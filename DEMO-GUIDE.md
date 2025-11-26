# Cross-Organization Azure DevOps Pipeline Templates Demo

## Overview

This document provides a complete guide for setting up and demonstrating cross-organization Azure DevOps pipeline templates using GitHub Enterprise Cloud.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  GitHub Enterprise Cloud                                    │
│                                                              │
│  ┌───────────────────────────┐  ┌──────────────────────┐  │
│  │ samcogan-templates org    │  │ samcogan-demo org    │  │
│  │                           │  │                      │  │
│  │ ┌───────────────────────┐ │  │ ┌────────────────┐ │  │
│  │ │azure-pipeline-        │ │  │ │ sample-app     │ │  │
│  │ │templates              │ │  │ │                │ │  │
│  │ │                       │ │  │ │ ┌────────────┐ │ │  │
│  │ │ • container-build.yml │◄────┼─┤│Consumes    │ │ │  │
│  │ │ • security-scan.yml   │ │  │ │ │templates   │ │ │  │
│  │ │ • code-build.yml      │ │  │ │ └────────────┘ │ │  │
│  │ │ • deploy-stage.yml    │ │  │ │                │ │  │
│  │ └───────────────────────┘ │  │ └────────────────┘ │  │
│  └───────────────────────────┘  └──────────────────────┘  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
                        │
                        ▼
              ┌──────────────────┐
              │  Azure DevOps    │
              │                  │
              │  Pipeline runs   │
              │  using templates │
              └──────────────────┘
```

## Repositories

### 1. Template Repository
**Location**: `samcogan-templates/azure-pipeline-templates`  
**URL**: https://github.com/samcogan-templates/azure-pipeline-templates

**Contents**:
- `templates/container-build.yml` - Container image build and push
- `templates/security-scan.yml` - Security scanning (code, dependencies, containers)
- `templates/code-build.yml` - Multi-language code build (dotnet, maven, gradle, npm, python)
- `templates/deploy-stage.yml` - Deployment to Azure services

### 2. Consumer Repository
**Location**: `samcogan-demo/sample-app`  
**URL**: https://github.com/samcogan-demo/sample-app

**Contents**:
- Simple .NET 8 web application
- `azure-pipelines.yml` - Pipeline that references cross-org templates
- Dockerfile for containerization

## Setup Instructions

### Prerequisites

- GitHub Enterprise Cloud account
- Access to both organizations (`samcogan-templates` and `samcogan-demo`)
- Azure DevOps organization
- Azure subscription (for deployment testing)

### Step 1: GitHub App Configuration

For cross-organization template access, configure a GitHub App:

#### 1.1 Create GitHub App

1. Go to either organization's settings
2. Navigate to **Settings** → **Developer settings** → **GitHub Apps**
3. Click **New GitHub App**
4. Configure:
   - **Name**: `Azure DevOps Pipeline Integration` (or your preferred name)
   - **Homepage URL**: Your Azure DevOps organization URL
   - **Webhook**: Uncheck "Active" (not needed for this use case)
   
5. Set **Repository permissions**:
   - **Contents**: Read-only
   - **Metadata**: Read-only
   - **Pull requests**: Read-only (optional, for PR builds)
   
6. Set **Where can this GitHub App be installed?**
   - Select **Any account**

7. Click **Create GitHub App**

8. **Generate a private key**:
   - After creation, scroll down to "Private keys"
   - Click **Generate a private key**
   - Save the downloaded `.pem` file securely

9. **Note the App ID** (shown at the top of the app settings page)

#### 1.2 Install GitHub App in Both Organizations

1. From the GitHub App settings, click **Install App**
2. Install in **samcogan-templates** organization:
   - Choose **Only select repositories**
   - Select `azure-pipeline-templates`
   - Click **Install**

3. Install in **samcogan-demo** organization:
   - Choose **Only select repositories**
   - Select `sample-app`
   - Click **Install**

### Step 2: Azure DevOps Service Connection

#### 2.1 Create GitHub Service Connection

1. In Azure DevOps, go to **Project Settings** → **Service connections**
2. Click **New service connection** → **GitHub**
3. Choose **GitHub App** as the authentication method
4. Enter:
   - **GitHub App ID**: The App ID from Step 1.1
   - **GitHub App private key**: Paste the contents of the `.pem` file
5. Name it **GitHubConnection**
6. Click **Verify and save**

#### 2.2 Verify Connection Access

1. Edit the service connection
2. Verify it shows access to both organizations
3. Ensure both repositories are listed:
   - `samcogan-templates/azure-pipeline-templates`
   - `samcogan-demo/sample-app`

### Step 3: Azure Service Connections

#### 3.1 Create Azure Resource Manager Connection

1. Go to **Project Settings** → **Service connections**
2. Click **New service connection** → **Azure Resource Manager**
3. Choose **Service principal (automatic)**
4. Select your Azure subscription
5. Name it **AzureDevConnection**
6. Grant access permission to all pipelines (or specific ones)
7. Click **Save**

#### 3.2 Create Azure Container Registry Connection

1. Go to **Project Settings** → **Service connections**
2. Click **New service connection** → **Docker Registry**
3. Choose **Azure Container Registry**
4. Select your subscription and registry
5. Name it **myACR** (or update the pipeline variable)
6. Click **Save**

### Step 4: Create Azure Resources (Optional for full demo)

```bash
# Login to Azure
az login

