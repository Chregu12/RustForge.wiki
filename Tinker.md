# Tinker - Interactive REPL

RustForge Tinker is a powerful interactive REPL (Read-Eval-Print Loop) inspired by Laravel's Tinker. It allows you to interact with your RustForge application directly from the command line, execute database queries, and explore your data.

## Features

- **Interactive Shell**: Full REPL with history and line editing
- **Database Queries**: Execute SQL and use the DB facade
- **Syntax Highlighting**: Colored output for SQL keywords and facades
- **Tab Completion**: Auto-complete commands, SQL keywords, and DB methods
- **Meta Commands**: Built-in commands for database exploration
- **Query Builder**: Parse Laravel-style `DB::table()` calls

## Quick Start

```bash
# Start Tinker with a database connection
forge tinker --database=sqlite://database.db

# Or use environment variable
export DATABASE_URL=postgres://user:pass@localhost/mydb
forge tinker
```

## Usage

### Starting Tinker

```bash
# With SQLite
forge tinker --database=sqlite://app.db

# With PostgreSQL
forge tinker --database=postgres://user:password@localhost/mydb

# With MySQL
forge tinker --database=mysql://user:password@localhost/mydb
```

### Meta Commands

Tinker supports several built-in meta commands (starting with `.`):

| Command | Aliases | Description |
|---------|---------|-------------|
| `.help` | `.h`, `.?` | Show available commands |
| `.exit` | `.quit`, `.q` | Exit Tinker |
| `.tables` | | List all database tables |
| `.schema <table>` | | Show table schema/structure |
| `.databases` | | List available databases |
| `.clear` | | Clear the screen |
| `.reconnect` | | Reconnect to database |
| `.env` | | Show environment info |
| `.history` | | Show history info |

### Example Session

```
╔═══════════════════════════════════════════╗
║     RustForge Tinker - Interactive REPL   ║
╚═══════════════════════════════════════════╝

Type .help for available commands
Type .exit or press Ctrl-D to exit

Connected to database.

Tinker> .tables

Tables:

  - users
  - posts
  - comments
  - migrations

Tinker> .schema users

Schema for users

  Column               Type            Nullable   Default
  ------------------------------------------------------------
  id                   integer         NO         -
  name                 text            NO         -
  email                text            NO         -
  password             text            NO         -
  created_at           timestamp       YES        CURRENT_TIMESTAMP
  updated_at           timestamp       YES        -

Tinker> SELECT * FROM users LIMIT 3

  3 row(s) returned.

Tinker> .exit
Goodbye!
```

## DB Facade Queries

Tinker understands Laravel-style DB facade syntax and converts it to SQL:

### Basic Queries

```
# Get all records
Tinker> DB::table("users").get()
→ SELECT * FROM users

# Get first record
Tinker> DB::table("users").first()
→ SELECT * FROM users LIMIT 1

# Count records
Tinker> DB::table("users").count()
→ SELECT COUNT(*) as count FROM users
```

### Where Clauses

```
# Simple where
Tinker> DB::table("users").where("id", 1).first()
→ SELECT * FROM users WHERE id = 1 LIMIT 1

# Where with value
Tinker> DB::table("users").where("active", true).get()
→ SELECT * FROM users WHERE active = true

# WhereIn clause
Tinker> DB::table("users").whereIn("role", ["admin", "mod"]).get()
→ SELECT * FROM users WHERE role IN ("admin", "mod")
```

### Ordering and Limiting

```
# Order by column
Tinker> DB::table("users").orderBy("name", "asc").get()
→ SELECT * FROM users ORDER BY name ASC

# Limit results
Tinker> DB::table("users").limit(10).get()
→ SELECT * FROM users LIMIT 10

# Combined
Tinker> DB::table("users").where("active", true).orderBy("created_at", "desc").limit(5).get()
→ SELECT * FROM users WHERE active = true ORDER BY created_at DESC LIMIT 5
```

### Raw SQL

```
# Direct SQL select
Tinker> DB::select("SELECT * FROM users WHERE email LIKE '%@gmail.com'")

# Execute statement
Tinker> DB::statement("UPDATE users SET active = true WHERE id = 1")
```

## Raw SQL Queries

You can also execute raw SQL directly:

```sql
-- Select queries
Tinker> SELECT * FROM users WHERE active = true

-- Insert
Tinker> INSERT INTO users (name, email) VALUES ('John', 'john@example.com')

-- Update
Tinker> UPDATE users SET name = 'Jane' WHERE id = 1

-- Delete
Tinker> DELETE FROM users WHERE id = 1

-- DDL
Tinker> CREATE TABLE temp (id INTEGER PRIMARY KEY, value TEXT)

-- Database-specific commands
Tinker> PRAGMA table_info(users)  -- SQLite
Tinker> SHOW TABLES               -- MySQL
Tinker> DESCRIBE users            -- MySQL
```

