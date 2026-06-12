# 🖥️ KajKori Local Setup Guide

Complete step-by-step instructions for getting KajKori running on your local machine.

---

## System Requirements

### Minimum Specifications
- **CPU:** 4 cores
- **RAM:** 8 GB
- **Disk:** 20 GB free space
- **Internet:** Broadband connection

### Recommended Specifications
- **CPU:** 8+ cores
- **RAM:** 16 GB
- **Disk:** 50 GB SSD
- **OS:** macOS 12+, Ubuntu 20.04+, Windows 10 with WSL2

---

## Operating System-Specific Setup

### macOS Setup

#### 1. Install Homebrew (if not installed)
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

#### 2. Install Required Tools
```bash
# Install Node.js (v18+)
brew install node

# Install Python (v3.10+)
brew install python

# Install PostgreSQL
brew install postgresql
brew services start postgresql

# Install Redis
brew install redis
brew services start redis

# Install git (if not installed)
brew install git

# Verify installations
node --version     # v18.0.0+
npm --version      # 9.0.0+
python3 --version  # 3.10.0+
psql --version     # psql (PostgreSQL) 15.0+
redis-cli ping     # Should return PONG
```

#### 3. Clone Repository
```bash
git clone https://github.com/yourusername/kajkori.git
cd kajkori
```

---

### Ubuntu/Debian Setup

#### 1. Update System
```bash
sudo apt-get update
sudo apt-get upgrade -y
```

#### 2. Install Required Tools
```bash
# Install Node.js (v18+)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install Python (v3.10+)
sudo apt-get install -y python3 python3-pip python3-venv

# Install PostgreSQL
sudo apt-get install -y postgresql postgresql-contrib
sudo systemctl start postgresql

# Install Redis
sudo apt-get install -y redis-server
sudo systemctl start redis-server

# Install Git
sudo apt-get install -y git

# Install build tools
sudo apt-get install -y build-essential

# Verify installations
node --version     # v18.0.0+
npm --version      # 9.0.0+
python3 --version  # 3.10.0+
psql --version     # psql (PostgreSQL) 15.0+
redis-cli ping     # Should return PONG
```

#### 3. Clone Repository
```bash
git clone https://github.com/yourusername/kajkori.git
cd kajkori
```

---

### Windows Setup (with WSL2)

#### 1. Enable WSL2
```powershell
# Open PowerShell as Administrator
wsl --install
wsl --set-default-version 2

# Restart your computer
```

#### 2. Install Ubuntu on WSL2
```powershell
# In PowerShell
wsl --install -d Ubuntu-22.04
```

#### 3. Setup Ubuntu (inside WSL2 terminal)
```bash
# Update system
sudo apt-get update
sudo apt-get upgrade -y

# Install required tools (same as Ubuntu/Debian above)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo apt-get install -y python3 python3-pip python3-venv
sudo apt-get install -y postgresql postgresql-contrib
sudo apt-get install -y redis-server
sudo apt-get install -y git build-essential

# Start services
sudo systemctl start postgresql
sudo systemctl start redis-server
```

#### 4. Clone Repository (inside WSL2)
```bash
git clone https://github.com/yourusername/kajkori.git
cd kajkori
```

---

## Database Setup

### Create PostgreSQL Database and User

```bash
# Connect to PostgreSQL
sudo -u postgres psql

# In PostgreSQL shell, execute:
```

```sql
-- Create database
CREATE DATABASE kajkori;

-- Create user
CREATE USER kajkori_user WITH PASSWORD 'secure_password_change_me';

-- Set user permissions
ALTER ROLE kajkori_user SET client_encoding TO 'utf8';
ALTER ROLE kajkori_user SET default_transaction_isolation TO 'read committed';
ALTER ROLE kajkori_user SET default_transaction_deferrable TO on;
ALTER ROLE kajkori_user SET timezone TO 'UTC';

-- Grant privileges
GRANT ALL PRIVILEGES ON DATABASE kajkori TO kajkori_user;

-- Connect to kajkori database
\c kajkori

-- Grant schema privileges
GRANT ALL PRIVILEGES ON SCHEMA public TO kajkori_user;

-- Exit psql
\q
```

### Import Database Schema

```bash
# From project root directory
psql -U kajkori_user -d kajkori < database/schema.sql
```

### Verify Database

```bash
# Connect to database
psql -U kajkori_user -d kajkori

# Check tables (in psql shell)
\dt

# Should see tables like: users, jobs, applications, etc.

# Exit psql
\q
```

---

## Backend Setup

### 1. Navigate to Backend Directory
```bash
cd backend
```

### 2. Install Dependencies
```bash
npm install
```

**Expected output:**
```
added XXX packages in X.XXs
```

### 3. Create Environment File
```bash
# Copy example environment
cp .env.example .env

# Edit .env file with your settings
nano .env
# or use your favorite editor
```

