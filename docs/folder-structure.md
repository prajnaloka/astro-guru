# Folder Structure

```
cosmic-website-v2/
├── frontend/                 # Next.js application
│   ├── src/
│   │   ├── app/             # App router pages
│   │   │   ├── (auth)/      # Auth pages
│   │   │   ├── (dashboard)/ # User dashboard
│   │   │   ├── admin/       # Admin panel
│   │   │   ├── api/         # API routes (if needed)
│   │   │   ├── horoscopes/  # Horoscope pages
│   │   │   ├── services/    # Astrology services
│   │   │   └── ...
│   │   ├── components/      # Reusable components
│   │   │   ├── ui/          # UI components
│   │   │   ├── forms/       # Form components
│   │   │   ├── chat/        # Chat components
│   │   │   └── ...
│   │   ├── lib/             # Utilities
│   │   ├── hooks/           # Custom hooks
│   │   ├── types/           # TypeScript types
│   │   └── styles/          # Global styles
│   ├── public/              # Static assets
│   ├── tailwind.config.js
│   ├── next.config.js
│   └── package.json
├── backend/                  # Express API server
│   ├── src/
│   │   ├── controllers/     # Route controllers
│   │   ├── models/          # Database models
│   │   ├── routes/          # API routes
│   │   ├── middleware/      # Custom middleware
│   │   ├── services/        # Business logic
│   │   ├── utils/           # Utilities
│   │   ├── config/          # Configuration
│   │   └── types/           # TypeScript types
│   ├── dist/                # Compiled JS
│   ├── tests/               # Unit tests
│   ├── migrations/          # DB migrations
│   ├── tsconfig.json
│   └── package.json
├── database/                 # Database related
│   ├── schemas/             # SQL schemas
│   ├── migrations/          # Migration files
│   └── seeds/               # Seed data
├── docker/                   # Docker configs
│   ├── Dockerfile.frontend
│   ├── Dockerfile.backend
│   └── docker-compose.yml
├── docs/                     # Documentation
│   ├── api.md               # API documentation
│   ├── database.md          # DB schema
│   └── deployment.md        # Deployment guide
├── .github/                  # GitHub configs
│   └── workflows/           # CI/CD
├── .vscode/                  # VS Code settings
├── README.md
└── package.json              # Root package.json
```