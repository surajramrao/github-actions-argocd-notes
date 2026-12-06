# Java/Maven PR validation on EKS

PR validation is the pre-merge part of CI. Post-merge CI builds, scans and publishes the production image and proposes a GitOps digest update. PR validation does not publish images or deploy.

## 1. ARC and credentials

Use a dedicated, isolated EKS runner pool for trusted internal PRs only. Do not attach production IAM roles or expose production networks to runner pods. For public repositories and untrusted fork PRs use GitHub-hosted runners with no sensitive credentials; never use pull_request_target to execute untrusted code. Restrict runner groups to approved repositories, use ephemeral runners, network policies and least privilege.

Store GitHub App credentials in AWS Secrets Manager under eks/github-runner-app, with JSON properties app_id, app_installation_id and app_private_key. Provision the secret securely outside Git; never commit actual values or put them in shell history. Grant only the ESO authentication identity secretsmanager:GetSecretValue and DescribeSecret on the specific secret ARN (and kms:Decrypt on its customer-managed key if required). The IAM trust policy for IRSA must restrict the OIDC subject to system:serviceaccount:arc-runners:secrets-sync-sa and audience to sts.amazonaws.com. Do not grant this role to runner pods. Pod Identity is an alternative with a separately configured ESO authentication model.

Example ESO manifests (requires installed ESO supporting external-secrets.io/v1; adjust for older CRDs):

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: arc-runners
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: secrets-sync-sa
  namespace: arc-runners
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::ACCOUNT_ID:role/eso-github-app
---
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: aws-secretsmanager-store
  namespace: arc-runners
spec:
  provider:
    aws:
      service: SecretsManager
      region: YOUR_AWS_REGION
      auth:
        jwt:
          serviceAccountRef:
            name: secrets-sync-sa
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: github-app-external-secret
  namespace: arc-runners
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secretsmanager-store
    kind: SecretStore
  target:
    name: github-app-secret
    creationPolicy: Owner
  data:
    - secretKey: github_app_id
      remoteRef:
        key: eks/github-runner-app
        property: app_id
    - secretKey: github_app_installation_id
      remoteRef:
        key: eks/github-runner-app
        property: app_installation_id
    - secretKey: github_app_private_key
      remoteRef:
        key: eks/github-runner-app
        property: app_private_key
```

ESO creates a native Kubernetes Secret; restrict RBAC and enable appropriate encryption at rest. Confirm ExternalSecret readiness before installing the scale set.

## 2. Install ARC

```bash
helm upgrade --install arc-controller --namespace arc-systems --create-namespace \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller
```

runner-values.yaml (replace URL with the trusted application repository or organization, not this public notes repository):

```yaml
githubConfigUrl: "https://github.com/YOUR_ORG/YOUR_PRIVATE_APP_REPO"
githubConfigSecret: github-app-secret
minRunners: 0
maxRunners: 10
template:
  spec:
    automountServiceAccountToken: false
    containers:
      - name: runner
        image: ghcr.io/actions/actions-runner:latest
        command: ["/home/runner/run.sh"]
        resources:
          requests:
            cpu: "1"
            memory: 2Gi
          limits:
            cpu: "2"
            memory: 4Gi
```

```bash
helm upgrade --install eks-java-runner --namespace arc-runners --create-namespace \
  -f runner-values.yaml \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set
```

Pin reviewed chart versions and runner image digest before production use. ARC scales on assigned jobs, not open PR count. Karpenter can provision underlying nodes when required.

## 3. PR validation workflow template

This is documentation, not an active workflow. Copy the YAML into .github/workflows/pr-validation.yml in a trusted private Java application repository only after configuring its prerequisites. Do not enable this internal runner workflow in the public notes repository.

```yaml
name: PR Validation (Java/Maven)
on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, ready_for_review]
permissions:
  contents: read
concurrency:
  group: pr-validation-${{ github.event.pull_request.number }}
  cancel-in-progress: true
jobs:
  validate:
    name: Java Code Quality and Security
    runs-on: eks-java-runner
    timeout-minutes: 30
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
          persist-credentials: false
      - name: Secret scanning
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GITLEAKS_LICENSE: ${{ secrets.GITLEAKS_LICENSE }}
          GITLEAKS_ENABLE_COMMENTS: "false"
          GITLEAKS_ENABLE_UPLOAD_ARTIFACT: "false"
      - name: Setup JDK
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: temurin
          cache: maven
      - name: Lint
        run: ./mvnw -B spotless:check
      - name: Compile, test and verify
        run: ./mvnw -B verify
      - name: Dependency vulnerability scan
        uses: aquasecurity/trivy-action@0.28.0
        with:
          scan-type: fs
          scan-ref: .
          scanners: vuln
          severity: HIGH,CRITICAL
          exit-code: '1'
      - name: SonarQube analysis and quality gate
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ vars.SONAR_HOST_URL }}
        run: |
          ./mvnw -B sonar:sonar \
            -Dsonar.projectKey=your-java-app-key \
            -Dsonar.qualitygate.wait=true
```

### Prerequisites and enforcement

- Configure Spotless in pom.xml, or replace the lint command with checkstyle:check if that is the configured linter. Never swallow lint failures.
- Configure JaCoCo XML coverage and test execution in pom.xml; Maven verify alone does not guarantee coverage.
- Ensure Trivy can discover Maven dependencies, including transitive dependencies; validate scanner output against the resolved dependency graph. Define an approved exception policy for vulnerabilities.
- Set SONAR_HOST_URL to the actual internal service URL, e.g. http://sonarqube.sonarqube.svc.cluster.local:9000 (prefer TLS where configured). Confirm service name, namespace, port and network policy. Use a project-scoped analysis token. Native SonarQube Server PR analysis requires Developer Edition or higher; scanner can autodetect GitHub PR metadata.
- Configure Gitleaks licensing if required for the organization and verify scan scope. Pin all actions to reviewed full commit SHAs before enabling; version tags above are illustrative and have not been runtime tested.
- Configure branch protection/rulesets on main: require Java Code Quality and Security check, approvals and up-to-date branches as appropriate. Prevent unauthorized bypass. If merge queue is enabled, configure and test merge_group validation separately.
- For untrusted public PRs, use a separate GitHub-hosted validation workflow without internal secrets. Do not treat a skipped internal job as successful mandatory validation.
- Post-merge CI should build the image, scan it, push to ECR using OIDC, and propose a GitOps digest update. Argo CD reconciles after GitOps approval.

## References

- https://docs.github.com/en/actions/tutorials/use-actions-runner-controller/get-started
- https://external-secrets.io/latest/provider/aws-secrets-manager/
- https://docs.sonarsource.com/sonarqube-server/
- https://trivy.dev/

This template requires environment-specific configuration and testing before activation.