# Create resource group
az group create --name rg-sampleapp --location eastus

# Create Azure Container Registry
az acr create --resource-group rg-sampleapp --name sampleappacr --sku Basic

# Create App Service Plan
az appservice plan create --name plan-sampleapp --resource-group rg-sampleapp --is-linux --sku B1

# Create App Service for Development
az webapp create --resource-group rg-sampleapp --plan plan-sampleapp --name sampleapp-dev --deployment-container-image-name nginx

# Create App Service for Production
az webapp create --resource-group rg-sampleapp --plan plan-sampleapp --name sampleapp-prod --deployment-container-image-name nginx
```

### Step 5: Configure Azure DevOps Pipeline

#### 5.1 Create Pipeline

1. In Azure DevOps, go to **Pipelines** → **Create Pipeline**
2. Choose **GitHub**
3. Select the **samcogan-demo/sample-app** repository
4. Choose **Existing Azure Pipelines YAML file**
5. Select `/azure-pipelines.yml`
6. Click **Continue**

#### 5.2 Authorize External Repository Access

When you run the pipeline for the first time, you'll need to authorize access:

1. The pipeline will pause and request permission
2. Click **View** on the permission request
3. Authorize access to the `samcogan-templates/azure-pipeline-templates` repository
4. Click **Permit**

#### 5.3 Update Pipeline Variables (if needed)

Edit `azure-pipelines.yml` in the `sample-app` repository to match your configuration:

```yaml
variables:
  - name: imageName
    value: 'sampleapp'  # Your image name
  - name: containerRegistry
    value: 'myACR'  # Your ACR service connection name
```

Update the service connection names:
```yaml
resources:
  repositories:
    - repository: templates
      endpoint: GitHubConnection  # Your GitHub service connection name
