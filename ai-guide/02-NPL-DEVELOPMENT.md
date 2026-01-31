# 02 - NPL Development Guide

## Overview

This guide covers **developing NPL protocols** that will be used to generate the complete application. NPL (Noumena Protocol Language) is a security-oriented DSL for modeling business processes where authorization is a first-class primitive.

---

## 1. File Structure

```npl
package yourpackage              // Must be first line

use otherpackage.SomeType        // Imports (optional)

// Type definitions at package level (NOT inside protocols)
struct MyStruct { ... };
enum MyEnum { ... };

// Protocols
@api
protocol[party1, party2] MyProtocol(...) { ... };

// Package-level functions
function helperFunction() -> { ... };
```

---

## 2. Type System

### Primitive Types

| Type | Description | Example |
|------|-------------|---------|
| `Boolean` | true/false | `true`, `false` |
| `Number` | Arbitrary-precision decimal | `42`, `3.14` |
| `Text` | String (**NOT** `String`) | `"hello"` |
| `DateTime` | Date+time with timezone | `now()`, `dateTimeOf(2025, 1, 29, 12, 0, 0)` |
| `LocalDate` | Date without time | `localDateOf(2025, 1, 29)` |
| `Duration` | Time duration | `hours(2)`, `minutes(30)`, `seconds(10)` |
| `Period` | Calendar period | `days(7)`, `weeks(2)`, `months(1)`, `years(1)` |
| `Unit` | Void/no value | - |

### Collection Types

| Type | Constructor | Example |
|------|-------------|---------|
| `List<T>` | `listOf(...)` | `listOf(1, 2, 3)` |
| `Set<T>` | `setOf(...)` | `setOf("a", "b")` |
| `Map<K, V>` | `mapOf(...)` | `mapOf(Pair("key", 1))` |
| `Optional<T>` | `optionalOf(...)` | `optionalOf(42)`, `optionalOf<Number>()` |
| `Pair<A, B>` | `Pair(a, b)` | `Pair("name", 100)` |

### User-Defined Types

```npl
// Struct - immutable data structure (use commas, NO var keyword)
struct Address {
    street: Text,
    city: Text,
    zip: Number
};

// Enum - named variants
enum Status { Pending, Active, Completed, Cancelled };

// Union - polymorphic type
union PaymentResult { Success, Failure, Pending };

// Identifier - opaque typed ID
identifier OrderId;

// Symbol - number with unit
symbol usd;
symbol eur;
```

---

## 3. Protocol Structure

```npl
package mypackage

struct AuditEntry {
    timestamp: DateTime,
    action: Text,
    actor: Text
};

@api
protocol[editor, approver] Document(
    var content: Text,           // var = mutable, stored in protocol
    createdBy: Text              // no var = available only in init block
) {
    // Require clause (validation at instantiation)
    require(content.length() > 0, "Content cannot be empty");

    // States
    initial state draft;
    state inReview;
    final state approved;
    final state rejected;

    // Private fields (must be initialized)
    private var history: List<AuditEntry> = listOf<AuditEntry>();
    private var version: Number = 1;

    // Public fields (must be initialized)
    var lastModified: DateTime = now();

    // Init block (runs on instantiation)
    init {
        history = history.with(AuditEntry(
            timestamp = now(),
            action = "Created",
            actor = createdBy
        ));
    };

    // Protocol function
    function wordCount() returns Number -> content.length();

    // Permissions (see section 5)
    @api
    permission[editor] edit(newContent: Text) | draft {
        require(newContent.length() > 0, "Content required");
        content = newContent;
        version = version + 1;
        lastModified = now();
    };

    @api
    permission[editor] submitForReview() | draft {
        become inReview;
    };

    @api
    permission[approver] approve() | inReview {
        become approved;
    };

    @api
    permission[approver] reject(reason: Text) | inReview {
        history = history.with(AuditEntry(
            timestamp = now(),
            action = "Rejected: " + reason,
            actor = "approver"
        ));
        become rejected;
    };
};
```

---

## 4. Party Declarations

Parties in protocol signatures define **roles** in the system:

