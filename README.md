<p align="center">
  <img src="assets/images/logo.png" alt="DBVibe logo" width="96" />
</p>
<h1 align="center"><a href="https://dbvibe.app">DBVibe</a></h1>

<p align="center">
  <strong>Database management tool for the AI era.</strong>
</p>

<p align="center">
  A unified desktop database client for SQL, analytical, NoSQL, cache, document, search, and cloud databases — with DBVibe Agent, MCP, and guided skills for safe AI-assisted database work.
</p>

<p align="center">
  <a href="https://dbvibe.app">https://dbvibe.app</a>
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="#editions">Editions</a> ·
  <a href="#features">Features</a> ·
  <a href="#dbvibe-agent-and-mcp">DBVibe Agent</a> ·
  <a href="#supported-databases">Supported Databases</a>
</p>

---

## What Is DBVibe?

DBVibe is a modern desktop database client for connecting to, exploring, querying, and managing databases from one polished interface.

DBVibe is developed from PromptQuery, so it keeps the same MCP-native foundation for AI-assisted database workflows while expanding the product direction around a broader desktop database client, DBVibe Agent, built-in skills, custom skills, and edition-based AI capacity.

With DBVibe, you can work directly in the desktop app, ask DBVibe Agent for help in AI Chat, or publish approved database context through a local MCP server for external AI tools such as Claude Desktop, Cursor, Codex, and other MCP-compatible agents. Permission prompts keep database access explicit before AI queries run.

DBVibe is designed for developers, database administrators, data analysts, sales and marketing teams, QA engineers, DevOps engineers, and teams that need a modern workflow for exploring, querying, analyzing, and managing databases.
<p align="center">
  <img src="assets/images/main-en.png" alt="DBVibe" width="900" />
</p>

## Why DBVibe?

Traditional database clients were built for humans writing queries by hand. DBVibe is built for a workflow where humans, databases, and AI agents work together safely.

DBVibe helps teams move faster without handing agents unrestricted database access:

- **One client for many databases**: Work with relational, analytical, document, key-value, cache, cloud, and search databases from one desktop app.
- **Local-first desktop workflow**: Use local database workflows without network access in Free, and in paid editions after license activation.
- **DBVibe Agent built in**: Ask the in-app agent to inspect approved schemas, draft SQL, explain results, optimize queries, audit data quality, and generate reports.
- **MCP-native by design**: Publish selected database connections as local MCP servers for Claude Desktop, Cursor, Codex, and other compatible tools.
- **Skills for repeatable expert workflows**: Use built-in skills or create custom skills for reusable database-specific instructions.
- **Safe by default**: Review connection, SQL, and operation details before AI or external agent workflows query your database.
- **Unified database management**: Browse schemas, run SQL, inspect tables, edit rows, import/export CSVs, visualize relationships, and batch-commit changes.
- **Cross-platform desktop app**: Use DBVibe on macOS, Windows, and Linux.

## Demo Video

A DBVibe demo video can be added here after publishing the GitHub repository.

For a GitHub-hosted inline video:

1. Open a new GitHub Issue, Pull Request, Discussion, or Release draft in this repository.
2. Drag your `.mp4`, `.mov`, or `.webm` demo video into the editor.
3. Wait for GitHub to generate a `github.com/user-attachments/assets/...` URL.
4. Paste the generated URL into this section.
5. Use H.264 MP4 for the best browser compatibility.

## Features

### Unified Database Interface

Use one consistent interface across databases for saved connections, schema browsing, table inspection, query tabs, saved SQL files, result viewing, and database operations.

### DBVibe Agent In AI Chat

Open AI Chat and use DBVibe Agent for in-app database help. The agent can inspect approved database context, draft SQL, run approved read queries, explain results, and guide analysis workflows.

### External Agent Mode With MCP

Start the local MCP server, choose which saved connections an external tool may access, and connect MCP-compatible tools such as Claude Desktop, Cursor, Codex, and other agent workflows.

### Permission Prompts Before Queries

Before AI workflows query a database, DBVibe shows permission prompts so you can review the connection, SQL, and operation. Approve only what you understand.

### Built-In Skills

