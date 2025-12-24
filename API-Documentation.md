# API Documentation

Comprehensive API documentation for RustForge v1.0.0.

## Core Modules

### rf-core

The core framework module providing application bootstrapping and lifecycle management.

```rust
use rf::Application;

// Create application
let app = Application::new();

// Configure application
let app = Application::builder()
    .env_file(".env")
    .log_level(LogLevel::Info)
    .build()?;

// Run application
app.run()?;
```

**Key Types:**
- `Application` - Main application container
- `Config` - Configuration management
- `Environment` - Environment variable access

---

### rf-orm

Database ORM based on SeaORM with additional Laravel-like features.

#### Defining Models

```rust
use rf::prelude::*;
use serde::{Serialize, Deserialize};

#[derive(Clone, Debug, PartialEq, DeriveEntityModel, Serialize, Deserialize)]
#[sea_orm(table_name = "users")]
pub struct Model {
    #[sea_orm(primary_key)]
    pub id: i32,

    #[sea_orm(unique)]
    pub email: String,

    pub name: String,

    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}

#[derive(Copy, Clone, Debug, EnumIter, DeriveRelation)]
pub enum Relation {
    #[sea_orm(has_many = "super::post::Entity")]
    Posts,
}

impl ActiveModelBehavior for ActiveModel {}
```

#### Query Builder

```rust
// Find all
let users = User::find().all(&db)?;

// Find by primary key
let user = User::find_by_id(1).one(&db)?;

// Filtering
let active_users = User::find()
    .filter(User::Column::Active.eq(true))
    .order_by_asc(User::Column::Name)
    .all(&db)?;

// Pagination
let page = User::find()
    .paginate(&db, 20)
    .fetch_page(0)?;

// Relationships
let user_with_posts = User::find_by_id(1)
    .find_with_related(Post::Entity)
    .all(&db)?;
```

#### Creating & Updating (Laravel-Style CRUD Macros)

**New in v1.0.3**: Use CRUD macros - no `json!()`, no `.await`!

```rust
use rf::prelude::*;

// ✅ CLEANEST: CRUD Macros (no json!, no .await!)
update!(User, 1, name = "John Doe");
create!(User, name = "John", email = "john@example.com");
let user = find!(User, 1);
delete!(User, 1);

// Also works: Struct-based (type-safe!)
#[derive(Serialize)]
struct NewUser { name: String, email: String }

User::create(NewUser {
    name: "John".into(),
    email: "john@example.com".into(),
}).await?;

// Also works: json! macro (backward compatible)
User::create(serde_json::json!({
    "name": "John",
    "email": "john@example.com"
})).await?;
```

**Available CRUD Macros:**

| Macro | Syntax | Equivalent |
|-------|--------|------------|
| `update!` | `update!(Model, id, field = value)` | `Model::update_by_id(id, json!({...})).await` |
| `create!` | `create!(Model, field = value)` | `Model::create(json!({...})).await` |
| `find!` | `find!(Model, id)` | `Model::find(id).await` |
| `delete!` | `delete!(Model, id)` | `Model::destroy(id).await` |

#### SeaORM-Style (Alternative)

```rust
// Create
let user = User::ActiveModel {
    name: Set("John".to_string()),
    email: Set("john@example.com".to_string()),
    ..Default::default()
};
let user = user.insert(&db)?;

// Update
let mut user: User::ActiveModel = user.into();
user.name = Set("Jane".to_string());
let user = user.update(&db)?;

// Delete
user.delete(&db)?;
```

**Key Types:**
- `Entity` - Database entity
- `Model` - Data model
- `ActiveModel` - Mutable model for insert/update
- `Column` - Table columns enum
- `Relation` - Model relationships

---

### rf-http

HTTP routing and request/response handling.

#### Router (Laravel-style Route Facade)

```rust
use rf::{Route, Request, Response, Json};

// Basic routes with Laravel-style facade
Route::get("/", home);
Route::post("/users", create_user);
Route::put("/users/:id", update_user);
Route::delete("/users/:id", delete_user);

// Route parameters
Route::get("/users/:id", |Path(id): Path<i32>| {
    // Use id
});

// Route groups with middleware
Route::middleware(&["auth"]).group(|| {
    Route::get("/profile", get_profile);
    Route::post("/logout", logout);
});

// Prefix groups
Route::prefix("/api/v1").group(|| {
    Route::resource("/posts", PostController);
});

// Named routes
Route::get("/dashboard", dashboard).name("dashboard");

// Multiple middleware
Route::middleware(&["auth", "verified", "admin"]).group(|| {
    Route::get("/admin", admin_panel);
});
```

