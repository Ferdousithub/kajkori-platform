# 🚀 KajKori Development Guide

## Complete Setup & Feature Implementation Guide

This guide covers everything you need to set up KajKori locally, customize it, and add new features.

---

## **Part 1: Local Development Setup**

### Prerequisites

You have all required tools installed:
- ✅ Node.js v22+ (for backend & admin dashboard)
- ✅ Python 3.11+ (for AI service)
- ⚠️ PostgreSQL (install locally or use cloud service)
- ⚠️ Redis (install locally or use cloud service)

### Step 1: PostgreSQL Setup

**Option A: Install Locally**
```bash
# macOS (using Homebrew)
brew install postgresql
brew services start postgresql

# Ubuntu/Debian
sudo apt-get install postgresql postgresql-contrib
sudo systemctl start postgresql

# Windows
# Download from https://www.postgresql.org/download/windows/
```

**Option B: Use Cloud Database (Recommended for testing)**
```bash
# Managed PostgreSQL services:
# - AWS RDS: https://aws.amazon.com/rds/postgresql/
# - DigitalOcean: https://www.digitalocean.com/products/managed-databases/
# - Heroku Postgres: https://www.heroku.com/postgres
# - Railway: https://railway.app
```

Create database and user:
```bash
# Connect to PostgreSQL
psql -U postgres

# In PostgreSQL shell:
CREATE DATABASE kajkori;
CREATE USER kajkori_user WITH PASSWORD 'your_secure_password';
ALTER ROLE kajkori_user SET client_encoding TO 'utf8';
ALTER ROLE kajkori_user SET default_transaction_isolation TO 'read committed';
ALTER ROLE kajkori_user SET default_transaction_deferrable TO on;
ALTER ROLE kajkori_user SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE kajkori TO kajkori_user;
\c kajkori
GRANT ALL PRIVILEGES ON SCHEMA public TO kajkori_user;
```

### Step 2: Redis Setup

**Option A: Install Locally**
```bash
# macOS
brew install redis
brew services start redis

# Ubuntu/Debian
sudo apt-get install redis-server
sudo systemctl start redis-server

# Windows: Use Windows Subsystem for Linux or Docker
```

**Option B: Use Cloud Redis**
```bash
# Services:
# - Redis Cloud: https://redis.com/try-free/
# - AWS ElastiCache
# - DigitalOcean Managed Redis
# - Upstash: https://upstash.com
```

### Step 3: Backend Setup

```bash
cd backend

# Copy environment file
cp .env.example .env

# Edit .env with your database credentials
# NODE_ENV=development
# PORT=3000
# DATABASE_URL=postgresql://kajkori_user:password@localhost:5432/kajkori
# REDIS_URL=redis://localhost:6379
# JWT_SECRET=your-super-secret-jwt-key-change-this

# Install dependencies
npm install

# Run database migrations (once database schema is set up)
npm run migrate

# Seed sample data
npm run seed

# Start development server
npm run dev
```

The backend will run at: **http://localhost:3000**

### Step 4: AI Service Setup

```bash
cd ai-service

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate
# On Windows:
# venv\Scripts\activate

# Install Python dependencies
pip install -r requirements.txt

# Download Bangla NLP models (optional, for advanced NLP features)
python3 -m spacy download xx_ent_wiki_sm

# Start FastAPI service
uvicorn api:app --reload --port 8000
```

The AI service will run at: **http://localhost:8000**

### Step 5: Admin Dashboard Setup

```bash
cd admin-dashboard

# Install dependencies
npm install

# Create .env file
echo "REACT_APP_API_URL=http://localhost:3000/api" > .env

# Start development server (runs on port 3000 or next available)
npm start
```

The admin dashboard will be available at: **http://localhost:3001**

### Step 6: Mobile App Setup

```bash
cd mobile-app

# Install dependencies
npm install

# Install iOS dependencies (macOS only)
cd ios && pod install && cd ..

# Start Metro bundler
npm start

# In another terminal:
# For Android:
npm run android

# For iOS (macOS only):
npm run ios
```

---

## **Part 2: Verification Checklist**

