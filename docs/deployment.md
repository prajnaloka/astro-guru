# Deployment Instructions

## Local Development
1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   cd frontend && npm install
   cd ../backend && npm install
   ```
3. Set up environment variables (copy from .env.example)
4. Start PostgreSQL and Redis
5. Run migrations: `cd backend && npm run migrate`
6. Start development servers: `npm run dev`

## Docker Deployment
1. Build images:
   ```bash
   docker-compose build
   ```
2. Start services:
   ```bash
   docker-compose up -d
   ```

## AWS Deployment
1. Set up ECS cluster
2. Create ECR repositories for frontend and backend
3. Push Docker images to ECR
4. Create task definitions
5. Set up load balancer and RDS PostgreSQL
6. Configure ElastiCache Redis
7. Deploy services

## Environment Variables
```env
# Database
DATABASE_URL=postgresql://user:pass@host:5432/db
REDIS_URL=redis://host:6379

# Auth
JWT_SECRET=your-secret-key
GOOGLE_CLIENT_ID=your-google-id
GOOGLE_CLIENT_SECRET=your-google-secret

# Payments
RAZORPAY_KEY_ID=your-razorpay-id
RAZORPAY_KEY_SECRET=your-razorpay-secret

# AI
GOOGLE_GEMINI_API_KEY=your-gemini-key

# Notifications
ONESIGNAL_APP_ID=your-app-id
ONESIGNAL_API_KEY=your-api-key

# Email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email
SMTP_PASS=your-password
```

## CI/CD Pipeline
1. GitHub Actions workflow for testing
2. Build and push Docker images
3. Deploy to staging environment
4. Run integration tests
5. Deploy to production

## Monitoring
- Set up Sentry for error tracking
- Configure CloudWatch for logs
- Set up alerts for performance metrics
- Monitor database connections and response times

## Security Checklist
- [ ] HTTPS enabled
- [ ] Environment variables secured
- [ ] Database encrypted
- [ ] Rate limiting implemented
- [ ] CORS configured
- [ ] Input validation
- [ ] SQL injection prevention
- [ ] XSS protection
- [ ] CSRF protection

## Scaling
- Horizontal pod autoscaling
- Database read replicas
- CDN for static assets
- Redis cluster for cache
- Load balancer configuration