#### Request Handling

```rust
use rf::{Request, Json, Query, Path, Form};

// JSON body
fn create_user(Json(payload): Json<CreateUserRequest>) -> Result<Response> {
    // payload is deserialized
}

// Query parameters
fn list_users(Query(params): Query<ListParams>) -> Result<Response> {
    // params.page, params.limit
}

// Path parameters
fn get_user(Path(id): Path<i32>) -> Result<Response> {
    // id from URL
}

// Form data
fn submit_form(Form(data): Form<FormData>) -> Result<Response> {
    // data from form
}

// Request headers
fn handler(req: Request) -> Result<Response> {
    let auth_header = req.headers().get("Authorization");
}
```

#### Response Building

```rust
use rf::Response;

// JSON response
Response::json(data)

// With status code
Response::json(data).status(201)

// Plain text
Response::text("Hello, World!")

// HTML
Response::html("<h1>Hello</h1>")

// Redirect
Response::redirect("/login")

// No content
Response::no_content()

// Custom headers
Response::json(data)
    .header("X-Custom", "value")
    .status(200)
```

**Key Types:**
- `Router` - Route definition
- `Request` - HTTP request
- `Response` - HTTP response
- `Json<T>` - JSON extractor
- `Query<T>` - Query param extractor
- `Path<T>` - Path param extractor
- `Form<T>` - Form data extractor

---

### rf-auth

Authentication and authorization with Laravel-style Auth facade.

#### Auth Facade (Laravel-style)

```rust
use rf::{Auth, Hash};

// Login user (like Laravel's Auth::login)
Auth::login(user)?;

// Attempt login with credentials (like Laravel's Auth::attempt)
let credentials = json!({
    "email": "user@example.com",
    "password": "secret"
});
if Auth::attempt(credentials)? {
    println!("Login successful!");
}

// Check if authenticated
if Auth::check() {
    println!("User is logged in");
}

// Check if guest
if Auth::guest() {
    println!("User is not logged in");
}

// Get current user
if let Some(user) = Auth::user::<User>() {
    println!("Welcome, {}", user.name);
}

// Get user ID
if let Some(id) = Auth::id() {
    println!("User ID: {}", id);
}

// Login with remember me
Auth::login_using_id(user_id, true)?;

// Check if via remember
if Auth::via_remember() {
    println!("Logged in via remember token");
}

// Logout
Auth::logout();

// Use specific guard
let api_guard = Auth::guard("api");
if api_guard.check() {
    println!("Authenticated on API guard");
}

// Role checks
if Auth::has_role("admin") {
    println!("User is admin");
}

if Auth::has_any_role(&["admin", "moderator"]) {
    println!("User has elevated privileges");
}
```

#### Password Hashing

```rust
use rf::Hash;

// Hash password
let hash = Hash::make("password123")?;

// Verify password
let is_valid = Hash::check("password123", &hash)?;
```

#### Protect Routes

```rust
use rf::Route;

// Protect routes with auth middleware
Route::middleware(&["auth"]).group(|| {
    Route::get("/profile", get_profile);
    Route::post("/logout", logout);
});
```

**Key Types:**
- `Auth` - Laravel-style authentication facade
- `Hash` - Password hashing
- `Guard` - Authentication guard

---

### rf-validation

Input validation framework.

#### Validation Rules

```rust
use rf::{Validate, ValidationRule};

#[derive(Debug, Deserialize, Validate)]
pub struct CreateUserRequest {
    #[validate(email)]
    pub email: String,

    #[validate(length(min = 3, max = 50))]
    pub name: String,

    #[validate(length(min = 8), regex = "^(?=.*[A-Z])(?=.*[0-9]).*$")]
    pub password: String,

    #[validate(confirmed)]
    pub password_confirmation: String,

    #[validate(range(min = 18, max = 120))]
    pub age: u8,
}

// Validate
let result = request.validate();
match result {
    Ok(_) => { /* Valid */ }
    Err(errors) => { /* Handle errors */ }
}
```

#### Custom Validators

```rust
use rf::{Validator, ValidationError};

pub struct UniqueEmail;

impl Validator for UniqueEmail {
    async fn validate(&self, value: &str, _context: &Context) -> Result<(), ValidationError> {
        let exists = User::find()
            .filter(User::Column::Email.eq(value))
            .count(&db)? > 0;

        if exists {
            return Err(ValidationError::new("email_exists", "Email already registered"));
        }

        Ok(())
    }
}
```