- [ ] PostgreSQL is running and kajkori database exists
- [ ] Redis is running on port 6379
- [ ] Backend starts with `npm run dev` (port 3000)
- [ ] Backend health check: `curl http://localhost:3000/health`
- [ ] AI Service starts: `uvicorn api:app --reload --port 8000`
- [ ] Admin Dashboard runs on http://localhost:3001
- [ ] Can log in to admin dashboard with admin@kajkori.com / admin123

---

## **Part 3: Key Files & Architecture**

### Backend Structure
```
backend/src/
├── server.js              # Express app entry point
├── config/
│   └── database.js       # PostgreSQL connection
├── routes/               # API endpoints
├── controllers/          # Business logic
├── models/              # Database models
├── middleware/          # Auth, validation
└── services/            # External integrations
```

### AI Service Structure
```
ai-service/
├── api.py              # FastAPI entry point
├── matching/
│   └── matcher.py      # Job matching algorithm
├── nlp/                # Bangla NLP processing
├── cv_generator/       # Auto-CV generation
└── interview_ai/       # Interview training
```

### Database Tables (Key ones)
```sql
- users (id, phone, email, type, verified, created_at)
- worker_profiles (user_id, name, skills, experience, salary_expectation)
- employer_profiles (user_id, company_name, industry, location)
- jobs (id, employer_id, title, description, salary, status)
- applications (id, job_id, worker_id, status, created_at)
- messages (id, sender_id, receiver_id, job_id, content, read)
- ratings (id, from_user_id, to_user_id, rating, comment)
```

---

## **Part 4: Feature Implementation Guides**

### Feature 1: Payment Integration (bKash/Nagad/Stripe)

**Location:** `backend/src/services/payment.js`

```javascript
// Example: Stripe integration for premium job postings

const stripe = require('stripe')(process.env.STRIPE_SECRET_KEY);

// Create payment intent for premium job posting
async function createPremiumJobPayment(jobId, employerId, amount) {
  try {
    const paymentIntent = await stripe.paymentIntents.create({
      amount: amount * 100, // Convert to cents
      currency: 'usd',
      metadata: {
        jobId: jobId,
        employerId: employerId,
        type: 'premium_job_posting'
      },
      description: `Premium job posting boost for job #${jobId}`
    });
    
    return {
      clientSecret: paymentIntent.client_secret,
      paymentIntentId: paymentIntent.id
    };
  } catch (error) {
    console.error('Payment creation error:', error);
    throw error;
  }
}

// Handle payment success
async function handlePaymentSuccess(paymentIntentId) {
  const paymentIntent = await stripe.paymentIntents.retrieve(paymentIntentId);
  
  const { jobId, employerId } = paymentIntent.metadata;
  
  // Update job in database as premium
  await db.query(
    'UPDATE jobs SET is_premium = true, premium_until = NOW() + INTERVAL 7 days WHERE id = $1',
    [jobId]
  );
  
  // Log transaction
  await db.query(
    'INSERT INTO transactions (employer_id, amount, type, status) VALUES ($1, $2, $3, $4)',
    [employerId, paymentIntent.amount / 100, 'premium_job', 'completed']
  );
}

module.exports = {
  createPremiumJobPayment,
  handlePaymentSuccess
};
```

**Setup Steps:**
1. Install Stripe SDK: `npm install stripe`
2. Get API keys from https://dashboard.stripe.com
3. Add to .env:
   ```
   STRIPE_PUBLIC_KEY=pk_test_...
   STRIPE_SECRET_KEY=sk_test_...
   ```
4. Create payment routes in `routes/payments.js`
5. Add webhook handler for payment events

### Feature 2: SMS Gateway Integration (Twilio)

**Location:** `backend/src/services/sms.js`

```javascript
// SMS service for OTP and notifications

const twilio = require('twilio');

const client = twilio(
  process.env.TWILIO_ACCOUNT_SID,
  process.env.TWILIO_AUTH_TOKEN
);