```npl
protocol[editor, approver, auditor] Document(...)
```

### Party Naming
- Can use any valid identifier: `editor`, `approver`, `pAdmin`, `pUser`
- The `p` prefix is optional convention, not required
- These map to Keycloak roles via party automation rules

### Party Operators in Permissions

| Operator | Name | Meaning |
|----------|------|---------|
| `[p]` | Single | Only this party can call |
| `[p1 \| p2]` | Unilateral (OR) | Either party can call |
| `[p1 & p2]` | Unanimous (AND) | Both must call together |
| `[*p]` | External | Non-signatory party |
| `[p1 & *p2]` | Mixed | Signatory + external |

```npl
// Either editor or approver can view
permission[editor | approver] view() returns Text {
    return content;
};

// Both buyer and seller must agree to finalize
permission[buyer & seller] finalize() {
    become completed;
};

// Any external party can read public info
permission[*reader] publicInfo() returns Text {
    return this.title;
};
```

---

## 5. Permissions

### Syntax (Order is STRICT)

```npl
@api
permission[party] actionName(param: Type) returns ReturnType | stateConstraint {
    // body
};
```

**Order**: `[party]` → `name(params)` → `returns Type` → `| state` → `{ body }`

### Examples

```npl
// Simple permission
@api
permission[editor] save() | draft {
    lastModified = now();
};

// With parameters and return
@api
permission[editor] updateTitle(newTitle: Text) returns Text | draft {
    require(newTitle.length() > 0, "Title required");
    var oldTitle = this.title;
    this.title = newTitle;
    return oldTitle;
};

// Multiple states allowed
@api
permission[approver] addComment(comment: Text) | draft, inReview {
    comments = comments.with(comment);
};
```

---

## 6. Obligations

Obligations are actions that **must** be completed by a deadline. They require `before` and `otherwise`.

```npl
obligation[approver] mustReview() before reviewDeadline | inReview {
    // This must happen before the deadline
    become reviewed;
} otherwise become expired;  // ONLY state transition allowed here
```

### Temporal Constraints

```npl
// Must happen before deadline
permission[p] earlyAction() before deadline { };

// Can only happen after start time
permission[p] lateAction() after startTime { };

// Only during a time window
permission[p] windowAction() between startTime and endTime { };
```

---

## 7. State Management

```npl
// State declarations
initial state created;      // Starting state
state processing;           // Intermediate state
state onHold;
final state completed;      // Terminal state (no further transitions)
final state cancelled;

// State transition
become processing;

// Checking current state
var current = this.activeState();  // Returns Optional<States>

// Comparing state (use getOrFail() to unwrap Optional)
if (activeState().getOrFail() == States.processing) {
    // ...
};

// All available states
MyProtocol.States.variants();  // Returns list of all states
```

---

## 8. Control Flow

### If-Else (semicolon after closing brace!)

```npl
if (condition) {
    doSomething();
};  // Semicolon required!

if (amount > 0) {
    process();
} else {
    reject();
};  // Semicolon required!

// If-else as expression
var status = if (amount > 0) "positive" else "negative";
```

### Match Expression (exhaustive)

```npl
var message = match(status) {
    Status.Pending -> "Waiting for approval"
    Status.Active -> "Currently active"
    Status.Completed -> "Finished"
    Status.Cancelled -> "Was cancelled"
};

// With type matching
var result = match(response) {
    is Number -> response * 2
    is Text -> response.length()
    else -> 0
};
```

### For-In Loop (ONLY loop type in NPL)

```npl
for (item in items) {
    process(item);
};

// With early return
function findFirst(items: List<Number>) returns Optional<Number> -> {
    for (item in items) {
        if (item > 10) {
            return optionalOf(item);
        };
    };
    return optionalOf<Number>();
};
```

---

## 9. Functions

```npl
// Package-level function with block body
function calculateTotal(items: List<Number>) returns Number -> {
    return items.fold(0, function(acc: Number, n: Number) -> acc + n);
};

// Single expression (return keyword optional)
function double(n: Number) -> n * 2;

// Lambda / Anonymous function
var triple = function(x: Number) -> x * 3;
items.map(function(x: Number) -> x * 2);

// With require clause
function divide(a: Number, b: Number) returns Number -> {
    require(b != 0, "Division by zero");
    return a / b;
};
```