**Required .env variables:**
```env
# Environment
NODE_ENV=development

# Server
PORT=3000

# Database
DATABASE_URL=postgresql://kajkori_user:secure_password_change_me@localhost:5432/kajkori

# Redis
REDIS_URL=redis://localhost:6379

# Authentication
JWT_SECRET=change_this_to_a_random_string_of_at_least_32_characters

# Optional: External Services (add later)
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=
STRIPE_PUBLIC_KEY=
STRIPE_SECRET_KEY=
GOOGLE_MAPS_API_KEY=
```

### 4. Run Database Migrations
```bash
npm run migrate
```

### 5. Seed Sample Data (Optional)
```bash
npm run seed

# Creates sample users, jobs, and applications
```

### 6. Start Backend Development Server
```bash
npm run dev

# Expected output:
# Server running on port 3000
# Connected to database
# Redis connected
```

### 7. Verify Backend
In a new terminal:
```bash
# Check API health
curl http://localhost:3000/health

# Expected response:
# {"status":"ok","timestamp":"2024-06-12T..."}
```

---

## AI Service Setup

### 1. Navigate to AI Service Directory
```bash
cd ai-service
```

### 2. Create Python Virtual Environment
```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate
# On Windows (WSL):
source venv/bin/activate
# On Windows (PowerShell):
# venv\Scripts\Activate.ps1
```

### 3. Install Python Dependencies
```bash
pip install -r requirements.txt

# This may take 5-10 minutes for large packages like PyTorch
```

### 4. Download NLP Models (Optional)
```bash
# For Bangla NLP support
python3 -m spacy download xx_ent_wiki_sm

# For English support
python3 -m spacy download en_core_web_sm
```

### 5. Create Environment File
```bash
cp .env.example .env

# Edit .env
nano .env
```

**Required .env variables:**
```env
ENVIRONMENT=development
DEBUG=true
DATABASE_URL=postgresql://kajkori_user:secure_password_change_me@localhost:5432/kajkori
```

### 6. Start AI Service
```bash
uvicorn api:app --reload --host 0.0.0.0 --port 8000

# Expected output:
# Uvicorn running on http://0.0.0.0:8000
# Application startup complete
```

### 7. Verify AI Service
In a new terminal:
```bash
# Check AI service health
curl http://localhost:8000/health

# Expected response:
# {"status":"healthy","version":"1.0.0"}
```

---

## Admin Dashboard Setup

### 1. Navigate to Admin Directory
```bash
cd admin-dashboard
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Create Environment File
```bash
echo "REACT_APP_API_URL=http://localhost:3000/api" > .env
```

### 4. Start Development Server
```bash
npm start

# The browser should automatically open to http://localhost:3001
# If not, manually navigate to http://localhost:3001
```

### 5. Login Credentials
- **Email:** admin@kajkori.com
- **Password:** admin123

---

## Mobile App Setup

### 1. Navigate to Mobile Directory
```bash
cd mobile-app
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Install iOS Pods (macOS only)
```bash
cd ios
pod install
cd ..
```

### 4. Start Metro Bundler
```bash
npm start

# This opens the Metro Bundler terminal
# You should see: Welcome to Metro!
```

### 5. Run on Android

**Prerequisites:**
- Android Studio installed
- Android Emulator running or Android device connected

```bash
# In a new terminal
cd mobile-app
npm run android

# This builds and runs the app on the emulator/device
```

### 6. Run on iOS (macOS only)

**Prerequisites:**
- Xcode installed
- iOS Simulator or device

```bash
# In a new terminal
cd mobile-app
npm run ios

# This builds and runs the app on the simulator
```

---

## Running All Services

### Option 1: Separate Terminal Windows

Terminal 1: Backend
```bash
cd backend
npm run dev
```

Terminal 2: AI Service
```bash
cd ai-service
source venv/bin/activate
uvicorn api:app --reload --port 8000
```

Terminal 3: Admin Dashboard
```bash
cd admin-dashboard
npm start
```

Terminal 4: Mobile App (optional)
```bash
cd mobile-app
npm start
```

### Option 2: Using tmux (macOS/Linux)

```bash
# Create tmux session
tmux new-session -d -s kajkori

# Create windows for each service
tmux new-window -t kajkori -n backend
tmux new-window -t kajkori -n ai-service
tmux new-window -t kajkori -n admin
tmux new-window -t kajkori -n mobile

# Start services in each window
tmux send-keys -t kajkori:backend "cd backend && npm run dev" Enter
tmux send-keys -t kajkori:ai-service "cd ai-service && source venv/bin/activate && uvicorn api:app --reload --port 8000" Enter
tmux send-keys -t kajkori:admin "cd admin-dashboard && npm start" Enter
tmux send-keys -t kajkori:mobile "cd mobile-app && npm start" Enter

# View tmux session
tmux attach -t kajkori

# To switch windows: Ctrl+B then N (next) or P (previous)
# To kill tmux session: tmux kill-session -t kajkori
```