// Send OTP during registration
async function sendOTP(phoneNumber) {
  try {
    const otp = Math.floor(100000 + Math.random() * 900000); // 6-digit OTP
    
    // Store OTP in Redis with 10-minute expiry
    await redis.setex(`otp:${phoneNumber}`, 600, otp);
    
    // Send SMS (in production)
    if (process.env.NODE_ENV === 'production') {
      await client.messages.create({
        body: `আপনার KajKori OTP হল: ${otp}`,
        from: process.env.TWILIO_PHONE_NUMBER,
        to: phoneNumber
      });
    }
    
    return { success: true, otp }; // Return OTP in dev mode
  } catch (error) {
    console.error('SMS sending error:', error);
    throw error;
  }
}

// Send notification to job seeker
async function sendJobNotification(phoneNumber, jobTitle) {
  try {
    if (process.env.NODE_ENV === 'production') {
      await client.messages.create({
        body: `নতুন চাকরি: ${jobTitle}। আপনার দক্ষতার সাথে মিলে গেছে। এখনই দেখুন!`,
        from: process.env.TWILIO_PHONE_NUMBER,
        to: phoneNumber
      });
    }
  } catch (error) {
    console.error('Job notification error:', error);
  }
}

// Send interview reminder
async function sendInterviewReminder(phoneNumber, interviewTime) {
  try {
    if (process.env.NODE_ENV === 'production') {
      await client.messages.create({
        body: `মনে রাখুন: আপনার ইন্টারভিউ ${interviewTime} এ। সময়মতো যোগ দিন।`,
        from: process.env.TWILIO_PHONE_NUMBER,
        to: phoneNumber
      });
    }
  } catch (error) {
    console.error('Interview reminder error:', error);
  }
}

module.exports = {
  sendOTP,
  sendJobNotification,
  sendInterviewReminder
};
```

**Setup Steps:**
1. Install Twilio SDK: `npm install twilio`
2. Sign up at https://www.twilio.com
3. Get Account SID and Auth Token
4. Add to .env:
   ```
   TWILIO_ACCOUNT_SID=your_account_sid
   TWILIO_AUTH_TOKEN=your_auth_token
   TWILIO_PHONE_NUMBER=+1234567890
   ```
5. Use in auth routes for OTP verification

### Feature 3: Advanced Job Matching Algorithm

**Location:** `ai-service/matching/matcher.py`

```python
# Advanced matching algorithm (7+ factors)

import numpy as np
from sklearn.metrics.pairwise import cosine_similarity
from datetime import datetime, timedelta