## Syntax Highlighting

Tinker provides syntax highlighting for:

- **SQL Keywords**: SELECT, FROM, WHERE, INSERT, UPDATE, etc. (blue)
- **DB Facade**: `DB::` calls (magenta)
- **Cache Facade**: `Cache::` calls (magenta)
- **Strings**: Single and double quoted strings (green)
- **Numbers**: Numeric values (yellow)
- **Meta Commands**: `.help`, `.tables`, etc. (cyan)

## Tab Completion

Press `Tab` to auto-complete:

### Meta Commands
```
Tinker> .ta<Tab>
→ .tables
```

### SQL Keywords
```
Tinker> SEL<Tab>
→ SELECT
```

### DB Methods
```
Tinker> DB::tab<Tab>
→ DB::table
```

### Query Builder Methods
```
Tinker> DB::table("users").<Tab>
→ .where(
→ .whereIn(
→ .orderBy(
→ .limit(
→ .first()
→ .get()
→ .count()
...
```

## Configuration

### Programmatic Usage

```rust
use rf_tinker::{Tinker, TinkerConfig};

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let config = TinkerConfig {
        database_url: Some("sqlite://app.db".to_string()),
        history_file: Some(".tinker_history".to_string()),
        highlighting: true,
        completion: true,
        prompt: "MyApp> ".to_string(),
        max_history: 1000,
    };

    let mut tinker = Tinker::new(config);
    tinker.run().await?;

    Ok(())
}
```

### With Existing Database Connection

```rust
use rf_tinker::Tinker;
use sea_orm::Database;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    // Connect to database
    let db = Database::connect("sqlite://app.db").await?;

    // Create Tinker with existing connection
    let mut tinker = Tinker::default().with_database(db);
    tinker.run().await?;

    Ok(())
}
```

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Tab` | Auto-complete |
| `↑` / `↓` | Navigate history |
| `Ctrl-C` | Cancel current line |
| `Ctrl-D` | Exit Tinker |
| `Ctrl-L` | Clear screen |
| `Ctrl-A` | Move to beginning of line |
| `Ctrl-E` | Move to end of line |
| `Ctrl-W` | Delete word before cursor |

## Environment Variables

Tinker respects the following environment variables:

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | Default database connection URL |
| `APP_ENV` | Application environment (shown in `.env`) |
| `APP_DEBUG` | Debug mode (shown in `.env`) |

## History

Command history is saved to `.tinker_history` in the current directory. History is loaded on startup and saved on exit.

```bash
# View history file
cat .tinker_history

# Clear history
rm .tinker_history
```

## Integration with Forge CLI

Tinker is integrated with the Forge CLI:

```bash
# Start Tinker (uses DATABASE_URL from .env)
forge tinker

# With specific database
forge tinker --database=sqlite://test.db

# With verbose output
forge tinker --verbose
```

## Supported Databases

| Database | Connection URL Format |
|----------|----------------------|
| PostgreSQL | `postgres://user:pass@host:5432/dbname` |
| MySQL | `mysql://user:pass@host:3306/dbname` |
| SQLite | `sqlite://path/to/database.db` |
| SQLite (memory) | `sqlite::memory:` |

## Tips & Tricks

### Quick Table Exploration

```
# List tables, then explore schema
Tinker> .tables
Tinker> .schema users
Tinker> SELECT * FROM users LIMIT 5
```

### Check Database Connection

```
# Show environment and connection info
Tinker> .env
# Reconnect if needed
Tinker> .reconnect
```

### Use Query Builder for Complex Queries

```
# Instead of writing complex SQL
Tinker> DB::table("orders")
    .where("status", "pending")
    .where("created_at", ">", "2024-01-01")
    .orderBy("total", "desc")
    .limit(10)
    .get()
```

## Troubleshooting

### "No database connection"

Make sure to provide a database URL:
```bash
forge tinker --database=sqlite://app.db
```

Or set the `DATABASE_URL` environment variable:
```bash
export DATABASE_URL=postgres://localhost/mydb
forge tinker
```

### Connection Failed

Check your connection string format and ensure the database is running:
```bash
# Test connection
psql postgres://user:pass@localhost/mydb
```

### Command Not Found

Use `.help` to see available commands:
```
Tinker> .help
```

---

## See Also

- **[Quick Start](Quick-Start)** - Get started with RustForge
- **[Features](Features)** - All RustForge features
- **[API Documentation](API-Documentation)** - Detailed API reference
