-> LMS (Learning Management System)

A multi-tier Learning Management System application built with ReactJS, Node.js and PostgreSQL deployed on a cloud server with NGINXand PM2

Architecture


Browser
   │
   ▼
ReactJS (Frontend)
   │
   ▼
NodeJS (Backend / API)
   │
   ▼
PostgreSQL (Database)
```

| Tier | Technology | Port | Purpose |
|---|---|---|---|
| Frontend Tier | ReactJS + NGINX | 80 | Serves web application |
| Application Tier | NodeJS | 8080 | Business logic and APIs |
| Database Tier | PostgreSQL | 5432 | Stores application data |
| Administration | SSH | 22 | Server management |

Security Group Rules

Inbound traffic allowed:

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | SSH Access |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 8080 | TCP | NodeJS Backend |
| 5432 | TCP | PostgreSQL Database |

Check active listening ports at any time:

```bash
sudo ss -ntpl
```

## Tech Stack

- **Frontend:** ReactJS
- **Backend:** Node.js 16
- **Database:** PostgreSQL
- **ORM:** Prisma
- **Web Server:** NGINX
- **Process Manager:** PM2
- **OS:** Ubuntu (Linux)

## Deployment Guide

### 1. Database Setup

Install PostgreSQL (follow the official PostgreSQL installation instructions for Ubuntu), then:

```bash
# Switch to postgres user
sudo su - postgres

# Open PostgreSQL console
psql

# Set postgres password
\password

# Exit
\q
exit
```

### 2. Backend Setup

Check existing versions:

```bash
node -v
npm -v
```

Install Node.js 16:

```bash
curl -sL https://deb.nodesource.com/setup_16.x | sudo bash -
sudo apt-get install -y nodejs
node -v
npm -v
```

### 3. Clone the Repository

```bash
git clone -b dev <repository-url>
cd ~/LMS-Architecture/lms-main/lms-main/api
```

### 4. Configure Backend Environment

Create a `.env` file in the `api` directory:

```env
MODE=production
PORT=8080
DATABASE_URL=postgresql://postgres:<postgres-password>@localhost:5432/postgres
```

### 5. Verify Database Connection

```bash
sudo su - postgres
psql
\dt
\q
```

(Initially, no tables/relations will exist — this is expected before migrations.)

### 6. Install Backend Dependencies

```bash
npm install
ls node_modules
```

### 7. Prisma Setup

Navigate to `api/prisma/migrations` to view migration files.

If Prisma version conflicts occur:

```bash
rm -rf node_modules package-lock.json
npm cache clean --force
npm install prisma@6.16.3 @prisma/client@6.16.3 --legacy-peer-deps
npm list prisma
```

Generate the Prisma client and apply the schema:

```bash
npx prisma generate
npx prisma db push
```

Verify tables were created:

```bash
sudo su - postgres
psql
\dt
```

### 8. Build & Test Backend

```bash
npm run build
ls build
node build/index.js
```

Test the API in a browser:

```
http://<PUBLIC-IP>:8080/api
```

### 9. Frontend Setup

```bash
cd ../webapp
vi .env
```

Add to `.env`:

```env
VITE_API_URL=http://<PUBLIC-IP>:8080/api
```

Install dependencies and build:

```bash
npm install
ls node_modules
npm run build
ls dist
```

### 10. Install & Configure NGINX

```bash
sudo apt update -y
sudo apt install nginx -y
sudo ss -ntpl
```

Deploy the frontend build:

```bash
ls /var/www/html/
sudo rm -rf /var/www/html/*
sudo cp -r dist/* /var/www/html/
ls /var/www/html/
```

Access the application:

```
http://<PUBLIC-IP>
```

### 11. PostgreSQL Service Management

```bash
sudo systemctl status postgresql
sudo systemctl stop postgresql
sudo systemctl start postgresql
sudo systemctl restart postgresql
```

### 12. Run Backend with PM2

```bash
sudo npm install -g pm2
pm2 start build/index.js --name lms-backend
pm2 status
pm2 restart lms-backend
pm2 stop lms-backend
pm2 delete lms-backend
pm2 save
pm2 startup
```

## Troubleshooting

| Check | Command |
|---|---|
| Running ports | `sudo ss -ntpl` |
| Backend logs | `pm2 logs lms-backend` |
| NGINX status | `sudo systemctl status nginx` |
| PostgreSQL status | `sudo systemctl status postgresql` |
| Node version | `node -v && npm -v` |

## Author

**Vasanth Naik Katravath**
AWS Cloud DevOps Engineer
