## Overview
This document describes the migration process of the CI/CD pipeline from Jenkins to GitHub Actions. The goal is to improve scalability, reduce maintenance overhead, and integrate better with GitHub repositories.

## Current State (Jenkins)
- Jenkins is used for building, testing, and deploying services.
- Pipelines are defined using **Jenkinsfile**.
- Uses AWS credentials stored in Jenkins.
- Deployment is triggered manually and automatically.

## Migration Plan
### 1. Evaluate the Current Jenkins Pipeline
- Identify key steps in the **Jenkinsfile**.
- Understand the dependencies (AWS credentials, Docker images, environment variables).
- Check for any scripts or external integrations used in the pipeline.

### 2. Design GitHub Actions Workflow
- Define **jobs** and **steps** based on the Jenkins pipeline.
- Configure environment variables and secrets in **GitHub Secrets**.
- Implement **Multi-Environment CI/CD Strategy** (Production, Staging, Development).
- Integrate **Semantic Release** for automated versioning and releases.
- Set up necessary actions for:
  - **Building Docker images**
  - **Running tests**
  - **Deploying to AWS ECS/EKS**
  - **Notifying teams via Slack/Email**

### 3. Create `.github/workflows/ci-cd.yml`

```yml
name: Deploy to AWS ECS with Semantic Release

on:
  push:
    branches:
      - stage
  pull_request:
    branches:
      - main

permissions:
  contents: write

env:
  AWS_REGION: us-west-2
  SERVICE_NAME: kafka-socketio-server
  TASK_FAMILY: kafka-socketio-server
  IMAGE_TAG: v_${{ github.run_number }}

jobs:
  deploy-stage:
    name: Deploy to Staging
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Configure AWS Credentials for Stage
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID_STAGE }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY_STAGE }}
          aws-region: $AWS_REGION

      - name: Login to AWS ECR
        run: |
          aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin ${{ secrets.STAGE_AWS_ACCOUNT_ID }}.dkr.ecr.$AWS_REGION.amazonaws.com

      - name: Build and Push Docker Image
        run: |
          docker build -t ${{ secrets.STAGE_AWS_ACCOUNT_ID }}.dkr.ecr.$AWS_REGION.amazonaws.com/$SERVICE_NAME:$IMAGE_TAG .
          docker push ${{ secrets.STAGE_AWS_ACCOUNT_ID }}.dkr.ecr.$AWS_REGION.amazonaws.com/$SERVICE_NAME:$IMAGE_TAG

      - name: Register New ECS Task Definition
        run: |
          sed -e "s;%BUILD_NUMBER%;${{ env.IMAGE_TAG }};g" socketio-server-kafka.json > kafka-socketio-server-${{ env.IMAGE_TAG }}.json
          aws ecs register-task-definition --cli-input-json file://kafka-socketio-server-${{ env.IMAGE_TAG }}.json

      - name: Update ECS Service
        run: |
          TASK_REVISION=$(aws ecs describe-task-definition --task-definition $TASK_FAMILY | jq -r '.taskDefinition.revision')
          aws ecs update-service --cluster kafka --service $SERVICE_NAME --task-definition $TASK_FAMILY:$TASK_REVISION --desired-count 1

  approve-prod:
    name: Manual Approval for Production Deployment
    runs-on: ubuntu-latest
    needs: deploy-stage
    environment:
      name: production
    steps:
      - name: Await manual approval
        run: echo "Production deployment pending approval..."

  deploy-prod:
    name: Deploy to Production
    runs-on: ubuntu-latest
    needs: approve-prod
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Configure AWS Credentials for Production
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID_PROD }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY_PROD }}
          aws-region: $AWS_REGION

      - name: Login to AWS ECR
        run: |
          aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin ${{ secrets.PROD_AWS_ACCOUNT_ID }}.dkr.ecr.$AWS_REGION.amazonaws.com

      - name: Build and Push Docker Image
        run: |
          docker build -t ${{ secrets.PROD_AWS_ACCOUNT_ID }}.dkr.ecr.$AWS_REGION.amazonaws.com/$SERVICE_NAME:$IMAGE_TAG .
          docker push ${{ secrets.PROD_AWS_ACCOUNT_ID }}.dkr.ecr.$AWS_REGION.amazonaws.com/$SERVICE_NAME:$IMAGE_TAG

      - name: Register New ECS Task Definition
        run: |
          sed -e "s;%BUILD_NUMBER%;${{ env.IMAGE_TAG }};g" socketio-server-kafka.json > kafka-socketio-server-${{ env.IMAGE_TAG }}.json
          aws ecs register-task-definition --cli-input-json file://kafka-socketio-server-${{ env.IMAGE_TAG }}.json

      - name: Update ECS Service
        run: |
          TASK_REVISION=$(aws ecs describe-task-definition --task-definition $TASK_FAMILY | jq -r '.taskDefinition.revision')
          aws ecs update-service --cluster kafka --service $SERVICE_NAME --task-definition $TASK_FAMILY:$TASK_REVISION --desired-count 1

  semantic-release:
    name: Semantic Release
    runs-on: ubuntu-latest
    needs: deploy-prod
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20.x'

      - name: Install dependencies
        run: npm install -g semantic-release @semantic-release/changelog @semantic-release/commit-analyzer @semantic-release/git @semantic-release/github @semantic-release/release-notes-generator @semantic-release/exec

      - name: Run Semantic Release
        env:
          GH_TOKEN: ${{ secrets.GH_TOKEN }}
        run: npx semantic-release

```

### 4. Test and Validate
- Run the GitHub Actions pipeline and compare execution time with Jenkins.
- Verify that all stages (build, test, deploy) run successfully.
- Ensure all required environment variables are set.

### 5. Decommission Jenkins
- Gradually disable Jenkins jobs while monitoring GitHub Actions stability.
- Archive Jenkins configurations in case rollback is needed.
- Fully transition to GitHub Actions.

## Semantic Release Integration
To automate versioning and release management, integrate **Semantic Release**:
- Ensures automatic versioning based on commit messages.
- Publishes releases automatically after successful CI/CD runs.
- Improves traceability of deployments.

## Conclusion
This migration improves automation, reduces maintenance overhead, and allows for native GitHub CI/CD integration. Additionally, **Multi-Environment CI/CD Strategy** and **Semantic Release** enhance deployment flexibility and release management.
