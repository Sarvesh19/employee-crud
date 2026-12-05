# Employee CRUD (Spring Boot + MySQL + Docker + Azure)

Simple Employee Management REST API (CRUD) built with Spring Boot 3, JPA, MySQL.

## API Endpoints
- `GET    /api/employees`        - list
- `GET    /api/employees/{id}`   - get one
- `POST   /api/employees`        - create
- `PUT    /api/employees/{id}`   - update
- `DELETE /api/employees/{id}`   - delete
- `GET    /actuator/health`      - health check

Sample create body:
```json
{ "name": "Jane Doe", "email": "jane@example.com", "department": "Engineering", "salary": 85000 }
```

## 1. Run locally (Docker Compose) — recommended
Prereqs: Docker Desktop.
```bash
cd employee-crud
docker compose up --build
```
App: http://localhost:8080/api/employees  (MySQL runs in a container automatically)

## 2. Run locally without Docker
Prereqs: JDK 17, Maven, local MySQL running.
```bash
export SPRING_DATASOURCE_URL='jdbc:mysql://localhost:3306/employeedb?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC'
export SPRING_DATASOURCE_USERNAME=root
export SPRING_DATASOURCE_PASSWORD=<your-password>
mvn spring-boot:run
```

## 3. Build & test
```bash
mvn clean test
mvn clean package -DskipTests
docker build -t employee-crud:local .
```

## 4. Deploy to Azure (recommended: Azure Container Apps + ACR + Azure MySQL)
This keeps the app and DB as managed services (no VM to maintain). The app runs as a container in Azure Container Apps; MySQL uses Azure Database for MySQL Flexible Server.

### Prereqs
- Azure subscription, Azure CLI (`az`) installed, Docker installed
- GitHub repo with this project pushed

### 4.1 One-time Azure setup (CLI)
```bash
# login & vars
az login
RG=rg-employee
LOC=eastus
ACR=myacr12345          # globally unique, lowercase
APP=employee-api
ENV=employee-env
MYSQL=employee-mysql-12345  # globally unique
MYSQL_ADMIN=mysqladmin
MYSQL_PASS='ChangeMeStrong!123'

# resource group
az group create -n $RG -l $LOC

# Azure Container Registry
az acr create -n $ACR -g $RG --sku Basic --admin-enabled true
ACR_LOGIN_SERVER=$(az acr show -n $ACR --query loginServer -o tsv)

# Azure Database for MySQL Flexible Server
az mysql flexible-server create -g $RG -n $MYSQL -l $LOC \
  --admin-user $MYSQL_ADMIN --admin-password $MYSQL_PASS \
  --sku-name Standard_B1ms --tier Burstable --public-access 0.0.0.0 --yes
az mysql flexible-server db create -g $RG --server-name $MYSQL --database-name employeedb
# allow Azure services
az mysql flexible-server firewall-rule create -g $RG -n $MYSQL \
  --rule-name AllowAzure --start-ip-address 0.0.0.0 --end-ip-address 0.0.0.0

# Container Apps environment
az extension add --name containerapp --upgrade
az provider register --namespace Microsoft.App
az containerapp env create -n $ENV -g $RG -l $LOC

# (initial) create the container app with a placeholder image, then configure env vars
az containerapp create -n $APP -g $RG --environment $ENV \
  --image mcr.microsoft.com/k8se/quickstart:latest \
  --ingress external --target-port 8080

# set DB env vars (app reads SPRING_DATASOURCE_*)
MYSQL_HOST=$(az mysql flexible-server show -g $RG -n $MYSQL --query fullyQualifiedDomainName -o tsv)
az containerapp update -n $APP -g $RG --set-env-vars \
  SPRING_DATASOURCE_URL="jdbc:mysql://${MYSQL_HOST}:3306/employeedb?createDatabaseIfNotExist=true&useSSL=true&requireSSL=false&serverTimezone=UTC" \
  SPRING_DATASOURCE_USERNAME="${MYSQL_ADMIN}" \
  SPRING_DATASOURCE_PASSWORD="${MYSQL_PASS}" \
  SPRING_JPA_HIBERNATE_DDL_AUTO=update

# grant the container app permission to pull from ACR (managed identity)
az containerapp identity assign -n $APP -g $RG --system-assigned
PRINCIPAL_ID=$(az containerapp identity show -n $APP -g $RG --query principalId -o tsv)
ACR_ID=$(az acr show -n $ACR --query id -o tsv)
az role assignment create --assignee $PRINCIPAL_ID --role AcrPull --scope $ACR_ID
az containerapp registry set -n $APP -g $RG --server $ACR_LOGIN_SERVER --identity system
```

### 4.2 GitHub Actions (CI/CD) setup
Create a service principal and save as GitHub secret `AZURE_CREDENTIALS`:
```bash
SUB_ID=$(az account show --query id -o tsv)
az ad sp create-for-rbac --name "gh-employee-crud" --role contributor \
  --scopes /subscriptions/$SUB_ID/resourceGroups/$RG --sdk-auth
```
In GitHub repo > Settings > Secrets and variables > Actions, add:
- `AZURE_CREDENTIALS` = (JSON output from command above)
- `ACR_NAME` = `myacr12345`
- `AZURE_RESOURCE_GROUP` = `rg-employee`
- `CONTAINER_APP_NAME` = `employee-api`

Push to `main` -> workflow `.github/workflows/deploy-azure.yml` builds, tests, pushes image to ACR, deploys to Container Apps.

Manual first deploy (optional):
```bash
az acr login -n $ACR
docker build -t $ACR_LOGIN_SERVER/employee-crud:latest .
docker push $ACR_LOGIN_SERVER/employee-crud:latest
az containerapp update -n $APP -g $RG --image $ACR_LOGIN_SERVER/employee-crud:latest
az containerapp show -n $APP -g $RG --query properties.configuration.ingress.fqdn -o tsv
```

## 5. Where to deploy on Azure (options)
- **Azure Container Apps (recommended here):** best for containerized web APIs. Serverless scaling, managed ingress/HTTPS, easy CI/CD. Use with Azure DB for MySQL.
- **AKS (Azure Kubernetes Service):** use when you need full Kubernetes control/orchestration (you mentioned scaling to multiple instances/K8s later) — manifests are in `k8s/`.
- **Azure App Service for Containers:** simple PaaS for a single container web app.

## 6. Kubernetes (AKS) — for later orchestration
```bash
# create AKS and attach ACR
az aks create -g $RG -n employee-aks --node-count 2 --attach-acr $ACR --generate-ssh-keys
az aks get-credentials -g $RG -n employee-aks

# create secret (do NOT commit real secrets)
kubectl create secret generic app-secrets --from-literal=mysql-root-password='ChangeMeStrong!123'

# deploy (update image in k8s/app.yaml to your ACR name first)
kubectl apply -f k8s/mysql.yaml
kubectl apply -f k8s/app.yaml
kubectl get pods,svc
```
For production on AKS, prefer Azure Database for MySQL (managed) instead of a MySQL pod, and store secrets in Azure Key Vault (CSI driver).

## 7. Notes
- DB password/creds are injected via env vars/secrets — never hardcode for real envs.
- `spring.jpa.hibernate.ddl-auto=update` is convenient for dev; use migrations (Flyway/Liquibase) for prod.
