# System Architecture

## Overview
The Cosmic Astrology Platform is a full-stack web application built with modern technologies for scalability and performance.

## Architecture Diagram
```
[Frontend (Next.js)] <-> [API Gateway (Express)] <-> [Services]
                              |
                              v
[Database (PostgreSQL)] <-> [Cache (Redis)] <-> [Search (Elasticsearch)]
                              |
                              v
[AI Service (Gemini API)] <-> [Payment Gateway (Razorpay)] <-> [Notifications (OneSignal)]
```

## Components

### Frontend
- **Framework**: Next.js 14 with App Router
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **SEO**: Next SEO
- **State Management**: React Context + Zustand
- **Forms**: React Hook Form

### Backend
- **Framework**: Node.js + Express
- **Language**: TypeScript
- **Authentication**: JWT + OAuth
- **Real-time**: Socket.io
- **Validation**: Joi
- **Logging**: Winston

### Database
- **Primary**: PostgreSQL
- **ORM**: Prisma
- **Cache**: Redis
- **Search**: Elasticsearch (optional)

### AI & Integrations
- **AI Model**: Google Gemini 1.5 Pro
- **Payments**: Razorpay
- **Notifications**: OneSignal
- **Analytics**: Google Analytics

### Deployment
- **Containerization**: Docker
- **Orchestration**: Docker Compose
- **Cloud**: AWS ECS / GCP Cloud Run
- **CDN**: Cloudflare
- **Monitoring**: Sentry

## Security
- HTTPS everywhere
- JWT tokens with refresh
- Rate limiting
- Input sanitization
- CORS configuration
- Helmet for security headers

## Scalability
- Horizontal scaling with load balancer
- Database read replicas
- CDN for static assets
- Redis for session and cache
- Microservices architecture ready