# Shope — User Stories

## Overview

Shope is a single-vendor electronics e-commerce platform
supporting product discovery, shopping carts, inventory
management, order processing and sandbox payments.

## US-001: Product Discovery

As a customer, I want to browse products without logging
in so that I can explore available electronics.

### Acceptance Criteria

- Products are publicly accessible.
- Products support pagination.
- Default page size is 20.
- Inactive products remain hidden.
- Out-of-stock products display availability.
- Loading, empty and error states are supported.

## US-002: Search and Filtering

As a customer, I want to search and filter products.

### Acceptance Criteria

- Search by product name.
- Case-insensitive searching.
- Filter by category, brand and price.
- Filter by applicable technical specifications.
- Sort by price and newest arrivals.
- Preserve filters through URL parameters.
- Reject invalid price ranges.

## US-003: Authentication

As a customer, I want to create and access my account.

### Acceptance Criteria

- Register using email and password.
- Prevent duplicate registrations.
- Securely hash passwords.
- Support login and logout.
- Handle expired sessions.
- Enforce role-based authorization.

## US-004: Shopping Cart

As a customer, I want to manage selected products.

### Acceptance Criteria

- Add, update and remove cart items.
- Support guest carts.
- Validate quantities.
- Calculate prices on the server.
- Revalidate prices during checkout.
- Cart additions do not reserve inventory.
- Merge guest and authenticated carts after login.
- Combine quantities for identical SKUs.
- Revalidate merged quantities against available inventory.
- Notify customers about unavailable quantities.
- Prevent repeated login requests from merging the same
  guest cart multiple times.

## US-005: Inventory Reservation

As a customer, I want inventory reserved during checkout.

### Acceptance Criteria

- Prevent negative inventory.
- Reserve inventory atomically.
- Expire reservations after 10 minutes.
- Release cancelled or expired reservations.
- Prevent duplicate reservations.
- Ensure multi-item reservations are atomic.

## US-006: Order Management

As a customer, I want to place and track orders.

### Acceptance Criteria

- Reject empty carts.
- Validate address ownership.
- Generate unique order identifiers.
- Preserve historical product pricing.
- Prevent duplicate orders.
- Restrict access to the order owner or authorized admin.

## US-007: Payment Processing

As a customer, I want to complete a sandbox payment.

### Acceptance Criteria

- Integrate Razorpay Test Mode.
- Verify payment signatures.
- Validate payment amount and currency.
- Handle payment failures.
- Deduplicate webhook events.
- Reconcile uncertain payment outcomes.
- Prevent duplicate fulfilment.
- Verify reservation validity before confirming an order.
- Prevent fulfilment against expired reservations.
- Initiate a refund for captured payments against expired
  reservations and track the refund until resolved.
- Record payment reconciliation failures for investigation.

## US-008: Administration

As an administrator, I want to manage the store.

### Acceptance Criteria

- Create and update products.
- Manage product variants.
- Update inventory.
- Manage orders.
- Restrict administrative access.

## US-009: Cancellation and Refunds

As a customer, I want to cancel eligible orders.

### Acceptance Criteria

- Prevent cancellation after dispatch.
- Restore eligible inventory exactly once.
- Initiate eligible refunds.
- Track refund status independently.

## Non-Functional Requirements

- - Target 1,000 concurrent virtual users.
- Sustain the target workload for 15 minutes.
- Simulate realistic browsing, searching, cart and checkout
  operations with randomized user think times.
- Record throughput, p50, p95 and p99 response latency.
- Monitor CPU, memory and database connection utilization.
- Verify inventory and payment consistency after load tests.
- Use mocked external payment services during load testing.
- Document test hardware and infrastructure configuration.
- Product API p95 latency below 300 ms.
- Cart API p95 latency below 500 ms.
- Unexpected HTTP error rate below 1%.
- Zero overselling.
- Zero duplicate order fulfilment.
- Automated testing and CI/CD.
- Structured logging and monitoring.