---

## 10. Optional Handling (NO null in NPL)

NPL has no `null`. Use `Optional<T>` for values that may not exist.

```npl
// Creating Optional
var some: Optional<Number> = optionalOf(42);
var none: Optional<Number> = optionalOf<Number>();  // Empty

// Checking and accessing
if (opt.isPresent()) {
    var value = opt.getOrFail();
};

// With default
var value = opt.getOrElse(0);

// Lazy computation if absent
var value = opt.computeIfAbsent(function() -> calculateDefault());
```

---

## 11. Collection Methods

### Universal Methods

```npl
collection.size()
collection.isEmpty()
collection.isNotEmpty()
collection.contains(element)
collection.map(function(x) -> transform(x))
collection.filter(function(x) -> x > 0)
collection.forEach(function(x) -> process(x))
collection.allMatch(function(x) -> x > 0)
collection.anyMatch(function(x) -> x > 0)
collection.fold(initial, function(acc, x) -> acc + x)
```

### List-Specific

```npl
list.get(index)
list.head()                  // First element
list.tail()                  // All except first
list.with(newElement)        // Add element (returns new list)
list.without(element)        // Remove element
list.withAt(index, element)  // Replace at index
list.reverse()
list.sort()
list.sortBy(function(x) -> x.field)
list.sum()                   // For Number lists only
list.findFirstOrNone(function(x) -> x > 10)
```

### Map-Specific

```npl
map.keys()
map.values()
map.getOrNone(key)           // Returns Optional
map.with(key, value)         // Add/update entry
map.without(key)             // Remove entry
```

---

## 12. Struct Operations

```npl
struct Person {
    name: Text,
    age: Number
};

// Creation (named parameters)
var person = Person(name = "Alice", age = 30);

// Access
var n = person.name;

// Modification (structs are IMMUTABLE - use copy)
var older = person.copy(age = 31);
```

---

## 13. Protocol Instantiation

```npl
// Basic instantiation
var doc = Document[editor, approver]("Initial content", "creator@example.com");

// With named arguments
var doc = Document[
    editor = alice,
    approver = bob
](content = "Content", createdBy = "system");

// With observers
Document[
    editor,
    approver,
    observers = mapOf(Pair("Auditor", auditor))
]("content", "creator");
```

---

## 14. DateTime and LocalDate

```npl
var now = now();
var date = localDateOf(2025, 1, 29);
var dt = dateTimeOf(2025, 1, 29, 14, 30, 0);

// Extraction
dt.day()      // 29
dt.month()    // 1
dt.year()     // 2025
dt.hour()     // 14

// Comparison
dt.isAfter(other, true)      // inclusive
dt.isBefore(other, false)    // exclusive
dt.isBetween(start, end, true)

// Arithmetic
var tomorrow = now.plus(days(1));
var lastWeek = now.minus(weeks(1));
var duration = start.durationUntil(end);
```

---

## 15. @api Annotation

Mark protocols and permissions with `@api` to generate REST endpoints:

```npl
@api
protocol[editor, approver] Document(...) {
    // Generates: POST /npl/mypackage/Document/ (create)
    // Generates: GET /npl/mypackage/Document/ (list)
    // Generates: GET /npl/mypackage/Document/{id} (get by ID)

    @api
    permission[editor] edit(content: Text) | draft {
        // Generates: POST /npl/mypackage/Document/{id}/edit
    };

    // Permission WITHOUT @api - not exposed via REST
    permission[editor] internalAction() {
        // Only callable from NPL code
    };
};
```

---

## 16. Testing

