# Phase 22: New Laravel Packages

This phase adds four new Laravel-inspired packages to RustForge:

- **rf-pest** - Expressive testing framework
- **rf-cashier** - Stripe billing integration
- **rf-mcp** - Model Context Protocol for AI integration
- **rf-nightwatch** - Application monitoring & health checks

---

## rf-pest - Testing Framework

Laravel Pest-style testing with expressive syntax.

### Installation

```toml
[dependencies]
rf-pest = "0.1"
```

### Usage

```rust
use rf::Pest;
use rf_pest::expect;

// Simple test
Pest::test("it adds numbers", || {
    let result = 2 + 2;
    expect(&result).to_equal(&4);
});

// BDD-style describe blocks
Pest::describe("Calculator", |ctx| {
    ctx.it("adds positive numbers", || {
        expect(&(1 + 1)).to_equal(&2);
    });

    ctx.it("handles zero", || {
        expect(&(0 + 5)).to_equal(&5);
    });
});

// Run all tests
Pest::run().execute();
```

### Expectations

```rust
expect(&value).to_equal(&expected);
expect(&boolean).to_be_true();
expect(&boolean).to_be_false();
expect(&option).to_be_some();
expect(&option).to_be_none();
expect(&string).to_contain("substring");
expect(&number).to_be_greater_than(&0);
expect(&number).to_be_less_than(&100);
expect(&vec).to_have_length(3);
```

---

## rf-cashier - Stripe Billing

Laravel Cashier-style Stripe integration.

### Installation

```toml
[dependencies]
rf-cashier = "0.1"
```

### Configuration

```rust
use rf_cashier::{Cashier, CashierConfig};

// Set up configuration
CashierConfig::new("sk_test_xxx", "pk_test_xxx")
    .webhook_secret("whsec_xxx")
    .currency("usd")
    .trial_days(14);
```

### Usage with Billable Models

```rust
use rf_cashier::{Billable, BillableExt};

// Implement Billable for your User model
impl Billable for User {
    fn billable_id(&self) -> i64 { self.id }
    fn billable_email(&self) -> &str { &self.email }
    fn stripe_id(&self) -> Option<&str> { self.stripe_id.as_deref() }
    // ... other methods
}

// Create subscriptions
let user = get_user();
user.new_subscription("default", "price_xxx")
    .trial_days(7)
    .create("pm_card_visa")
    .await?;

// Check subscription status
if user.subscribed("default").await? {
    println!("User is subscribed!");
}

// Create checkout session
let checkout = user.checkout("price_xxx")
    .success_url("https://example.com/success")
    .cancel_url("https://example.com/cancel")
    .create()
    .await?;

// Billing portal
let portal_url = user.billing_portal_url("https://example.com/account").await?;
```

### Webhooks

```rust
use rf_cashier::webhook_handler;
use axum::Router;

let app = Router::new()
    .route("/stripe/webhook", post(webhook_handler));
```

---

## rf-mcp - Model Context Protocol

AI integration using Model Context Protocol for connecting AI assistants.

### Installation

```toml
[dependencies]
rf-mcp = "0.1"
```

### Defining Tools

```rust
use rf::Mcp;
use rf_mcp::{ToolResult, McpResult};

// Register a tool
Mcp::tool("search_users")
    .description("Search for users by name")
    .string_param("query", "Search query", true)
    .number_param("limit", "Max results", false)
    .handler(|input| Box::pin(async move {
        let query = input["query"].as_str().unwrap_or("");
        // Search logic here...
        Ok(serde_json::json!({ "users": [] }))
    }))
    .register();
```

### Defining Resources

```rust
// Register a resource
Mcp::resource("user://{id}")
    .name("User Resource")
    .description("Fetch user by ID")
    .handler(|uri| async move {
        let id = extract_id(&uri);
        let user = get_user(id).await?;
        Ok(ResourceContent::json(&uri, serde_json::to_string(&user)?))
    })
    .register();
```

### Defining Prompts

```rust
// Register a prompt template
Mcp::prompt("summarize", "Please summarize the following content: {{content}}")
    .description("Summarize text content")
    .arg_description("content", "The text to summarize")
    .register();
```

### Running the Server

```rust
#[tokio::main]
async fn main() {
    // Register tools, resources, prompts...

    // Start the MCP server
    Mcp::serve().await.unwrap();
}
```

---

## rf-nightwatch - Monitoring

Application monitoring, health checks, metrics, and alerting.

### Installation

```toml
[dependencies]
rf-nightwatch = "0.1"
```

### Health Checks

```rust
use rf::Nightwatch;
use rf_nightwatch::CheckResult;

// Register health checks
Nightwatch::check("database", || async {
    match db_connection().await {
        Ok(_) => CheckResult::pass("Database connected"),
        Err(e) => CheckResult::fail(format!("Database error: {}", e)),
    }
}).register();

Nightwatch::check("redis", || async {
    CheckResult::pass("Redis available")
}).register();
```

### Metrics

```rust
// Counter
Nightwatch::counter("http_requests_total").increment();
Nightwatch::counter("api_calls").increment_by(5);

// Gauge
Nightwatch::gauge("active_connections").set(42.0);
Nightwatch::gauge("queue_size").increment();

// Histogram (for timings, sizes, etc.)
Nightwatch::histogram("response_time").record(0.125);
```

### Alerts

```rust
use rf_nightwatch::AlertLevel;

Nightwatch::alert("high_error_rate")
    .description("Error rate exceeded threshold")
    .critical()
    .when("error_rate > 0.05")
    .notify("email", "admin@example.com")
    .notify("slack", "#ops-alerts")
    .register();
```

### Event Recording

```rust
use rf_nightwatch::EventType;

Nightwatch::record(EventType::Request, "GET /api/users");
Nightwatch::record(EventType::Query, "SELECT * FROM users");
Nightwatch::record(EventType::Exception, "NullPointerException");
```

### HTTP Endpoints

Start the monitoring server:

```rust
// Standalone server
Nightwatch::serve("0.0.0.0:9090").await?;

// Or embed in your app
let app = Router::new()
    .merge(Nightwatch::router())
    .route("/", get(handler));
```

Available endpoints:
- `GET /health` - Full health check status
- `GET /ready` - Kubernetes readiness probe
- `GET /live` - Kubernetes liveness probe
- `GET /metrics` - All metrics
- `GET /events` - Recent events
- `GET /dashboard` - Full dashboard data
- `GET /checks` - List all registered checks

---

## Using with rf Crate

All new packages are available through the `rf` crate:

```rust
// Direct imports
use rf::{Pest, Cashier, Mcp, Nightwatch};

// Module imports
use rf::services::testing::*;      // rf-pest
use rf::services::payments::*;      // rf-cashier
use rf::services::ai::*;            // rf-mcp
use rf::services::monitoring::*;    // rf-nightwatch

// Prelude includes all facades
use rf::prelude::*;
```
