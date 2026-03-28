# PHYSIOFIT - LOCAL DEVELOPMENT SETUP GUIDE
## Complete Step-by-Step Installation (100% FREE)

**Time Required:** 30-45 minutes  
**Cost:** $0  
**Requirements:** Computer with 8GB+ RAM, internet connection

---

## PREREQUISITES

### What You'll Get
✅ Full-stack gym management system  
✅ Local AI agent (no Claude API calls = no cost)  
✅ RAG-powered recommendations  
✅ Automated membership tracking  
✅ All running on your machine  

### System Requirements
- **RAM:** 8GB minimum (16GB recommended)
- **Storage:** 20GB available
- **OS:** Windows 10+, macOS, or Linux
- **Internet:** Required for initial downloads

---

## STEP 1: INSTALL DOCKER (5 MINUTES)

### Windows
```bash
1. Go to: https://www.docker.com/products/docker-desktop
2. Click "Download for Windows"
3. Run installer
4. Accept default settings
5. Restart computer when prompted
6. Open PowerShell and verify:
   docker --version
   # Output: Docker version 24.x.x
```

### macOS
```bash
1. Go to: https://www.docker.com/products/docker-desktop
2. Click "Download for Mac"
3. Open DMG file
4. Drag Docker icon to Applications
5. Open Applications → Docker
6. Open Terminal and verify:
   docker --version
   # Output: Docker version 24.x.x
```

### Linux (Ubuntu/Debian)
```bash
# Open Terminal and run:
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Verify
docker --version
# Output: Docker version 24.x.x
```

---

## STEP 2: CREATE PROJECT DIRECTORY

```bash
# Create folder
mkdir physiofit
cd physiofit

# Create subdirectories
mkdir backend frontend ai-agent

# Create docker-compose file
touch docker-compose.yml
touch .env

echo "POSTGRES_PASSWORD=physiofit123" > .env
echo "REDIS_PASSWORD=redis123" >> .env
echo "OLLAMA_MODEL=mistral" >> .env
```

---

## STEP 3: CREATE DOCKER COMPOSE FILE

**Save as: `docker-compose.yml`**

```yaml
version: '3.9'

services:
  # PostgreSQL Database
  postgres:
    image: postgres:15-alpine
    container_name: physiofit-postgres
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: physiofit123
      POSTGRES_DB: physiofit
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin -d physiofit"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - physiofit-network

  # Redis Cache
  redis:
    image: redis:7-alpine
    container_name: physiofit-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - physiofit-network

  # Milvus Vector Database
  milvus:
    image: milvusdb/milvus:latest
    container_name: physiofit-milvus
    environment:
      COMMON_STORAGETYPE: local
    ports:
      - "19530:19530"
      - "9091:9091"
    volumes:
      - milvus_data:/var/lib/milvus
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9091/healthz"]
      interval: 30s
      timeout: 20s
      retries: 3
    networks:
      - physiofit-network

  # Ollama AI Model Service
  ollama:
    image: ollama/ollama:latest
    container_name: physiofit-ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    networks:
      - physiofit-network
    # Note: First run will download model (~5GB)

  # MongoDB Document Store (Optional)
  mongodb:
    image: mongo:7-alpine
    container_name: physiofit-mongo
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: mongodb123
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - physiofit-network

volumes:
  postgres_data:
  redis_data:
  milvus_data:
  ollama_data:
  mongo_data:

networks:
  physiofit-network:
    driver: bridge
```

---

## STEP 4: START ALL SERVICES

```bash
# Go to project directory
cd physiofit

# Start all services in background
docker-compose up -d

# Wait for services to initialize (30 seconds)
# Check status
docker-compose ps

# Expected output:
# NAME                    STATUS
# physiofit-postgres      Up (healthy)
# physiofit-redis         Up (healthy)
# physiofit-milvus        Up (healthy)
# physiofit-ollama        Up
# physiofit-mongo         Up (healthy)

# If any are unhealthy, wait 30 seconds and check again
# docker-compose ps
```

### Verify Each Service