```npl
package mypackage_test

@test
function test_document_creation(test: Test) -> {
    var doc = Document['editor', 'approver']("content", "creator");

    test.assertEquals("content", doc.content, "Content should match");
    test.assertTrue(doc.activeState().isPresent(), "Should have active state");
};

@test
function test_edit_requires_content(test: Test) -> {
    var doc = Document['editor', 'approver']("content", "creator");

    test.assertFails(
        function() -> doc.edit['editor'](""),
        "Should fail with empty content"
    );
};

@test
function test_state_transition(test: Test) -> {
    var doc = Document['editor', 'approver']("content", "creator");

    doc.submitForReview['editor']();
    test.assertEquals(
        Document.States.inReview,
        doc.activeState().getOrFail(),
        "Should be in review"
    );
};
```

Run tests: `npl test` or `cd npl && mvn test`

---

## 17. Notifications (External Integration)

For async communication with external systems:

```npl
// Define notification (outside protocols)
notification sendEmail(to: Text, subject: Text, body: Text) returns Text;

// Use in protocol
@api
permission[sender] notifyApprover(email: Text) | draft {
    notify sendEmail(email, "Review Required", "Please review document");
};

// With callback for response handling
permission[sender] notifyWithCallback(email: Text) {
    notify sendEmail(email, "Subject", "Body") resume handleResponse;
};

permission[sender] handleResponse(result: NotifyResult<Text>) {
    match (result) {
        is NotifySuccess<Text> -> {
            var messageId = result.result;
            // Handle success
        }
        is NotifyFailure -> {
            // Handle failure
        }
    };
};
```

---

## 18. Critical Syntax Rules

### Rules That WILL Cause Compilation Errors

| Rule | ❌ Wrong | ✅ Correct |
|------|----------|-----------|
| Type name | `String` | `Text` |
| Nullable | `Text?` | `Optional<Text>` |
| Boolean AND | `and` | `&&` |
| Boolean OR | `or` | `\|\|` |
| Ternary | `a ? b : c` | `if (a) b else c` |
| Struct fields | `var x: Text;` | `x: Text,` |
| After if-else | `} else { }` | `} else { };` |
| Uninitialized | `var x: Text;` | `var x: Text = "";` |
| Permission order | `| state returns Type` | `returns Type \| state` |

### Reserved Keywords (NEVER use as identifiers)

```
after, and, become, before, between, const, copy, else, enum,
final, for, function, guard, identifier, if, in, init, initial,
is, match, native, notification, notify, obligation, optional,
or, otherwise, package, permission, private, protocol, require,
resume, return, returns, state, struct, symbol, this, union,
use, var, vararg, with, true, false
```

**Especially avoid**: `state`, `symbol`, `resume`, `init`, `copy`

---

## 19. Project Structure

```
project/
├── npl.yml                          # CLI configuration
├── src/
│   ├── main/
│   │   ├── npl-1.0/                # Versioned source directory (required name!)
│   │   │   └── mypackage/
│   │   │       └── MyProtocol.npl
│   │   ├── migration.yml            # Migration descriptor
│   │   └── rules/
│   │       └── rules.yml            # Party automation rules
│   └── test/
│       └── npl/
│           └── mypackage/
│               └── MyProtocolTests.npl
└── output/
    ├── openapi/                     # Generated OpenAPI specs
    └── puml/                        # Generated diagrams
```

---

## 20. Frontend Integration Notes

> **Note**: The `@frontend` comment convention below is specific to this ai-guide for UI generation hints. It is NOT part of NPL syntax.

When writing NPL protocols intended for frontend generation, you can add inline comments to hint at UI display:

```npl
protocol[owner] Item(
    // @frontend: Display as main title
    var name: Text,

    // @frontend: Display in "Details" section as currency
    var price: Number,

    // @frontend: Display as status chip (green=active, red=inactive)
    var status: Text
) { ... };
```

These comments are parsed by the AI during frontend generation, not by the NPL compiler.

---

## Next Steps

Once NPL protocols are developed:
1. **Compile**: `cd npl && mvn package` or `npl check`
2. **Test**: `npl test` or `cd npl && mvn test`
3. **Verify OpenAPI**: Check `npl/target/generated-sources/openapi/` for `*-openapi.yml`
4. **Proceed to**: [03-KEYCLOAK-PROVISIONING.md](./03-KEYCLOAK-PROVISIONING.md)
