# Phase 23: Laravel Helper Macros

**Version 1.0.4** - December 24, 2025

Phase 23 introduces powerful macros that simplify common development tasks, making RustForge even more Laravel-like and developer-friendly.

## Overview

| Macro | Purpose | Keyboard Friendly |
|-------|---------|------------------|
| `routes!` | Define routes without `\|\|` pipes | Yes (German keyboard!) |
| `migration!` | Database migrations in few lines | N/A |
| `request!` | Form validation structs | N/A |
| `send_mail!` | Email sending simplified | N/A |
| `dispatch!` | Event dispatching | N/A |
| `job!` | Background job definition | N/A |
| `cache!` remember | Lazy caching with closures | N/A |

## Installation

All macros are included in the `rf` crate:

```toml
[dependencies]
rf = "1.0.4"
```

```rust
use rf::prelude::*;
// Or specific imports:
use rf::{routes, migration, request, send_mail, dispatch, job};
```

---

## routes! Macro

**Problem solved:** The `||` closure syntax is difficult to type on German keyboards (requires AltGr+< twice).

### Basic Syntax

```rust
use rf::routes;

routes! {
    get "/" => home_controller::index,
    get "/about" => home_controller::about,
    post "/contact" => contact_controller::store,
    put "/users/:id" => user_controller::update,
    delete "/users/:id" => user_controller::destroy,
}
```

### With Middleware

```rust
routes! {
    // Public routes
    get "/" => home_controller::index,
    get "/login" => auth_controller::show_login,
    post "/login" => auth_controller::login,

    // Protected routes
    middleware ["auth"] {
        get "/dashboard" => dashboard_controller::index,
        get "/profile" => profile_controller::show,
        put "/profile" => profile_controller::update,
    }

    // Admin routes
    middleware ["auth", "admin"] {
        get "/admin" => admin_controller::index,
        delete "/admin/users/:id" => admin_controller::delete_user,
    }
}
```

### With Prefix

```rust
routes! {
    prefix "/api/v1" {
        get "/users" => api::users::index,
        post "/users" => api::users::store,
        get "/users/:id" => api::users::show,
        put "/users/:id" => api::users::update,
        delete "/users/:id" => api::users::destroy,
    }

    prefix "/api/v2" {
        get "/users" => api::v2::users::index,
    }
}
```

### Combined Middleware and Prefix

```rust
routes! {
    middleware ["api", "throttle:60"] {
        prefix "/api" {
            get "/status" => api::status,

            middleware ["auth:sanctum"] {
                get "/user" => api::current_user,
                post "/logout" => api::logout,
            }
        }
    }
}
```

---

## migration! Macro

**Problem solved:** Laravel migrations are 50+ lines of PHP. With this macro, it's just a few lines.

### Create Table

```rust
use rf::migration;

migration! {
    create_users_table {
        id: bigint primary autoincrement,
        email: string(255) unique not_null,
        name: string(100) not_null,
        password: string(255) not_null,
        email_verified_at: timestamp nullable,
        remember_token: string(100) nullable,
        created_at: timestamp default_now,
        updated_at: timestamp nullable,
    }
}

migration! {
    create_posts_table {
        id: bigint primary autoincrement,
        user_id: bigint not_null references("users", "id"),
        title: string(255) not_null,
        slug: string(255) unique not_null,
        body: text not_null,
        published_at: timestamp nullable,
        created_at: timestamp default_now,
        updated_at: timestamp nullable,
    }
}
```

### Modify Table

```rust
migration! {
    add_role_to_users {
        add role: string(50) default "user",
        add is_admin: boolean default false,
        add avatar_url: string(500) nullable,
    }
}

migration! {
    update_posts_table {
        add view_count: integer default 0,
        add featured: boolean default false,
        drop legacy_field,
        rename old_column => new_column,
    }
}
```

### Field Types

