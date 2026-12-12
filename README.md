# SaaS Dashboard

A self-hosted Next.js dashboard for selling digital products and managing
subscriptions. It includes a Stripe checkout, Supabase authentication and
database services, product management, customer tools, analytics, and content
protection.

![SaaS dashboard](admin-panel/public/screenshots/dashboard.png)

## Features

- Product, variant, pricing, waitlist, and sales funnel management
- One-time purchases and recurring Stripe subscriptions
- Customer accounts, refunds, invoices, and account management
- Embedded and external-site checkout components
- Protected content delivery and license validation
- Revenue, sales, and product analytics
- REST API, OpenAPI specification, and MCP server
- English and Polish localization
- Supabase Row Level Security and configurable security protections

## Tech Stack

- Next.js 16 and React 19
- TypeScript
- Tailwind CSS
- Supabase for PostgreSQL, authentication, storage, and realtime services
- Stripe for payments and subscriptions
- Vitest and Playwright

## Local Development

### Prerequisites

- Node.js 20 or later
- Bun 1.1 or later
- Docker
- Supabase CLI 2.45 or later

### Setup

From the repository root:

```bash
npx supabase start
npx supabase db reset

cd admin-panel
cp .env.example .env.local
bun install
bun run dev
```

Open `http://localhost:3000`. Local Supabase services are available through the
Supabase CLI.

Configure `.env.local` with the local Supabase keys reported by
`npx supabase start`. Stripe keys and any optional integrations are documented
in `.env.example`.

## Commands

Run application commands from `admin-panel/`:

```bash
bun run dev          # Start the development server
bun run build        # Create a production build
bun run start        # Start the production build
bun run lint         # Run ESLint
bun run typecheck    # Run the TypeScript checker
bun run test:unit    # Run Vitest unit tests
bun run test:smoke   # Run smoke tests in Chromium
bun run test         # Run the Playwright test suite
```

## Project Structure

```text
admin-panel/   Next.js application
mcp-server/    MCP server
supabase/      Database migrations and seed data
scripts/       Setup and deployment utilities
bruno/         API collection
docs-site/     Documentation site
n8n/           Example workflow resources
```

## Configuration

The application can be configured through environment variables and, for some
integrations, the admin panel. Start with `admin-panel/.env.example` for local
development and `.env.fullstack.example` for the full Docker Compose setup.

## Full Docker Stack

The repository includes a Docker Compose configuration with Supabase services
and the admin panel:

```bash
cp .env.fullstack.example .env.fullstack
# Edit .env.fullstack with production values.

docker compose -f docker-compose.fullstack.yml --env-file .env.fullstack up -d
```

Review `docker-compose.fullstack.yml` and the example environment file before
exposing the stack to the internet.

## Documentation

- [Contributing](CONTRIBUTING.md)
- [Features](FEATURES.md)
- [Security](SECURITY.md)
- [Development guide](AGENTS.md)
- [API collection](bruno/README.md)
- [MCP server](mcp-server/README.md)
- [Documentation site](docs-site/README.md)

## License

Elastic License 2.0. See [LICENSE](LICENSE).