class JobMatcher:
    def __init__(self):
        self.weights = {
            'skill_match': 0.30,        # 30% - Skill alignment
            'experience': 0.20,         # 20% - Years of experience
            'location': 0.15,           # 15% - Geographic proximity
            'salary': 0.15,             # 15% - Salary expectations
            'availability': 0.10,       # 10% - When they can start
            'education': 0.05,          # 5% - Educational background
            'work_history': 0.05        # 5% - Previous companies/stability
        }
    
    def calculate_match_score(self, job, worker_profile):
        """Calculate comprehensive match score (0-100)"""
        
        scores = {}
        
        # 1. Skill matching (semantic similarity)
        scores['skill_match'] = self._calculate_skill_match(
            job['required_skills'],
            worker_profile['skills']
        )
        
        # 2. Experience level matching
        scores['experience'] = self._calculate_experience_match(
            job['experience_required'],
            worker_profile['years_of_experience']
        )
        
        # 3. Location matching (distance-based)
        scores['location'] = self._calculate_location_match(
            job['location'],
            worker_profile['location'],
            max_distance_km=50  # Accept jobs within 50km
        )
        
        # 4. Salary expectation matching
        scores['salary'] = self._calculate_salary_match(
            job['salary_min'],
            job['salary_max'],
            worker_profile['salary_expectation']
        )
        
        # 5. Availability matching
        scores['availability'] = self._calculate_availability_match(
            job['start_date_required'],
            worker_profile['available_from_date']
        )
        
        # 6. Education level matching
        scores['education'] = self._calculate_education_match(
            job['education_required'],
            worker_profile['education_level']
        )
        
        # 7. Work history matching (stability indicator)
        scores['work_history'] = self._calculate_work_history_score(
            worker_profile['employment_history']
        )
        
        # Calculate weighted average
        total_score = sum(
            scores[factor] * self.weights[factor]
            for factor in self.weights
        )
        
        return {
            'total_score': round(total_score, 2),
            'breakdown': {k: round(v, 2) for k, v in scores.items()},
            'match_reason': self._generate_match_reason(scores)
        }
    
    def _calculate_skill_match(self, required_skills, worker_skills):
        """Calculate skill alignment using semantic similarity"""
        if not required_skills or not worker_skills:
            return 0.0
        
        # Simple matching (can be improved with embeddings)
        matched = 0
        for required in required_skills:
            if any(required.lower() == ws.lower() for ws in worker_skills):
                matched += 1
        
        return min((matched / len(required_skills)) * 100, 100)
    
    def _calculate_experience_match(self, required_years, worker_years):
        """Match experience level"""
        if worker_years >= required_years:
            return 100.0
        elif worker_years >= required_years * 0.8:
            return 80.0
        elif worker_years >= required_years * 0.6:
            return 60.0
        else:
            return max(0, (worker_years / required_years) * 100)
    
    def _calculate_location_match(self, job_location, worker_location, max_distance_km=50):
        """Match based on geographic proximity"""
        # In production, use actual distance calculation
        if job_location.lower() == worker_location.lower():
            return 100.0
        # Same district
        elif job_location.split(',')[0] == worker_location.split(',')[0]:
            return 75.0
        # Same region
        elif job_location.split(',')[1] == worker_location.split(',')[1]:
            return 50.0
        else:
            return 0.0
    
    def _calculate_salary_match(self, job_min, job_max, worker_expectation):
        """Match salary expectations"""
        if worker_expectation <= job_max and worker_expectation >= job_min:
            return 100.0
        elif worker_expectation < job_min:
            # Willing to work for less - good for employer
            shortfall = ((job_min - worker_expectation) / job_min)
            return max(70, 100 - (shortfall * 30))
        else:
            # Expecting more - penalize slightly
            excess = ((worker_expectation - job_max) / job_max)
            return max(0, 100 - (excess * 50))
    
    def _calculate_availability_match(self, job_start_date, worker_available_from):
        """Match job start date with worker availability"""
        days_until_job_start = (job_start_date - datetime.now()).days
        days_until_worker_available = (worker_available_from - datetime.now()).days
        
        if worker_available_from <= job_start_date:
            return 100.0
        else:
            days_late = (worker_available_from - job_start_date).days
            if days_late <= 7:
                return 80.0
            elif days_late <= 30:
                return 50.0
            else:
                return 0.0
    
    def _calculate_education_match(self, required_education, worker_education):
        """Match education level"""
        education_hierarchy = {
            'primary': 1,
            'secondary': 2,
            'diploma': 3,
            'bachelors': 4,
            'masters': 5
        }
        
        required_level = education_hierarchy.get(required_education.lower(), 1)
        worker_level = education_hierarchy.get(worker_education.lower(), 1)
        
        if worker_level >= required_level:
            return 100.0
        else:
            return (worker_level / required_level) * 80
    
    def _calculate_work_history_score(self, employment_history):
        """Calculate stability based on job history"""
        if not employment_history:
            return 0.0
        
        total_experience = sum(job.get('duration_months', 0) for job in employment_history)
        avg_job_duration = total_experience / len(employment_history) if employment_history else 0
        
        # Prefer longer average job tenure (indicates stability)
        if avg_job_duration >= 36:  # 3 years average
            return 100.0
        elif avg_job_duration >= 24:
            return 80.0
        elif avg_job_duration >= 12:
            return 60.0
        else:
            return 40.0
    
    def _generate_match_reason(self, scores):
        """Generate human-readable match explanation"""
        reasons = []
        
        for factor, score in sorted(scores.items(), key=lambda x: x[1], reverse=True):
            if score >= 80:
                reasons.append(f"✓ Excellent {factor.replace('_', ' ')}")
            elif score >= 60:
                reasons.append(f"◐ Good {factor.replace('_', ' ')}")
            elif score > 0:
                reasons.append(f"△ Some {factor.replace('_', ' ')} overlap")
        
        return reasons[:3]  # Return top 3 reasons