**Key Types:**
- `Validate` - Validation trait
- `Validator` - Custom validator trait
- `ValidationError` - Validation error
- `ValidationResult` - Validation result

---

### rf-cache

Caching layer with Laravel-style Cache facade.

#### Basic Usage (Laravel-style)

```rust
use rf::{Cache, Duration};

// Put value in cache
Cache::put("key", &"value", Duration::from_secs(3600))?;

// Get value from cache
let value: Option<String> = Cache::get("key")?;

// Check if key exists
if Cache::has("key")? {
    println!("Key exists");
}

// Remember (cache with closure) - like Laravel's Cache::remember
let users = Cache::remember("users:all", Duration::from_secs(3600), || {
    Ok(User::find().all(&db))
})?;

// Remember forever
let settings = Cache::remember_forever("settings", || {
    Ok(load_settings())
})?;

// Store forever (no expiration)
Cache::forever("key", &"value")?;

// Add only if doesn't exist
let added = Cache::add("unique_key", &"value", Duration::from_secs(60))?;

// Pull: get and delete
let value: Option<String> = Cache::pull("temp_key")?;

// Forget (delete single key)
Cache::forget("key")?;

// Flush all cache
Cache::flush()?;

// Increment/decrement counters
Cache::increment("counter", 1)?;
Cache::decrement("counter", 1)?;
```

#### Cache Tags

```rust
use rf::{Cache, Duration};

// Create tagged cache
let tagged = Cache::tags(&["users", "posts"]);
tagged.set("key", &"value", Duration::from_secs(3600))?;

// Flush all entries with specific tag
Cache::tags(&["users"]).flush()?;
```

**Key Types:**
- `Cache` - Laravel-style cache facade
- `TaggedCache` - Tagged cache operations

---

### rf-queue & rf-jobs

Background job processing.

#### Defining Jobs

```rust
use rf::{Job, JobContext};
use serde::{Serialize, Deserialize};

#[derive(Debug, Serialize, Deserialize)]
pub struct SendEmailJob {
    pub to: String,
    pub subject: String,
    pub body: String,
}

#[async_trait]
impl Job for SendEmailJob {
    async fn handle(&self, _ctx: &JobContext) -> Result<(), Error> {
        // Send email
        Mail::to(&self.to)
            .subject(&self.subject)
            .body(&self.body)
            .send()?;

        Ok(())
    }

    fn max_tries(&self) -> u32 {
        3
    }

    fn timeout(&self) -> u64 {
        60
    }
}
```

#### Dispatching Jobs

```rust
use rf::Queue;

// Dispatch immediately
Queue::push(SendEmailJob {
    to: "user@example.com".to_string(),
    subject: "Hello".to_string(),
    body: "Welcome!".to_string(),
})?;

// Delay (in seconds)
Queue::later(60, job)?;

// Specific queue
Queue::on("emails").push(job)?;

// Chain jobs
Queue::chain(vec![
    Box::new(job1),
    Box::new(job2),
    Box::new(job3),
])?;
```

**Key Types:**
- `Job` - Job trait
- `Queue` - Queue facade
- `QueueManager` - Queue manager
- `JobContext` - Job execution context

---

### rf-mail

Email sending.

#### Sending Emails

```rust
use rf::Mail;

// Simple email
Mail::to("user@example.com")
    .subject("Welcome!")
    .body("Welcome to RustForge!")
    .send()?;

// With template
Mail::to("user@example.com")
    .subject("Order Confirmation")
    .view("emails.order", json!({
        "order_id": 12345
    }))
    .send()?;

// With attachment
Mail::to("user@example.com")
    .subject("Invoice")
    .attach("/path/to/invoice.pdf")
    .send()?;

// Multiple recipients
Mail::to("user1@example.com")
    .cc("user2@example.com")
    .bcc("admin@example.com")
    .subject("Newsletter")
    .send()?;

// Queue email
Mail::to("user@example.com")
    .subject("Welcome")
    .queue()?;
```

**Key Types:**
- `Mail` - Mail facade
- `Mailable` - Mailable trait
- `MailDriver` - Mail driver trait

---

### rf-storage

File storage with Laravel-style Storage facade.

#### File Operations (Laravel-style)