```

### Step 6: Create Azure DevOps Environments

1. Go to **Pipelines** → **Environments**
2. Create **Development** environment:
   - Click **New environment**
   - Name: `Development`
   - Resource: None
   - Click **Create**

3. Create **Production** environment with approval:
   - Click **New environment**
   - Name: `Production`
   - Resource: None
   - Click **Create**
   - Click the **⋮** menu → **Approvals and checks**
   - Add **Approvals**
   - Add approvers
   - Click **Create**

## Testing the Demo

### Test 1: Verify Template Access

1. Run the pipeline in Azure DevOps
2. Check that it successfully checks out the template repository
3. Verify logs show: `Checking out samcogan-templates/azure-pipeline-templates@main`

### Test 2: Validate Template Execution

1. Check that each stage runs:
   - Build stage (code build + container build)
   - Security scan stage
   - Deploy to Development
   - Deploy to Production (with approval)

2. Verify template parameters are correctly passed

### Test 3: Cross-Org Permissions

1. Verify the GitHub App has access to both repositories
2. Check service connection permissions in Azure DevOps
3. Confirm external repository authorization is in place

## Demonstration Script

### Part 1: Architecture Overview (5 minutes)

1. Show the two GitHub organizations
2. Explain the template repository structure
3. Show the consumer repository
4. Explain the cross-org relationship

### Part 2: Template Repository Walkthrough (10 minutes)

1. Open `samcogan-templates/azure-pipeline-templates`
2. Show each template file:
   - `container-build.yml` - Explain parameters and steps
   - `security-scan.yml` - Show different scan types
   - `code-build.yml` - Highlight multi-language support
   - `deploy-stage.yml` - Explain deployment options
3. Show the README documentation

### Part 3: Consumer Pipeline Configuration (10 minutes)

1. Open `samcogan-demo/sample-app`
2. Show the application code (simple .NET app)
3. Open `azure-pipelines.yml`
4. Explain the key sections:
   ```yaml
   resources:
     repositories:
       - repository: templates
         type: github
         name: samcogan-templates/azure-pipeline-templates
         endpoint: GitHubConnection
   ```
5. Show template usage:
   ```yaml
   - template: templates/container-build.yml@templates
     parameters:
       imageName: $(imageName)
   ```

### Part 4: Permissions and Access Setup (15 minutes)

1. **GitHub App Configuration**:
   - Show the GitHub App in organization settings
   - Demonstrate installed repositories
   - Show permissions (Contents: Read, Metadata: Read)

2. **Azure DevOps Service Connection**:
   - Open service connection settings
   - Show GitHub App authentication
   - Verify organization access

3. **Pipeline Permissions**:
   - Show external repository authorization
   - Explain security implications

### Part 5: Live Pipeline Execution (10 minutes)

1. Trigger a pipeline run
2. Show the checkout of external repository
3. Watch stages execute using templates
4. Point out where templates are being used
5. Show approval gate for production deployment

### Part 6: Troubleshooting Common Issues (10 minutes)

1. **"Repository not found" error**:
   - Check GitHub App installation
   - Verify service connection permissions
   - Confirm repository name is correct

2. **"Template not found" error**:
   - Verify template path: `templates/template-name.yml@templates`
   - Check branch reference: `ref: refs/heads/main`

3. **Permission denied**:
   - Authorize external repository in Azure DevOps
   - Check GitHub App permissions
   - Verify service connection access

## Key Points to Emphasize

1. **Centralized Template Management**: Updates in the template repo automatically affect all consumers
2. **Cross-Org Capabilities**: GitHub Enterprise Cloud enables sharing across organization boundaries
3. **Security**: GitHub App provides secure, scoped access
4. **Reusability**: Templates eliminate duplication and ensure consistency
5. **Governance**: Centralized templates enforce organizational standards

## Troubleshooting Guide

### Issue: Pipeline can't access template repository

**Symptoms**: Error message "Repository 'samcogan-templates/azure-pipeline-templates' not found"

**Solutions**:
1. Verify GitHub App is installed in both organizations
2. Check service connection has correct App ID and private key
3. Ensure repository names are exact (case-sensitive)
4. Confirm the service connection is authorized in Azure DevOps

### Issue: Template file not found

**Symptoms**: Error "The template file 'templates/container-build.yml' was not found"

**Solutions**:
1. Verify the template path is correct
2. Check the branch reference (`ref: refs/heads/main`)
3. Ensure template files exist in the repository
4. Verify the `@templates` repository alias is correct

### Issue: Permission denied on checkout

**Symptoms**: "Permission denied" or "Unauthorized" during repository checkout

**Solutions**:
1. Authorize the external repository in Azure DevOps pipeline permissions
2. Check GitHub App has Contents: Read permission
3. Verify the GitHub App installation hasn't been revoked
4. Confirm service connection is not expired

### Issue: Parameters not being passed to templates

**Symptoms**: Template uses default values instead of provided parameters

**Solutions**:
1. Check parameter names match exactly (case-sensitive)
2. Verify indentation in YAML is correct
3. Ensure parameters are defined in the template
4. Check for typos in parameter values

## Best Practices

1. **Version Control Templates**: Use tags or branches for stable template versions
2. **Document Parameters**: Keep template documentation up-to-date
3. **Test Changes**: Test template changes in a dev environment first
4. **Least Privilege**: Grant minimal permissions needed (read-only for templates)
5. **Monitor Access**: Regularly audit GitHub App installations and permissions
6. **Use Environments**: Leverage Azure DevOps environments for deployment approvals
7. **Secure Secrets**: Never hardcode secrets in templates or pipelines

## Additional Resources

- [Azure Pipelines YAML Schema](https://docs.microsoft.com/azure/devops/pipelines/yaml-schema)
- [Template Types in Azure Pipelines](https://docs.microsoft.com/azure/devops/pipelines/process/templates)
- [GitHub Apps Documentation](https://docs.github.com/apps)
- [Azure DevOps Service Connections](https://docs.microsoft.com/azure/devops/pipelines/library/service-endpoints)

## Support

For questions or issues:
- Template Repository: https://github.com/samcogan-templates/azure-pipeline-templates
- Sample App Repository: https://github.com/samcogan-demo/sample-app