# API endpoint example
from fastapi import FastAPI

app = FastAPI()
matcher = JobMatcher()

@app.post("/api/matching/calculate")
async def calculate_match(job_id: int, worker_id: int):
    """Calculate match score between a job and worker"""
    # Fetch job and worker data from database
    job = await get_job(job_id)
    worker = await get_worker(worker_id)
    
    # Calculate match
    result = matcher.calculate_match_score(job, worker)
    
    return result
```

**Usage:**
```python
# Get matched jobs for a worker
@app.get("/api/jobs/matched")
async def get_matched_jobs(worker_id: int, limit: int = 10):
    worker = await get_worker(worker_id)
    all_jobs = await get_all_active_jobs()
    
    matches = []
    for job in all_jobs:
        match = matcher.calculate_match_score(job, worker)
        matches.append({
            'job': job,
            'match': match
        })
    
    # Sort by score and return top matches
    sorted_matches = sorted(matches, key=lambda x: x['match']['total_score'], reverse=True)
    return sorted_matches[:limit]
```

### Feature 4: Real-time Notifications & Chat

**Location:** `backend/src/services/websocket.js`

```javascript
// WebSocket service for real-time chat and notifications

const socketIO = require('socket.io');
const redis = require('redis');

class ChatService {
  constructor(io) {
    this.io = io;
    this.redisClient = redis.createClient({
      url: process.env.REDIS_URL
    });
    this.setupSocketEvents();
  }
  
  setupSocketEvents() {
    this.io.on('connection', (socket) => {
      console.log(`User connected: ${socket.id}`);
      
      // Join user's personal room
      socket.on('join_user_room', (userId) => {
        socket.join(`user_${userId}`);
        console.log(`User ${userId} joined their room`);
      });
      
      // Send message
      socket.on('send_message', async (data) => {
        const { senderId, receiverId, jobId, content } = data;
        
        const message = {
          id: `msg_${Date.now()}`,
          senderId,
          receiverId,
          jobId,
          content,
          timestamp: new Date(),
          read: false
        };
        
        // Save to database
        await this.saveMessage(message);
        
        // Send to recipient
        this.io.to(`user_${receiverId}`).emit('receive_message', message);
        
        // Send confirmation to sender
        socket.emit('message_sent', { messageId: message.id });
      });
      
      // Mark message as read
      socket.on('mark_read', async (messageId) => {
        await this.markMessageAsRead(messageId);
        this.io.emit('message_read', { messageId });
      });
      
      // Typing indicator
      socket.on('user_typing', (data) => {
        const { senderId, receiverId } = data;
        this.io.to(`user_${receiverId}`).emit('user_typing', { senderId });
      });
      
      // Job application notification
      socket.on('notify_application', async (data) => {
        const { jobId, workerId, employerId } = data;
        
        const notification = {
          type: 'new_application',
          jobId,
          workerId,
          timestamp: new Date()
        };
        
        // Save notification
        await this.saveNotification(notification);
        
        // Send to employer
        this.io.to(`user_${employerId}`).emit('new_application', notification);
        
        // Send push notification
        await this.sendPushNotification(employerId, `নতুন আবেদন পেয়েছেন!`);
      });
      
      socket.on('disconnect', () => {
        console.log(`User disconnected: ${socket.id}`);
      });
    });
  }
  
  async saveMessage(message) {
    // Save to PostgreSQL
    await db.query(
      'INSERT INTO messages (sender_id, receiver_id, job_id, content, created_at) VALUES ($1, $2, $3, $4, $5)',
      [message.senderId, message.receiverId, message.jobId, message.content, message.timestamp]
    );
  }
  
  async markMessageAsRead(messageId) {
    await db.query('UPDATE messages SET read = true WHERE id = $1', [messageId]);
  }
  
  async saveNotification(notification) {
    await db.query(
      'INSERT INTO notifications (type, job_id, worker_id, employer_id, created_at) VALUES ($1, $2, $3, $4, $5)',
      [notification.type, notification.jobId, notification.workerId, notification.employerId, notification.timestamp]
    );
  }
  
