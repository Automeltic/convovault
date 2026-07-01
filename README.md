# Convovault

Transform ephemeral chat conversations from Slack, Microsoft Teams, and Discord into a structured, searchable, and actionable knowledge base using AI-powered natural language processing.

## Features

- **Multi-Platform Ingestion**: Connect Slack, Teams, and Discord workspaces via webhooks and bots
- **AI Summarization**: Automatically generate summaries of conversation threads
- **Smart Tagging**: Extract keywords, topics, and entities using AI
- **Semantic Search**: Find past decisions and discussions using natural language queries
- **Task Automation**: Auto-generate task tickets in Jira, Asana, or Linear when decisions are logged
- **Full-Text Search**: Traditional text search with faceted filtering
- **Vector Embeddings**: Semantic search using PGvector for similarity matching
- **Analytics Dashboard**: Track team activity, top tags, and conversation trends

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      Frontend (React + Vite)                      │
└─────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                   API Gateway (Express + TypeScript)             │
├─────────────┬─────────────┬─────────────┬─────────────────────┤
│   Auth      │  Ingestion  │   Search    │   Task Integration  │
│  Service    │   Service   │   Service   │      Service       │
└─────────────┴─────────────┴─────────────┴─────────────────────┘
         │               │               │               │
         ▼               ▼               ▼               ▼
┌─────────────┬─────────────────────┬─────────────────────────────┐
│  PostgreSQL │    Message Queue    │      Elasticsearch         │
│  (PGvector) │    (Bull/BullMQ)     │                            │
└─────────────┴─────────────────────┴─────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              NLP Pipeline (Python + FastAPI)                     │
│   - Summarization (GPT-4)                                        │
│   - Entity Extraction                                            │
│   - Keyword Tagging                                              │
│   - Embedding Generation                                         │
└─────────────────────────────────────────────────────────────────┘
```

## Tech Stack

- **Backend**: Node.js, Express, TypeScript
- **Frontend**: React, TypeScript, Vite, Zustand, React Query
- **Database**: PostgreSQL with PGvector extension
- **Search**: Elasticsearch
- **Cache**: Redis
- **NLP**: Python, FastAPI, OpenAI, Hugging Face
- **Task Queue**: BullMQ
- **Container**: Docker, Kubernetes

## Getting Started

### Prerequisites

- Node.js 18+
- Python 3.10+
- PostgreSQL 15+ with PGvector extension
- Redis 6+
- Elasticsearch 8+
- Docker & Docker Compose (optional)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/your-org/convovault.git
cd convovault
```

2. **Setup environment variables**
```bash
cp .env.example .env
# Edit .env with your configuration
```

3. **Start infrastructure with Docker**
```bash
docker-compose -f infrastructure/docker/docker-compose.yml up -d
```

4. **Install backend dependencies**
```bash
cd backend
npm install
npm run db:migrate
npm run dev
```

5. **Install frontend dependencies**
```bash
cd ../frontend
npm install
npm run dev
```

