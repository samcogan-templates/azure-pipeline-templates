# Azure DevOps Pipeline Templates

This repository contains reusable Azure DevOps pipeline templates for common CI/CD tasks. These templates are designed to be referenced from other repositories, including cross-organization usage.

## Available Templates

### 1. Container Build Template (`templates/container-build.yml`)
Builds and pushes Docker container images.

**Parameters:**
- `dockerfilePath`: Path to Dockerfile (default: 'Dockerfile')
- `imageName`: Name of the container image
- `imageTag`: Tag for the image (default: Build.BuildId)
- `containerRegistry`: Azure Container Registry service connection
- `buildContext`: Docker build context (default: '.')

### 2. Security Scan Template (`templates/security-scan.yml`)
Runs security scans on code, dependencies, and containers.

**Parameters:**
- `scanType`: Type of scan (all/code/container/dependencies)
- `imageName`: Container image to scan
- `imageTag`: Image tag (default: 'latest')
- `failOnSeverity`: Severity level to fail on (CRITICAL/HIGH/MEDIUM/LOW)

### 3. Code Build Template (`templates/code-build.yml`)
Builds applications using various build tools.

**Parameters:**
- `buildTool`: Build tool to use (dotnet/maven/gradle/npm/python)
- `buildConfiguration`: Build configuration (default: 'Release')
- `projectPath`: Path to project (default: '.')
- `runTests`: Whether to run tests (default: true)
- `publishArtifacts`: Whether to publish artifacts (default: true)

### 4. Deploy Stage Template (`templates/deploy-stage.yml`)
Deploys applications to various Azure services.

**Parameters:**
- `environment`: Target environment name
- `serviceConnection`: Azure service connection
- `deploymentType`: Type of deployment (container/webapp/function/kubernetes)
- `resourceName`: Name of the Azure resource
- `imageName`: Container image name (for container deployments)
- `imageTag`: Image tag (default: 'latest')
- `requiresApproval`: Whether deployment requires approval (default: true)

## Using Templates from Another Repository

### Same Organization

```yaml
resources:
  repositories:
    - repository: templates
      type: github
      name: samcogan-templates/azure-pipeline-templates
      endpoint: GitHubConnection

jobs:
  - template: templates/container-build.yml@templates
    parameters:
      imageName: 'myapp'
      containerRegistry: 'myACR'
```

### Cross-Organization (GitHub Enterprise Cloud)

For cross-organization template usage, you need to configure additional permissions:

```yaml
resources:
  repositories:
    - repository: templates
      type: github
      name: samcogan-templates/azure-pipeline-templates
      endpoint: GitHubConnection
      ref: refs/heads/main

jobs:
  - template: templates/container-build.yml@templates
    parameters:
      imageName: 'myapp'
      containerRegistry: 'myACR'
```

## Cross-Organization Setup Requirements

### 1. GitHub App Configuration

To enable cross-organization template access, you need to configure a GitHub App:

1. **Create a GitHub App** (if not already created)
   - Go to Organization Settings → Developer settings → GitHub Apps
   - Create a new GitHub App or use an existing one
   - Grant the following permissions:
     - Repository permissions:
       - Contents: Read
       - Metadata: Read

2. **Install the GitHub App in Both Organizations**
   - Install the app in `samcogan-templates` (template org)
   - Install the app in `samcogan-demo` (consuming org)
   - Grant repository access to the relevant repositories

3. **Configure Azure DevOps Service Connection**
   - In Azure DevOps, create a GitHub service connection
   - Use the GitHub App authentication method
   - Provide the App ID and generate a private key
   - Test the connection

### 2. Repository Permissions

- The template repository (`azure-pipeline-templates`) should be accessible to the GitHub App
- The consuming repository needs read access to the template repository
- For private template repositories, ensure the service connection has appropriate access

### 3. Azure DevOps Pipeline Configuration

- Use the same service connection name in both organizations
- Reference the full repository path: `organization/repository`
- Specify the branch/ref explicitly when using cross-org templates

## Best Practices

1. **Version Control**: Use specific branches or tags for stable template versions
2. **Testing**: Test templates in a development environment before using in production
3. **Documentation**: Keep template parameters well-documented
4. **Security**: Regularly scan templates for security vulnerabilities
5. **Permissions**: Follow the principle of least privilege for GitHub App permissions

## Example Usage

See the [samcogan-demo](https://github.com/samcogan-demo) organization for examples of consuming these templates.

## Support

For issues or questions, please open an issue in this repository.