```rust
use rf::Storage;

// Put file (uses default disk)
Storage::put("path/to/file.txt", contents)?;

// Get file
let contents = Storage::get("path/to/file.txt")?;

// Delete file
Storage::delete("path/to/file.txt")?;

// Check existence
if Storage::exists("path/to/file.txt")? {
    println!("File exists");
}

// Use specific disk
Storage::disk("s3").put("uploads/photo.jpg", contents)?;
let contents = Storage::disk("s3").get("uploads/photo.jpg")?;

// Copy file
Storage::copy("old.txt", "new.txt")?;

// Move file
Storage::move_file("old.txt", "new.txt")?;

// File info
let size = Storage::size("path/to/file.txt")?;
let modified = Storage::last_modified("path/to/file.txt")?;
```

#### Directory Operations

```rust
use rf::Storage;

// List files in directory
let files = Storage::files("directory/")?;

// List all files (recursive)
let all_files = Storage::all_files("directory/")?;

// List directories
let dirs = Storage::directories("directory/")?;
```

#### Temporary URLs

```rust
// Generate signed URL (1 hour)
let url = Storage::disk("s3")
    .temporary_url("private/file.pdf", 3600)?;
```

**Key Types:**
- `Storage` - Laravel-style storage facade
- `Disk` - Storage disk interface

---

## Middleware

### Available Middleware

```rust
use rf::middleware;

// Authentication
router.use_middleware(middleware::auth());

// CORS
router.use_middleware(middleware::cors());

// Rate limiting
router.use_middleware(middleware::rate_limit(60, 60)); // 60 req/min

// Logging
router.use_middleware(middleware::logger());

// CSRF protection
router.use_middleware(middleware::csrf());

// Compression
router.use_middleware(middleware::compress());
```

### Custom Middleware

```rust
use rf::{Middleware, Request, Response, Next};

pub struct CustomMiddleware;

#[async_trait]
impl Middleware for CustomMiddleware {
    async fn handle(&self, req: Request, next: Next) -> Result<Response> {
        // Before request
        println!("Before: {}", req.uri());

        let response = next.run(req)?;

        // After request
        println!("After: {}", response.status());

        Ok(response)
    }
}
```

---

## Error Handling

### Error Types

```rust
use rf::Error;

// Application errors
pub enum Error {
    NotFound(String),
    BadRequest(String),
    Unauthorized(String),
    Forbidden(String),
    InternalError(String),
    ValidationError(ValidationErrors),
    DatabaseError(DbErr),
}

// Convert to HTTP response
impl Into Response> for Error {
    fn into_response(self) -> Response {
        match self {
            Error::NotFound(msg) => Response::json(json!({
                "error": msg
            })).status(404),
            Error::BadRequest(msg) => Response::json(json!({
                "error": msg
            })).status(400),
            // ...
        }
    }
}
```

---

## Configuration

### Environment Variables

```env
# Application
APP_NAME=MyApp
APP_ENV=production
APP_DEBUG=false
APP_URL=https://example.com

# Database
DATABASE_URL=postgres://user:pass@localhost/db

# Cache
CACHE_DRIVER=redis
REDIS_URL=redis://localhost:6379

# Queue
QUEUE_DRIVER=redis

# Mail
MAIL_DRIVER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=username
MAIL_PASSWORD=password

# Storage
FILESYSTEM_DRIVER=s3
AWS_ACCESS_KEY_ID=key
AWS_SECRET_ACCESS_KEY=secret
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=bucket
```

### Accessing Config

```rust
use rf::Config;

let app_name = Config::get("app.name")?;
let database_url = Config::get("database.url")?;
let debug = Config::get("app.debug").unwrap_or(false);
```

---

## Testing

### HTTP Testing

```rust
use rf::TestCase;

#[tokio::test]
async fn test_user_registration() {
    let test = TestCase::new();

    let response = test.post("/auth/register", json!({
        "email": "test@example.com",
        "name": "Test User",
        "password": "password123"
    }));

    response.assert_status(201);
    response.assert_json(json!({
        "email": "test@example.com"
    }));
}
```

### Database Testing

```rust
use rf::DatabaseTestCase;

#[tokio::test]
async fn test_user_creation() {
    let test = DatabaseTestCase::new();

    let user = User::factory()
        .create(&test.db())?;

    assert_eq!(user.email, "test@example.com");
}
```

---

## Laravel-Style Macros (Phase 21)

RustForge includes powerful macros that provide Laravel-like syntax for common tasks.

### routes! Macro

Define routes without the pipe operator (German keyboard friendly).

**Syntax:**
```rust
routes! {
    METHOD "path" => handler_function,

    middleware ["middleware1", "middleware2"] {
        METHOD "path" => handler,
    }

    prefix "/prefix" {
        METHOD "path" => handler,
    }
}
```

