# API Endpoints

## Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/google` - Google OAuth login
- `POST /api/auth/refresh` - Refresh JWT token
- `POST /api/auth/logout` - Logout

## Users
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update user profile
- `POST /api/users/birth-chart` - Create birth chart
- `GET /api/users/birth-chart` - Get user's birth charts
- `GET /api/users/wallet` - Get wallet balance
- `POST /api/users/wallet/topup` - Top up wallet

## Horoscopes
- `GET /api/horoscopes/daily/:zodiac` - Daily horoscope
- `GET /api/horoscopes/weekly/:zodiac` - Weekly horoscope
- `GET /api/horoscopes/monthly/:zodiac` - Monthly horoscope
- `GET /api/horoscopes/yearly/:zodiac` - Yearly horoscope

## Services
- `GET /api/services/kundli` - Generate Kundli
- `POST /api/services/matchmaking` - Matchmaking analysis
- `GET /api/services/dosha` - Dosha analysis
- `GET /api/services/career` - Career guidance
- `GET /api/services/marriage` - Marriage prediction

## Astrologers
- `GET /api/astrologers` - List astrologers (with filters)
- `GET /api/astrologers/:id` - Get astrologer details
- `POST /api/astrologers/:id/book` - Book consultation
- `GET /api/astrologers/:id/reviews` - Get astrologer reviews

## Chat
- `POST /api/chat/start` - Start chat session
- `POST /api/chat/message` - Send message
- `GET /api/chat/history/:sessionId` - Get chat history
- `POST /api/chat/end` - End chat session

## AI Chatbot
- `POST /api/ai/chat` - Send message to AI chatbot
- `GET /api/ai/history` - Get AI chat history

## Reports
- `GET /api/reports` - List user's reports
- `GET /api/reports/:id` - Get report details
- `POST /api/reports/:id/purchase` - Purchase report
- `GET /api/reports/:id/download` - Download PDF

## Payments
- `POST /api/payments/create-order` - Create Razorpay order
- `POST /api/payments/verify` - Verify payment
- `GET /api/payments/history` - Payment history

## Admin
- `GET /api/admin/users` - List users
- `GET /api/admin/astrologers` - List astrologers
- `POST /api/admin/astrologers/:id/approve` - Approve astrologer
- `GET /api/admin/analytics` - Analytics data
- `POST /api/admin/content` - Manage content
- `GET /api/admin/transactions` - Transaction reports
- `POST /api/admin/coupons` - Manage coupons

## Notifications
- `POST /api/notifications/send` - Send push notification
- `GET /api/notifications/history` - Notification history

## Content
- `GET /api/content/articles` - List articles
- `GET /api/content/videos` - List videos
- `GET /api/content/blogs` - List blogs