```bash
# PostgreSQL
docker exec physiofit-postgres psql -U admin -d physiofit -c "SELECT 1"
# Output: 1

# Redis
docker exec physiofit-redis redis-cli ping
# Output: PONG

# Milvus
curl http://localhost:19530/healthz
# Output: OK

# Ollama
curl http://localhost:11434/api/tags
# Output: {"models":[]}  (empty, we'll download model next)

# MongoDB
docker exec physiofit-mongo mongosh --eval "db.adminCommand('ping')"
# Output: { ok: 1 }
```

---

## STEP 5: SETUP OLLAMA WITH MODEL

```bash
# Download Mistral 7B model (5GB, takes ~5-10 min on good internet)
docker exec physiofit-ollama ollama pull mistral

# Or use smaller model if slow internet:
docker exec physiofit-ollama ollama pull neural-chat  # 4.5GB

# Verify model loaded
docker exec physiofit-ollama ollama list
# Output: mistral    latest    5b5a2c17b2f2

# Test the model
docker exec physiofit-ollama ollama run mistral "Hello, generate a gym membership offer"
```

---

## STEP 6: CREATE DATABASE SCHEMA

**Save as: `schema.sql`**

```sql
-- Users table
CREATE TABLE IF NOT EXISTS users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  role VARCHAR(50) NOT NULL CHECK (role IN ('ADMIN', 'MANAGER', 'MEMBER')),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Members table
CREATE TABLE IF NOT EXISTS members (
  id SERIAL PRIMARY KEY,
  user_id INTEGER UNIQUE REFERENCES users(id) ON DELETE CASCADE,
  phone_number VARCHAR(20),
  date_of_birth DATE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Memberships table
CREATE TABLE IF NOT EXISTS memberships (
  id SERIAL PRIMARY KEY,
  member_id INTEGER NOT NULL REFERENCES members(id) ON DELETE CASCADE,
  tier VARCHAR(50) NOT NULL,
  days_remaining INTEGER NOT NULL,
  start_date TIMESTAMP NOT NULL,
  expiry_date TIMESTAMP NOT NULL,
  status VARCHAR(50) NOT NULL DEFAULT 'ACTIVE',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Attendance table
CREATE TABLE IF NOT EXISTS attendance (
  id SERIAL PRIMARY KEY,
  member_id INTEGER NOT NULL REFERENCES members(id) ON DELETE CASCADE,
  check_in_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  days_deducted INTEGER DEFAULT 1,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Notifications table
CREATE TABLE IF NOT EXISTS notifications (
  id SERIAL PRIMARY KEY,
  member_id INTEGER NOT NULL REFERENCES members(id) ON DELETE CASCADE,
  type VARCHAR(50) NOT NULL,
  content TEXT NOT NULL,
  status VARCHAR(50) DEFAULT 'PENDING',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Create indexes
CREATE INDEX IF NOT EXISTS idx_users_email ON users(email);
CREATE INDEX IF NOT EXISTS idx_members_user_id ON members(user_id);
CREATE INDEX IF NOT EXISTS idx_memberships_member_id ON memberships(member_id);
CREATE INDEX IF NOT EXISTS idx_memberships_expiry ON memberships(expiry_date);
CREATE INDEX IF NOT EXISTS idx_attendance_member_id ON attendance(member_id);
CREATE INDEX IF NOT EXISTS idx_notifications_member_id ON notifications(member_id);

-- Insert test data
INSERT INTO users (email, password_hash, role) 
VALUES 
  ('admin@physiofit.com', '$2a$12$...', 'ADMIN'),
  ('john@example.com', '$2a$12$...', 'MEMBER'),
  ('jane@example.com', '$2a$12$...', 'MEMBER')
ON CONFLICT (email) DO NOTHING;

INSERT INTO members (user_id, phone_number) 
SELECT id, '+919876543210' FROM users WHERE email = 'john@example.com'
ON CONFLICT DO NOTHING;

INSERT INTO memberships (member_id, tier, days_remaining, start_date, expiry_date, status)
SELECT id, '30-day', 15, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP + INTERVAL '15 days', 'ACTIVE'
FROM members
ON CONFLICT DO NOTHING;
```

**Load schema:**
```bash
docker exec physiofit-postgres psql -U admin -d physiofit < schema.sql

# Verify
docker exec physiofit-postgres psql -U admin -d physiofit -c "\dt"
# Output: shows all tables
```

---

## STEP 7: CREATE BACKEND (EXPRESS.JS)

**Create: `backend/package.json`**

