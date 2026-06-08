# Context-Kit Knowledge Base

## 1. Vision & Core Concept

### The Problem
In the era of AI-powered vibe coding, developers generate hundreds of lines of code across multiple files in minutes. The speed is revolutionary, but a critical problem emerges: **loss of architectural context**. When AI creates code, developers often lose track of the "blast radius" — understanding what connects to what, what a change in one file breaks in another, and how the overall system architecture looks. The code works, but the mental map is gone.

### The Solution: Context-Kit
**Context-Kit** is an open-source CLI tool and visualization ecosystem that brings **Observation** back to AI-generated codebases. It implements the **C4 Model** (by Simon Brown) as an **"Architecture as Comments"** system — a unique approach invented by [abdoar.com](https://abdoar.com) where architectural metadata lives directly inside your source code as structured comments, rather than in external diagram files that cause merge conflicts and drift out of sync.

The core philosophy: **Your architecture documentation should live where your code lives, breathe when your code changes, and be readable by both humans and machines.**

---

## 2. The C4 Model Foundation

Context-Kit is built on the **C4 Model** (Context, Containers, Components, Code), a hierarchical approach to software architecture diagramming created by Simon Brown.

### The Four Levels (Zoom Levels)

| Level | Name | Description | Audience | Example Elements |
|---|---|---|---|---|
| **L1** | **System Context** | The helicopter view. Shows the system as a black box, surrounded by users and external systems. | Non-technical stakeholders, business analysts | Users, external APIs, main application |
| **L2** | **Container** | Zooms into the system. Shows the high-level applications and data stores that make up the software system. | Technical stakeholders, architects | Frontend app, Backend API, Database, Message Queue |
| **L3** | **Component** | Zooms into a single container. Shows the major structural building blocks and their interactions. | Developers, team leads | Controllers, Services, Repositories, Modules |
| **L4** | **Code** | Zooms into a single component. Shows the actual classes, interfaces, functions, and their relationships. | Developers working on specific tasks | Classes, Functions, Interfaces, ORM models |

### Why C4 Model?
- **Hierarchical**: Like Google Maps — you can zoom in and out without losing context.
- **Notation Independent**: Can be drawn with UML, boxes-and-lines, or any visual style.
- **Tooling Independent**: The model exists independently of the diagramming tool.
- **Developer Friendly**: Created by a developer, for developers. Not academic or heavy.
- **Already Proven**: Used by thousands of teams worldwide, supported by Structurizr.

### Context-Kit's Unique Extension to C4

While the C4 Model provides static architectural layers, Context-Kit adds **dynamic behavioral dimensions** that are critical for understanding AI-generated code:

| Extension | Description | Purpose |
|---|---|---|
| **Person** | A human actor who interacts with the system (extends C4 Person) | Identifies who triggers what |
| **Persona** | A role-based subset of a Person (e.g., "Admin User" vs "Guest User") | Groups behavioral patterns |
| **Scenario** | A specific user journey or workflow (e.g., "User Checkout Flow") | Traces which code paths are triggered |
| **Tags** | Labels for filtering and categorization (e.g., `[core]`, `[external]`, `[payment]`) | Enables filtered views and search |
| **Categories** | Logical groupings across the architecture (e.g., `Security`, `Infrastructure`) | Cross-cutting concerns |

These extensions allow developers to answer questions like: *"If I am an Admin User (Persona) performing a Refund (Scenario), which Containers, Components, and Code elements are involved?"*

---

## 3. Architecture as Comments (The Invention)

### The Concept
Instead of maintaining separate `.puml`, `.dsl`, or `.drawio` files that:
- Drift out of sync with code
- Cause merge conflicts in Git
- Require developers to context-switch
- Are invisible to AI coding assistants

**Architecture as Comments** embeds architectural metadata directly inside source code files as structured, language-agnostic comment blocks. The architecture is **literally part of the code**.

### Why This Matters for Vibe Coding
When you use Cursor, KiloCode, AntiGravity, or VSCode Copilot:
1. The AI sees the comments in its context window
2. The AI understands the architectural intent
3. The AI generates code that **fits** the existing architecture
4. The AI can suggest updates to the architecture comments when code changes

This creates a **feedback loop**: Code generates Comments → Comments guide AI → AI generates better Code.

---

## 4. The Comment Format (Strict Syntax)

To ensure bulletproof parsing across languages (TypeScript, Python, Go, Rust, Java, etc.), Context-Kit uses strict block delimiters and YAML-style key-value pairs inside.

### Language-Agnostic Delimiters

| Language | Start Tag | End Tag |
|---|---|---|
| JavaScript / TypeScript / C / Java / Go | `// @context-kit-start` | `// @context-kit-end` |
| Python / Ruby / Shell / YAML | `# @context-kit-start` | `# @context-kit-end` |
| HTML / XML / Markdown | `<!-- @context-kit-start -->` | `<!-- @context-kit-end -->` |
| CSS / SQL | `/* @context-kit-start */` | `/* @context-kit-end */` |
| JSON (not natively supported) | Use adjacent `.context-kit.json` file |  |

### Block Schema (YAML Inside Comments)

Every block is a YAML document with the following fields:

```yaml
# Required Fields
layer: System | Container | Component | Code   # C4 abstraction level
id: unique_snake_case_id                       # Globally unique identifier
name: Human Readable Name                       # Display label

# Optional Fields (used where appropriate)
parent: parent_id                               # Hierarchical parent (for L2-L4)
description: Short sentence describing purpose  # Human-readable explanation
tech: Technology Stack                          # e.g., "React", "Node.js", "PostgreSQL"
tags: [tag1, tag2]                              # Array of string tags for filtering

# Relationship Fields (connects this element to others)
connects:
  - target: target_id                           # ID of the connected element
    relation: describes relationship               # e.g., "Reads from", "Sends events to"
    scenario: scenario_id                        # Optional: only active in this scenario
    persona: persona_id                          # Optional: only active for this persona

# Scenario-specific activation (unique to Context-Kit)
scenarios:
  - id: checkout_flow
    active: true                                  # Is this element involved?
    description: "Handles payment processing"
    triggers: [event1, event2]                    # Events triggered by this element

# Persona-specific activation (unique to Context-Kit)
personas:
  - id: admin_user
    active: true
    permissions: [read, write, delete]
```

### Complete Example: Layer-by-Layer

#### L1: System Context (Person + System)
Usually placed in a top-level entry file like `src/main.ts` or `app.py`.

```typescript
// @context-kit-start
// layer: Person
// id: platform_user
// name: Platform User
// description: A human who interacts with the application to manage their profile and perform actions.
// tech: N/A
// tags: [human, end-user]
// connects:
//   - target: core_platform
//     relation: Interacts with via web and mobile interfaces
// personas:
//   - id: guest_user
//     active: true
//   - id: admin_user
//     active: true
// @context-kit-end

// @context-kit-start
// layer: System
// id: core_platform
// name: Core SaaS Platform
// description: The complete software ecosystem delivering business value to users.
// tech: N/A
// tags: [internal, platform]
// connects:
//   - target: stripe_payment_system
//     relation: Processes payments via
//   - target: sendgrid_email_system
//     relation: Sends transactional emails via
// scenarios:
//   - id: user_registration
//     active: true
//   - id: checkout_flow
//     active: true
// @context-kit-end
```

#### L2: Container Diagram (Apps + Databases)
Placed in files that represent the container boundary (e.g., `src/api/server.ts`, `src/db/schema.ts`).

```typescript
// @context-kit-start
// layer: Container
// id: backend_api
// parent: core_platform
// name: Backend API Service
// description: Core business logic, authentication, and REST/GraphQL endpoints.
// tech: Node.js, Express, Apollo GraphQL
// tags: [backend, api, microservice]
// connects:
//   - target: primary_database
//     relation: Reads and writes persistent data to
//   - target: redis_cache
//     relation: Caches session and rate-limit data in
// scenarios:
//   - id: user_registration
//     active: true
//     triggers: [user.registered, email.verification-sent]
//   - id: checkout_flow
//     active: true
//     triggers: [payment.processed]
// @context-kit-end

// @context-kit-start
// layer: Container
// id: primary_database
// parent: core_platform
// name: Primary PostgreSQL Database
// description: Stores user profiles, orders, transactions, and audit logs.
// tech: PostgreSQL 15
// tags: [database, storage, persistence]
// @context-kit-end

// @context-kit-start
// layer: Container
// id: redis_cache
// parent: core_platform
// name: Redis Cache Layer
// description: High-speed caching for sessions, rate limiting, and hot data.
// tech: Redis 7
// tags: [cache, infrastructure]
// @context-kit-end
```

#### L3: Component Diagram (Controllers, Services, Modules)
Placed directly above the code element it describes.

```typescript
// @context-kit-start
// layer: Component
// id: auth_controller
// parent: backend_api
// name: Authentication Controller
// description: Handles login, logout, JWT token generation, and password reset flows.
// tech: Node.js, Passport.js, JWT
// tags: [security, auth, controller]
// connects:
//   - target: primary_database
//     relation: Verifies credentials against
//   - target: redis_cache
//     relation: Stores active sessions in
// personas:
//   - id: guest_user
//     active: true
//     permissions: [read]
//   - id: admin_user
//     active: true
//     permissions: [read, write]
// @context-kit-end
export class AuthController {
  async login(req, res) { ... }
  async logout(req, res) { ... }
}

// @context-kit-start
// layer: Component
// id: payment_service
// parent: backend_api
// name: Payment Processing Service
// description: Orchestrates payment intents, charge captures, and webhook handling.
// tech: Node.js, Stripe SDK
// tags: [payment, core, service]
// connects:
//   - target: stripe_payment_system
//     relation: Creates payment intents via
//   - target: primary_database
//     relation: Records transaction status to
// scenarios:
//   - id: checkout_flow
//     active: true
//     triggers: [payment.succeeded, payment.failed]
// @context-kit-end
export class PaymentService {
  async processPayment(orderId) { ... }
}
```

#### L4: Code Diagram (Classes, Functions, Interfaces)
Placed above individual classes, functions, or interfaces.

```typescript
// @context-kit-start
// layer: Code
// id: jwt_token_generator
// parent: auth_controller
// name: JWT Token Generator
// description: Generates signed JWT access and refresh tokens with configurable expiry.
// tech: Node.js, jsonwebtoken library
// tags: [security, utility]
// @context-kit-end
export function generateJWT(payload: UserPayload): TokenPair { ... }
```

---

## 5. The Configuration File (`context-kit.yml`)

When you run `context-kit init`, a root-level configuration file is created. This file holds the **global, project-level metadata** that doesn't belong inside individual code files.

### Structure of `context-kit.yml`

```yaml
# Context-Kit Configuration File
version: "1.0"
project:
  id: my_project
  name: "My SaaS Platform"
  description: "A brief description of the project for diagram headers."

# Global Tags Registry (for autocomplete and validation)
tags:
  - id: core
    name: "Core Logic"
    color: "#FF5733"
    description: "Critical business logic"
  - id: external
    name: "External Systems"
    color: "#33FF57"
    description: "Third-party integrations"
  - id: infrastructure
    name: "Infrastructure"
    color: "#3357FF"
    description: "DevOps and infrastructure"

# Global Categories (cross-cutting concerns)
categories:
  - id: security
    name: "Security & Auth"
    description: "All security-related components"
  - id: performance
    name: "Performance"
    description: "Caching, optimization, and scaling"

# Persons (Actors)
persons:
  - id: platform_user
    name: "Platform User"
    description: "Any human interacting with the platform"
    tags: [human]

# Personas (Roles within a Person)
personas:
  - id: guest_user
    person: platform_user
    name: "Guest User"
    description: "Unauthenticated visitor browsing public pages"
    permissions: [read]
  - id: registered_user
    person: platform_user
    name: "Registered User"
    description: "Authenticated user with an active account"
    permissions: [read, write]
  - id: admin_user
    person: platform_user
    name: "Administrator"
    description: "Power user with elevated privileges"
    permissions: [read, write, delete, admin]

# Scenarios (User Journeys / Workflows)
scenarios:
  - id: user_registration
    name: "User Registration"
    description: "A new user signs up and verifies their email"
    trigger: "platform_user"
    steps:
      - type: text
        content: "User opens the registration page"
      - type: container
        id: frontend_app
        content: "Fills registration form in the web app"
      - type: component
        id: auth_controller
        content: "Form submission hits the Auth Controller"
      - type: code
        id: validate_email
        content: "Email format is validated"
      - type: container
        id: backend_api
        content: "API processes the request and creates the user record"
      - type: component
        id: email_service
        content: "Verification email is dispatched"
      - type: text
        content: "User clicks the verification link in their inbox"
      - type: container
        id: backend_api
        content: "Account is activated in the database"
  - id: checkout_flow
    name: "Checkout & Payment"
    description: "User adds items to cart and completes purchase"
    trigger: "registered_user"
    steps:
      - type: text
        content: "User adds items to the shopping cart"
      - type: container
        id: frontend_app
        content: "Navigates to checkout and enters shipping details"
      - type: component
        id: payment_service
        content: "Enters payment information"
      - type: container
        id: backend_api
        content: "Payment is processed via the API"
      - type: system
        id: stripe_payment_system
        content: "Stripe charges the customer's card"
      - type: component
        id: email_service
        content: "Order confirmation email is sent"

# Export Settings
export:
  output_dir: "./context-kit-output"
```

### Why Separate Configuration from Code?

| What lives in `context-kit.yml` | What lives in Code Comments |
|---|---|
| Global metadata (persons, personas, scenarios, tags) | Individual element metadata (id, parent, tech, connects) |
| Project-level settings | Element-specific relationships |
| Color themes and visual preferences | Scenario-specific activation (`active: true/false`) |
| Step definitions and scenario flows | Dynamic behavioral links (triggers, permissions) |

This separation ensures that:
- The configuration file is small, human-editable, and rarely changes
- The code comments are generated and updated by AI as code evolves
- The system scales to millions of lines of code without a monolithic config file

---

## 6. The CLI (`context-kit` NPM Package)

### Installation

```bash
# Global installation (recommended)
npm install -g context-kit

# Or use via npx (no install)
npx context-kit <command>
```

### CLI Commands Reference

| Command | Description | Output |
|---|---|---|
| `context-kit init` | Initializes a new project. Creates `context-kit.yml`, sets up directory structure, and installs IDE integration. | `context-kit.yml`, `.cursorrules` (if requested) |
| `context-kit init --integration <name>` | Initializes with specific IDE integration. Supported: `cursor`, `kilocode`, `vscode`, `antigravity`, `jetbrains`, `neovim`. | IDE-specific config files |
| `context-kit init --all` | Initializes with all available integrations. | All config files |
| `context-kit sync` | Scans the entire codebase, parses all `@context-kit` comment blocks, validates relationships, and updates the internal model. | Updated `.context-kit-cache.json` |
| `context-kit generate` | Generates the unified output file containing the complete Abstract Syntax Tree (AST) of the architecture. | `context-kit-output.json` or `context-kit-output.yml` |
| `context-kit verify` | Lints the codebase. Checks for orphaned elements, missing parents, broken connections, and elements missing architectural comments. | Terminal report with warnings/errors |
| `context-kit verify --fix` | Attempts to auto-fix common issues (missing IDs, auto-generate missing tags). | Fixed code comments |
| `context-kit watch` | Runs `sync` continuously on file changes. Useful during active development. | Live-updating architecture model |
| `context-kit diagram` | Generates a Mermaid diagram and prints it to the terminal or opens it in a browser. | Mermaid diagram string or HTML file |
| `context-kit export --format <type>` | Exports to various formats: `json`, `yaml`, `structurizr`, `plantuml`, `mermaid`. | File in specified format |
| `context-kit scenario <id>` | Filters the architecture to show only elements active in the specified scenario. | Filtered JSON/YAML output |
| `context-kit persona <id>` | Filters the architecture to show only elements accessible to the specified persona. | Filtered JSON/YAML output |
| `context-kit serve` | Starts a local web server with an interactive diagram viewer. | URL: `http://localhost:3000` |
| `context-kit version` | Shows current version and checks for updates. | Version string |
| `context-kit help [command]` | Shows detailed help for any command. | Help text |

### Example CLI Usage Flow

```bash
# 1. Initialize the project
$ context-kit init --integration cursor
✓ Created context-kit.yml
✓ Updated .cursorrules with Context-Kit slash commands
✓ Created .vscode/context-kit-snippets.json

# 2. AI now generates code with architecture comments
# (Developer writes features with AI assistance)

# 3. Sync the architecture
$ context-kit sync
✓ Scanned 142 files
✓ Found 38 architectural blocks
✓ Validated 89 relationships
✓ No errors found

# 4. Generate the unified output
$ context-kit generate --format yaml
✓ Generated context-kit-output.yml (12.4 KB)

# 5. View a specific scenario
$ context-kit scenario checkout_flow
✓ Filtering for scenario: checkout_flow
✓ Active elements: 7 containers, 14 components, 23 code elements

# 6. Serve the interactive viewer
$ context-kit serve
✓ Interactive viewer running at http://localhost:3000
```

---

## 7. IDE & AI Integration

### The Philosophy
Context-Kit does not replace your IDE or AI tool. It **integrates** with them. By injecting rules and slash commands into the AI's system prompt, the AI knows how to read, write, and maintain architectural comments automatically.

### Supported Integrations

| IDE / AI Tool | Integration Method | Config File Modified |
|---|---|---|
| **Cursor** | Appends to `.cursorrules` | `.cursorrules` |
| **KiloCode** | Appends to `.kilo/rules/*.md` | `.kilo/rules/context-kit.md` |
| **VSCode + Copilot** | Adds to `.vscode/settings.json` snippets | `.vscode/context-kit-snippets.json` |
| **AntiGravity** | Adds to `.antigravity/rules.md` | `.antigravity/rules.md` |
| **JetBrains (IntelliJ, WebStorm, PyCharm)** | Adds to `.idea/context-kit.xml` | `.idea/context-kit.xml` |
| **Neovim** | Adds to `.nvim/lua/context-kit.lua` | `.nvim/lua/context-kit.lua` |

### What Gets Injected?

When you run `context-kit init --integration cursor`, the tool appends a block to `.cursorrules` containing:

1. **Syntax Rules**: How to write `@context-kit-start` blocks for different languages
2. **Layer Definitions**: What each C4 layer means and when to use it
3. **Idempotency Rules**: How to check if an element already exists before creating duplicates
4. **Relationship Rules**: When to add `connects`, `parent`, `scenarios`, and `personas`
5. **Validation Rules**: Required vs optional fields for each layer
6. **Update Rules**: When modifying code, check if the architecture comment needs updating

### AI Slash Commands

Once integrated, developers can type these commands in any AI chat panel:

| Slash Command | Description | AI Action |
|---|---|---|
| `/context-kit-init` | Tells the AI to initialize Context-Kit in the project. | Runs `context-kit init` via terminal |
| `/context-kit-sync` | Tells the AI to scan the codebase and sync the architecture. | Runs `context-kit sync` and reports results |
| `/context-kit-verify` | Tells the AI to check its own work for missing architecture comments. | Runs `context-kit verify` and suggests fixes |
| `/context-kit-diagram` | Tells the AI to generate a Mermaid diagram of the current architecture. | Reads `context-kit-output.yml` and generates diagram |
| `/context-kit-new-person <id>` | Creates a new Person in the architecture. | Updates `context-kit.yml` |
| `/context-kit-new-persona <id>` | Creates a new Persona under an existing Person. | Updates `context-kit.yml` |
| `/context-kit-new-scenario <id>` | Creates a new Scenario and marks active elements. | Updates `context-kit.yml` and relevant code comments |
| `/context-kit-tag <id>` | Adds a tag to an existing architectural element. | Updates code comments |
| `/context-kit-connect <from> <to>` | Creates a relationship between two elements. | Updates `connects` arrays in code comments |
| `/context-kit-trace <scenario>` | Traces a scenario through the codebase to find involved files. | Lists all files with `active: true` for that scenario |
| `/context-kit-help` | Shows all available Context-Kit commands. | Lists commands with descriptions |

### Example AI Interaction

**Developer**: `/context-kit-new-scenario checkout_flow`

**AI (KiloCode / Cursor)**:
> I'll create a new scenario `checkout_flow` in `context-kit.yml`. Since this is a new scenario, I need you to tell me which components are involved, or I can scan the codebase for payment-related components. Would you like me to auto-detect based on tags like `[payment]` and `[order]`?

**Developer**: `Auto-detect`

**AI**:
> Done. I found 14 components tagged with `[payment]` or `[order]`. I've marked them as `active: true` for the `checkout_flow` scenario. I've also traced the connections and marked the upstream containers (`backend_api`, `frontend_app`) and downstream systems (`stripe_payment_system`) as active. Run `/context-kit-sync` to validate.

---

## 8. The Abstract Syntax Tree (AST) Output

### What `context-kit generate` Produces

The `generate` command produces a single, unified file (JSON or YAML) that is the **source of truth** for all visualizations. This file is an Abstract Syntax Tree representing the entire architecture.

### JSON Output Structure

```json
{
  "version": "1.0",
  "generated_at": "2026-06-08T21:49:26Z",
  "project": {
    "id": "my_project",
    "name": "My SaaS Platform",
    "description": "..."
  },
  "metadata": {
    "total_files_scanned": 142,
    "total_blocks_found": 38,
    "total_relationships": 89,
    "layers": {
      "Person": 1,
      "System": 2,
      "Container": 4,
      "Component": 14,
      "Code": 23
    }
  },
  "persons": [
    {
      "id": "platform_user",
      "name": "Platform User",
      "personas": [
        {
          "id": "guest_user",
          "name": "Guest User",
          "permissions": ["read"]
        },
        {
          "id": "admin_user",
          "name": "Administrator",
          "permissions": ["read", "write", "delete"]
        }
      ]
    }
  ],
  "scenarios": [
    {
      "id": "checkout_flow",
      "name": "Checkout & Payment",
      "steps": [
        {
          "type": "text",
          "content": "User opens the registration page"
        },
        {
          "type": "container",
          "id": "frontend_app",
          "content": "Fills registration form in the web app"
        },
        {
          "type": "component",
          "id": "auth_controller",
          "content": "Form submission hits the Auth Controller"
        }
      ],
      "active_elements": [
        "frontend_app",
        "backend_api",
        "payment_service",
        "stripe_payment_system"
      ]
    }
  ],
  "elements": [
    {
      "layer": "System",
      "id": "core_platform",
      "name": "Core SaaS Platform",
      "description": "...",
      "tags": ["internal", "platform"],
      "file_path": "src/main.ts",
      "line_number": 12,
      "connects": [
        {
          "target": "stripe_payment_system",
          "relation": "Processes payments via"
        }
      ]
    },
    {
      "layer": "Container",
      "id": "backend_api",
      "parent": "core_platform",
      "name": "Backend API Service",
      "description": "...",
      "tech": "Node.js, Express",
      "tags": ["backend", "api"],
      "file_path": "src/api/server.ts",
      "line_number": 5,
      "connects": [
        {
          "target": "primary_database",
          "relation": "Reads and writes data to"
        }
      ],
      "scenarios": {
        "checkout_flow": {
          "active": true,
          "triggers": ["payment.processed"]
        }
      }
    }
  ],
  "relationships": [
    {
      "source": "backend_api",
      "target": "primary_database",
      "relation": "Reads and writes data to",
      "type": "directed"
    }
  ],
  "tags_registry": {
    "core": { "color": "#FF5733", "count": 12 },
    "external": { "color": "#33FF57", "count": 5 }
  }
}
```

### Why an AST?

- **Language Agnostic**: The AST is independent of source code language.
- **Queryable**: Can be filtered by scenario, persona, tag, or layer.
- **Versionable**: A single file is easier to diff in Git than scattered comments.
- **Portable**: Can be uploaded to any viewer (web, VSCode extension, JetBrains plugin).
- **Validatable**: Structural validation ensures no broken links or orphaned elements.

---

## 9. Visualization & End-User Results

### The Problem with Traditional Diagrams

Static diagrams (PNG, PDF, even PlantUML) are:
- **Read-only**: You cannot zoom into a box and see what code is inside it.
- **Disconnected**: The diagram does not link to the actual code files.
- **Stale**: The moment code changes, the diagram is outdated.

### Context-Kit Visualization Ecosystem

The `context-kit-output.yml` file is consumed by multiple viewers to produce interactive, modern UI/UX experiences.

#### 1. Next.js Web Viewer
A deployable React/Next.js application that renders the architecture as an interactive web app.

**Features**:
- **Zoom Navigation**: Click any System → zoom into Containers → click any Container → zoom into Components → click any Component → zoom into Code.
- **Scenario Filter**: Select a scenario from a dropdown (e.g., "Checkout Flow") and the diagram highlights only active elements, fading out the rest.
- **Persona Filter**: Select a persona (e.g., "Admin User") and the diagram shows only elements that `active: true` for that persona.
- **Tag Filters**: Toggle tags on/off to filter the view.
- **Code Linking**: Click any element (even a single function at the Code layer) and it opens the source file in GitHub, GitLab, or your local editor via `vscode://` protocol links.
- **Search**: Type "payment" and all matching elements are highlighted.
- **Diff Mode**: Upload two versions of `context-kit-output.yml` and the diagram highlights what changed (new elements, removed connections).
- **Export**: Export the current view as PNG, SVG, or Mermaid code.

#### 2. VSCode Extension
Installed via the VSCode marketplace.

**Features**:
- **Sidebar Tree View**: A tree in the Explorer sidebar showing the full architecture hierarchy.
- **Inline Decorations**: When you open a file, VSCode shows colored badges in the gutter indicating which C4 layer each block belongs to.
- **Hover Tooltips**: Hover over a comment block to see its relationships rendered as a mini diagram.
- **Command Palette**: `Ctrl+Shift+P` → "Context-Kit: Show Diagram" to open an interactive webview panel.
- **Scenario Highlighting**: Select a scenario in the sidebar and all files involved in that scenario are highlighted in the file explorer.

#### 3. JetBrains Plugin
Compatible with IntelliJ IDEA, WebStorm, PyCharm, etc.

**Features**:
- **Tool Window**: A dedicated "Context-Kit" tool window showing the architecture map.
- **Code Navigation**: Double-click any element in the tool window to jump to its source code.
- **Refactoring Support**: When you rename a class or move a file, the plugin suggests updating the corresponding `id` or `parent` in the architecture comment.
- **Inspections**: Warnings in the editor when an architecture block has a broken `parent` or `target` reference.

#### 4. Terminal Viewer
For quick checks without a browser:

```bash
$ context-kit diagram --layer Container
```
Renders an ASCII diagram in the terminal:

```
┌─────────────────────────────────────────┐
│           Core SaaS Platform            │
│  ┌──────────┐      ┌──────────────┐   │
│  │ Frontend │─────▶│  Backend API  │   │
│  │  (React) │      │ (Node.js)    │   │
│  └──────────┘      └──────┬───────┘   │
│                           │           │
│                      ┌────┴────┐       │
│                      │ Primary │       │
│                      │  DB     │       │
│                      │(Postgre)│      │
│                      └─────────┘       │
└─────────────────────────────────────────┘
```

---

## 10. The Scenario Traceability Superpower

### What Makes Context-Kit Unique

Traditional C4 tools (like Structurizr) excel at static architecture. Context-Kit adds **dynamic behavioral traceability**.

### Scenario Tracing Example

Consider the scenario: **"Admin User processes a refund"**

1. **Person**: `platform_user`
2. **Persona**: `admin_user` (has `permissions: [read, write, delete, admin]`)
3. **Scenario**: `refund_processing`
4. **Trace Path**:
   - Person → `frontend_app` (Container, `personas: admin_user: active`)
   - `frontend_app` → `backend_api` (Container, `scenarios: refund_processing: active`)
   - `backend_api` → `payment_service` (Component, `scenarios: refund_processing: active`)
   - `payment_service` → `stripe_payment_system` (External System, `scenarios: refund_processing: active`)
   - `payment_service` → `audit_log` (Component, `triggers: [refund.completed]`)

### Visual Result
When the user selects `refund_processing` in the viewer:
- All elements involved in the scenario are **highlighted in full color**.
- All elements NOT involved are **faded to 20% opacity**.
- A sidebar shows the **step-by-step flow** as a navigable timeline. Each step is either a text milestone or a clickable node that links directly to its corresponding C4 element (Container, Component, or Code) in the architecture diagram.
- A **coverage meter** shows: "This scenario touches 7 files, 12 components, and 23 functions."

### Impact on Development
- **Onboarding**: New developers can select a scenario and see exactly which files to read.
- **Testing**: QA can see which code paths a scenario touches and ensure test coverage.
- **Refactoring**: Before changing a component, see which scenarios it affects.
- **Incident Response**: When a bug is reported for a scenario, instantly see the blast radius.

---

## 11. Workflow: From Zero to Visualized Architecture

### Step-by-Step for a New Project

```bash
# Step 1: Install Context-Kit
npm install -g context-kit

# Step 2: Initialize with your IDE
cd my-new-project
context-kit init --integration cursor

# Step 3: Define your actors and scenarios (manually or with AI)
# Edit context-kit.yml to add persons, personas, and scenarios

# Step 4: Start vibe coding with AI
# The AI now knows the architecture rules and writes comments as it generates code
# Example: "Create a payment controller"
# AI generates the code AND the @context-kit-start block above it

# Step 5: Sync and validate
context-kit sync
context-kit verify

# Step 6: Generate the architecture file
context-kit generate --format json

# Step 7: Visualize
context-kit serve
# Open http://localhost:3000 in your browser
# Zoom in, filter by scenario, click to see code
```

### Step-by-Step for an Existing Project

```bash
# Step 1: Initialize
context-kit init --integration vscode

# Step 2: Auto-scan existing code (AI-assisted)
context-kit sync --auto-annotate
# The AI analyzes existing files and suggests @context-kit blocks for major classes/functions
# You review and approve each suggestion

# Step 3: Manually define top-level systems in your entry file
# Add System and Container blocks to src/main.ts or app.py

# Step 4: Sync and verify
context-kit sync
context-kit verify

# Step 5: Generate and visualize
context-kit generate
context-kit serve
```

---

## 12. Format Summary & Quick Reference

### Comment Block Template (TypeScript/JavaScript)

```typescript
// @context-kit-start
// layer: [System|Container|Component|Code]
// id: unique_snake_case_id
// parent: parent_id           # Required for L2, L3, L4
// name: Human Readable Name
// description: Short sentence
// tech: Technology Name
// tags: [tag1, tag2]
// connects:
//   - target: target_id
//     relation: Relationship description
// scenarios:
//   - id: scenario_id
//     active: true|false
//     triggers: [event_name]
// personas:
//   - id: persona_id
//     active: true|false
//     permissions: [read, write]
// @context-kit-end
```

### Comment Block Template (Python)

```python
# @context-kit-start
# layer: Component
# id: auth_service
# parent: backend_api
# name: Authentication Service
# description: Validates credentials and manages sessions
# tech: Python, FastAPI, JWT
# tags: [security, auth]
# connects:
#   - target: primary_database
#     relation: Reads user credentials from
# @context-kit-end
```

### Minimal Block (Only Required Fields)

```typescript
// @context-kit-start
// layer: Code
// id: hash_password
// name: Password Hasher
// @context-kit-end
```

### Configuration File Template (`context-kit.yml`)

```yaml
version: "1.0"
project:
  id: my_project
  name: "My Project"
  description: "..."

persons: []
personas: []
scenarios: []
tags: []
categories: []

export:
  output_dir: "./context-kit-output"
```

---

## 13. Expected End-User Results

### For Individual Developers (Vibe Coders)
- **Never lose context**: Even after 100 AI-generated files, you can zoom out and see the whole system.
- **AI-aware architecture**: The AI knows your architecture and generates code that fits it.
- **One command to see everything**: `context-kit serve` opens a map of your entire codebase.
- **Scenario debugging**: "Why does checkout fail?" → Select the scenario → see the exact code path.

### For Teams
- **Shared understanding**: Junior and senior developers see the same architecture map.
- **Code reviews**: Reviewers can see the architectural impact of a PR before reading code.
- **Onboarding**: New hires understand the system in hours, not weeks.
- **Documentation that doesn't rot**: The architecture updates itself as code changes.

### For Organizations
- **Compliance**: Generate architecture diagrams for audits automatically.
- **Scale**: Works for monoliths and microservices. Each service has its own `context-kit.yml` and the parent repo aggregates them.
- **Multi-repo support**: `context-kit sync --monorepo` scans all packages in a monorepo and links them.
- **Stakeholder communication**: Show non-technical managers the System Context diagram; show developers the Component diagram.

### For AI Tool Builders (Cursor, KiloCode, etc.)
- **Structured context**: The AI receives a structured, hierarchical map of the codebase rather than raw file listings.
- **Smarter generation**: When asked to "add a feature", the AI knows exactly where to inject new components and how to connect them.
- **Self-healing**: The AI can detect when a code change breaks an architectural relationship and suggest a fix.

---

## 14. Glossary

| Term | Definition |
|---|---|
| **C4 Model** | Hierarchical architecture model (Context, Containers, Components, Code) by Simon Brown |
| **Architecture as Comments** | Embedding architectural metadata directly in source code comments (invented by abdoar.com) |
| **Context-Kit** | The CLI tool, visualization ecosystem, and methodology described in this document |
| **Person** | A human actor who interacts with the system (C4 L1) |
| **Persona** | A role-based subset of a Person with specific permissions and behaviors |
| **Scenario** | A specific user journey or workflow that traces through the architecture |
| **Layer** | A C4 abstraction level (System, Container, Component, Code) |
| **Element** | Any architectural node (a Person, System, Container, Component, or Code block) |
| **Relationship** | A directed connection between two elements with a descriptive label |
| **Tag** | A label for filtering, coloring, and categorizing elements |
| **AST Output** | The unified JSON/YAML file generated by `context-kit generate` containing the complete architecture tree |
| **Vibe Coding** | AI-assisted rapid coding where developers describe features and AI generates code |

---

## 15. References & Inspirations

- **C4 Model**: [https://c4model.com](https://c4model.com) — The official C4 Model website by Simon Brown
- **Structurizr**: [https://structurizr.com](https://structurizr.com) — The reference implementation of the C4 Model as code
- **Architecture as Comments**: Invented by [abdoar.com](https://abdoar.com) as part of the Context-Kit project
- **C4 Model Book**: *"Software Architecture for Developers"* by Simon Brown (O'Reilly)
- **Vibe Coding**: Term coined by Andrej Karpathy to describe AI-assisted coding workflows

---

*Document Version: 1.0*
*Last Updated: 2026-06-08*
*Project: Context-Kit by abdoar.com*