| Type | Syntax | Description |
|------|--------|-------------|
| `bigint` | `id: bigint` | 64-bit integer |
| `integer` | `count: integer` | 32-bit integer |
| `smallint` | `status: smallint` | 16-bit integer |
| `boolean` | `active: boolean` | True/false |
| `string(n)` | `name: string(100)` | VARCHAR(n) |
| `text` | `body: text` | Long text |
| `timestamp` | `created_at: timestamp` | Datetime |
| `date` | `birth_date: date` | Date only |
| `json` | `metadata: json` | JSON data |
| `uuid` | `uuid: uuid` | UUID |

### Field Modifiers

| Modifier | Description |
|----------|-------------|
| `primary` | Primary key |
| `autoincrement` | Auto-increment |
| `unique` | Unique constraint |
| `not_null` | NOT NULL |
| `nullable` | NULL allowed |
| `default value` | Default value |
| `default_now` | Default CURRENT_TIMESTAMP |
| `references("table", "column")` | Foreign key |

---

## request! Macro

**Problem solved:** Define form validation structs with clean, readable syntax.

### Basic Usage

```rust
use rf::request;

request! {
    CreateUserRequest {
        email: email,
        name: length(3, 50),
        password: length(8) + uppercase + number,
        age: range(18, 120) | optional,
    }
}

// Usage:
let request = CreateUserRequest {
    email: "john@example.com".into(),
    name: "John".into(),
    password: "SecurePass123".into(),
    age: Some("25".into()),
};

match request.validate() {
    Ok(()) => println!("Valid!"),
    Err(errors) => println!("Errors: {:?}", errors),
}
```

### Validation Rules

| Rule | Syntax | Description |
|------|--------|-------------|
| Email | `email` | Valid email format |
| Length | `length(min)` or `length(min, max)` | String length |
| Range | `range(min, max)` | Numeric range |
| Uppercase | `uppercase` | Contains uppercase |
| Number | `number` | Contains digit |
| Optional | `\| optional` | Field is optional |

### Combining Rules

Use `+` to require all rules:
```rust
password: length(8) + uppercase + number,  // All required
```

Use `|` for modifiers:
```rust
age: range(18, 120) | optional,  // Optional with range validation
```

---

## send_mail! Macro

**Problem solved:** Send emails without verbose Mail facade chains.

### Simple Email

```rust
use rf::send_mail;

send_mail!(
    to = "user@example.com",
    subject = "Welcome to RustForge!",
    body = "Thanks for joining us!",
);
```

### With Template

```rust
send_mail!(
    to = "user@example.com",
    subject = "Order Confirmation",
    template = "emails.order_confirmation",
    data = order_data,
);
```

### With Attachments

```rust
send_mail!(
    to = "user@example.com",
    subject = "Your Invoice",
    template = "emails.invoice",
    data = invoice_data,
    attach = "/path/to/invoice.pdf",
);
```

### Queue Email

```rust
send_mail!(
    to = "user@example.com",
    subject = "Weekly Newsletter",
    template = "emails.newsletter",
    data = newsletter_data,
    queue,  // Send via queue instead of immediately
);
```

### All Options

| Option | Type | Description |
|--------|------|-------------|
| `to` | String | Recipient email |
| `subject` | String | Email subject |
| `body` | String | Plain text body |
| `template` | String | Template name |
| `data` | Any (Serialize) | Template data |
| `attach` | String | Attachment path |
| `queue` | Flag | Send via queue |

---

## dispatch! Macro

**Problem solved:** Dispatch events with clean syntax.

### Named Events

```rust
use rf::dispatch;

// Simple event
dispatch!(user.registered, user_id = 1, email = "john@example.com");

// Order event
dispatch!(order.placed, order_id = 123, total = 99.99, items = 3);

// With delay (seconds)
dispatch!(order.shipped, order_id = 123, delay = 3600);
```

### Struct Events

```rust
// Define event struct
#[derive(Serialize)]
struct UserRegistered {
    user_id: i64,
    email: String,
}

// Dispatch
dispatch!(UserRegistered {
    user_id: 1,
    email: "john@example.com".into()
});

// Delayed dispatch
dispatch!(delay: 3600, OrderShipped { order_id: 123 });
```

