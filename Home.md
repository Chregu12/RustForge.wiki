# Welcome to RustForge

![RustForge Logo](https://img.shields.io/badge/RustForge-v1.0.1-blue)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-green)](LICENSE)
[![Rust](https://img.shields.io/badge/rust-1.75%2B-orange)](https://www.rust-lang.org/)

**RustForge** is a production-ready web application framework for Rust, inspired by Laravel. It provides a complete, batteries-included development experience with 100% Laravel 12 feature parity.

## What is RustForge?

RustForge brings the elegant developer experience of Laravel to the Rust ecosystem. Whether you're building APIs, web services, or full-stack applications, RustForge provides all the tools you need:

- **Elegant Syntax**: Write expressive, readable code
- **Complete Tooling**: 50+ CLI commands for rapid development
- **Battle-Tested**: Production-ready with comprehensive test coverage
- **Performant**: Built on Rust's zero-cost abstractions
- **Type-Safe**: Compile-time guarantees for reliability

## Laravel-Style Syntax

RustForge now supports **Laravel-identical syntax** for a familiar developer experience:

```rust
use rf::{Route, Hash, rules};

// Laravel-style routes
Route::post("/users", |req| {
    // Validate with pipes
    req.validate(rules! {
        email: required | email,
        password: required | min(8),
    });

    // Hash passwords
    let hash = Hash::make(&req.password);

    // Create user
    User::create(data)
});
```

**[Learn more about Laravel Syntax](Laravel-Syntax)**

## Quick Links

- **[Installation Guide](Installation)** - Get started with RustForge
- **[Quick Start](Quick-Start)** - Build your first application
- **[Laravel Syntax](Laravel-Syntax)** - Use familiar Laravel syntax!
- **[Tinker REPL](Tinker)** - Interactive database shell
- **[Features](Features)** - Explore what RustForge offers
- **[API Documentation](API-Documentation)** - Detailed API reference
- **[Examples](Examples)** - Learn by example
- **[Migration Guide](Migration-Guide)** - Migrate from other frameworks
- **[Phase 22: New Packages](Phase-22-New-Packages)** - Pest, Cashier, MCP, Nightwatch
- **[Phase 23: Laravel Helper Macros](Phase-23-Macros)** - routes!, migration!, request!, send_mail!, dispatch!, job!

## Key Features

### ORM & Database
- Eloquent-style ORM with relationships
- Query builder with type-safe queries
- Database migrations and seeders
- Multiple database support (PostgreSQL, MySQL, SQLite)

### Authentication & Security
- **rf-sanctum**: API token authentication (Laravel Sanctum port)
- **rf-passport**: Full OAuth2 server implementation (Laravel Passport port)
- JWT and session-based auth
- Password hashing and validation
- CSRF protection
- Rate limiting

### Admin Panel
- **rf-nova**: Laravel Nova-style admin panel
- Resource management with CRUD operations
- Metrics and dashboards
- Custom actions and filters

### HTTP & Routing
- Expressive routing system
- Middleware support
- Request validation
- Response formatting (JSON, XML, HTML)
- RESTful resource controllers

### Monitoring & Debugging
- **rf-horizon**: Queue monitoring dashboard
- **rf-telescope**: Debug and profiling assistant
- **rf-tinker**: Interactive REPL for database exploration
- Real-time metrics and insights

### Caching & Performance
- Multiple cache drivers (Redis, Memcached, File)
- Query result caching
- Cache tagging and expiration
- Performance optimizations

### Queue & Jobs
- Background job processing
- Multiple queue drivers
- Job retry and failure handling
- Scheduled tasks

### Testing & Quality
- **rf-pest**: Expressive testing framework (Laravel Pest port)
- **rf-testing**: Test utilities and assertions

### Payments & Billing
- **rf-cashier**: Stripe billing integration (Laravel Cashier port)

### AI Integration
- **rf-mcp**: Model Context Protocol for AI assistants

### Additional Features
- Event system with listeners
- Mail system with templates
- File storage (Local, S3)
- Broadcasting (WebSockets)
- GraphQL support
- Internationalization (i18n)
- **rf-nightwatch**: Health checks and monitoring
- Audit logging

## Architecture

RustForge follows a modular architecture with clear separation of concerns:

```
rf-core/          # Core framework functionality
rf-orm/           # ORM and database layer
rf-eloquent/      # Eloquent-style ORM
rf-http/          # HTTP routing and middleware
rf-auth/          # Authentication system
rf-sanctum/       # API token authentication
rf-passport/      # OAuth2 server
rf-nova/          # Admin panel
rf-horizon/       # Queue monitoring
rf-telescope/     # Debug assistant
rf-tinker/        # Interactive REPL
rf-validation/    # Input validation
rf-cache/         # Caching layer
rf-queue/         # Job queue system
rf-jobs/          # Background jobs
rf-mail/          # Email system
rf-storage/       # File storage
rf-broadcast/     # WebSocket broadcasting
rf-pest/          # Testing framework
rf-cashier/       # Stripe billing
rf-mcp/           # AI integration
rf-nightwatch/    # Monitoring & health
...               # 95+ total packages
```

## System Requirements

- **Rust**: 1.75 or higher
- **Database**: PostgreSQL 12+, MySQL 8+, or SQLite 3.35+
- **Cache** (optional): Redis 6+ or Memcached 1.6+
- **OS**: Linux, macOS, or Windows

## Community & Support

- **Repository**: https://github.com/Chregu12/RustForge
- **Issues**: Report bugs and request features
- **Discussions**: Ask questions and share ideas
- **License**: MIT OR Apache-2.0

## Getting Started

Ready to build something amazing? Start with our [Installation Guide](Installation) and then follow the [Quick Start](Quick-Start) tutorial to create your first RustForge application.

## Version Information

- **Current Version**: 1.0.4
- **Last Updated**: December 24, 2025
- **Status**: Production Ready
- **Rust Edition**: 2021

## Recent Updates (v1.0.4) - Phase 23

**Laravel Helper Macros** - Simplify syntax even further!
- **`routes!`** - Define routes without `||` (German keyboard friendly!)
- **`migration!`** - Database migrations in few lines instead of 50+
- **`request!`** - Form validation with clean syntax
- **`send_mail!`** - Email sending without boilerplate
- **`dispatch!`** - Event dispatching simplified
- **`job!`** - Background job definition in declarative style
- **`cache!` remember pattern** - Lazy caching with closures

### v1.0.3 - Phase 22

- Added **rf-pest** - Laravel Pest-style testing framework
- Added **rf-cashier** - Stripe billing integration (Laravel Cashier port)
- Added **rf-mcp** - Model Context Protocol for AI integration
- Added **rf-nightwatch** - Application monitoring & health checks
- **CRUD Macros** - `update!`, `create!`, `find!`, `delete!` (no `json!` or `.await` needed!)
- **Struct-based ORM API** - Use structs instead of `json!()` for create/update operations
- Updated **rf** crate with all new exports

### v1.0.2

- Added **rf-tinker** - Laravel Tinker-style interactive REPL
- Merged all facade crates into their main crates (cleaner imports)
- Added **rf-dusk**, **rf-echo**, **rf-envoy**, **rf-sail**, **rf-spark** (Phase 21)

### v1.0.1
- Added **rf-nova** - Laravel Nova-style admin panel
- Added **rf-passport** - Full OAuth2 server implementation
- Added **rf-sanctum** - API token authentication
- Enhanced **rf-horizon** with worker management and websocket support
- Improved build stability

## Credits

RustForge is created and maintained by **chregu12** and inspired by the Laravel framework.

---

*Happy coding with RustForge!*
