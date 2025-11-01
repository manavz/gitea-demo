# Gitea CI/CD Integration Guide

## Overview
This setup includes:
- **Gitea Actions** (built-in CI/CD, GitHub Actions compatible)
- **Gitea Act Runner** (executes workflows)
- Support for external CI/CD tools (Jenkins, GitLab CI, Drone)

---

## Part 1: Gitea Actions (Built-in CI/CD)

### Step 1: Enable Gitea Actions
Actions are already enabled via environment variables in docker-compose.yml

### Step 2: Generate Runner Registration Token

**Method 1: Via Web UI (After Gitea is running)**
1. Login as admin
2. Go to **Site Administration** → **Actions** → **Runners**
3. Click **Create new Runner**
4. Copy the registration token
5. Update `.env` file:
   ```bash
   RUNNER_TOKEN=your_copied_token_here
   ```

**Method 2: Via Command Line**
```bash
# Generate token via CLI
docker exec -it gitea gitea actions generate-runner-token

# Copy the token and update .env file
nano .env
```

### Step 3: Start the Runner
```bash
# Start Gitea Actions runner
docker-compose --profile cicd up -d

# Verify runner is connected
docker-compose logs gitea-runner

# Check in Web UI: Site Administration → Actions → Runners
```

### Step 4: Create Your First Workflow

Create `.gitea/workflows/build.yml` in your repository:

```yaml
name: Build and Test
on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm install
      
      - name: Run tests
        run: npm test
      
      - name: Build project
        run: npm run build

  docker-build:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Build Docker image
        run: docker build -t myapp:${{ gitea.sha }} .
```

### Step 5: Example Workflows for Common Tasks

**Python Application:**
```yaml
name: Python CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install pytest pytest-cov
      
      - name: Run tests
        run: pytest --cov=./ --cov-report=xml
      
      - name: Lint with flake8
        run: |
          pip install flake8
          flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
```

**Docker Build & Push:**
```yaml
name: Docker Build
on:
  push:
    tags:
      - 'v*'

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build and push
        run: |
          echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u ${{ secrets.DOCKER_USERNAME }} --password-stdin
          docker build -t myorg/myapp:${{ gitea.ref_name }} .
          docker push myorg/myapp:${{ gitea.ref_name }}
```

---

## Part 2: Jenkins Integration

### Step 1: Add Jenkins to Docker Compose

Add to your `docker-compose.yml`:

```yaml
  jenkins:
    image: jenkins/jenkins:lts
    container_name: jenkins
    restart: always
    user: root
    ports:
      - "8080:8080"
      - "50000:50000"
    volumes:
      - jenkins_data:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - gitea
    profiles:
      - jenkins
```

Add volume:
```yaml
volumes:
  jenkins_data:
    driver: local
```

### Step 2: Start Jenkins
```bash
docker-compose --profile jenkins up -d

# Get initial admin password
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

### Step 3: Configure Gitea Plugin in Jenkins
1. Access Jenkins: `http://localhost:8080`
2. Install plugins: **Gitea Plugin**, **Git Plugin**, **Pipeline**
3. Manage Jenkins → Configure System → Gitea Servers
4. Add Gitea server:
   - Name: `Gitea`
   - Server URL: `http://gitea:3000`
   - Manage hooks: Yes

### Step 4: Create Jenkinsfile in Repository

```groovy
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                sh 'npm install'
                sh 'npm run build'
            }
        }
        
        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
        
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                sh './deploy.sh'
            }
        }
    }
    
    post {
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
```

---

## Part 3: Drone CI Integration

### Step 1: Add Drone to Docker Compose

```yaml
  drone:
    image: drone/drone:2
    container_name: drone
    restart: always
    environment:
      - DRONE_GITEA_SERVER=http://gitea:3000
      - DRONE_GITEA_CLIENT_ID=${DRONE_CLIENT_ID}
      - DRONE_GITEA_CLIENT_SECRET=${DRONE_CLIENT_SECRET}
      - DRONE_RPC_SECRET=${DRONE_RPC_SECRET}
      - DRONE_SERVER_HOST=${GITEA_DOMAIN}:8081
      - DRONE_SERVER_PROTO=http
    ports:
      - "8081:80"
    volumes:
      - drone_data:/data
    networks:
      - gitea
    profiles:
      - drone

  drone-runner:
    image: drone/drone-runner-docker:1
    container_name: drone-runner
    restart: always
    environment:
      - DRONE_RPC_PROTO=http
      - DRONE_RPC_HOST=drone
      - DRONE_RPC_SECRET=${DRONE_RPC_SECRET}
      - DRONE_RUNNER_CAPACITY=2
      - DRONE_RUNNER_NAME=drone-runner-01
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - gitea
    depends_on:
      - drone
    profiles:
      - drone
```

### Step 2: Configure OAuth in Gitea
1. Gitea → Settings → Applications → Create OAuth2 Application
2. Application Name: `Drone CI`
3. Redirect URI: `http://localhost:8081/login`
4. Copy Client ID and Client Secret to `.env`

### Step 3: Create .drone.yml

```yaml
kind: pipeline
type: docker
name: default

steps:
  - name: build
    image: node:18
    commands:
      - npm install
      - npm run build

  - name: test
    image: node:18
    commands:
      - npm test

  - name: docker-build
    image: plugins/docker
    settings:
      repo: myorg/myapp
      tags: 
        - latest
        - ${DRONE_COMMIT_SHA:0:8}
      username:
        from_secret: docker_username
      password:
        from_secret: docker_password
    when:
      branch:
        - main
```

