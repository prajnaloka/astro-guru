# Database Schema

## Overview
PostgreSQL database with Prisma ORM for type-safe database access.

## Models

### User
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  phone VARCHAR(20),
  password_hash VARCHAR(255),
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  date_of_birth DATE,
  time_of_birth TIME,
  place_of_birth VARCHAR(255),
  gender VARCHAR(10),
  profile_image_url VARCHAR(500),
  wallet_balance DECIMAL(10,2) DEFAULT 0,
  is_verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

### Astrologer
```sql
CREATE TABLE astrologers (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  bio TEXT,
  expertise TEXT[],
  languages TEXT[],
  experience_years INTEGER,
  rating DECIMAL(3,2),
  total_reviews INTEGER DEFAULT 0,
  hourly_rate DECIMAL(8,2),
  availability JSONB,
  is_online BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### BirthChart
```sql
CREATE TABLE birth_charts (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  date_of_birth DATE NOT NULL,
  time_of_birth TIME NOT NULL,
  place_of_birth VARCHAR(255) NOT NULL,
  latitude DECIMAL(10,8),
  longitude DECIMAL(11,8),
  timezone VARCHAR(50),
  chart_data JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### ChatSession
```sql
CREATE TABLE chat_sessions (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  astrologer_id INTEGER REFERENCES astrologers(id),
  session_type VARCHAR(20), -- 'chat', 'call', 'video'
  status VARCHAR(20) DEFAULT 'active',
  started_at TIMESTAMP DEFAULT NOW(),
  ended_at TIMESTAMP,
  duration_minutes INTEGER,
  cost DECIMAL(8,2)
);
```

### Transaction
```sql
CREATE TABLE transactions (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  type VARCHAR(20), -- 'wallet_topup', 'service_payment', 'refund'
  amount DECIMAL(10,2),
  currency VARCHAR(3) DEFAULT 'INR',
  status VARCHAR(20),
  payment_method VARCHAR(50),
  razorpay_order_id VARCHAR(255),
  razorpay_payment_id VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW()
);
```

### Report
```sql
CREATE TABLE reports (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  type VARCHAR(50), -- 'kundli', 'matchmaking', 'career', etc.
  title VARCHAR(255),
  content TEXT,
  pdf_url VARCHAR(500),
  cost DECIMAL(8,2),
  created_at TIMESTAMP DEFAULT NOW()
);
```

### Review
```sql
CREATE TABLE reviews (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  astrologer_id INTEGER REFERENCES astrologers(id),
  rating INTEGER CHECK (rating >= 1 AND rating <= 5),
  comment TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### AIChatLog
```sql
CREATE TABLE ai_chat_logs (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  session_id VARCHAR(255),
  user_message TEXT,
  ai_response TEXT,
  prompt_used TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

## Indexes
- Users: email, phone
- Astrologers: user_id, rating, is_online
- BirthCharts: user_id
- ChatSessions: user_id, astrologer_id, status
- Transactions: user_id, status
- Reports: user_id, type
- Reviews: astrologer_id
- AIChatLogs: user_id, session_id

## Relations
- User -> BirthChart (1:many)
- User -> ChatSession (1:many)
- User -> Transaction (1:many)
- User -> Report (1:many)
- User -> Review (1:many)
- User -> AIChatLog (1:many)
- Astrologer -> ChatSession (1:many)
- Astrologer -> Review (1:many)