# Swimflow Composition Learning Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Basic Structure](#basic-structure)
3. [Core Components](#core-components)
4. [Node Notation Styles](#node-notation-styles)
5. [Flow Patterns](#flow-patterns)
6. [Advanced Features](#advanced-features)
7. [Practical Examples](#practical-examples)
8. [Best Practices](#best-practices)

---

## Introduction

Swimflow is a domain-specific language (DSL) for creating swimlane diagrams using simple text syntax. It's designed for documenting workflows, processes, and system interactions across different actors or components.

**Key Benefits:**
- Text-based format (version control friendly)
- Live preview in VSCode
- Multiple notation styles for flexibility
- Rich visual features (colors, boxes, labels)
- Deterministic rendering

**File Extensions:** `.swimflow` or `.sf`

---

## Basic Structure

Every swimflow file follows this general structure:

```swimflow
// 1. Diagram declaration (optional but recommended)
diagram "Title" {
  theme light
  coloredNodes true
  compactMode true
}

// 2. Description (optional)
description top color blue {
  Multi-line description
  explaining the scenario
}

// 3. Lane definitions (required)
lane actor1 { label "Actor 1" color blue }
lane actor2 { label "Actor 2" color green }

// 4. Node definitions (required)
node actor1.start "Start Process"
node actor2.process "Process Data"

// 5. Flow definitions (required)
flow start -> process

// 6. Additional elements (optional)
note above start "User initiates"
box critical { column 10 to 20 }
```

---

## Core Components

### 1. Diagram Declaration

Define the diagram title and global options:

```swimflow
diagram "My Workflow" {
  theme light                    // light or dark
  compactMode true               // Compress lane width
  coloredNodes true              // Auto-color nodes
  showColumnGuides true          // Show column guides
  laneHeight 100                 // Custom lane height
  nodeSize medium                // small, medium, or large
  columnSpacing 10               // Default spacing (default: 10)
}
```

**Alternative:** Separate options block
```swimflow
diagram "My Workflow"

options {
  theme dark
  nodeSize large
}
```

### 2. Description Blocks

Add context with multiline descriptions:

```swimflow
description top color blue {
Given a user wants to complete a task
When they follow the workflow
Then the system processes their request
}

description bottom color green {
Additional notes or assumptions
can be placed at the bottom
}
```

**Options:**
- Position: `top` or `bottom`
- Color: Any color from the palette (optional)

### 3. Lanes (Swimlanes)

Define actors or components as horizontal lanes:

```swimflow
// Basic lane
lane user { label "User" color blue }

// Lane with custom label
lane api { label "API Gateway" color green }

// Shorthand (uses ID as label)
lane database { color purple }
```

**Available Colors:**
- Reds: `red`, `orange`, `amber`, `rose`, `pink`, `fuchsia`
- Yellows/Greens: `yellow`, `lime`, `green`, `emerald`, `teal`
- Blues: `cyan`, `sky`, `blue`, `indigo`, `violet`, `purple`
- Neutrals: `gray`, `slate`, `lightgray`, `darkgray`, `black`, `none`

### 4. Nodes

Nodes represent steps or activities in the workflow.

**Three notation styles:**

```swimflow
// STYLE 1: Longhand (most explicit)
node start in user at 10 "User Action"

// STYLE 2: Shorthand with explicit column
node user.click at 20 "Click Button"

// STYLE 3: Shorthand with auto-column (simplest)
node user.submit "Submit Form"
```

**Node Sizes:**
- `small`: 120×50px, 11px font (default)
- `medium`: 160×60px, 12px font
- `large`: 200×70px, 13px font

**Bulk Node Creation:**
```swimflow
node start process end in user
node api.validate api.execute api.respond
```

### 5. Flows (Arrows)

Connect nodes with arrows:

```swimflow
// Arrow types
flow a -> b          // Forward arrow
flow b <- c          // Backward arrow
flow d <-> e         // Bidirectional
flow f -- g          // No arrows (line only)

// Shorthand arrows
flow a > b           // Same as ->
flow b < c           // Same as <-
flow d - e           // Same as --

// With styles
flow a -> b style solid
flow c -> d style dashed
flow e -> f style dotted

// With labels
flow a -> b label "API Call"
flow c -> d label "Request" position start
flow e -> f label "Response" position end
flow g -> h label "Data" position middle

// Chained flows (multiple in one line)
flow start > validate > process > save
```

**Label Positions:**
- `start` - Near source node
- `middle` - Center of line (default)
- `end` - Near target node

---

## Node Notation Styles

### When to Use Each Style

**Longhand (`node id in lane at column "Label"`):**
- Best for beginners learning the syntax
- When you want maximum clarity
- When working with complex diagrams

```swimflow
node start in user at 10 "User Login"
node validate in api at 20 "Validate Credentials"
```

**Shorthand with Column (`node lane.id at column "Label"`):**
- When you need precise column control
- For aligning nodes across lanes
- Most common in production diagrams

```swimflow
node user.start at 10 "User Login"
node api.validate at 20 "Validate Credentials"
node db.check at 20 "Check Database"
```

**Shorthand Auto-column (`node lane.id "Label"`):**
- For quick prototyping
- When column order matters more than exact position
- For simple sequential workflows

```swimflow
node user.start "User Login"
node user.validate "Validate Form"
node user.submit "Submit Data"
```

### Mixing Styles

You can mix notation styles in the same diagram:

```swimflow
// Use auto-column for simple sequences
node user.login "Login"
node user.browse "Browse Products"

// Use explicit columns for alignment
node api.auth at 10 "Authenticate"
node db.query at 10 "Query User"

// Use longhand for clarity when needed
node special in external at 50 "External API Call"
```

---

## Flow Patterns

### Common Flow Patterns

**Sequential Flow:**
```swimflow
flow start -> step1 -> step2 -> end
```

**Parallel Flows:**
```swimflow
flow start -> process1
flow start -> process2
flow process1 -> merge
flow process2 -> merge
```

**Cross-Lane Communication:**
```swimflow
flow frontend.request -> backend.process
flow backend.process -> database.query
flow database.result -> backend.response
flow backend.response -> frontend.display
```

**Conditional Flows:**
```swimflow
flow validate -> approve label "Valid"
flow validate -> reject label "Invalid"
```

**Audit/Logging Flows:**
```swimflow
flow process -> save
flow process -> log style dotted label "Audit"
```

---

## Advanced Features

### 1. Notes

Add annotations to nodes:

```swimflow
note above start "User initiates the workflow"
note below process "This step may take several minutes"
```

### 2. Bounding Boxes

Highlight sections with colored boxes:

```swimflow
// Single column box
box initialization {
  column 10
  lanes user
  style solid
  label "Start"
  color blue
}

// Column range
box processing {
  column 20 to 40
  lanes api, database
  style dashed
  label "Backend Processing"
  color green
}

// Lane range
box deployment {
  column 50 to 70
  lanes dev to prod
  style dotted
  label "Deployment Pipeline"
  color amber
}

// Span all lanes
box critical {
  column 30
  lanes all
  style solid
  label "Critical Section"
  color red
}
```

**Box Properties:**
- `column X` or `column X to Y` - Column range
- `lanes all` - Spans all lanes
- `lanes A to B` - Lane range
- `lanes A, B, C` - Explicit lane list
- `style` - `solid`, `dashed`, or `dotted`
- `color` - Any color from palette
- `label` - Text label
- `labelPosition` - `top`, `bottom`, `left`, or `right`

### 3. Windows

Group specific lanes and columns (lighter styling than boxes):

```swimflow
window backend {
  from column 20 to 50
  lanes api, database, cache
  label "Backend Services"
}
```

**Difference:**
- **Box**: Bold border, can span all lanes
- **Window**: Light dashed border, requires specific lanes

---

## Practical Examples

### Example 1: Simple User Authentication

```swimflow
diagram "User Authentication Flow" {
  theme light
  coloredNodes true
  compactMode true
}

lane user { label "User" color blue }
lane frontend { label "Frontend" color green }
lane backend { label "Backend API" color purple }
lane database { label "Database" color amber }

node user.enter at 10 "Enter Credentials"
node frontend.validate at 20 "Validate Form"
node backend.auth at 30 "Authenticate"
node database.check at 30 "Check Credentials"
node backend.token at 40 "Generate Token"
node frontend.redirect at 50 "Redirect to Dashboard"

flow enter -> validate
flow validate -> auth
flow auth -> check
flow check -> token label "Valid"
flow token -> redirect

note above enter "User enters username/password"
note above check "Query user table"
```

### Example 2: E-Commerce Order Processing

```swimflow
diagram "Order Processing Workflow" {
  theme light
  coloredNodes true
  nodeSize medium
}

description top color blue {
Customer places an order through the website.
The system validates inventory, processes payment,
and fulfills the order.
}

lane customer { label "Customer" color blue }
lane web { label "Web App" color green }
lane api { label "Order API" color purple }
lane payment { label "Payment Service" color amber }
lane inventory { label "Inventory" color cyan }
lane fulfillment { label "Fulfillment" color orange }

// Customer actions
node customer.browse at 10 "Browse Products"
node customer.cart at 20 "Add to Cart"
node customer.checkout at 30 "Checkout"

// Web app processing
node web.validate at 30 "Validate Cart"
node web.confirm at 70 "Show Confirmation"

// API processing
node api.create at 40 "Create Order"
node api.process at 50 "Process Order"
node api.complete at 60 "Complete Order"

// Payment processing
node payment.charge at 50 "Charge Card"

// Inventory management
node inventory.check at 40 "Check Stock"
node inventory.reserve at 50 "Reserve Items"

// Fulfillment
node fulfillment.pick at 60 "Pick Items"
node fulfillment.ship at 70 "Ship Order"

// Flows
flow browse -> cart
flow cart -> checkout
flow checkout -> validate
flow validate -> create
flow create -> check
flow check -> process label "In Stock"
flow process -> charge
flow process -> reserve
flow charge -> complete label "Success"
flow reserve -> pick
flow complete -> pick
flow pick -> ship
flow ship -> confirm

// Highlight critical sections
box payment_processing {
  column 50
  lanes payment
  style solid
  label "Payment"
  color amber
}

box fulfillment_zone {
  column 60 to 70
  lanes fulfillment
  style dashed
  label "Fulfillment Center"
  color orange
}
```

### Example 3: CI/CD Pipeline

```swimflow
diagram "Continuous Integration/Deployment Pipeline" {
  theme dark
  coloredNodes true
  compactMode true
  nodeSize medium
}

lane developer { label "Developer" color blue }
lane git { label "Git Repository" color slate }
lane ci { label "CI Server" color green }
lane test { label "Test Environment" color amber }
lane staging { label "Staging" color orange }
lane production { label "Production" color red }

// Development phase
node developer.code at 10 "Write Code"
node developer.commit at 20 "Commit Changes"
node git.push at 20 "Push to Branch"

// CI phase
node ci.trigger at 30 "Trigger Build"
node ci.build at 40 "Build Application"
node ci.unit at 50 "Run Unit Tests"
node ci.lint at 50 "Code Quality Check"

// Testing phase
node test.deploy at 60 "Deploy to Test"
node test.integration at 70 "Integration Tests"
node test.e2e at 80 "E2E Tests"

// Staging phase
node staging.deploy at 90 "Deploy to Staging"
node staging.smoke at 100 "Smoke Tests"

// Production phase
node production.approve at 110 "Manual Approval"
node production.deploy at 120 "Deploy to Production"
node production.monitor at 130 "Monitor Metrics"

// Flows
flow code -> commit
flow commit -> push
flow push -> trigger
flow trigger -> build
flow build -> unit
flow build -> lint
flow unit -> deploy label "Tests Pass"
flow lint -> deploy label "Quality OK"
flow deploy -> integration
flow integration -> e2e
flow e2e -> deploy label "Tests Pass"
flow deploy -> smoke
flow smoke -> approve label "Staging OK"
flow approve -> deploy label "Approved"
flow deploy -> monitor

// Highlight phases
box development_phase {
  column 10 to 20
  lanes developer, git
  style solid
  label "Development"
  color blue
}

box ci_phase {
  column 30 to 50
  lanes ci
  style dashed
  label "Continuous Integration"
  color green
}

box testing_phase {
  column 60 to 100
  lanes test, staging
  style dotted
  label "Testing & Validation"
  color amber
}

box production_phase {
  column 110 to 130
  lanes production
  style solid
  label "Production Deployment"
  color red
}
```

### Example 4: Approval Workflow with Decision Points

```swimflow
diagram "Document Approval Workflow" {
  theme light
  coloredNodes true
  nodeSize medium
}

description top color blue {
Document approval workflow with multiple decision points.
Documents can be approved, rejected, or sent back for revision.
}

lane author { label "Author" color blue }
lane reviewer { label "Reviewer" color green }
lane manager { label "Manager" color purple }
lane system { label "System" color gray }

// Author actions
node author.create at 10 "Create Document"
node author.submit at 20 "Submit for Review"
node author.revise at 40 "Revise Document"

// Reviewer actions
node reviewer.review at 30 "Review Document"
node reviewer.approve at 40 "Approve"
node reviewer.reject at 40 "Request Changes"

// Manager actions
node manager.final at 50 "Final Review"
node manager.approve at 60 "Approve"
node manager.reject at 60 "Reject"

// System actions
node system.notify at 30 "Send Notification"
node system.publish at 70 "Publish Document"
node system.archive at 70 "Archive"

// Main flow
flow create -> submit
flow submit -> notify
flow notify -> review
flow review -> approve label "Approved"
flow review -> reject label "Changes Needed"
flow reject -> revise style dashed
flow revise -> submit style dotted label "Resubmit"
flow approve -> final
flow final -> approve label "Approved"
flow final -> reject label "Rejected"
flow approve -> publish
flow reject -> archive style dashed

// Notes
note above review "Check quality and accuracy"
note above final "Executive approval required"
note above publish "Make available to organization"

// Highlight decision points
box review_decision {
  column 30 to 40
  lanes reviewer
  style solid
  label "Review Decision"
  color green
}

box final_decision {
  column 50 to 60
  lanes manager
  style solid
  label "Final Decision"
  color purple
}
```

---

## Best Practices

### 1. Column Numbering

**Use multiples of 10 for flexibility:**
```swimflow
// Good - allows inserting nodes between
node user.start at 10
node user.process at 20
node user.end at 30

// Can later insert:
node user.validate at 15
```

**Default column spacing is 10:**
```swimflow
diagram "My Workflow" {
  columnSpacing 10  // This is the default
}
```

### 2. Lane Organization

**Order lanes by logical flow:**
```swimflow
// Top to bottom represents typical flow
lane user { color blue }
lane frontend { color green }
lane backend { color purple }
lane database { color amber }
```

**Group related lanes:**
```swimflow
// Frontend layers
lane ui { color blue }
lane web { color cyan }

// Backend layers
lane api { color green }
lane service { color emerald }

// Data layers
lane cache { color amber }
lane database { color orange }
```

### 3. Color Selection

**Use contrasting colors for adjacent lanes:**
```swimflow
lane user { color blue }      // Cool color
lane api { color orange }     // Warm color
lane db { color purple }      // Cool color
```

**Color by responsibility:**
```swimflow
lane user { color blue }           // User-facing: blue
lane frontend { color green }      // Frontend: green
lane backend { color purple }      // Backend: purple
lane external { color amber }      // External: amber/orange
lane monitoring { color gray }     // Infrastructure: gray
```

### 4. Flow Clarity

**Use labels for important flows:**
```swimflow
flow validate -> process label "Valid"
flow validate -> error label "Invalid"
```

**Use styles to indicate flow types:**
```swimflow
flow main -> next                    // Normal flow: solid
flow main -> audit style dotted      // Audit/logging: dotted
flow main -> async style dashed      // Async/background: dashed
```

**Keep labels short:**
```swimflow
// Good
flow a -> b label "Success"

// Too verbose
flow a -> b label "When the validation succeeds, proceed to next step"
```

### 5. Documentation

**Use descriptions for context:**
```swimflow
description top color blue {
Given: Initial conditions
When: Trigger event
Then: Expected outcome
}
```

**Use notes for specific details:**
```swimflow
note above critical_step "This step requires admin privileges"
note below api_call "External API with 5s timeout"
```

### 6. Visual Grouping

**Use boxes to highlight phases:**
```swimflow
box initialization {
  column 10 to 20
  label "Setup Phase"
  color blue
}

box processing {
  column 30 to 60
  label "Processing Phase"
  color green
}

box completion {
  column 70 to 80
  label "Completion Phase"
  color amber
}
```

**Use windows for architectural boundaries:**
```swimflow
window frontend {
  from column 10 to 30
  lanes ui, web
  label "Frontend Layer"
}

window backend {
  from column 40 to 70
  lanes api, service, database
  label "Backend Layer"
}
```

### 7. Diagram Options

**Enable helpful features:**
```swimflow
diagram "My Workflow" {
  theme light              // Choose based on presentation context
  coloredNodes true        // Auto-color coordination
  compactMode true         // Reduce whitespace
  nodeSize medium          // Larger for presentations
  showColumnGuides false   // Hide for final version
}
```

### 8. Notation Consistency

**Pick a style and stick with it:**
```swimflow
// Consistent shorthand with explicit columns
node user.start at 10 "Login"
node user.browse at 20 "Browse"
node user.checkout at 30 "Checkout"

// Don't mix unnecessarily
node user.start at 10 "Login"
node browse in user at 20 "Browse"  // Inconsistent
node user.checkout "Checkout"       // Inconsistent
```

### 9. Comments

**Use comments to explain complex logic:**
```swimflow
// Payment processing with retry logic
flow charge -> verify
flow verify -> retry label "Failed"  // Max 3 retries
flow retry -> charge style dashed
```

**Document assumptions:**
```swimflow
// Assumes user is already authenticated
node user.dashboard at 10 "View Dashboard"
```

### 10. File Organization

**Structure for readability:**
```swimflow
// 1. Diagram declaration
diagram "Title" { options }

// 2. Description
description top { context }

// 3. Lane definitions
lane a { }
lane b { }

// 4. Node definitions (grouped by lane)
node a.node1
node a.node2

node b.node1
node b.node2

// 5. Flow definitions
flow node1 -> node2

// 6. Visual elements
note above node1 "Note"
box section { }
```

---

## Quick Reference Card

### Essential Syntax

```swimflow
// Diagram
diagram "Title" { theme light }

// Lane
lane id { label "Name" color blue }

// Nodes
node lane.id at 10 "Label"
node lane.id "Label"

// Flows
flow a -> b
flow a -> b style dashed label "Text"
flow a > b > c  // Chained

// Notes
note above id "Text"

// Box
box id {
  column 10 to 20
  lanes all
  label "Text"
  color blue
}
```

### Common Patterns

```swimflow
// Sequential
flow a -> b -> c -> d

// Parallel
flow a -> b
flow a -> c

// Conditional
flow a -> b label "Yes"
flow a -> c label "No"

// Audit
flow a -> b
flow a -> log style dotted
```

---

## Troubleshooting

### Common Issues

**Arrows not connecting?**
- Verify node IDs match exactly in flow statements
- Ensure nodes exist before defining flows
- Check for typos in node IDs

**Text getting cut off?**
- Increase node size: `nodeSize medium` or `nodeSize large`
- Text automatically wraps based on node width

**Lanes too short?**
- Set custom `laneHeight` in options
- Or use `nodeSize` for automatic adaptive heights

**Diagram too wide?**
- Enable `compactMode true`
- Reduce column spacing
- Use auto-column notation

**Colors not showing?**
- Enable `coloredNodes true` for automatic node coloring
- Verify color names are from the supported palette

---

## Additional Resources

- **README.md** - Full feature documentation
- **SWIMFLOW-DSL.md** - Formal grammar specification
- **samples/** - Example diagrams
- **VSCode Extension** - Live preview and syntax highlighting

---

## Summary

Swimflow is a powerful yet simple DSL for creating swimlane diagrams. Key takeaways:

1. **Start simple** - Use basic lanes, nodes, and flows
2. **Choose a notation style** - Shorthand is most common
3. **Use columns wisely** - Multiples of 10 for flexibility
4. **Add visual elements** - Colors, boxes, labels for clarity
5. **Document context** - Descriptions and notes explain the "why"
6. **Iterate** - Start with structure, refine with styling

The best way to learn is by doing - start with a simple workflow and gradually add features as needed!