---

## job! Macro

**Problem solved:** Define background jobs declaratively.

### Basic Job

```rust
use rf::job;

job! {
    SendWelcomeEmail(to: String, name: String) {
        Mail::to(&self.to)
            .subject("Welcome!")
            .body(&format!("Hello {}!", self.name))
            .send()
            .await
    }
}

// Dispatch the job:
SendWelcomeEmail::new("user@example.com".into(), "John".into())
    .dispatch()
    .await?;
```

### With Options

```rust
job! {
    ProcessVideo(video_id: i64, resolution: String) {
        let video = Video::find(self.video_id).await?;
        video.transcode(&self.resolution).await?;
        Ok(())
    }

    retries = 5,
    timeout = 600,
    queue = "video-processing",
    backoff = [60, 300, 900],
}
```

### Job Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `retries` | u32 | 3 | Max retry attempts |
| `timeout` | u64 | 60 | Timeout in seconds |
| `queue` | &str | "default" | Queue name |
| `backoff` | [u64] | [60] | Retry delays in seconds |

---

## cache! Remember Pattern

**Problem solved:** Cache computation results with lazy evaluation.

### Remember with TTL

```rust
use rf::cache;

// Cache for 1 hour (3600 seconds)
let users = cache!(remember: "all_users", 3600, || {
    User::all().await
});

// Cache API response
let weather = cache!(remember: "weather_data", 300, || {
    fetch_weather_api().await
});
```

### Remember Forever

```rust
// Cache permanently (until manually cleared)
let config = cache!(remember_forever: "app_config", || {
    load_configuration()
});

// Cache static data
let countries = cache!(remember_forever: "countries_list", || {
    Country::all().await
});
```

### Existing Cache Operations

The cache! macro also supports:

```rust
// Get value
let value = cache!(get "key");
let value = cache!(get "key", default_value);

// Put value
cache!(put: "key", value, 3600);

// Put forever
cache!(forever: "key", value);

// Check existence
if cache!(has: "key") { ... }

// Remove
cache!(forget: "key");

// Clear all
cache!(flush);
```

---

## Complete Example

Here's a complete example combining multiple macros:

```rust
use rf::prelude::*;

// Define migrations
migration! {
    create_orders_table {
        id: bigint primary autoincrement,
        user_id: bigint not_null references("users", "id"),
        total: integer not_null,
        status: string(50) default "pending",
        created_at: timestamp default_now,
    }
}

// Define validation
request! {
    CreateOrderRequest {
        user_id: range(1, 999999999),
        items: length(1),
    }
}

// Define background job
job! {
    ProcessOrder(order_id: i64) {
        let order = Order::find(self.order_id).await?;
        order.process().await?;

        // Send confirmation email
        send_mail!(
            to = order.user.email,
            subject = "Order Confirmed",
            template = "emails.order_confirmed",
            data = order,
        );

        // Dispatch event
        dispatch!(order.processed, order_id = self.order_id);

        Ok(())
    }

    retries = 3,
    timeout = 120,
}

// Define routes
routes! {
    get "/" => home_controller::index,

    middleware ["auth"] {
        prefix "/orders" {
            get "/" => order_controller::index,
            post "/" => order_controller::store,
            get "/:id" => order_controller::show,
        }
    }
}

// Controller
mod order_controller {
    pub async fn store(req: Request) -> Response {
        let data: CreateOrderRequest = req.validate()?;

        let order = Order::create(data).await?;

        // Queue the processing job
        ProcessOrder::new(order.id).dispatch().await?;

        Response::json(order)
    }
}
```

---

## See Also

- [Laravel Syntax](Laravel-Syntax) - Overview of Laravel-style syntax
- [Quick Start](Quick-Start) - Get started with RustForge
- [API Documentation](API-Documentation) - Full API reference
- [Phase 22 New Packages](Phase-22-New-Packages) - rf-pest, rf-cashier, rf-mcp, rf-nightwatch

---

*Last updated: December 24, 2025*