DBVibe includes guided agent skills for common database workflows, including SQL generation, SQL explanation, SQL optimization, dashboard/report building, database health checks, index advice, spreadsheet import help, and SQL dialect conversion.

### Custom Skills

Create custom skills for reusable database workflows. Skills can be scoped broadly or tied to a specific connection, database, and schema so DBVibe Agent can follow your team’s repeatable process.

### AI Capacity For Agents

Use monthly DBVibe Agent AI credits in the desktop app. Paid editions include higher monthly AI capacity, and extra AI credit packs can be activated when needed.

### Local MCP Server

Publish approved database context through a local MCP server. Ultimate and Team editions can expose DBVibe skills to external MCP agents through tools such as `list_skills`, `get_skill`, and `suggest_skill`.

### ER Diagram

Understand database structure with interactive ER diagrams rendered from live schema metadata.

### CSV Import And Export

Import CSV files into database tables and export query results quickly without manual formatting work.

### Batch Commit

Make row-level inserts, updates, and deletes, review the full diff, and commit changes in one atomic operation.

### Connection Options

Use direct connections, SSL, SSH tunnels, jump hosts, and proxy settings where supported by the database adapter.

## DBVibe Agent And MCP

DBVibe supports two AI workflows:

- **DBVibe Agent**: Built into AI Chat for guided in-app database help.
- **External Agent Mode**: Uses a local MCP server so external tools can work with selected DBVibe connections.

A typical safe DBVibe Agent workflow can:

1. List available database connections.
2. Pick the active or most relevant connection.
3. List tables, collections, indexes, or schemas depending on the database type.
4. Inspect metadata for important tables or collections.
5. Suggest safe read-only exploration queries.
6. Run approved queries after permission prompts.
7. Summarize findings in plain English.

DBVibe keeps humans in the loop by requiring explicit approval boundaries for AI-assisted database access, especially for write, delete, schema, or high-risk actions.

## Skills

Skills are reusable expert workflows that guide DBVibe Agent through multi-step database tasks. They are useful when a task needs domain-specific checks, a consistent output format, or repeatable decision-making.

Built-in and planned skill areas include:

- **SQL Generator**: Convert natural language into safe, dialect-aware SQL using the selected database context.
- **SQL Explainer**: Explain SQL queries in plain English for review, onboarding, and debugging.
- **SQL Optimizer**: Review query shape, indexes, joins, filters, and database-specific performance opportunities.
- **Dashboard And Report Builder**: Create polished reports with charts, KPIs, tables, explanations, and exportable artifacts.
- **Schema Documentation Writer**: Generate human-readable database, schema, table, column, and relationship documentation.
- **Data Quality Auditor**: Find nulls, duplicates, invalid values, suspicious outliers, inconsistent formats, and referential issues.
- **Database Health Check**: Inspect database metadata and summarize operational or design concerns.
- **Index Advisor**: Recommend indexes and explain tradeoffs using schema and query patterns.
- **Spreadsheet Importer**: Help clean imported spreadsheets, infer types, and prepare table creation or import plans.
- **SQL Dialect Converter**: Convert SQL between PostgreSQL, MySQL, SQLite, SQL Server, Oracle, ClickHouse, DuckDB, and other dialects.

Custom skills let you encode your own team workflows, connection-specific rules, naming conventions, reporting style, and safety checklist.

## Editions

DBVibe has Free, Lite, Ultimate, and Team editions.

### Free

Start with local database work and limited AI agent usage.

- Free desktop edition.
- Local database workflows without network access.
- MCP server enabled.
- SQL databases only.
- Up to 1 SQL database connection.
- Up to 1 query file creation.
- Built-in DBVibe Agent skills for guided database help.
- 20 DBVibe Agent AI credits each month, network required for AI use.
- 20 external agent MCP calls each month for Claude, Codex, Cursor, and other agent workflows, network required for AI use.

### Lite

Local desktop database client for solo work.

- 1 seat / 1 computer activation.
- Local database workflows without network access after activation.
- Network required for license activation.
- Unlimited local database connections.
- MCP server enabled.
- Unlimited query tabs and saved SQL files.
- Support for all database types.
- Built-in DBVibe Agent skills for SQL optimization, reports, schema docs, and data quality checks.
- Custom skills for reusable connection-specific database workflows.
- 200 DBVibe Agent AI credits each month.
- Unlimited external agent MCP calls each month for Claude, Codex, Cursor, and other agent workflows.