  async sendPushNotification(userId, message) {
    // Implementation for push notifications
    // Use Firebase Cloud Messaging or OneSignal
  }
}

module.exports = ChatService;
```

### Feature 5: Admin Dashboard Features

**Location:** `admin-dashboard/src/pages/Analytics.jsx`

```jsx
// Analytics dashboard with key metrics

import React, { useState, useEffect } from 'react';
import { LineChart, BarChart, PieChart } from 'recharts';
import { Card, Statistic, DatePicker, Select } from 'antd';

export function AnalyticsDashboard() {
  const [metrics, setMetrics] = useState(null);
  const [dateRange, setDateRange] = useState(['7d']);
  
  useEffect(() => {
    fetchAnalytics();
  }, [dateRange]);
  
  const fetchAnalytics = async () => {
    const response = await fetch(
      `/api/admin/analytics?range=${dateRange[0]}`,
      { headers: { Authorization: `Bearer ${localStorage.getItem('token')}` } }
    );
    const data = await response.json();
    setMetrics(data);
  };
  
  return (
    <div className="analytics-dashboard">
      <h1>Platform Analytics</h1>
      
      {/* Key Metrics */}
      <div className="metrics-grid">
        <Card>
          <Statistic 
            title="Total Users" 
            value={metrics?.totalUsers || 0}
            prefix="👥"
          />
        </Card>
        <Card>
          <Statistic 
            title="Active Jobs" 
            value={metrics?.activeJobs || 0}
            prefix="💼"
          />
        </Card>
        <Card>
          <Statistic 
            title="Applications" 
            value={metrics?.totalApplications || 0}
            prefix="📄"
          />
        </Card>
        <Card>
          <Statistic 
            title="Success Rate" 
            value={metrics?.successRate || 0}
            suffix="%"
            prefix="✓"
          />
        </Card>
      </div>
      
      {/* Charts */}
      <Card title="User Growth">
        <LineChart data={metrics?.userGrowthData || []}>
          {/* Chart implementation */}
        </LineChart>
      </Card>
      
      <Card title="Job Categories">
        <BarChart data={metrics?.jobCategoryData || []}>
          {/* Chart implementation */}
        </BarChart>
      </Card>
      
      <Card title="User Distribution">
        <PieChart data={metrics?.userDistribution || []}>
          {/* Chart implementation */}
        </PieChart>
      </Card>
    </div>
  );
}
```

---

## **Part 5: Customization Checklist**

### Branding
- [ ] Update colors in `backend/src/config/theme.js`
- [ ] Update logo in mobile app assets
- [ ] Update app name in `package.json` files
- [ ] Update company info in README files

### Business Logic
- [ ] Adjust job matching weights
- [ ] Add custom job categories
- [ ] Set commission/transaction fees
- [ ] Define verification requirements
- [ ] Create custom reporting

### Integrations
- [ ] Set up Twilio for SMS
- [ ] Integrate payment gateway (Stripe/bKash/Nagad)
- [ ] Add Google Maps API
- [ ] Connect Firebase for push notifications
- [ ] Set up email service (SendGrid/Mailgun)

### Performance
- [ ] Enable database query caching
- [ ] Set up Redis for session management
- [ ] Implement API rate limiting
- [ ] Add search indexing (Elasticsearch optional)
- [ ] Optimize images and assets

### Security
- [ ] Enable HTTPS
- [ ] Set up JWT refresh tokens
- [ ] Implement CORS properly
- [ ] Add request validation
- [ ] Set up security headers
- [ ] Enable password hashing

---

## **Part 6: Deployment Guides**

### Deploy to Railway

```bash
# Install Railway CLI
npm i -g @railway/cli

# Login to Railway
railway login

# Link project
railway link