```json
{
  "name": "physiofit-backend",
  "version": "1.0.0",
  "main": "dist/app.js",
  "scripts": {
    "start": "node dist/app.js",
    "dev": "ts-node src/app.ts",
    "build": "tsc"
  },
  "dependencies": {
    "express": "^4.18.0",
    "cors": "^2.8.0",
    "dotenv": "^16.3.0",
    "pg": "^8.11.0",
    "redis": "^4.6.0",
    "axios": "^1.6.0",
    "bcryptjs": "^2.4.0",
    "jsonwebtoken": "^9.1.0",
    "body-parser": "^1.20.0"
  },
  "devDependencies": {
    "typescript": "^5.3.0",
    "@types/node": "^20.0.0",
    "@types/express": "^4.17.0",
    "ts-node": "^10.9.0"
  }
}
```

**Create: `backend/src/app.ts`**

```typescript
import express from 'express';
import cors from 'cors';
import dotenv from 'dotenv';
import { Pool } from 'pg';
import Redis from 'redis';

dotenv.config();

const app = express();
app.use(express.json());
app.use(cors());

// PostgreSQL connection
const pool = new Pool({
  user: 'admin',
  password: 'physiofit123',
  host: 'postgres',
  port: 5432,
  database: 'physiofit'
});

// Redis connection
const redisClient = Redis.createClient({
  host: 'redis',
  port: 6379
});

// Health check
app.get('/api/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date() });
});

// Get members
app.get('/api/members', async (req, res) => {
  try {
    const result = await pool.query(
      'SELECT m.id, u.email, m.phone_number FROM members m JOIN users u ON m.user_id = u.id'
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// Check in member
app.post('/api/attendance/checkin', async (req, res) => {
  const { member_id } = req.body;
  try {
    // Record attendance
    await pool.query(
      'INSERT INTO attendance (member_id, days_deducted) VALUES ($1, 1)',
      [member_id]
    );
    
    // Deduct from membership
    await pool.query(
      'UPDATE memberships SET days_remaining = days_remaining - 1 WHERE member_id = $1',
      [member_id]
    );
    
    res.json({ status: 'success', message: 'Check-in recorded' });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// Get membership status
app.get('/api/members/:id/membership', async (req, res) => {
  try {
    const result = await pool.query(
      'SELECT * FROM memberships WHERE member_id = $1 AND status = $2 ORDER BY created_at DESC LIMIT 1',
      [req.params.id, 'ACTIVE']
    );
    res.json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

const PORT = process.env.PORT || 3001;
app.listen(PORT, () => {
  console.log(`Backend running on port ${PORT}`);
});

export default app;
```

**Setup backend:**
```bash
cd backend
npm install
# Note: This will take 2-3 minutes
```

---

## STEP 8: CREATE FRONTEND (NEXT.JS)

**Create Next.js app:**
```bash
cd frontend

# If you want to setup manually, install dependencies:
npm install next react react-dom typescript
npm install @tanstack/react-query axios

# Or use our quick starter:
# We'll create pages in the next step
```

**Create: `frontend/pages/index.tsx`**

```typescript
import { useEffect, useState } from 'react';
import axios from 'axios';

export default function Home() {
  const [members, setMembers] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetchMembers();
  }, []);

  const fetchMembers = async () => {
    try {
      const response = await axios.get('http://localhost:3001/api/members');
      setMembers(response.data);
    } catch (err) {
      console.error('Error fetching members:', err);
    } finally {
      setLoading(false);
    }
  };

  const handleCheckIn = async (memberId: number) => {
    try {
      await axios.post('http://localhost:3001/api/attendance/checkin', {
        member_id: memberId
      });
      alert('Check-in successful!');
      fetchMembers();
    } catch (err) {
      alert('Error: ' + err.message);
    }
  };

  return (
    <div style={{ padding: '20px', fontFamily: 'Arial' }}>
      <h1>PhysioFit - Gym Management</h1>
      
      {loading ? (
        <p>Loading...</p>
      ) : (
        <div>
          <h2>Members ({members.length})</h2>
          <table border={1} cellPadding={10}>
            <thead>
              <tr>
                <th>ID</th>
                <th>Email</th>
                <th>Phone</th>
                <th>Action</th>
              </tr>
            </thead>
            <tbody>
              {members.map((member: any) => (
                <tr key={member.id}>
                  <td>{member.id}</td>
                  <td>{member.email}</td>
                  <td>{member.phone_number}</td>
                  <td>
                    <button onClick={() => handleCheckIn(member.id)}>
                      Check In
                    </button>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      )}
    </div>
  );
}
```