### Ultimate

Everything in Lite plus higher AI limits and unlimited external agent workflows.

- 2 seats / 2 computer activations.
- Includes all Lite features.
- Local database workflows without network access after activation.
- Network required for license activation.
- Publish database connections as local MCP servers.
- Create custom skills and expose DBVibe skills to external MCP agents with `list_skills`, `get_skill`, and `suggest_skill`.
- Read-only by default with approval prompts for all queries.
- 500 DBVibe Agent AI credits each month.
- Unlimited external agent MCP calls each month for Claude, Codex, Cursor, and other agent workflows.

### Team

Ultimate features for teams, with one license that activates 20 computers.

- 20 seats / 20 computer activations per license.
- Includes all Ultimate features.
- Local database workflows without network access after activation.
- Network required for license activation.
- Publish database connections as local MCP servers.
- Create custom skills and expose DBVibe skills to external MCP agents with `list_skills`, `get_skill`, and `suggest_skill`.
- Read-only by default with approval prompts for all queries.
- 2000 DBVibe Agent AI credits each month.
- Unlimited external agent MCP calls each month for Claude, Codex, Cursor, and other agent workflows.

## Supported Databases

DBVibe supports SQL, analytical, NoSQL, cache, document, cloud, and search databases from one desktop interface.

### SQL And Analytical Databases

- PostgreSQL
- MySQL
- MariaDB
- SQLite
- DuckDB
- ClickHouse
- SQL Server
- Oracle
- IBM Db2
- Supabase PostgreSQL

### NoSQL, Cache, Cloud, And Search Databases

- MongoDB
- MongoDB Atlas
- Redis
- Memcached
- DynamoDB
- Firebase
- Elasticsearch

## Download

DBVibe is available for:

- macOS, including Apple Silicon and Intel
- Windows 10 / 11, 64-bit
- Linux, including AppImage and `.deb` builds

Use the links below to learn more or download DBVibe:

- [Website](https://dbvibe.app)
- [Download](https://dbvibe.app/#download)
- [Pricing](https://dbvibe.app/pricing)
- [Documentation](https://dbvibe.app/docs)

## Security Model

DBVibe is designed around explicit user control and local-first database workflows:

- Saved database connections are managed by the desktop app.
- Local database workflows can run without network access in Free, and in paid editions after activation.
- Paid licenses require network access for activation.
- AI features require network access.
- DBVibe Agent and external MCP workflows use permission prompts before database queries run.
- Users choose which connections external agents can access.
- Users can review generated SQL and operation details before approval.
- Sensitive data, secrets, connection strings, and production data should not be posted in public GitHub issues.

DBVibe helps users work with AI agents and databases without giving agents unrestricted production access.

## Public Roadmap

Planned areas of improvement include:

- More database integrations.
- Better DBVibe Agent workflows.
- More built-in DBVibe skills.
- Expanded custom skill management.
- Higher-quality report and dashboard generation.
- Better schema documentation and data quality workflows.
- More granular AI and MCP permission controls.
- Team collaboration features.
- Improved import/export workflows.
- Additional chart and visualization options.

Have an idea? Open a feature request in GitHub Issues.

## Issues And Feedback

Use this repository to report reproducible bugs, request features, and share database compatibility problems:

- [Bug report](../../issues/new?template=bug_report.md)
- [Feature request](../../issues/new?template=feature_request.md)
- [Database compatibility issue](../../issues/new?template=database_compatibility.md)

Before opening an issue, please search existing issues to avoid duplicates.

## Source Code

DBVibe is currently distributed as a desktop application. This public repository is used for product information, issue tracking, feature requests, and community feedback.

The application source code is not included in this repository.

## Useful Links

- Website: https://dbvibe.app
- Documentation: https://dbvibe.app/docs
- Download: https://dbvibe.app/#download
- Pricing: https://dbvibe.app/pricing
- Issues: ../../issues
- Releases: ../../releases
