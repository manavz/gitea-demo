# gitea-demo
complete setup to self host gitea on linux server using docker.

# 1. Create directory
```mkdir -p ~/gitea && cd ~/gitea```

# 2. Save the docker-compose.yml and .env files

# 3. Edit .env - CHANGE THE PASSWORD!
```nano .env```

# 4. Start Gitea
```docker-compose up -d```

# 5. Open browser
```http://localhost:3000```