**Methods:** `get`, `post`, `put`, `patch`, `delete`, `options`, `any`

**Example:**
```rust
use rf::prelude::*;

routes! {
    get "/posts" => post_controller::index,
    post "/posts" => post_controller::store,
    get "/posts/{id}" => post_controller::show,
    put "/posts/{id}" => post_controller::update,
    delete "/posts/{id}" => post_controller::destroy,

    middleware ["auth"] {
        get "/profile" => profile::show,
        put "/profile" => profile::update,
    }

    prefix "/api/v1" {
        get "/users" => api::users::index,
        post "/users" => api::users::store,
    }
}
```

---

### migration! Macro

Create database migrations with Laravel-style DSL syntax.

**Syntax:**
```rust
migration! {
    create_table table_name {
        column_name: type [modifiers] [= default_value],
        ...
    }
}
```

**Column Types:**
- `primary` - Auto-incrementing primary key
- `string` - String/VARCHAR column
- `integer` / `i32` / `i64` - Integer column
- `bool` / `boolean` - Boolean column
- `timestamps` - Creates created_at and updated_at columns

**Modifiers:**
- `unique` - Adds unique constraint (string only)
- `nullable` - Allows NULL values
- `= "default"` - Sets default value

**Example:**
```rust
use rf::prelude::*;

migration! {
    create_table users {
        id: primary,
        email: string unique,
        name: string,
        password: string,
        role: string = "user",
        active: bool = true,
        bio: string nullable,
        timestamps,
    }
}

migration! {
    create_table posts {
        id: primary,
        user_id: integer,
        title: string,
        slug: string unique,
        content: string,
        published: bool = false,
        view_count: integer = 0,
        timestamps,
    }
}
```

---

### request! Macro

Define form request validation with Laravel-style syntax.

**Syntax:**
```rust
request! {
    RequestName {
        field_name: rule1(params) + rule2 + rule3,
        optional_field: rule | optional,
    }
}
```

**Validation Rules:**
- `email` - Valid email format
- `length(min)` - Minimum length
- `length(min, max)` - Length between min and max
- `range(min, max)` - Numeric range
- `uppercase` - Must contain uppercase letter
- `number` - Must contain number
- `optional` - Field is optional

**Example:**
```rust
use rf::prelude::*;

request! {
    CreateUser {
        email: email,
        name: length(3, 50),
        password: length(8) + uppercase + number,
        age: range(18, 120) | optional,
    }
}

request! {
    UpdatePost {
        title: length(5, 200),
        content: length(50),
        category_id: range(1, 100),
        published: optional,
    }
}

// Usage in handler
pub async fn store(Json(payload): Json<CreateUser>) -> Result<Response, Error> {
    payload.validate()?;  // Returns Err if validation fails

    // Create user...
    Ok(Response::json(user))
}
```

---

### send_mail! Macro

Send emails with Laravel-style syntax.

**Syntax:**
```rust
send_mail!(
    to = "email",
    subject = "subject",
    body = "body",              // Simple text body
    template = "template.path", // Or use template
    data = data_object,         // Template data
    attach = "/path/to/file",   // Attachment
    queue,                      // Queue instead of sending immediately
);
```

**Options:**
- `to` - Recipient email address (required)
- `subject` - Email subject line (required)
- `body` - Plain text email body
- `template` - Template path (alternative to body)
- `data` - Data passed to template
- `attach` - File path to attach
- `queue` - Queue the email instead of sending immediately

**Example:**
```rust
use rf::prelude::*;

// Simple email
send_mail!(
    to = "user@example.com",
    subject = "Welcome!",
    body = "Thanks for joining RustForge!"
);

// With template and data
send_mail!(
    to = &user.email,
    subject = "Order Confirmation",
    template = "emails.order",
    data = json!({
        "order_id": order.id,
        "total": order.total,
        "items": order.items
    })
);

// With attachment and queue
send_mail!(
    to = "customer@example.com",
    subject = "Your Invoice",
    template = "emails.invoice",
    data = invoice_data,
    attach = "/tmp/invoice.pdf",
    queue,
);
```

---

### dispatch! Macro

Dispatch events to listeners with Laravel-style syntax.

**Syntax:**
```rust
// Dispatch event struct
dispatch!(EventStruct { field: value, ... });

// Dispatch named event
dispatch!(event.name, field = value, ...);

// Delayed dispatch
dispatch!(delay: seconds, EventStruct { ... });
```