6. **Start NLP pipeline**
```bash
cd ../nlp-pipeline
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Using Docker Compose (Recommended)

```bash
docker-compose -f infrastructure/docker/docker-compose.yml up -d
```

## Environment Variables

See `.env.example` for all configuration options. Key variables:

| Variable | Description | Required |
|----------|-------------|----------|
| `DATABASE_URL` | PostgreSQL connection string | Yes |
| `REDIS_URL` | Redis connection string | Yes |
| `ELASTICSEARCH_URL` | Elasticsearch URL | Yes |
| `JWT_SECRET` | Secret for JWT signing | Yes |
| `OPENAI_API_KEY` | OpenAI API key | Yes |
| `SLACK_*` | Slack OAuth credentials | For Slack |
| `MICROSOFT_*` | Microsoft OAuth credentials | For Teams |
| `DISCORD_*` | Discord bot credentials | For Discord |
| `JIRA_*` | Jira integration settings | For Jira tasks |
| `ASANA_*` | Asana integration settings | For Asana tasks |
| `LINEAR_*` | Linear integration settings | For Linear tasks |

## API Documentation

### Authentication

```
POST /api/v1/auth/login          - Login with email/password
POST /api/v1/auth/register       - Register new user
POST /api/v1/auth/refresh        - Refresh access token
POST /api/v1/auth/logout         - Logout user
GET  /api/v1/auth/oauth/:provider - OAuth login (slack, google, microsoft, discord)
```

### Workspaces

```
GET    /api/v1/workspaces              - List user's workspaces
POST   /api/v1/workspaces              - Create workspace
GET    /api/v1/workspaces/:id          - Get workspace details
PATCH  /api/v1/workspaces/:id          - Update workspace
DELETE /api/v1/workspaces/:id          - Delete workspace
POST   /api/v1/workspaces/:id/connect  - Connect platform (Slack/Teams/Discord)
```

### Channels

```
GET  /api/v1/workspaces/:id/channels   - List channels in workspace
POST /api/v1/workspaces/:id/channels   - Add channel to workspace
GET  /api/v1/channels/:id              - Get channel details
DELETE /api/v1/channels/:id            - Remove channel
```

### Messages

```
GET  /api/v1/channels/:id/messages     - List messages (paginated)
GET  /api/v1/messages/:id              - Get message with summary and tags
GET  /api/v1/messages/:id/thread       - Get full thread (parent + replies)
POST /api/v1/channels/:id/ingest       - Manual message ingest (webhook)
```

### Search

```
POST /api/v1/search                    - Search messages
Query params:
  - q: Search query
  - workspaceId: Filter by workspace
  - channels: Filter by channel IDs (comma-separated)
  - tags: Filter by tag IDs (comma-separated)
  - dateFrom: Start date (ISO 8601)
  - dateTo: End date (ISO 8601)
  - searchType: 'semantic' or 'fulltext'
  - limit: Results per page (default: 20)
  - offset: Pagination offset
```

### Tasks

```
GET    /api/v1/tasks                   - List generated tasks
POST   /api/v1/tasks                   - Create task manually
GET    /api/v1/tasks/:id               - Get task details
PATCH  /api/v1/tasks/:id               - Update task status
DELETE /api/v1/tasks/:id               - Delete task
```

### Tags

```
GET /api/v1/tags                       - List all tags with message counts
POST /api/v1/tags                      - Create tag
DELETE /api/v1/tags/:id                - Delete tag
```

### Export

```
POST /api/v1/export                    - Export data
Body: { type: 'pdf' | 'csv', format: 'search' | 'channel', ids: [...] }
```

## Webhooks

### Slack

Configure in Slack App settings:
- Request URL: `https://your-domain.com/api/v1/webhooks/slack`
- Events: `message.channels`, `message.groups`, `message.im`, `message.mpim`

### Microsoft Teams

Configure in Azure Portal:
- Webhook URL: `https://your-domain.com/api/v1/webhooks/teams`

### Discord

Configure Discord bot with message intents and use the bot token.

## Development

### Project Structure

```
convovault/
├── backend/                 # Node.js Express API
│   ├── src/
│   │   ├── config/         # Configuration
│   │   ├── controllers/    # Route handlers
│   │   ├── middleware/      # Express middleware
│   │   ├── models/         # Database models
│   │   ├── routes/         # API routes
│   │   ├── services/       # Business logic
│   │   ├── types/          # TypeScript types
│   │   └── utils/          # Utilities
│   └── package.json
├── frontend/               # React SPA
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── pages/         # Page components
│   │   ├── hooks/         # Custom hooks
│   │   ├── services/      # API client
│   │   ├── store/         # Zustand store
│   │   ├── types/         # TypeScript types
│   │   └── utils/         # Utilities
│   └── package.json
├── nlp-pipeline/          # Python NLP service
│   ├── app/
│   │   ├── services/      # NLP services
│   │   └── models/        # ML models
│   └── requirements.txt
├── infrastructure/
│   ├── docker/            # Docker configs
│   └── k8s/               # Kubernetes configs
└── migrations/            # Database migrations
```

### Running Tests

```bash
# Backend
cd backend
npm test

# Frontend
cd frontend
npm test

# E2E
npm run test:e2e
```

### Database Migrations

```bash
cd backend
npm run db:migrate          # Run migrations
npm run db:migrate:rollback # Rollback last migration
npm run db:seed             # Seed database with sample data
```

## Deployment

### Docker

```bash
docker build -t convovault:latest .
docker run -p 3001:3001 convovault:latest
```

### Kubernetes

```bash
kubectl apply -f infrastructure/k8s/
```

See `infrastructure/k8s/README.md` for detailed deployment instructions.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - see LICENSE file for details.

## Acknowledgments

- OpenAI for GPT-4 and embedding models
- Hugging Face for NLP tools
- Slack, Microsoft, and Discord for platform APIs
