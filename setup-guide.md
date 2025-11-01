# Gitea Complete Setup Guide

## Prerequisites
- Docker and Docker Compose installed on your Linux host
- Sudo/root access
- Open ports 3000 (HTTP) and 2222 (SSH)

## Step 1: Create Project Directory
```bash
mkdir -p ~/gitea
cd ~/gitea
```

## Step 2: Create Configuration Files
Create both `docker-compose.yml` and `.env` files in the `~/gitea` directory using the provided artifacts.

## Step 3: Configure Environment Variables
Edit the `.env` file and customize:

### Security (IMPORTANT!)
```bash
POSTGRES_PASSWORD=YourSecurePasswordHere123!
```

### Domain Configuration
If using a domain name:
```bash
GITEA_DOMAIN=git.yourdomain.com
GITEA_ROOT_URL=https://git.yourdomain.com
```

For local/IP access:
```bash
GITEA_DOMAIN=192.168.1.100  # Your server IP
GITEA_ROOT_URL=http://192.168.1.100:3000
```

### Access Control (for team of 6)
```bash
DISABLE_REGISTRATION=true  # Prevent public signups
REQUIRE_SIGNIN_VIEW=false  # Allow viewing repos without login (set true for private)
DISABLE_REGULAR_ORG_CREATION=false  # Allow users to create organizations
```

## Step 4: Launch Gitea
```bash
# Start services
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f gitea
```

## Step 5: Initial Setup (Web Interface)
1. Open browser: `http://localhost:3000` (or your configured URL)
2. You'll see the initial configuration page
3. Most settings are pre-configured via docker-compose
4. **Create Admin Account:**
   - Admin Username: `admin`
   - Password: (choose strong password)
   - Email: your-email@example.com
5. Click "Install Gitea"

## Step 6: Admin Configuration

### Create User Accounts
1. Login as admin
2. Go to **Site Administration** (top right menu)
3. Click **User Accounts** → **Create User Account**
4. Create accounts for your 6 team members

### Create Organizations (for project management)
1. Click **+** (top right) → **New Organization**
2. Create organization for each project:
   - Project 1: `project-alpha`
   - Project 2: `project-beta`

### Add Team Members to Organizations
1. Go to Organization → **Teams**
2. Create teams with permissions:
   - **Owners**: Full admin access
   - **Members**: Read/Write access
   - **Read-only**: View access only
3. Add members to appropriate teams

### Repository Settings
1. Organization Settings → **Default Repository Settings**
2. Set default branch protection rules
3. Configure webhooks if needed

## Step 7: Configure Git on Client Machines

### For HTTPS
```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"

# Clone repository
git clone http://your-server:3000/username/repo.git
```

### For SSH
```bash
# Generate SSH key (if needed)
ssh-keygen -t ed25519 -C "your-email@example.com"

# Add to Gitea: User Settings → SSH/GPG Keys → Add Key
cat ~/.ssh/id_ed25519.pub

# Clone via SSH
git clone ssh://git@your-server:2222/username/repo.git
```

## Step 8: Admin Best Practices

### Security Settings (Admin Panel → Configuration)
- Enable Two-Factor Authentication
- Set password complexity requirements
- Configure session timeouts
- Enable audit logging

### Backup Strategy
```bash
# Backup script
#!/bin/bash
BACKUP_DIR="/backup/gitea"
DATE=$(date +%Y%m%d_%H%M%S)

# Backup volumes
docker-compose stop
tar -czf $BACKUP_DIR/gitea_data_$DATE.tar.gz -C /var/lib/docker/volumes/gitea_gitea_data .
tar -czf $BACKUP_DIR/postgres_data_$DATE.tar.gz -C /var/lib/docker/volumes/gitea_postgres_data .
docker-compose start
```

### Monitoring
```bash
# Check container health
docker-compose ps

# View resource usage
docker stats gitea gitea-db

# Check logs
docker-compose logs --tail=100 gitea
```

## Step 9: Common Admin Tasks

### Reset User Password (via CLI)
```bash
docker exec -it gitea gitea admin user change-password --username USERNAME --password NEWPASS
```

### Create User via CLI
```bash
docker exec -it gitea gitea admin user create \
  --username newuser \
  --password password123 \
  --email user@example.com \
  --must-change-password
```

### Database Backup
```bash
docker exec gitea-db pg_dump -U gitea gitea > backup_$(date +%Y%m%d).sql
```

## Step 10: Maintenance

### Update Gitea
```bash
docker-compose pull
docker-compose up -d
```

### View Storage Usage
```bash
docker system df -v
```

### Clean Old Images
```bash
docker image prune -a
```

## Troubleshooting

### Can't connect to database
```bash
docker-compose logs postgres
# Check if postgres is healthy
docker exec gitea-db pg_isready -U gitea
```

### Permission issues
```bash
# Fix volume permissions
sudo chown -R 1000:1000 /var/lib/docker/volumes/gitea_gitea_data
```

### Port conflicts
Edit `.env` and change:
```bash
GITEA_HTTP_PORT=8080
GITEA_SSH_PORT=2223
```

## Firewall Configuration
```bash
# Allow HTTP and SSH ports
sudo ufw allow 3000/tcp
sudo ufw allow 2222/tcp
sudo ufw reload
```

## Additional Features

### Enable LFS (Large File Storage)
In Gitea admin panel:
1. Site Administration → Configuration
2. Enable Git LFS support

### Webhooks for CI/CD
Organization/Repository → Settings → Webhooks → Add Webhook

### Branch Protection
Repository → Settings → Branches → Add Branch Protection Rule

## Support & Documentation
- Gitea Docs: https://docs.gitea.io
- Logs location: `docker-compose logs gitea`
- Config file: Inside container at `/data/gitea/conf/app.ini`