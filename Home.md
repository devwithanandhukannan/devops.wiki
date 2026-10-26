# .NET Application to AWS ECS (Fargate) സമ്പൂർണ്ണ ഡിപ്ലോയ്‌മെന്റ് ഗൈഡ് (Malayalam)

ഈ ഡോക്യുമെന്റിൽ ഒരു **.NET Web API / Application**, **Dockerize** ചെയ്ത്, **GitHub Actions CI/CD** വഴി **Amazon ECR**-ലേക്ക് പുഷ് ചെയ്യാനും, തുടർന്ന് **AWS Secrets Manager**, **IAM Roles** എന്നിവ സംയോജിപ്പിച്ച് **AWS ECS (Fargate)**-ൽ സീറോ-ഡൗൺടൈമോടെ ഡിപ്ലോയ് ചെയ്യാനുമുള്ള മുഴുവൻ ഘട്ടങ്ങളും ലളിതമായി വിശദീകരിച്ചിരിക്കുന്നു.

---

## 📑 ഉള്ളടക്കം (Table of Contents)
1. [ആർക്കിടെക്ചർ അവലോകനം (Architecture Flow)](#1-ആർക്കിടെക്ചർ-അവലോകനം-architecture-flow)
2. [ഘട്ടം 1: .NET Dockerfile തയ്യാറാക്കൽ](#ഘട്ടം-1-net-dockerfile-തയ്യാറാക്കൽ)
3. [ഘട്ടം 2: Amazon ECR-ൽ Repository നിർമ്മിക്കൽ](#ഘട്ടം-2-amazon-ecr-ൽ-repository-നിർമ്മിക്കൽ)
4. [ഘട്ടം 3: GitHub Actions CI/CD കോൺഫിഗറേഷൻ](#ഘട്ടം-3-github-actions-cicd-കോൺഫിഗറേഷൻ)
5. [ഘട്ടം 4: AWS Secrets Manager-ൽ രഹസ്യങ്ങൾ സൂക്ഷിക്കൽ](#ഘട്ടം-4-aws-secrets-manager-ൽ-രഹസ്യങ്ങൾ-സൂക്ഷിക്കൽ)
6. [ഘട്ടം 5: IAM Role (Task Execution Role) അനുമതികൾ](#ഘട്ടം-5-iam-role-task-execution-role-അനുമതികൾ)
7. [ഘട്ടം 6: Amazon ECS Cluster നിർമ്മിക്കൽ](#ഘട്ടം-6-amazon-ecs-cluster-നിർമ്മിക്കൽ)
8. [ഘട്ടം 7: ECS Task Definition കോൺഫിഗറേഷൻ](#ഘട്ടം-7-ecs-task-definition-കോൺഫിഗറേഷൻ)
9. [ഘട്ടം 8: ECS Service വഴി ആപ്പ് ലൈവാക്കൽ](#ഘട്ടം-8-ecs-service-വഴി-ആപ്പ്-ലൈവാക്കൽ)
10. [ഘട്ടം 9: ലൈവ് പരിശോധനയും ഡീബഗ്ഗിംഗും (Testing & Debugging)](#ഘട്ടം-9-ലൈവ്-പരിശോധനയും-ഡീബഗ്ഗിംഗും-testing--debugging)

---

## 1. ആർക്കിടെക്ചർ അവലോകനം (Architecture Flow)

```text
[ Developer ]
     │  git push origin main
     ▼
[ GitHub Repository ]
     │  GitHub Actions Trigger
     ▼
[ GitHub Actions Runner ]
     │  1. Check out .NET code
     │  2. Authenticate with AWS ECR
     │  3. Build Docker image
     │  4. Push image to Amazon ECR
     ▼
[ Amazon ECR (Container Registry) ]
     │  Stores Docker image tag (e.g. :latest)
     ▼
[ AWS ECS (Elastic Container Service - Fargate) ]
     │
     ├── Task Execution Role ──► Fetches Secrets from [ AWS Secrets Manager ]
     │                           (MongoDB URL, JWT Keys, API Keys)
     │
     ├── Task Role ────────────► Access to [ Amazon S3 Bucket ]
     │                           (Medical reports, invoices)
     ▼
[ Running .NET Container ]
     │  Port 80 (HTTP)
     ▼
[ Application Load Balancer / Public Ingress ]
     │
     ▼
[ Live End Users / Swagger UI ]
```

---

## ഘട്ടം 1: .NET Dockerfile തയ്യാറാക്കൽ

നിങ്ങളുടെ .NET പ്രൊജക്റ്റിന്റെ റൂട്ട് ഫോൾഡറിൽ (Root folder) `Dockerfile` എന്ന പേരിൽ ഫയൽ നിർമ്മിച്ച് താഴെ കാണുന്ന കോഡ് നൽകുക:

```dockerfile
# 1. ആപ്പ് ബിൽഡ് ചെയ്യുന്ന ഘട്ടം (Build Stage)
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /app

# പ്രൊജക്റ്റ് ഫയൽ കോപ്പി ചെയ്ത് ഡിപൻഡൻസികൾ റീസ്റ്റോർ ചെയ്യുന്നു
COPY *.csproj ./
RUN dotnet restore

# മുഴുവൻ കോഡും കോപ്പി ചെയ്ത് റിലീസ് മോഡിൽ പബ്ലിഷ് ചെയ്യുന്നു
COPY . ./
RUN dotnet publish -c Release -o /out

# 2. കണ്ടെയ്നർ റൺ ചെയ്യുന്ന ഘട്ടം (Lightweight Runtime Stage)
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
COPY --from=build /out .

# കണ്ടെയ്നർ ലിസൺ ചെയ്യുന്ന പോർട്ട് (80)
ENV ASPNETCORE_HTTP_PORTS=80
EXPOSE 80

# നിങ്ങളുടെ പ്രൊജക്റ്റിന്റെ യഥാർത്ഥ DLL ഫയൽ നാമം ഇവിടെ നൽകുക
ENTRYPOINT ["dotnet", "YourProjectName.dll"]
```

> **ശ്രദ്ധിക്കുക:** `YourProjectName.dll` എന്നതിന് പകരം നിങ്ങളുടെ .NET ആപ്പിന്റെ പേര് നൽകുക. ഒപ്പം `.dockerignore` ഫയൽ ഉണ്ടാക്കി `bin`, `obj`, `.git` എന്നിവ ചേർക്കുക.

---

## ഘട്ടം 2: Amazon ECR-ൽ Repository നിർമ്മിക്കൽ

1. AWS Console-ൽ **Amazon ECR** (Elastic Container Registry) തുറക്കുക.
2. മഞ്ഞ നിറത്തിലുള്ള **`Create repository`** ക്ലിക്ക് ചെയ്യുക.
3. **Visibility**: `Private` തിരഞ്ഞെടുക്കുക.
4. **Repository name**: `apendir-backend` എന്ന് നൽകുക.
5. താഴെ പോയി **Create repository** ക്ലിക്ക് ചെയ്യുക.

---

## ഘട്ടം 3: GitHub Actions CI/CD കോൺഫിഗറേഷൻ

നിങ്ങൾ `main` ബ്രാഞ്ചിലേക്ക് കോഡ് പുഷ് ചെയ്യുമ്പോൾ ഓട്ടോമാറ്റിക്കായി ഇമേജ് ബിൽഡ് ചെയ്ത് ECR-ലേക്ക് അപ്‌ലോഡ് ചെയ്യാൻ:

### A. GitHub Secrets സെറ്റ് ചെയ്യുക
GitHub Repo -> **Settings** -> **Secrets and variables** -> **Actions** -> **New repository secret**:
- `AWS_ACCESS_KEY_ID`: നിങ്ങളുടെ AWS IAM അഡ്മിൻ Access Key.
- `AWS_SECRET_ACCESS_KEY`: നിങ്ങളുടെ AWS IAM Secret Access Key.

### B. Workflow ഫയൽ ഉണ്ടാക്കുക
പ്രൊജക്റ്റിൽ `.github/workflows/ecr-push.yml` എന്ന ഫയൽ ഉണ്ടാക്കി താഴെ കാണുന്നത് പേസ്റ്റ് ചെയ്യുക:

```yaml
name: Build and Push Docker Image to AWS ECR

on:
  push:
    branches:
      - main

jobs:
  build-and-push:
    name: Build & Push to ECR
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-south-1

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, tag, and push image to Amazon ECR
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          ECR_REPOSITORY: apendir-backend
          IMAGE_TAG: latest
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          echo "Successfully pushed new Docker image to ECR!"
```

---

## ഘട്ടം 4: AWS Secrets Manager-ൽ രഹസ്യങ്ങൾ സൂക്ഷിക്കൽ

ഡാറ്റാബേസ് പാസ്‌വേഡുകളും API കീകളും കോഡിൽ ഹാർഡ്‌കോഡ് ചെയ്യാതെ സുരക്ഷിതമായി സൂക്ഷിക്കാൻ:

1. AWS Console-ൽ **Secrets Manager** തുറക്കുക -> **Store a new secret**.
2. **Secret type**: `Other type of secret`.
3. **Key/value pairs** നൽകുക (.NET കൺവെൻഷനായ ഇരട്ട അണ്ടർസ്കോർ `__` ഉപയോഗിക്കുക):
   - `ConnectionStrings__MongoAtlas` = `mongodb+srv://...`
   - `JwtSettings__Secret` = `SuperSecretJwtKey...`
   - `AWS__Region` = `ap-south-1`
   - `AWS__S3BucketName` = `apendir-medical-reports-prod`
4. **Secret name**: `apendir/backend/secrets` എന്ന് നൽകി സേവ് ചെയ്യുക.
5. നിർമ്മിച്ച സീക്രട്ടിന്റെ **Secret ARN** കോപ്പി ചെയ്തു വെയ്ക്കുക:
   `arn:aws:secretsmanager:ap-south-1:145884810267:secret:apendir/backend/secrets-XXXXXX`

---

## ഘട്ടം 5: IAM Role (Task Execution Role) അനുമതികൾ

ECS കണ്ടെയ്നറിന് ECR-ൽ നിന്ന് ഇമേജ് വലിച്ചെടുക്കാനും Secrets Manager വായിക്കാനും പെർമിഷൻ നൽകണം:

1. **IAM** -> **Roles** -> **`ecsTaskExecutionRole`** തുറക്കുക.
2. **Add permissions** -> **Create inline policy** ക്ലിക്ക് ചെയ്യുക (JSON ടാബ്):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:ap-south-1:145884810267:secret:apendir/backend/secrets-*"
    }
  ]
}
```
3. പോളിസിക്ക് `AllowSecretsAccess` എന്ന് പേര് നൽകി സേവ് ചെയ്യുക.

---

## ഘട്ടം 6: Amazon ECS Cluster നിർമ്മിക്കൽ

1. AWS Console-ൽ **Amazon ECS** സന്ദർശിക്കുക.
2. **Clusters** -> **Create cluster**.
3. **Cluster name**: `default` (അല്ലെങ്കിൽ നിങ്ങളുടെ ഇഷ്ടമുള്ള പേര്).
4. **Infrastructure**: **AWS Fargate (serverless)** തിരഞ്ഞെടുക്കുക.
5. **Create** ക്ലിക്ക് ചെയ്യുക.

---

## ഘട്ടം 7: ECS Task Definition കോൺഫിഗറേഷൻ

1. ECS Console-ൽ **Task definitions** -> **Create new task definition**.
2. **Task definition family**: `default-apendir-backend-d8db`.
3. **Infrastructure**:
   - Launch type: `AWS Fargate`
   - CPU: `0.5 vCPU`, Memory: `1 GB`
4. **Task execution role**: `ecsTaskExecutionRole` തിരഞ്ഞെടുക്കുക.
5. **Container Details**:
   - Container Name: `apendir-container`
   - Image URI: `145884810267.dkr.ecr.ap-south-1.amazonaws.com/apendir-backend:latest`
   - Port mappings: Container port `80` (TCP, HTTP)
6. **Environment variables (Secrets ലിങ്ക് ചെയ്യുക)**:
   - Key: `ConnectionStrings__MongoAtlas`
     - Type: `ValueFrom`
     - Value: `arn:aws:secretsmanager:ap-south-1:145884810267:secret:apendir/backend/secrets-XXXXXX:ConnectionStrings__MongoAtlas::`
   - Key: `JwtSettings__Secret`
     - Type: `ValueFrom`
     - Value: `arn:aws:secretsmanager:ap-south-1:145884810267:secret:apendir/backend/secrets-XXXXXX:JwtSettings__Secret::`
7. **Create** ക്ലിക്ക് ചെയ്യുക (പുതിയൊരു Revision നിർമ്മിക്കപ്പെടും).

---

## ഘട്ടം 8: ECS Service വഴി ആപ്പ് ലൈവാക്കൽ

1. നിങ്ങളുടെ ECS ക്ലസ്റ്ററിലേക്ക് (`default`) പോകുക.
2. **Services** ടാബിൽ **Create** ക്ലിക്ക് ചെയ്യുക (അല്ലെങ്കിൽ നിലവിലുള്ള സർവീസ് തിരഞ്ഞെടുത്ത് **Update** ക്ലിക്ക് ചെയ്യുക).
3. **Deployment configuration**:
   - Family: `default-apendir-backend-d8db`
   - Revision: ഏറ്റവും പുതിയത് (ഉദാ: `LATEST`)
   - Service name: `apendir-backend-d8db`
   - Desired tasks: `1`
4. **Networking**:
   - നിങ്ങളുടെ **VPC**, സബ്‌നെറ്റുകൾ (Subnets) തിരഞ്ഞെടുക്കുക.
   - **Public IP**: `Turn on` ചെയ്യുക.
   - **Security group**: പോർട്ട് 80 (HTTP) ഓപ്പൺ ആയിരിക്കണം.
5. **Create / Update** ക്ലിക്ക് ചെയ്യുക.

---

## ഘട്ടം 9: ലൈവ് പരിശോധനയും ഡീബഗ്ഗിംഗും (Testing & Debugging)

### 1. പുതിയ ഇമേജ് എത്തുമ്പോൾ സർവീസ് വീണ്ടും വിന്യസിക്കാൻ (Force Redeployment)
GitHub Actions വഴി ECR-ലേക്ക് പുതിയ ഇമേജ് എത്തിയാൽ, AWS CloudShell-ൽ ഈ ഒരൊറ്റ കമാൻഡ് റൺ ചെയ്താൽ മതി:
```bash
aws ecs update-service \
    --cluster default \
    --service apendir-backend-d8db \
    --force-new-deployment
```

### 2. ലൈവ് ആപ്പ് ബ്രൗസറിൽ പരിശോധിക്കുക
നിങ്ങളുടെ ECS Service-ലെ **Public ingress path** അല്ലെങ്കിൽ ടാസ്കിന്റെ **Public IP** ബ്രൗസറിൽ തുറക്കുക:
```text
https://<YOUR_INGRESS_DOMAIN>/swagger
```

### 3. കണ്ടെയ്നറിനുള്ളിൽ നേരിട്ട് കയറി പരിശോധിക്കാൻ (ECS Exec)
```bash
aws ecs execute-command \
    --cluster default \
    --task <YOUR_TASK_ID> \
    --container apendir-container \
    --interactive \
    --command "/bin/sh"
```
കണ്ടെയ്നറിനുള്ളിൽ എത്തിയാൽ എൻവയോൺമെന്റ് വേരിയബിളുകൾ കാണാൻ `printenv` എന്ന് റൺ ചെയ്യുക.

---

### ചെലവ് കുറയ്ക്കാനുള്ള നുറുങ്ങുകൾ (Cost Tips)
- പരീക്ഷണം കഴിഞ്ഞയുടൻ ECS Service-ന്റെ **Desired tasks = 0** ആക്കുകയോ സർവീസ് ഡിലീറ്റ് ചെയ്യുകയോ ചെയ്യുക.
- Secrets Manager-ന് മാസം $0.40 ചാർജ്ജ് വരും; പൂർണ്ണമായും സൗജന്യമായി വേണമെങ്കിൽ **AWS Systems Manager (SSM) Parameter Store (Standard)** ഉപയോഗിക്കാം.
