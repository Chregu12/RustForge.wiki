# Features

RustForge provides 100% Laravel 12 feature parity, bringing the elegant Laravel developer experience to Rust. This page provides a comprehensive overview of all features.

## Table of Contents

- [Laravel Helper Macros (Phase 23)](#laravel-helper-macros-phase-23)
- [ORM & Database](#orm--database)
- [Authentication & Authorization](#authentication--authorization)
- [HTTP & Routing](#http--routing)
- [Validation](#validation)
- [Caching](#caching)
- [Queue & Jobs](#queue--jobs)
- [Events & Listeners](#events--listeners)
- [Mail System](#mail-system)
- [File Storage](#file-storage)
- [Broadcasting](#broadcasting)
- [Rate Limiting](#rate-limiting)
- [Internationalization](#internationalization-i18n)
- [GraphQL](#graphql)
- [Health Checks](#health-checks)
- [Audit Logging](#audit-logging)
- [Tinker REPL](#tinker-repl)
- [CLI Commands](#cli-commands)
- [Service Container](#service-container)
- [Testing](#testing)

---

## Laravel Helper Macros (Phase 23)

Phase 23 introduces powerful Laravel-style helper macros that make RustForge development even more elegant and productive.

### Features

- **routes! macro**: Define routes without `||` syntax (German keyboard friendly)
- **migration! macro**: Database migrations with clean DSL
- **request! macro**: Form validation with automatic rules
- **CRUD macros**: `update!`, `create!`, `find!`, `delete!` without json! or .await
- **send_mail! macro**: Quick email sending
- **dispatch! macro**: Event dispatching made simple
- **job! macro**: Define background jobs with retries
- **cache! macro**: Enhanced caching with remember pattern

### routes! Macro

Define routes without closure syntax, solving the German keyboard `||` problem:

```rust
use rf::routes;

routes! {
    // Simple routes
    get "/posts" => post_controller::index,
    post "/posts" => post_controller::store,
    get "/posts/{id}" => post_controller::show,
    put "/posts/{id}" => post_controller::update,
    delete "/posts/{id}" => post_controller::destroy,

    // With middleware
    middleware ["auth"] {
        get "/profile" => profile_controller::show,
        put "/profile" => profile_controller::update,
    }

    // With prefix
    prefix "/api/v1" {
        get "/users" => api::users::index,
        post "/users" => api::users::store,
    }

    // Combined
    prefix "/admin" {
        middleware ["auth", "admin"] {
            get "/dashboard" => admin::dashboard,
            get "/users" => admin::users::index,
        }
    }
}
```

### migration! Macro

Define database migrations with clean, Laravel-style DSL:

```rust
use rf::migration;

migration! {
    create_table users {
        id: primary,
        email: string unique,
        name: string,
        password: string,
        age: integer nullable,
        active: boolean default(true),
        timestamps,
    }
}

migration! {
    create_table posts {
        id: primary,
        user_id: integer,
        title: string,
        content: text,
        published: boolean default(false),
        published_at: timestamp nullable,
        timestamps,
    }
}
```

**Supported column types:**
- `primary` - Auto-incrementing primary key
- `string` - VARCHAR(255)
- `text` - TEXT
- `integer` - INTEGER
- `bigint` - BIGINT
- `float` - FLOAT
- `decimal` - DECIMAL
- `boolean` - BOOLEAN
- `timestamp` - TIMESTAMP
- `date` - DATE
- `json` - JSON

**Column modifiers:**
- `nullable` - Allow NULL values
- `unique` - Add unique constraint
- `default(value)` - Set default value
- `timestamps` - Add created_at and updated_at

### request! Macro

Define form validation requests with automatic validation:

```rust
use rf::request;

request! {
    CreateUser {
        email: email,
        name: length(3, 50),
        password: length(8),
        age: optional,
    }
}

request! {
    UpdatePost {
        title: length(5, 200),
        body: length(10),
        published: optional,
        tags: optional,
    }
}

request! {
    RegisterUser {
        // Combine multiple rules
        password: length(8) + uppercase + number,
        confirm_password: confirmed,
        terms: accepted,
    }
}
```

**Available validation rules:**
- `email` - Valid email address
- `length(min)` or `length(min, max)` - String length
- `optional` - Field is optional
- `confirmed` - Must match `field_confirmation`
- `accepted` - Must be truthy (for terms acceptance)
- `uppercase` - Must contain uppercase letter
- `number` - Must contain number
- `url` - Valid URL
- `ip` - Valid IP address
- `alpha` - Only alphabetic characters
- `alphanumeric` - Only alphanumeric characters

### CRUD Macros

Simplified database operations without `json!` or `.await`:

```rust
use rf::{create, update, find, delete};

// Create - no json! needed
let user = create!(User,
    name = "John Doe",
    email = "john@example.com",
    password = password_hash
);

let post = create!(Post,
    user_id = user_id,
    title = "My First Post",
    content = "Post content here",
    published = true
);

// Find by ID
let user = find!(User, 1);
let post = find!(Post, post_id);

// Update - no json! needed
update!(User, user_id,
    name = "Jane Doe",
    email = "jane@example.com"
);

update!(Post, post_id,
    title = "Updated Title",
    published = true
);

// Delete
delete!(User, user_id);
delete!(Post, post_id);
```

**Benefits:**
- No need to wrap values in `json!(...)`
- No manual `.await` calls in the macro
- Clean, Laravel-like syntax
- Type-safe field assignments

### send_mail! Macro

Quick email sending with Laravel-style syntax:

```rust
use rf::send_mail;

// Simple email
send_mail!(
    to = "user@example.com",
    subject = "Welcome!",
    body = "Welcome to our app!"
);

// With template
send_mail!(
    to = "user@example.com",
    subject = "Order Confirmation",
    template = "emails.order",
    data = json!({ "order_id": 123, "total": 99.99 })
);

// With attachment and queue
send_mail!(
    to = "user@example.com",
    subject = "Invoice",
    template = "emails.invoice",
    data = json!({ "invoice_id": 456 }),
    attach = "invoices/456.pdf",
    queue = true
);

// Multiple recipients
send_mail!(
    to = ["user1@example.com", "user2@example.com"],
    cc = "manager@example.com",
    bcc = "admin@example.com",
    subject = "Team Update",
    body = "Important announcement..."
);
```

### dispatch! Macro

Dispatch events with clean syntax:

```rust
use rf::dispatch;

// Dispatch with named fields
dispatch!(user.registered, user_id = 1, email = "john@example.com");

// Dispatch event struct
dispatch!(UserRegistered {
    user_id: 1,
    email: "john@example.com".into()
});

// Delayed dispatch (in seconds)
dispatch!(order.shipped, order_id = 123, delay = 3600);

// With explicit delay method
dispatch!(delay: 3600, OrderShipped { order_id: 123 });
```

### job! Macro

Define background jobs with retry logic:

```rust
use rf::job;

job! {
    SendWelcomeEmail(user_id: i64, email: String) {
        send_mail!(
            to = &self.email,
            subject = "Welcome!",
            template = "emails.welcome",
            data = json!({ "user_id": self.user_id })
        )
    }
    tries = 3,
    backoff = [60, 300, 900],
}

job! {
    ProcessVideo(video_id: i64, resolution: String) {
        let video = find!(Video, self.video_id)?;
        video.process(&self.resolution).await?;
        Ok(())
    }
    tries = 5,
    timeout = 3600,
}

job! {
    GenerateReport(report_id: i64) {
        let report = find!(Report, self.report_id)?;
        let data = report.generate_data().await?;
        Storage::put(&format!("reports/{}.pdf", self.report_id), data)?;
        Ok(())
    }
}
```

**Job options:**
- `tries` - Number of retry attempts (default: 1)
- `backoff` - Retry backoff in seconds (default: exponential)
- `timeout` - Job timeout in seconds (default: 60)
- `queue` - Queue name (default: "default")

### cache! Macro (Enhanced)

Laravel-style caching with remember pattern:

```rust
use rf::cache;

// Get from cache
let value = cache!("key");

// Cache for duration (in seconds)
cache!(put: "key", value, 3600);

// Cache forever
cache!(forever: "config", settings);

// Remove from cache
cache!(forget: "key");

// Remember pattern (cache with fallback)
let users = cache!(remember: "users:all", 3600, || {
    DB::table("users").get()
});

// Remember forever
let settings = cache!(remember_forever: "app:settings", || {
    load_settings_from_db()
});

// Pull (get and delete)
let temp_value = cache!(pull: "temp_key");

// Add (only if doesn't exist)
cache!(add: "unique_key", value, 3600);

// Increment/decrement
cache!(increment: "counter");
cache!(decrement: "counter");
cache!(increment: "score", 5);
```

**Remember pattern benefits:**
- Automatic cache-aside pattern
- Executes closure only on cache miss
- Stores result in cache automatically
- Clean, Laravel-like syntax

---

## ORM & Database

RustForge includes a powerful Laravel-style DB facade and query builder.

### Features

- **DB Facade**: Laravel-style `DB::table()` query builder
- **Query Builder**: Fluent, chainable query methods
- **Migrations**: Version control for your database schema
- **Seeders**: Populate database with test data
- **Multiple Databases**: PostgreSQL, MySQL, SQLite support
- **Transactions**: `DB::transaction()` support
- **Raw Queries**: `DB::select()`, `DB::insert()`, `DB::update()`, `DB::delete()`
- **Pagination**: Built-in pagination support

### Example

```rust
use rf::DB;

// Query
let users = DB::table("users")
    .r#where("active", true)
    .order_by("name", "asc")
    .limit(10)
    .get()?;

// Find by ID
let user = DB::table("users").find(1)?;

// Create (returns the record)
let user = DB::table("users").create(json!({
    "name": "John",
    "email": "john@example.com"
}))?;

// Update
DB::table("users")
    .r#where("id", 1)
    .update(json!({"active": true}))?;

// Delete
DB::table("users")
    .r#where("id", 1)
    .delete()?;

// Advanced queries
let users = DB::table("users")
    .r#where("active", true)
    .where_op("age", ">=", 18)
    .where_in("role", vec!["admin", "mod"])
    .where_like("name", "John%")
    .order_by_desc("created_at")
    .paginate(15, 1)?;

// Raw queries
let users = DB::select("SELECT * FROM users WHERE active = ?", &[true.into()])?;

// Transactions
DB::begin_transaction()?;
// ... operations
DB::commit()?;
```

### Supported Databases

| Database | Version | Status |
|----------|---------|--------|
| PostgreSQL | 12+ | ✅ Full Support |
| MySQL | 8+ | ✅ Full Support |
| SQLite | 3.35+ | ✅ Full Support |

---

## Authentication & Authorization

Complete authentication system with multiple strategies.

### Features

- **Multiple Auth Strategies**: JWT, Session, OAuth
- **Password Hashing**: Bcrypt with configurable cost
- **User Registration & Login**: Built-in endpoints
- **Password Reset**: Email-based password recovery
- **Email Verification**: Verify user emails
- **Remember Me**: Persistent login sessions
- **Two-Factor Auth**: TOTP-based 2FA
- **API Tokens**: Personal access tokens
- **Policies**: Resource-based authorization
- **Middleware**: Route protection

### Example

```rust
use rf::{Auth, Hash};

// Register user
let password_hash = Hash::make("password123")?;
let user = User::create(email, name, password_hash)?;

// Login with Laravel-style Auth facade
Auth::login(user)?;

// Or attempt login with credentials (like Laravel's Auth::attempt)
let credentials = json!({
    "email": "user@example.com",
    "password": "secret"
});
if Auth::attempt(credentials)? {
    println!("Login successful!");
}

// Check authentication
if Auth::check() {
    println!("User is authenticated");
}

// Get current user
if let Some(user) = Auth::user::<User>() {
    println!("Welcome, {}", user.name);
}

// Get user ID
if let Some(id) = Auth::id() {
    println!("User ID: {}", id);
}

// Logout
Auth::logout();

// Protect routes with middleware
router.group(middleware::auth(), |router| {
    router.get("/profile", get_profile);
});

// Check authorization
if !user.can("edit-post", &post) {
    return Err(Error::Forbidden);
}
```

### Supported Auth Methods

- JWT (JSON Web Tokens)
- Session-based authentication
- OAuth 2.0 (Google, GitHub, Facebook)
- API tokens
- Basic HTTP authentication

---

## HTTP & Routing

Expressive routing system with middleware support.

### Features

- **RESTful Routing**: Resource-based routes
- **Route Parameters**: Dynamic URL segments
- **Route Groups**: Organize routes with common attributes
- **Middleware**: Request/response pipeline
- **CORS Support**: Cross-origin resource sharing
- **Request Validation**: Built-in validation
- **Response Formatting**: JSON, XML, HTML
- **File Uploads**: Multipart form data handling
- **Streaming**: Large file streaming
- **WebSockets**: Real-time communication

### Example

```rust
use rf::{Route, Request, Response, middleware};

// Laravel-style Route facade
Route::get("/", home);
Route::post("/users", create_user);
Route::put("/users/:id", update_user);
Route::delete("/users/:id", delete_user);

// Route groups with middleware
Route::middleware(&["auth"]).group(|| {
    Route::prefix("/api/v1").group(|| {
        Route::get("/posts", list_posts);
        Route::post("/posts", create_post);
        Route::get("/posts/:id", show_post);
    });
});

// Resource routes (like Laravel)
Route::resource("/users", UserController);

// Named routes
Route::get("/profile", profile).name("profile");

// Route with multiple middleware
Route::middleware(&["auth", "verified"]).group(|| {
    Route::get("/dashboard", dashboard);
});

// Apply global middleware
Route::use_middleware(middleware::cors());
Route::use_middleware(middleware::rate_limit(60, 60));
```

### Available Middleware

- Authentication
- CORS
- Rate Limiting
- Logging
- CSRF Protection
- Compression (gzip, brotli)
- Timeout
- Request ID

---

## Validation

Powerful validation framework with custom rules.

### Features

- **Built-in Rules**: 40+ validation rules
- **Custom Rules**: Define your own validators
- **Nested Validation**: Validate nested structures
- **Array Validation**: Validate array elements
- **Conditional Validation**: Rules based on conditions
- **Custom Messages**: Localized error messages
- **Automatic Validation**: Via derive macros

### Example

```rust
use rf::{Validate, ValidationRule};
use serde::Deserialize;

#[derive(Debug, Deserialize, Validate)]
pub struct CreateUserRequest {
    #[validate(email)]
    pub email: String,

    #[validate(length(min = 3, max = 50))]
    pub name: String,

    #[validate(length(min = 8), regex = "^(?=.*[A-Z])(?=.*[0-9]).*$")]
    pub password: String,

    #[validate(range(min = 18, max = 120))]
    pub age: u8,

    #[validate(url)]
    pub website: Option<String>,
}

// In handler
pub fn create_user(
    Json(payload): Json<CreateUserRequest>
) -> Result<Response, Error> {
    payload.validate()?; // Auto validates
    // ... create user
}
```

### Available Rules

- `required`, `optional`
- `email`, `url`, `ip`
- `length(min, max)`, `range(min, max)`
- `regex(pattern)`
- `in(values)`, `not_in(values)`
- `unique(table, column)`
- `exists(table, column)`
- `date`, `after(date)`, `before(date)`
- `confirmed` (password confirmation)
- `alpha`, `alpha_numeric`, `numeric`
- Custom rules

---

## Caching

High-performance caching layer with multiple drivers.

### Features

- **Multiple Drivers**: Redis, Memcached, File, In-Memory
- **Cache Tags**: Group related cache items
- **Cache Events**: Listen to cache operations
- **Atomic Locks**: Prevent race conditions
- **Remember**: Cache query results
- **Cache Aside**: Automatic cache population
- **TTL Support**: Time-to-live for cache items

### Example

```rust
use rf::{Cache, Duration};

// Simple caching with Laravel-style facade
Cache::put("key", &"value", Duration::from_secs(3600))?;
let value: Option<String> = Cache::get("key")?;

// Check if key exists
if Cache::has("key")? {
    println!("Key exists");
}

// Cache with closure (like Laravel's Cache::remember)
let users = Cache::remember("users:all", Duration::from_secs(3600), || {
    Ok(User::find().all(&db)?)
})?;

// Store forever
Cache::forever("config", &"value")?;

// Remember forever
let settings = Cache::remember_forever("settings", || {
    Ok(load_settings()?)
})?;

// Pull: get and delete
let value: Option<String> = Cache::pull("temp_key")?;

// Add only if doesn't exist
let added = Cache::add("unique_key", &"value", Duration::from_secs(60))?;

// Increment/decrement
Cache::increment("counter", 1)?;
Cache::decrement("counter", 1)?;

// Cache tags
let tagged = Cache::tags(&["users", "posts"]);
tagged.set("key", &"value", Duration::from_secs(3600))?;

// Flush tagged cache
Cache::tags(&["users"]).flush()?;

// Remove single key
Cache::forget("key")?;

// Flush all cache
Cache::flush()?;
```

### Supported Cache Drivers

| Driver | Best For | Persistent |
|--------|----------|------------|
| Redis | Production, distributed | ✅ Yes |
| Memcached | Production, simple | ✅ Yes |
| File | Development, small apps | ✅ Yes |
| Memory | Testing, temporary | ❌ No |

---

## Queue & Jobs

Background job processing with multiple queue drivers.

### Features

- **Multiple Drivers**: Redis, Database, In-Memory
- **Job Retry**: Automatic retry with exponential backoff
- **Job Priority**: High/normal/low priority queues
- **Delayed Jobs**: Schedule jobs for future execution
- **Job Chaining**: Execute jobs in sequence
- **Job Batching**: Group related jobs
- **Failed Job Handling**: Dedicated failed jobs table
- **Queue Workers**: Multiple concurrent workers
- **Job Monitoring**: Track job progress

### Example

```rust
use rf::{Queue, Job};
use serde::{Serialize, Deserialize};

#[derive(Debug, Serialize, Deserialize)]
pub struct SendEmailJob {
    pub to: String,
    pub subject: String,
    pub body: String,
}

impl Job for SendEmailJob {
    fn handle(&self) -> Result<(), Error> {
        // Send email
        Mail::to(&self.to)
            .subject(&self.subject)
            .body(&self.body)
            .send()?;
        Ok(())
    }
}

// Dispatch job
Queue::push(SendEmailJob {
    to: "user@example.com".to_string(),
    subject: "Welcome!".to_string(),
    body: "Welcome to RustForge!".to_string(),
})?;

// Delayed job
Queue::later(60, SendEmailJob { /* ... */ })?;

// Job chain
Queue::chain(vec![
    Box::new(ProcessOrder { /* ... */ }),
    Box::new(SendConfirmation { /* ... */ }),
    Box::new(UpdateInventory { /* ... */ }),
])?;
```

### Running Workers

```bash
# Start queue worker
forge queue:work

# Specific queue
forge queue:work --queue=emails

# Multiple workers
forge queue:work --workers=4
```

---

## Events & Listeners

Event-driven architecture with synchronous and asynchronous listeners.

### Features

- **Event Dispatching**: Dispatch custom events
- **Event Listeners**: Subscribe to events
- **Event Discovery**: Automatic listener registration
- **Async Listeners**: Non-blocking event handling
- **Event Broadcasting**: Broadcast to WebSocket clients
- **Event Replay**: Replay events for debugging

### Example

```rust
use rf::Event;
use serde::{Serialize, Deserialize};

// Define event
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct UserRegistered {
    pub user_id: i32,
    pub email: String,
}

// Register listeners (typically in bootstrap)
Event::listen("user.registered", |event: UserRegistered| {
    // Send welcome email
    Mail::to(&event.email)
        .subject("Welcome!")
        .send()?;
    Ok(())
});

Event::listen("user.registered", |event: UserRegistered| {
    // Log the registration
    Log::info(&format!("New user registered: {}", event.email));
    Ok(())
});

// Dispatch event (like Laravel's Event::dispatch)
Event::dispatch("user.registered", UserRegistered {
    user_id: 1,
    email: "user@example.com".to_string(),
})?;

// Check if event has listeners
if Event::has_listeners("user.registered") {
    println!("Event has listeners");
}

// Dispatch multiple events
Event::dispatch_many(vec![
    ("user.created", json!({"id": 1})),
    ("notification.send", json!({"type": "welcome"})),
])?;
```

---

## Mail System

Email sending with multiple drivers and templates.

### Features

- **Multiple Drivers**: SMTP, Mailgun, SendGrid, SES
- **Email Templates**: HTML and text templates
- **Attachments**: Send files with emails
- **Queue Support**: Queue emails for async sending
- **Markdown Emails**: Write emails in Markdown
- **Testing**: Email testing utilities

### Example

```rust
use rf::Mail;

// Simple email with Laravel-style facade
Mail::to("user@example.com")
    .subject("Welcome!")
    .body("Welcome to RustForge!")
    .send()?;

// With CC and BCC
Mail::to("user@example.com")
    .cc("manager@example.com")
    .bcc("admin@example.com")
    .subject("Weekly Report")
    .body("...")
    .send()?;

// With template
Mail::to("user@example.com")
    .subject("Order Confirmation")
    .view("emails.order_confirmation", json!({
        "order_number": "12345",
        "total": 99.99
    }))
    .send()?;

// With attachment
Mail::to("user@example.com")
    .subject("Invoice")
    .attach("/path/to/invoice.pdf")
    .send()?;

// Queue email for async sending
Mail::to("user@example.com")
    .subject("Newsletter")
    .body("...")
    .queue()?;

// Send to multiple recipients
Mail::to(&["user1@example.com", "user2@example.com"])
    .subject("Announcement")
    .body("...")
    .send()?;
```

### Supported Mail Drivers

- SMTP
- Mailgun
- SendGrid
- Amazon SES
- Postmark
- Log (for testing)

---

## File Storage

Unified file storage interface for local and cloud storage.

### Features

- **Multiple Drivers**: Local, S3, FTP
- **Streaming**: Stream large files
- **Visibility**: Public/private file access
- **Temporary URLs**: Signed URLs for private files
- **File Operations**: Copy, move, delete, exists
- **Directory Operations**: List, create, delete directories

### Example

```rust
use rf::Storage;

// Store file with Laravel-style facade
Storage::put("uploads/photo.jpg", file_contents)?;

// Get file
let contents = Storage::get("uploads/photo.jpg")?;

// Delete file
Storage::delete("uploads/photo.jpg")?;

// Check if file exists
if Storage::exists("uploads/photo.jpg")? {
    println!("File exists");
}

// Use specific disk
Storage::disk("s3").put("uploads/photo.jpg", file_contents)?;
let contents = Storage::disk("s3").get("uploads/photo.jpg")?;

// Generate temporary URL (1 hour)
let url = Storage::disk("s3")
    .temporary_url("uploads/photo.jpg", 3600)?;

// List files in directory
let files = Storage::files("uploads/")?;
let all_files = Storage::all_files("uploads/")?; // recursive

// List directories
let dirs = Storage::directories("uploads/")?;

// Copy and move
Storage::copy("old/path.jpg", "new/path.jpg")?;
Storage::move_file("old/path.jpg", "new/path.jpg")?;

// Get file info
let size = Storage::size("uploads/photo.jpg")?;
let modified = Storage::last_modified("uploads/photo.jpg")?;
```

### Supported Storage Drivers

- Local filesystem
- Amazon S3
- DigitalOcean Spaces
- Wasabi
- Any S3-compatible storage

---

## Broadcasting

Real-time event broadcasting via WebSockets.

### Features

- **WebSocket Support**: Pusher, Socket.io compatible
- **Private Channels**: Authenticated channels
- **Presence Channels**: Track online users
- **Client Events**: Client-to-client messaging
- **Broadcasting Events**: Broadcast events to channels

### Example

```rust
use rf::{Broadcast, Channel};

// Broadcast to channel
Broadcast::channel("chat.1")
    .send(json!({
        "message": "Hello, World!",
        "user": "John"
    }))?;

// Private channel
Broadcast::private("user.1")
    .send(json!({
        "notification": "New message"
    }))?;

// Presence channel
Broadcast::presence("chat.1")
    .join(user_id)?;
```

---

## Rate Limiting

Protect your API from abuse with rate limiting.

### Features

- **Multiple Strategies**: Fixed window, sliding window
- **Multiple Stores**: Redis, in-memory
- **Per-User Limits**: Different limits per user
- **Custom Keys**: Rate limit by IP, user, API key
- **Headers**: X-RateLimit headers in responses

### Example

```rust
use rf::middleware;

// Global rate limit (60 requests per minute)
router.use_middleware(middleware::rate_limit(60, 60));

// Per-route rate limit
router.get("/api/data", middleware::rate_limit(10, 60).apply(handler));

// Custom rate limiter
let limiter = RateLimiter::for_user()
    .max_attempts(100)
    .decay_minutes(1)
    .by(|req| req.user_id());

router.use_middleware(limiter);
```

---

## Internationalization (i18n)

Multi-language support with translation files.

### Features

- **Translation Files**: JSON-based translations
- **Pluralization**: Language-specific pluralization
- **Parameter Replacement**: Dynamic values in translations
- **Locale Detection**: Auto-detect user locale
- **Fallback Locales**: Fallback to default language

### Example

```rust
use rf::Trans;

// Simple translation
let message = Trans::get("welcome.message")?;

// With parameters
let message = Trans::get("welcome.user", json!({
    "name": "John"
}))?;

// Pluralization
let message = Trans::choice("messages.count", 5)?;

// Change locale
Trans::set_locale("de")?;
```

---

## GraphQL

GraphQL API support with schema generation.

### Features

- **Schema Generation**: Generate GraphQL schema from Rust types
- **Queries & Mutations**: Full GraphQL support
- **Subscriptions**: Real-time updates via WebSocket
- **DataLoader**: Batch and cache database queries
- **Playground**: Built-in GraphQL playground

### Example

```rust
use rf::{Schema, Object, Context};

#[Object]
impl Query {
    async fn users(&self, ctx: &Context<'_>) -> Result<Vec<User>> {
        let db = ctx.data::<Database>()?;
        Ok(User::find().all(db)?)
    }

    async fn user(&self, ctx: &Context<'_>, id: i32) -> Result<Option<User>> {
        let db = ctx.data::<Database>()?;
        Ok(User::find_by_id(id).one(db)?)
    }
}

#[Object]
impl Mutation {
    async fn create_user(
        &self,
        ctx: &Context<'_>,
        name: String,
        email: String,
    ) -> Result<User> {
        let db = ctx.data::<Database>()?;
        let user = User::create(name, email).insert(db)?;
        Ok(user)
    }
}
```

---

## Health Checks

Monitor application health and dependencies.

### Features

- **Custom Checks**: Define custom health checks
- **Database Check**: Verify database connectivity
- **Cache Check**: Verify cache connectivity
- **Disk Space**: Monitor disk usage
- **Response Format**: JSON health status

### Example

```rust
use rf::{HealthCheck, Check};

let health = HealthCheck::new()
    .register(Check::database())
    .register(Check::cache())
    .register(Check::custom("api", || {
        // Custom health check logic
        Ok(())
    }));

// GET /health
router.get("/health", health.handler());
```

---

## Audit Logging

Track user actions and system events.

### Features

- **Automatic Tracking**: Track model changes
- **Custom Events**: Log custom events
- **User Tracking**: Associate events with users
- **Metadata**: Store additional context
- **Query Logs**: Search audit logs

### Example

```rust
use rf::{Audit, AuditLog};

// Automatic tracking (via trait)
#[derive(Model, Auditable)]
pub struct Post {
    // Model fields
}

// Custom audit log
AuditLog::create()
    .user(user_id)
    .event("payment.processed")
    .metadata(json!({
        "amount": 99.99,
        "currency": "USD"
    }))
    .save()?;

// Query logs
let logs = AuditLog::for_user(user_id)
    .event_type("payment.processed")
    .get()?;
```

---

## Tinker REPL

Interactive shell for exploring your application and database.

### Features

- **Interactive REPL**: Full readline support with history
- **Database Queries**: Execute SQL and DB facade calls
- **Syntax Highlighting**: Colored SQL and facade syntax
- **Tab Completion**: Auto-complete commands and keywords
- **Meta Commands**: Built-in commands for database exploration
- **Query Builder**: Parse Laravel-style `DB::table()` syntax

### Example

```bash
# Start Tinker
forge tinker --database=sqlite://app.db
```

```
╔═══════════════════════════════════════════╗
║     RustForge Tinker - Interactive REPL   ║
╚═══════════════════════════════════════════╝

Tinker> .tables

Tables:
  - users
  - posts
  - comments

Tinker> DB::table("users").where("active", true).limit(5).get()

  5 row(s) returned.

Tinker> SELECT * FROM users WHERE id = 1

  1 row(s) returned.

Tinker> .schema users

Schema for users

  Column               Type            Nullable   Default
  ------------------------------------------------------------
  id                   integer         NO         -
  name                 text            NO         -
  email                text            NO         -

Tinker> .exit
Goodbye!
```

### Available Commands

| Command | Description |
|---------|-------------|
| `.help` | Show available commands |
| `.tables` | List all database tables |
| `.schema <table>` | Show table structure |
| `.databases` | List databases |
| `.clear` | Clear screen |
| `.exit` | Exit Tinker |

**[Full Tinker Documentation](Tinker)**

---

## CLI Commands

50+ built-in CLI commands for development.

### Features

- **Code Generation**: Generate models, controllers, migrations
- **Database Operations**: Migrate, seed, rollback
- **Cache Operations**: Clear, flush cache
- **Queue Operations**: Run workers, retry failed jobs
- **Development Server**: Built-in development server

### Available Commands

```bash
# Code Generation
forge make:model User --migration
forge make:controller UserController
forge make:migration create_users_table
forge make:seeder UserSeeder
forge make:factory UserFactory
forge make:request StoreUserRequest
forge make:policy UserPolicy
forge make:job SendEmailJob
forge make:event UserRegistered
forge make:listener SendWelcomeEmail
forge make:mail WelcomeEmail
forge make:notification OrderShipped
forge make:middleware CheckRole

# Database
forge migrate                    # Run migrations
forge migrate:rollback          # Rollback last migration
forge migrate:reset             # Reset all migrations
forge migrate:refresh           # Reset and re-run all migrations
forge migrate:fresh             # Drop all tables and re-migrate
forge migrate:status            # Show migration status
forge db:seed                   # Seed database
forge db:wipe                   # Drop all tables

# Cache
forge cache:clear               # Clear application cache
forge cache:forget <key>        # Remove specific cache entry
forge config:cache              # Cache configuration
forge config:clear              # Clear config cache
forge route:cache               # Cache routes
forge route:clear               # Clear route cache

# Queue
forge queue:work                # Start queue worker
forge queue:retry <id>          # Retry failed job
forge queue:flush               # Delete all failed jobs
forge queue:restart             # Restart queue workers

# Development
forge serve                     # Start development server
forge tinker                    # Interactive REPL
forge route:list                # List all routes
forge schedule:run              # Run scheduled tasks
forge schedule:list             # List scheduled tasks

# Testing
forge test                      # Run tests
forge test --coverage           # Run tests with coverage
```

---

## Service Container

Dependency injection container for managing services.

### Features

- **Auto-wiring**: Automatic dependency resolution
- **Singletons**: Singleton service registration
- **Interfaces**: Bind interfaces to implementations
- **Contextual Binding**: Different bindings per context
- **Service Providers**: Organize service registration

### Example

```rust
use rf::Container;

// Register service
let container = Container::new();
container.singleton(|| Database::connect());
container.bind(|| EmailService::new());

// Resolve service
let db: Arc<Database> = container.resolve()?;

// Bind interface to implementation
container.bind_interface::<dyn Cache, RedisCache>();

// Service provider
pub struct AppServiceProvider;

impl ServiceProvider for AppServiceProvider {
    fn register(&self, container: &Container) {
        container.singleton(|| Database::connect());
        container.bind(|| Cache::redis());
    }

    fn boot(&self) {
        // Bootstrap services
    }
}
```

---

## Testing

Comprehensive testing utilities.

### Features

- **Unit Tests**: Test individual components
- **Integration Tests**: Test feature workflows
- **HTTP Tests**: Test API endpoints
- **Database Tests**: Test with test database
- **Mocking**: Mock dependencies
- **Factories**: Generate test data
- **Assertions**: Rich assertion library

### Example

```rust
use rf::{TestCase, DatabaseTestCase};

#[tokio::test]
async fn test_user_registration() {
    let mut test = TestCase::new();

    let response = test.post("/auth/register", json!({
        "email": "test@example.com",
        "name": "Test User",
        "password": "password123"
    }));

    response.assert_status(201);
    response.assert_json_contains(json!({
        "user": {
            "email": "test@example.com"
        }
    }));

    // Verify in database
    let user = User::find()
        .filter(User::Column::Email.eq("test@example.com"))
        .one(&test.db())?
        .unwrap();

    assert_eq!(user.name, "Test User");
}
```

---

## Next Steps

- **[API Documentation](API-Documentation)** - Detailed API reference
- **[Examples](Examples)** - Code examples for each feature
- **[Quick Start](Quick-Start)** - Build your first app
- **[Migration Guide](Migration-Guide)** - Migrate from other frameworks

---

*Have a feature request? Open an issue on [GitHub](https://github.com/Chregu12/RustForge/issues).*
