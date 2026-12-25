# .NET 10 Full-featured Vite React SPA Identity Auth Template

A modern full-stack .NET 10.0 + Vite React 19 SPA project template that combines the power of ServiceStack with a fast Vite-powered React development experience. It provides a production-ready foundation for building scalable web applications with integrated authentication, database management, and background job processing.

![](https://github.com/ServiceStack/docs.servicestack.net/blob/main/MyApp/wwwroot/img/pages/react/react-spa.webp)

> Browse [source code](https://github.com/NetCoreTemplates/react-spa)

## Quick Start

```bash
npx create-net react-spa MyProject
```

## Jumpstart with Copilot

Instantly [scaffold a new App with this template](https://github.com/new?template_name=react-spa&template_owner=NetCoreTemplates) using GitHub Copilot, just describe the features you want and watch Copilot build it!

## [react-templates.net](https://react-templates.net)

[![](https://github.com/ServiceStack/servicestack.net/blob/main/MyApp/wwwroot/img/posts/vibecode-react-templates/bg.webp?raw=true)](https://react-templates.net)

## Getting Started

Run Server .NET Project (automatically starts both .NET and Vite dev servers):

```bash
cd MyProject
dotnet watch
```

## Architecture

### Hybrid Development Approach

**Development Mode:**

![](https://raw.githubusercontent.com/ServiceStack/docs.servicestack.net/refs/heads/main/MyApp/wwwroot/img/pages/react/info/react-static-dev.svg)

- ASP.NET Core proxies requests to Vite dev server (running on port 5173)
- Hot Module Replacement (HMR) support for instant UI updates
- WebSocket proxying for Vite HMR functionality

**Production Mode:**

![](https://raw.githubusercontent.com/ServiceStack/docs.servicestack.net/refs/heads/main/MyApp/wwwroot/img/pages/react/info/react-static-prod.svg)

- React app is built and output to `/dist`
- Static files served directly from ASP.NET Core's `/wwwroot`
- No separate Node.js server required in production

## Features

### 🔐 Identity Authentication

Full ASP.NET Core Identity integration with ServiceStack's Auth features:

- **Credentials Authentication** - Email/password sign-in with secure cookie sessions
- **User Registration** - With email confirmation support
- **Role-based Authorization** - Admin, Manager, Employee roles with `[ValidateHasRole]`
- **Admin Users UI** - Built-in user management at `/admin-ui/users`
- **API Keys** - Generate and manage API keys for programmatic access

### 📊 [AutoQuery CRUD](#autoquery-crud-dev-workflow)

Declarative APIs with automatic query and CRUD functionality:

- **AutoQuery** - Queryable APIs with filtering, sorting, and pagination
- **AutoQueryData** - In-memory queryable data sources
- **Audit History** - Automatic tracking of data changes
- **Bookings Example** - Complete CRUD example with role-based permissions

### 🎨 React 19 + shadcn/ui Components

Modern UI built with:

- **React 19** - Latest React with concurrent features
- **Vite+** - Unified toolchain: Vite 8 (Rolldown) with HMR, Vitest, Oxlint and Oxfmt via the `vp` CLI
- **TypeScript 7** - Type checked by Oxlint (TypeScript Go)
- **React Router 7** - Type-safe client-side routing
- **shadcn/ui** - Beautiful, accessible component library
- **Tailwind CSS 4** - Utility-first styling with dark mode support
- **@servicestack/react** - Pre-built form components and AutoQueryGrid
- **SWR** - React Hooks for data fetching with caching

### 🗄️ Database

SQLite with dual ORM support:

- **OrmLite** - ServiceStack's fast micro-ORM for services
- **Entity Framework Core** - For Identity and complex queries
- **Code-First Migrations** - EF Core migrations in `/Migrations`
- **Database Admin UI** - Browse data at `/admin-ui/database`
- **SQLite** - Default database - [Upgrade to PostgreSQL/SQL Server/MySQL](#upgrading-to-enterprise-database)

### ⚙️ Background Jobs

Durable job processing with ServiceStack's Background Jobs:

- **Command Pattern** - Type-safe job definitions
- **Email Queue** - SMTP email sending via background jobs
- **Recurring Jobs** - Scheduled task execution
- **Job Dashboard** - Monitor jobs at `/admin-ui/jobs`
- Uses monthly rolling Sqlite databases by default - [Upgrade to PostgreSQL/SQL Server/MySQL](#upgrading-to-enterprise-database)

### 📝 MDX Blog

Integrated markdown blog with:

- **MDX Support** - Markdown with React components
- **Syntax Highlighting** - Prism.js code blocks
- **vite-plugin-press** - Static content generation
- **Frontmatter** - YAML metadata for posts
- **Typography Styling** - Beautiful prose with `@tailwindcss/typography`

### 📡 Request Logging

Comprehensive API logging:

- **SqliteRequestLogger** - Persistent request logging to SQLite
- **Request Body Tracking** - Full request payload capture
- **Error Tracking** - Automatic error logging
- **Admin Dashboard** - View logs at `/admin-ui/logging`

### 🔄 TypeScript DTOs

Automatic TypeScript type generation:

- **Type-Safe API Calls** - Generated from C# DTOs
- **Regenerated on Startup** - `dtos.ts` is updated every time the .NET App starts
- **ServiceStack Client** - Full-featured TypeScript client

### 📖 OpenAPI & Scalar

API documentation with modern tooling:

- **OpenAPI 3.0** - Auto-generated API specifications
- **Scalar API Reference** - Interactive API documentation at `/scalar/v1`
- **Development Mode** - API docs available in development

### 🤖 AI Chat Integration

Built-in AI chat capabilities:

- **ChatFeature** - Multi-provider AI chat API
- **Configurable Providers** - ServiceStack, OpenAI, Anthropic, Google, Groq, and more
- **Chat History** - Persistent storage with `DbChatStore`
- **Admin Analytics** - Chat usage insights at `/admin-ui/chat`

### 🏥 Health Checks

Production-ready health monitoring:

- **Health Endpoint** - `/up` for load balancer checks
- **Custom Health Checks** - Extensible health check framework

### 🐳 Docker Deployment

Production-ready containerization:

- **Kamal Deployment** - Zero-downtime deploys with Kamal
- **GitHub Container Registry** - Automatic container builds
- **SSL Auto-Certification** - Let's Encrypt integration
- **Volume Persistence** - `App_Data` volume mounting for SQLite

### 🌙 Dark Mode

Built-in theme support:

- **System Preference** - Respects OS dark mode setting
- **Tailwind CSS 4** - Native dark mode utilities
- **Consistent Theming** - All components support dark mode

## Example Pages

| Page               | Description |
|--------------------|-------------|
| `/`                | Home page with getting started guide |
| `/todomvc`         | TodoMVC example with ServiceStack APIs |
| `/bookings-auto`   | AutoQueryGrid with automatic columns |
| `/bookings-custom` | Custom booking form with validation |
| `/admin`           | Protected admin page (requires Admin role) |
| `/profile`         | User profile management |
| `/blog`            | MDX blog listing |
| `/shadcn-ui`       | shadcn/ui component showcase |
| `/about`           | About page (MDX) |
| `/privacy`         | Privacy policy page (MDX) |

## Admin UIs

Access built-in admin dashboards at:

- `/admin-ui` - Admin dashboard home
- `/admin-ui/users` - User management
- `/admin-ui/database` - Database browser
- `/admin-ui/logging` - Request logs
- `/admin-ui/jobs` - Background jobs
- `/admin-ui/apikeys` - API key management
- `/admin-ui/chat` - AI chat analytics

### Project Structure

```
MyApp/                       # Main ASP.NET Core host
├── Configure.*.cs           # Modular startup configuration
├── Program.cs               # Application entry point
└── wwwroot/                 # Static files (production)

MyApp.Client/                # Vite React SPA frontend
├── src/
│   ├── pages/               # React Router pages
│   ├── components/          # React components
│   ├── lib/                 # Utilities and helpers
│   └── styles/              # Tailwind CSS styles
├── public/                  # Static assets
├── dist/                    # Build output (production)
└── vite.config.ts           # Vite+ config (build, lint, fmt, test)

MyApp.ServiceInterface/      # Service implementations
├── MyServices.cs            # Example services
└── Data/                    # EF Core DbContext

MyApp.ServiceModel/          # DTOs and service contracts
├── Bookings.cs              # AutoQuery CRUD example
└── Hello.cs                 # Example service contract

MyApp.Tests/                 # Integration and unit tests

config/                      # Deployment configuration
└── deploy.yml               # Kamal deployment settings

.github/                     # GitHub Actions workflows
└── workflows/
    ├── build.yml            # CI build and test
    ├── build-container.yml  # Container image build
    └── release.yml          # Production deployment with Kamal
```


## Development Workflow

### 1. Start Development

```bash
dotnet watch
```

This automatically starts both .NET and Vite dev servers.

### 2. TypeScript DTOs

TypeScript DTOs in `MyApp.Client/src/lib/dtos.ts` are generated automatically from your C# service models every time the .NET App starts.
This is done by the `dtos` StartupTask in [Configure.StartupTasks.GenerateDtos.cs](MyApp/Configure.StartupTasks.GenerateDtos.cs).
After modifying C# service models, restart the .NET App and the updated DTOs are ready to use.

It's typically never needed, but DTOs can also be regenerated manually against a running .NET App with `npm run dtos` in `MyApp` or `MyApp.Client`.

### 3. Database Migrations

**OrmLite and Entity Framework:**

```bash
npm run migrate
```

**OrmLite (for application data):**

Create migration classes in `MyApp/Migrations/` following the pattern in `Migration1000.cs`.

### 4. Testing

**Frontend:**
```bash
cd MyApp.Client
npm run test        # Run tests in watch mode
npm run test:ui     # Run tests with UI
npm run test:run    # Run tests once
```

**Format, lint & type check:**
```bash
cd MyApp.Client
npm run check       # Format + lint + type check
npm run fmt         # Format files
```

The [Vite+](https://viteplus.dev) `vp` CLI is installed locally, so the npm scripts work without a global install.
Install the optional global CLI (`curl -fsSL https://vite.plus | bash`) to run `vp` commands directly.


## Configuration

### Key Configuration Files

- **MyApp/appsettings.json** - Application configuration
- **MyApp.Client/vite.config.ts** - Vite+ configuration (build, lint, fmt, test)
- **MyApp.Client/src/styles/index.css** - Tailwind CSS configuration
- **config/deploy.yml** - Kamal deployment settings

### App Settings

Configure in `appsettings.json` or environment:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "DataSource=App_Data/app.db;Cache=Shared"
  },
  "SmtpConfig": {
    "Host": "smtp.example.com",
    "Port": 587,
    "FromEmail": "noreply@example.com",
    "FromName": "MyApp"
  },
  "AppConfig": {
    "BaseUrl": "https://myapp.example.com"
  }
}
```

### App Settings Secrets

Instead of polluting each GitHub Reposity with multiple App-specific GitHub Action Secrets, you can save all your secrets in a single `APPSETTINGS_PATCH` GitHub Action Secret to patch `appsettings.json` with environment-specific configuration using [JSON Patch](https://jsonpatch.com). E.g:

```json
[
    {
        "op":"replace",
        "path":"/ConnectionStrings/DefaultConnection",
        "value":"Server=service-postgres;Port=5432;User Id=dbuser;Password=dbpass;Database=dbname;Pooling=true;"
    },
    { "op":"add", "path":"/SmtpConfig", "value":{
        "UserName": "SmptUser",
        "Password": "SmptPass",
        "Host": "email-smtp.us-east-1.amazonaws.com",
        "Port": 587,
        "From": "noreply@example.org",
        "FromName": "MyApp",
        "Bcc": "copy@example.org"
      } 
    },
    { "op":"add", "path":"/Admins", "value": ["admin1@email.com","admin2@email.com"] },
    { "op":"add", "path":"/CorsFeature/allowOriginWhitelist/-", "value":"https://servicestack.net" }
]
```

### SMTP Email

Enable email sending by uncommenting in `Program.cs`:

```csharp
services.AddSingleton<IEmailSender<ApplicationUser>, EmailSender>();
```

## Upgrading to Enterprise Database

To switch from SQLite to PostgreSQL/SQL Server/MySQL:

1. Install preferred RDBMS (ef-postgres, ef-mysql, ef-sqlserver), e.g:

```bash
npx add-in ef-postgres
```

2. Install `db-identity` to use RDBMS `DatabaseJobsFeature` for background jobs and `DbRequestLogger` for Request Logs:

```bash
npx add-in db-identity
```

## Adding Features with AI Agents

[AGENTS.md](AGENTS.md) and the skills in [.claude/skills](.claude/skills) teach AI Agents how to build features in this project, so you can describe what you want, e.g:

> Add a Products feature that Employees can manage, with a page to search and edit them

The [autoquery](.claude/skills/autoquery/SKILL.md) skill covers creating the C# data model, [AutoQuery CRUD](https://docs.servicestack.net/autoquery/crud) APIs and [DB Migrations](https://docs.servicestack.net/ormlite/db-migrations). It's also a good reference for writing them yourself.

After reviewing the changes, run any new migrations from the `MyApp` folder with:

```bash
npm run migrate
```

If you want to change a migration that only you've run, revert it first, which also deletes the data in its tables:

```bash
npm run revert:last
```

## Deployment

### Docker + Kamal

This project includes GitHub Actions for CI/CD with automatic Docker image builds and production [deployment with Kamal](https://docs.servicestack.net/kamal-deploy). The `/config/deploy.yml` configuration is designed to be reusable across projects—it dynamically derives service names, image paths, and volume mounts from environment variables, so you only need to configure your server's IP and hostname using GitHub Action secrets.

### GitHub Action Secrets

**Required - App Specific*:

The only secret needed to be configured per Repository.

| Variable | Example | Description |
|----------|---------|-------------|
| `KAMAL_DEPLOY_HOST` | `example.org` | Hostname used for SSL certificate and Kamal proxy |

**Required** (Organization Secrets):

Other Required variables can be globally configured in your GitHub Organization or User secrets which will
enable deploying all your Repositories to the same server.

| Variable | Example  | Description |
|----------|----------|-------------|
| `KAMAL_DEPLOY_IP`   | `100.100.100.100` | IP address of the server to deploy to |
| `SSH_PRIVATE_KEY`   | `ssh-rsa ...`     | SSH private key to access the server |
| `LETSENCRYPT_EMAIL` | `me@example.org`  | Email for Let's Encrypt SSL certificate |

**Optional**:

| Variable | Example | Description |
|----------|---------|-------------|
| `SERVICESTACK_LICENSE` | `...` | ServiceStack license key |

**Inferred** (from GitHub Action context):

These are inferred from the GitHub Action context and don't need to be configured.

| Variable | Source | Description |
|----------|--------|-------------|
| `GITHUB_REPOSITORY` | `${{ github.repository }}` | e.g. `acme/example.org` - used for service name and image |
| `KAMAL_REGISTRY_USERNAME` | `${{ github.actor }}` | GitHub username for container registry |
| `KAMAL_REGISTRY_PASSWORD` | `${{ secrets.GITHUB_TOKEN }}` | GitHub token for container registry auth |

#### Features

- **Docker containerization** with optimized .NET images
- **SSL auto-certification** via Let's Encrypt
- **GitHub Container Registry** integration
- **Volume persistence** for App_Data including any SQLite database

## AI-Assisted Development with AGENTS.md

As part of our objectives of improving developer experience and embracing modern AI-assisted development workflows - all new .NET SPA templates include a comprehensive `AGENTS.md` file designed to optimize AI-assisted development workflows.

### What is AGENTS.md?

[AGENTS.md](https://agents.md) onboards AI assistants to your codebase by using a structured documentation file that provides it with complete context about your project's architecture, conventions, and technology choices. This enables more accurate code generation, better suggestions, and faster problem-solving.

### What's Included

Each template's `AGENTS.md` contains:

- **Project Architecture Overview** - Technology stack, design patterns, and key architectural decisions
- **Project Structure** - Gives AI assistants a map of the codebase
- **ServiceStack Conventions** - DTO patterns, Service implementation, AutoQuery, Authentication, and Validation
- **API Integration** - TypeScript DTO generation, API client usage, component patterns, and form handling
- **Database Patterns** - OrmLite setup, migrations, and data access patterns
- **Common Development Tasks** - Step-by-step guides for adding APIs, implementing features, and extending functionality
- **Testing & Deployment** - Test patterns and deployment workflows

### Extending with Project-Specific Details

The existing `AGENTS.md` serves as a solid foundation, but for best results, you should extend it with project-specific details like the purpose of the project, key parts and features of the project and any unique conventions you've adopted.

### Benefits

- **Faster Onboarding** - New developers (and AI assistants) understand project conventions immediately
- **Consistent Code Generation** - AI tools generate code following your project's patterns
- **Better Context** - AI assistants can reference specific ServiceStack patterns and conventions
- **Reduced Errors** - Clear documentation of framework-specific conventions
- **Living Documentation** - Keep it updated as your project evolves

### How to Use

Claude Code and most AI Assistants already support automatically referencing `AGENTS.md` files, for others you can just include it in your prompt context when asking for help, e.g:

> Using my project's AGENTS.md, can you help me add a new AutoQuery API for managing Products?

The AI will understand your App's ServiceStack conventions, React setup, and project structure, providing more accurate and contextual assistance.

## Learn More

- [react-templates.net](https://react-templates.net)
- [ServiceStack React Components](https://react.servicestack.net)
- [ServiceStack Documentation](https://docs.servicestack.net)
- [Vite Documentation](https://vite.dev)
- [React Documentation](https://react.dev)
- [AutoQuery CRUD](https://react-templates.net/docs/autoquery/crud)
- [Background Jobs](https://docs.servicestack.net/background-jobs)
- [AI Chat API](https://docs.servicestack.net/ai-chat-api)