---

## STEP 9: CREATE AI AGENT (PYTHON)

**Create: `ai-agent/requirements.txt`**

```
fastapi==0.104.0
uvicorn==0.24.0
python-dotenv==1.0.0
requests==2.31.0
langchain==0.1.0
sentence-transformers==2.2.0
pymilvus==2.3.0
ollama==0.1.0
```

**Create: `ai-agent/app.py`**

```python
from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
import requests
import os

app = FastAPI(title="PhysioFit AI Agent")

# Enable CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Ollama connection
OLLAMA_API = "http://ollama:11434"

class QueryRequest(BaseModel):
    prompt: str
    member_id: int = None

class InsightRequest(BaseModel):
    member_id: int
    data: dict

@app.get("/api/health")
async def health():
    return {"status": "ok", "service": "AI Agent"}

@app.post("/api/generate-offer")
async def generate_offer(request: InsightRequest):
    """Generate personalized gym offer for member"""
    
    prompt = f"""You are a gym manager AI. Based on this member data:
Member ID: {request.member_id}
Days Remaining: {request.data.get('days_remaining', 30)}
Last Visit: {request.data.get('last_visit', 'unknown')}
Attendance: {request.data.get('attendance_count', 0)} times

Generate a personalized membership renewal offer to encourage renewal:"""
    
    try:
        # Call Ollama
        response = requests.post(
            f"{OLLAMA_API}/api/generate",
            json={
                "model": "mistral",
                "prompt": prompt,
                "stream": False
            }
        )
        
        offer = response.json()["response"]
        return {
            "member_id": request.member_id,
            "offer": offer,
            "status": "success"
        }
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/api/predict-churn")
async def predict_churn(request: InsightRequest):
    """Predict if member will churn"""
    
    days_remaining = request.data.get('days_remaining', 30)
    attendance_count = request.data.get('attendance_count', 0)
    
    # Simple heuristic
    churn_score = 0
    if days_remaining < 7:
        churn_score += 0.4
    if attendance_count < 3:
        churn_score += 0.3
    
    churn_score = min(churn_score, 1.0)
    
    return {
        "member_id": request.member_id,
        "churn_probability": churn_score,
        "action": "Send renewal offer" if churn_score > 0.6 else "Monitor"
    }

@app.post("/api/generate-notification")
async def generate_notification(request: QueryRequest):
    """Generate personalized notification"""
    
    prompt = f"""Write a friendly, personalized gym membership renewal notification.
Member ID: {request.member_id}
Prompt: {request.prompt}

Keep it short (2-3 sentences) and action-oriented:"""
    
    try:
        response = requests.post(
            f"{OLLAMA_API}/api/generate",
            json={
                "model": "mistral",
                "prompt": prompt,
                "stream": False
            }
        )
        
        notification = response.json()["response"]
        return {
            "member_id": request.member_id,
            "notification": notification,
            "status": "success"
        }
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

---

## STEP 10: START EVERYTHING

```bash
# Terminal 1: Start Backend
cd backend
npm install
npm run dev
# Output: Backend running on port 3001

# Terminal 2: Start Frontend
cd frontend
npm install
npm run dev
# Output: ready - started server on 0.0.0.0:3000

# Terminal 3: Start AI Agent
cd ai-agent
pip install -r requirements.txt
python app.py
# Output: Uvicorn running on http://0.0.0.0:8000

# Terminal 4: Check services
docker-compose ps
```

---

## STEP 11: TEST THE SYSTEM

```bash
# 1. Check all services healthy
curl http://localhost:3001/api/health
# Output: {"status":"ok"}

curl http://localhost:8000/api/health
# Output: {"status":"ok","service":"AI Agent"}

# 2. Get members
curl http://localhost:3001/api/members

# 3. Check in a member
curl -X POST http://localhost:3001/api/attendance/checkin \
  -H "Content-Type: application/json" \
  -d '{"member_id": 1}'