### Option 3: Using npm-run-all

```bash
cd /path/to/kajkori

# Install globally (one-time)
npm install -g npm-run-all

# Run all services
npm-run-all --parallel backend ai-service admin
```

---

## Verification Checklist

### Services Running
- [ ] PostgreSQL is running
- [ ] Redis is running
- [ ] Backend API running on port 3000
- [ ] AI Service running on port 8000
- [ ] Admin Dashboard running on port 3001

### Backend Verification
```bash
curl http://localhost:3000/health
# Should return: {"status":"ok"}

curl http://localhost:3000/api/jobs
# Should return: {"status":"success","data":[...]}
```

### AI Service Verification
```bash
curl http://localhost:8000/health
# Should return: {"status":"healthy"}
```

### Admin Dashboard
- Navigate to http://localhost:3001
- Login with admin@kajkori.com / admin123
- Dashboard should load without errors

### Database
```bash
psql -U kajkori_user -d kajkori -c "SELECT COUNT(*) FROM users;"
# Should return a number > 0 (or 0 if no data seeded yet)
```

---

## Common Issues & Solutions

### Issue: "Port 3000 already in use"
```bash
# Find process using port 3000
lsof -i :3000

# Kill the process
kill -9 <PID>

# Or change port in .env
PORT=3001
```

### Issue: "PostgreSQL connection refused"
```bash
# Check if PostgreSQL is running
sudo systemctl status postgresql
# or
brew services list | grep postgresql

# Start PostgreSQL
sudo systemctl start postgresql
# or
brew services start postgresql

# Check connection
psql -U postgres
```

### Issue: "Redis connection refused"
```bash
# Check if Redis is running
redis-cli ping

# If not, start Redis
sudo systemctl start redis-server
# or
brew services start redis
```

### Issue: "npm ERR! code E403"
```bash
# Clear npm cache
npm cache clean --force

# Try installing again
npm install
```

### Issue: "ModuleNotFoundError" in Python
```bash
# Ensure virtual environment is activated
source venv/bin/activate

# Reinstall dependencies
pip install -r requirements.txt
```

### Issue: "Module not found" in backend
```bash
# From backend directory
rm -rf node_modules
npm install
```

### Issue: Mobile app won't build
```bash
# Clear Metro cache
npm start -- --reset-cache

# Clear node_modules
cd mobile-app
rm -rf node_modules
npm install

# For Android
cd android && ./gradlew clean && cd ..

# For iOS
cd ios && pod deintegrate && pod install && cd ..
```

---

## Performance Optimization

### Database Optimization
```sql
-- Create indexes for faster queries
CREATE INDEX idx_jobs_status ON jobs(status);
CREATE INDEX idx_jobs_employer_id ON jobs(employer_id);
CREATE INDEX idx_applications_job_id ON applications(job_id);
CREATE INDEX idx_applications_worker_id ON applications(worker_id);
CREATE INDEX idx_messages_receiver_id ON messages(receiver_id);

-- Analyze tables
ANALYZE jobs;
ANALYZE applications;
ANALYZE messages;
```

### Redis Optimization
```bash
# Check Redis memory usage
redis-cli info memory

# Clear Redis cache (if needed)
redis-cli FLUSHALL
```

### Node.js Optimization
```javascript
// In backend code
process.env.NODE_ENV = 'development'; // Change to 'production' for speed

// Enable clustering for multiple cores
const cluster = require('cluster');
const os = require('os');

if (cluster.isMaster) {
  for (let i = 0; i < os.cpus().length; i++) {
    cluster.fork();
  }
} else {
  app.listen(3000);
}
```

---

## Next Steps

1. ✅ Complete setup above
2. ✅ Verify all services are running
3. Review the codebase structure
4. Read DEVELOPMENT_GUIDE.md for customization
5. Read FEATURES_ROADMAP.md for feature implementation
6. Start building!

---

## Helpful Resources

- **Node.js Docs:** https://nodejs.org/docs
- **PostgreSQL Docs:** https://www.postgresql.org/docs
- **Redis Docs:** https://redis.io/docs
- **Express.js Docs:** https://expressjs.com
- **React Docs:** https://react.dev
- **React Native Docs:** https://reactnative.dev
- **FastAPI Docs:** https://fastapi.tiangolo.com

---

## Getting Help

1. Check the troubleshooting section above
2. Review error messages carefully
3. Check GitHub issues
4. Ask on Stack Overflow
5. Contact team support

---

**Ready to start developing? Complete the setup above and let's begin! 🚀**

**Built with ❤️ for Bangladesh's workforce**

Version: 1.0 | Last Updated: June 2026