**Example:**
```rust
use rf::prelude::*;

// Dispatch with struct
dispatch!(UserRegistered {
    user_id: user.id,
    email: user.email.clone(),
    registered_at: Utc::now()
});

// Dispatch with named event
dispatch!(order.shipped, order_id = 123, tracking_number = "ABC123");

// Delayed dispatch (after 1 hour)
dispatch!(delay: 3600, OrderReminder {
    order_id: order.id,
    customer_email: customer.email
});

// Event definition
pub struct UserRegistered {
    pub user_id: i64,
    pub email: String,
    pub registered_at: DateTime<Utc>,
}

// Event handler
#[async_trait]
impl EventHandler for SendWelcomeEmailListener {
    async fn handle(&self, event: &UserRegistered) -> Result<(), Error> {
        send_mail!(
            to = &event.email,
            subject = "Welcome!",
            template = "emails.welcome",
            queue
        );
        Ok(())
    }
}
```

---

### job! Macro

Define background jobs with automatic retry logic.

**Syntax:**
```rust
job! {
    JobName(field1: Type1, field2: Type2, ...) {
        // Job implementation
        // Access fields with self.field1, self.field2, etc.
    }

    retries = 3,           // Number of retry attempts
    timeout = 300,         // Timeout in seconds
    backoff = [60, 300],   // Backoff delays in seconds
    queue = "queue-name",  // Queue name
}
```

**Options:**
- `retries` - Maximum retry attempts (default: 0)
- `timeout` - Job timeout in seconds (default: unlimited)
- `backoff` - Array of backoff delays between retries in seconds
- `queue` - Queue name to use (default: "default")

**Example:**
```rust
use rf::prelude::*;

job! {
    SendWelcomeEmail(user_id: i64, email: String, name: String) {
        send_mail!(
            to = &self.email,
            subject = "Welcome to RustForge!",
            template = "emails.welcome",
            data = json!({
                "name": &self.name,
                "user_id": self.user_id
            }),
            queue,
        );

        Log::info(&format!("Sent welcome email to {}", &self.email));

        Ok(())
    }

    retries = 3,
    timeout = 60,
    backoff = [30, 60, 120],
    queue = "emails",
}

job! {
    ProcessVideo(video_id: i64, resolution: String) {
        let video = Video::find(self.video_id).await?;
        video.process(&self.resolution).await?;

        // Update database
        update!(Video, self.video_id,
            status = "processed",
            processed_at = Utc::now()
        );

        Ok(())
    }

    queue = "video-processing",
    retries = 5,
    timeout = 3600,
}

// Dispatch jobs
SendWelcomeEmail {
    user_id: 1,
    email: "user@example.com".into(),
    name: "John Doe".into(),
}
.dispatch()?;

ProcessVideo {
    video_id: 42,
    resolution: "1080p".into(),
}
.dispatch()?;
```

---

### cache! Macro

Cache operations with remember pattern support.

**Syntax:**
```rust
// Get from cache
cache!("key")
cache!("key", default_value)

// Put in cache
cache!(put: "key", value, ttl_seconds)

// Remember pattern
cache!(remember: "key", Duration, || async { compute_value() })
cache!(remember_forever: "key", || async { compute_value() })

// Other operations
cache!(forget: "key")
cache!(has: "key")
cache!(flush)
cache!(forever: "key", value)
```

**Example:**
```rust
use rf::prelude::*;

// Simple get with default
let user = cache!("user:123", User::default());

// Put with TTL (1 hour)
cache!(put: "user:123", user_data, 3600);

// Remember pattern - cache result of expensive operation
let popular_posts = cache!(
    remember: "posts:popular",
    Duration::from_secs(300),
    || async {
        DB::table("posts")
            .where("published", true)
            .order_by_desc("views")
            .limit(10)
            .get()
    }
);

// Remember forever
let app_settings = cache!(
    remember_forever: "app:settings",
    || async {
        DB::table("settings").get()
    }
);

// Store forever (no expiration)
cache!(forever: "permanent_config", config);

// Forget (delete) cache entry
cache!(forget: "user:123");

// Check if cached
if cache!(has: "user:123") {
    println!("User data is cached");
}

// Flush all cache
cache!(flush);
```

---

## Next Steps

- **[Features](Features)** - Explore all features
- **[Examples](Examples)** - Code examples
- **[Quick Start](Quick-Start)** - Build your first app
- **[Migration Guide](Migration-Guide)** - Migrate from other frameworks

---

*For detailed documentation on specific modules, see the inline documentation in the source code.*