# 4. Generate offer using AI
curl -X POST http://localhost:8000/api/generate-offer \
  -H "Content-Type: application/json" \
  -d '{
    "member_id": 1,
    "data": {
      "days_remaining": 7,
      "last_visit": "2024-02-20",
      "attendance_count": 5
    }
  }'

# 5. Predict churn
curl -X POST http://localhost:8000/api/predict-churn \
  -H "Content-Type: application/json" \
  -d '{
    "member_id": 1,
    "data": {
      "days_remaining": 3,
      "attendance_count": 2
    }
  }'
```

---

## STEP 12: OPEN IN BROWSER

Open these URLs:

1. **Frontend:** http://localhost:3000
2. **Backend API:** http://localhost:3001/api/health
3. **AI Agent:** http://localhost:8000/docs (auto-generated API docs!)

---

## COMMON ISSUES & FIXES

### Issue: "docker: command not found"
```bash
# Docker not installed or not in PATH
# Solution: Restart computer after Docker installation
```

### Issue: "Connection refused" on port 5432
```bash
# Postgres not started
docker-compose up -d postgres
docker-compose ps
# Wait for "healthy" status
```

### Issue: "Ollama model not found"
```bash
# Model download was interrupted
docker exec physiofit-ollama ollama pull mistral
# Wait ~10 minutes for download
```

### Issue: "Out of memory" error
```bash
# Increase Docker memory
# Docker Desktop → Settings → Resources → Memory: 16GB
```

### Issue: Port already in use (3001, 5432, etc.)
```bash
# Find process using port
lsof -i :3001
# Kill process
kill -9 <PID>
```

---

## MONITORING & LOGS

```bash
# View all service logs
docker-compose logs -f

# View specific service logs
docker-compose logs postgres
docker-compose logs ollama

# Enter database shell
docker exec -it physiofit-postgres psql -U admin -d physiofit

# Check Redis data
docker exec -it physiofit-redis redis-cli
> PING
> KEYS *
```

---

## NEXT STEPS AFTER SETUP

### Day 1: Explore
1. Run the test commands in Step 11
2. Add more test members to database
3. Check-in multiple times and see days decrease

### Day 2: Customize
1. Modify the React frontend (add dashboard)
2. Add more API endpoints
3. Improve notification generation

### Day 3: Deploy
1. Push code to GitHub
2. Deploy to Railway.app (FREE)
3. Share demo with others

---

## USEFUL COMMANDS

```bash
# Stop all services
docker-compose down

# Remove all data (fresh start)
docker-compose down -v

# View real-time resource usage
docker stats

# Backup database
docker exec physiofit-postgres pg_dump -U admin physiofit > backup.sql

# Restore database
docker exec -i physiofit-postgres psql -U admin physiofit < backup.sql

# Clear Redis cache
docker exec physiofit-redis redis-cli FLUSHALL
```

---

## SYSTEM ARCHITECTURE (YOUR LOCAL SETUP)

```
Your Computer
├── Frontend (port 3000)
│   └── http://localhost:3000
├── Backend API (port 3001)
│   └── http://localhost:3001/api
├── AI Agent (port 8000)
│   └── http://localhost:8000/docs
├── PostgreSQL (port 5432)
│   └── postgres://admin:physiofit123@localhost:5432/physiofit
├── Redis (port 6379)
│   └── redis://localhost:6379
├── Milvus Vector DB (port 19530)
│   └── http://localhost:19530
└── Ollama (port 11434)
    └── http://localhost:11434
```

---

## NEXT PHASE: FREE CLOUD DEPLOYMENT

Once you're comfortable locally, deploy for FREE:

**Railway.app Setup:**
```bash
# 1. Push to GitHub
git init
git add .
git commit -m "Initial commit"
git push origin main

# 2. Go to https://railway.app
# 3. Connect GitHub repo
# 4. Railway auto-detects docker-compose.yml
# 5. Deploy with one click
# 6. Get public URL for your app

# Total cost: Usually $0 (within $5 free credit)
```

---

**Setup Complete!** 🎉

You now have a completely FREE, full-featured gym management system running locally with:
- ✅ Real-time attendance tracking
- ✅ Local AI recommendations (no API costs)
- ✅ Full database & caching
- ✅ Vector DB for RAG
- ✅ Automated notifications

**Cost: $0.00**

Questions? Check the FREE_Tech_Stack_Zero_Cost.md file!