# Deploy
railway up
```

### Deploy to DigitalOcean App Platform

1. Push code to GitHub
2. Connect GitHub to DigitalOcean Apps
3. Create app.yaml:
```yaml
name: kajkori
services:
  backend:
    github:
      repo: yourusername/kajkori
      branch: main
    build_command: "npm install"
    run_command: "npm start"
    environment_slug: "node-js"
    ports:
      - 3000
  
  ai-service:
    github:
      repo: yourusername/kajkori
      branch: main
    build_command: "pip install -r requirements.txt"
    run_command: "uvicorn ai-service/api:app --host 0.0.0.0 --port 8000"
    environment_slug: "python"
    ports:
      - 8000

databases:
  - name: db
    engine: PG
    version: 15
  - name: cache
    engine: REDIS
    version: 7
```

### Environment Variables for Production

```bash
# Backend
NODE_ENV=production
PORT=3000
DATABASE_URL=postgresql://user:pass@db:5432/kajkori
REDIS_URL=redis://cache:6379
JWT_SECRET=<generate-random-string>
TWILIO_ACCOUNT_SID=<your-sid>
TWILIO_AUTH_TOKEN=<your-token>
STRIPE_SECRET_KEY=<your-key>

# AI Service
ENVIRONMENT=production
DATABASE_URL=postgresql://user:pass@db:5432/kajkori
GOOGLE_CLOUD_API_KEY=<your-key>
```

---

## **Part 7: Testing & Quality Assurance**

### Backend Testing

```bash
# Run unit tests
npm test

# Run with coverage
npm run test:coverage

# Test specific routes
npm test -- routes/jobs.test.js
```

### Load Testing

```bash
# Install Artillery
npm install -g artillery

# Create load test
artillery quick --count 100 --num 1000 http://localhost:3000/api/health

# Run load test
artillery run loadtest.yml
```

### Integration Testing

```bash
# Test API endpoints
curl http://localhost:3000/api/health
curl http://localhost:8000/health

# Test database connection
psql $DATABASE_URL -c "SELECT count(*) FROM users;"
```

---

## **Part 8: Troubleshooting**

### Backend Issues

**Port already in use:**
```bash
# Find process using port 3000
lsof -i :3000
# Kill it
kill -9 <PID>
```

**Database connection error:**
```bash
# Check if PostgreSQL is running
psql -U postgres
# Check connection string in .env
```

**Redis connection error:**
```bash
# Check if Redis is running
redis-cli ping
# Should return: PONG
```

### AI Service Issues

**Python dependencies missing:**
```bash
source venv/bin/activate
pip install -r requirements.txt
```

**Port 8000 already in use:**
```bash
# Change port in ai-service/api.py
uvicorn api:app --reload --port 8001
```

---

## **Part 9: Performance Optimization**

### Database Optimization
```sql
-- Create indexes for faster queries
CREATE INDEX idx_jobs_status ON jobs(status);
CREATE INDEX idx_applications_job_id ON applications(job_id);
CREATE INDEX idx_messages_receiver_id ON messages(receiver_id);
CREATE INDEX idx_worker_profiles_skills ON worker_profiles(skills);
```

### API Optimization
```javascript
// Add response caching
const redis = require('redis');
const cacheMiddleware = (req, res, next) => {
  const key = `api:${req.path}`;
  redis.get(key, (err, data) => {
    if (data) return res.json(JSON.parse(data));
    next();
  });
};
```

### Mobile App Optimization
```javascript
// Implement lazy loading
const jobs = lazy(() => import('./pages/Jobs'));

// Optimize images
import { Image } from 'react-native';
Image.cache = 'only-if-cached';
```

---

## **Resources & Links**

- **Express.js Docs:** https://expressjs.com
- **FastAPI Docs:** https://fastapi.tiangolo.com
- **React Native:** https://reactnative.dev
- **PostgreSQL:** https://www.postgresql.org/docs
- **Redis:** https://redis.io/documentation
- **Stripe API:** https://stripe.com/docs/api
- **Twilio:** https://www.twilio.com/docs

---

## **Getting Help**

- Check the project README.md for overview
- Review QUICKSTART.md for setup
- Check FILE_INDEX.md for file locations
- Check documentation in `/docs` folder

---

**Ready to start developing? Begin with Part 1: Local Development Setup!**

**Built with ❤️ for Bangladesh's workforce**

Last Updated: June 2026