---

## Part 4: Webhook Configuration

### Setup Webhooks for External CI/CD

1. Repository → Settings → Webhooks → Add Webhook
2. Configure:
   - **Payload URL**: Your CI/CD endpoint
   - **Content Type**: application/json
   - **Secret**: Generate secure token
   - **Events**: Push, Pull Request, Tag

**Example webhook payload handler (Node.js):**
```javascript
const express = require('express');
const crypto = require('crypto');
const app = express();

app.post('/webhook', express.json(), (req, res) => {
    const signature = req.headers['x-gitea-signature'];
    const secret = 'your-webhook-secret';
    
    const hmac = crypto.createHmac('sha256', secret);
    const digest = hmac.update(JSON.stringify(req.body)).digest('hex');
    
    if (signature === digest) {
        console.log('Webhook verified!');
        // Trigger your CI/CD pipeline
        triggerPipeline(req.body);
        res.status(200).send('OK');
    } else {
        res.status(401).send('Unauthorized');
    }
});
```

---

## Part 5: Repository Secrets Management

### Add Secrets for CI/CD

**Via Web UI:**
1. Repository → Settings → Secrets
2. Add secrets (API keys, passwords, tokens)
3. Use in workflows: `${{ secrets.SECRET_NAME }}`

**Via CLI:**
```bash
# Add organization secret
docker exec -it gitea gitea actions secret add \
  --owner myorg \
  --name DOCKER_PASSWORD \
  --value "your-password"

# Add repository secret
docker exec -it gitea gitea actions secret add \
  --owner myorg \
  --repo myrepo \
  --name API_KEY \
  --value "your-api-key"
```

---

## Part 6: Multi-Stage Pipeline Example

**Complete CI/CD Pipeline (.gitea/workflows/production.yml):**

```yaml
name: Production Pipeline

on:
  push:
    branches: [ main ]
  workflow_dispatch:

env:
  REGISTRY: docker.io
  IMAGE_NAME: myorg/myapp

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm test
      - run: npm run test:coverage

  security-scan:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v3
      - name: Run security scan
        run: |
          npm audit --audit-level=high
          npm run security-check

  build:
    runs-on: ubuntu-latest
    needs: [test, security-scan]
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run build
      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: build-output
          path: dist/

  docker:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/checkout@v3
      - name: Build image
        run: |
          docker build -t ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ gitea.sha }} .
          docker tag ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ gitea.sha }} ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest
      
      - name: Push to registry
        run: |
          echo ${{ secrets.DOCKER_PASSWORD }} | docker login ${{ env.REGISTRY }} -u ${{ secrets.DOCKER_USERNAME }} --password-stdin
          docker push ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ gitea.sha }}
          docker push ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest

  deploy:
    runs-on: ubuntu-latest
    needs: docker
    environment: production
    steps:
      - name: Deploy to production
        run: |
          # SSH into production server and deploy
          ssh deploy@production-server "docker pull ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest && docker-compose up -d"
```

---

## Part 7: Monitoring & Notifications

### Slack Notifications

```yaml
- name: Slack Notification
  if: always()
  run: |
    curl -X POST ${{ secrets.SLACK_WEBHOOK }} \
      -H 'Content-Type: application/json' \
      -d '{
        "text": "Build ${{ job.status }}: ${{ gitea.repository }} - ${{ gitea.sha }}"
      }'
```

### Email Notifications
Configure in Gitea → Site Administration → Mailer Settings

---

## Part 8: Best Practices

### 1. Branch Protection with CI/CD
- Repository Settings → Branches
- Require status checks to pass before merging
- Enable "Require review from Code Owners"

### 2. Caching Dependencies
```yaml
- name: Cache node modules
  uses: actions/cache@v3
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```

### 3. Matrix Builds
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [16, 18, 20]
        os: [ubuntu-latest, windows-latest]
    steps:
      - uses: actions/setup-node@v3
        with:
          node-version: ${{ matrix.node-version }}
```

### 4. Environment-Specific Deployments
```yaml
jobs:
  deploy-staging:
    if: github.ref == 'refs/heads/develop'
    environment: staging
    
  deploy-production:
    if: github.ref == 'refs/heads/main'
    environment: production
    needs: deploy-staging
```

---

## Quick Start Commands

```bash
# Start Gitea with Actions runner
docker-compose --profile cicd up -d

# Start with Jenkins
docker-compose --profile jenkins up -d

# Start with Drone
docker-compose --profile drone up -d

# Start all CI/CD tools
docker-compose --profile cicd --profile jenkins --profile drone up -d

# View runner logs
docker-compose logs -f gitea-runner

# Restart runner
docker-compose restart gitea-runner
```

---

## Troubleshooting

### Runner not connecting
```bash
# Check runner logs
docker-compose logs gitea-runner

# Verify token is correct
docker exec -it gitea gitea actions generate-runner-token

# Restart runner
docker-compose restart gitea-runner
```

### Workflow not triggering
- Check repository has Actions enabled
- Verify workflow file is in `.gitea/workflows/`
- Check runner is online in Admin panel
- Review webhook delivery logs

### Docker-in-Docker issues
```bash
# Ensure runner has docker socket access
ls -l /var/run/docker.sock

# Fix permissions if needed
sudo chmod 666 /var/run/docker.sock
```

---

## Resources
- Gitea Actions Docs: https://docs.gitea.io/en-us/actions/
- GitHub Actions Compatible: https://github.com/actions
- Example Workflows: https://gitea.com/gitea/act_runner