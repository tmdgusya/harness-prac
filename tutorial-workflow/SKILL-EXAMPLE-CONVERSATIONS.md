# Skills in Action: Example Conversations

**Realistic examples showing how requirements-clarifier and implementation-planner work in practice**

---

## Table of Contents

1. [Scenario 1: Vague Authentication Request](#scenario-1-vague-authentication-request)
2. [Scenario 2: "Fix This Bug" Request](#scenario-2-fix-this-bug-request)
3. [Scenario 3: Performance Improvement](#scenario-3-performance-improvement)
4. [Scenario 4: API Feature Request](#scenario-4-api-feature-request)
5. [Scenario 5: Refactoring Request](#scenario-5-refactoring-request)
6. [Scenario 6: Combined Workflow (Clarify → Plan → Implement)](#scenario-6-combined-workflow)

---

## Scenario 1: Vague Authentication Request

### Initial Request

```
User: "Add user authentication to the app"
```

### requirements-clarifier Activates

**Claude**: I want to make sure I implement the right authentication solution for your needs. Let me ask a few critical questions:

**Problem Understanding:**
1. What problem are you trying to solve with authentication? (e.g., restrict access to features, personalize user experience, protect sensitive data)
2. Who will be using this? (end users, admins, internal team)
3. What does success look like? (users can log in, sessions persist securely, can reset passwords)

**Scope & Constraints:**
4. Timeline: When do you need this? (guides whether we use a simple solution or robust production-ready system)
5. Any existing authentication system to integrate with? (SSO, OAuth providers, legacy system)

### User Responds

```
User: "1. Restrict access to paid features
2. Regular end users
3. Users can sign up with email/password, stay logged in
4. Need it live next week
5. No existing system, starting fresh"
```

### Claude Asks Follow-up Questions

**Claude**: Thanks! That helps a lot. A few more targeted questions:

**Functional Requirements:**
1. Do users need to verify their email before accessing features? (affects security vs. UX trade-off)
2. Should users be able to reset their own passwords? (adds complexity but expected feature)

**Technical Preferences:**
3. Any framework preference or restriction? (e.g., "use what we have", "avoid external dependencies")
4. Where should user data be stored? (PostgreSQL, MongoDB, or something else)

### User Responds

```
User: "1. No email verification needed for now
2. Yes, password reset is required
3. Use NestJS with TypeORM (what we have)
4. PostgreSQL"
```

### Claude Confirms Understanding

**Claude**: Perfect! Here's my understanding of what you need:

**Summary:**
- Email/password authentication for NestJS app
- Restrict access to paid features based on auth status
- Password reset functionality
- PostgreSQL + TypeORM
- 1-week timeline (so we'll prioritize simplicity over perfection)
- No email verification initially

**Success Criteria:**
- Users can sign up and log in
- Authenticated users can access paid features
- Non-authenticated users are redirected
- Password reset flow works
- Session persists (JWT tokens)

Does this match your expectations? If yes, I'll create an implementation plan.

### User Approves

```
User: "Yes, that's exactly what I need"
```

### implementation-planner Activates

**Claude**: Great! Here's the implementation plan:

---

# Implementation Plan: Email/Password Authentication

## Success Criteria
- [ ] Users can sign up with email/password
- [ ] Users can log in and receive JWT token
- [ ] Authenticated users can access paid features
- [ ] Non-auth users are redirected to login
- [ ] Password reset works (send email, allow reset)
- [ ] Tests pass

## Components

| File | Type | Purpose |
|------|------|---------|
| `src/auth/auth.module.ts` | New | Auth module structure |
| `src/auth/auth.service.ts` | New | Core auth logic (hash, compare, JWT) |
| `src/auth/auth.controller.ts` | New | API endpoints (/register, /login, /reset) |
| `src/auth/jwt.strategy.ts` | New | JWT validation strategy |
| `src/auth/jwt.guard.ts` | New | Route guard for protected routes |
| `src/users/users.service.ts` | New | User CRUD operations |
| `src/users/entities/user.entity.ts` | New | User database entity |
| `src/main.ts` | Modify | Register auth module globally |

## Tasks

### Phase 1: Foundation & User Entity (30 min)
- [1.1] Install dependencies: `@nestjs/jwt`, `@nestjs/passport`, `passport-jwt`, `bcrypt`, `class-validator` (5 min)
- [1.2] Create User entity with email, password (hashed), createdAt fields (10 min)
- [1.3] Create users module and service (basic CRUD) (15 min)

### Phase 2: Auth Service Core (45 min)
- [2.1] Implement password hashing (bcrypt) (10 min)
- [2.2] Implement user registration (hash password, save to DB) (15 min)
- [2.3] Implement login (verify credentials, generate JWT) (15 min)
- [2.4] Add JWT secret + expiration config (5 min)

### Phase 3: JWT Strategy & Guards (30 min)
- [3.1] Create JWT strategy for token validation (15 min)
- [3.2] Create JWT guard for route protection (10 min)
- [3.3] Add decorator for public routes (5 min)

### Phase 4: API Endpoints (30 min)
- [4.1] POST /auth/register (email, password) (10 min)
- [4.2] POST /auth/login (email, password) (10 min)
- [4.3] Apply JWT guard to paid feature routes (10 min)

### Phase 5: Password Reset (45 min)
- [5.1] Generate reset token, save to DB with expiry (15 min)
- [5.2] POST /auth/forgot-password (send email - mock for now) (15 min)
- [5.3] POST /auth/reset-password (verify token, update password) (15 min)

### Phase 6: Testing & Verification (45 min)
- [6.1] Unit tests for auth service (15 min)
- [6.2] Integration tests for auth flow (15 min)
- [6.3] Manual testing: register → login → access protected → logout (10 min)
- [6.4] Test password reset flow (5 min)

**Total estimated time: 3 hours 45 min**

## Dependencies
- Task 2.2 depends on 1.3 (need users table)
- Task 3.1 depends on 2.4 (need JWT config)
- Task 4.3 depends on 3.2 (need guard)
- Task 6.2 depends on 4.1 and 4.2 (need endpoints)

## Risks & Mitigations

| Risk | Mitigation |
|------|-----------|
| JWT secret exposed in code | Use environment variables, document setup |
| Password reset requires email service | Mock email initially, integrate real service later |
| Token expiration edge case | Set 7-day expiry, mention in documentation |
| Time pressure (1 week) | Skip email verification, add to v2 roadmap |

## Verification
```
✅ curl -X POST /auth/register -d '{"email":"test@example.com","password":"pass123"}'
✅ curl -X POST /auth/login -d '{"email":"test@example.com","password":"pass123"}' → returns JWT
✅ curl -H "Authorization: Bearer <jwt>" /api/paid-features → 200 OK
✅ curl /api/paid-features (no auth) → 401 Unauthorized
✅ npm test → all pass
```

## Notes
- Using bcrypt for password hashing (industry standard)
- JWT expires in 7 days (configurable via env var)
- Password reset tokens expire in 1 hour
- Mocking email service initially (use console.log)
- No email verification (can add in v2)
- Consider adding refresh tokens in v2 for better UX

---

Does this plan look good? Any adjustments you'd like me to make?

### User Approves Plan

```
User: "Looks great, let's start"
```

### Implementation Begins

**Claude**: Let's start with Phase 1. I'll create the User entity and users module first...

---

## Scenario 2: "Fix This Bug" Request

### Initial Request

```
User: "The checkout process is broken"
```

### requirements-clarifier Activates

**Claude**: I want to understand the bug properly before fixing it. Let me ask a few questions:

**Problem Understanding:**
1. What exactly happens during checkout that's "broken"? (error message, hangs, wrong amount charged?)
2. What's the expected behavior? (successful payment, order confirmation)
3. When did this start happening? (after a deployment, always been broken, intermittent?)

**Reproduction:**
4. Can you share the steps to reproduce? (add items → go to checkout → what happens?)
5. What browser/environment are you testing in?

### User Responds

```
User: "1. User gets 'Payment failed: invalid amount' error
2. Should process payment and show order confirmation
3. Started after we deployed the new pricing changes yesterday
4. Add any item to cart, proceed to checkout, enter payment details, submit
5. Chrome, but happens in all browsers"
```

### Claude Asks Follow-up

**Claude**: Thanks for the details! That deployment context is really helpful. A couple more questions:

**Context:**
1. What changed in the pricing deployment? (new price tiers, currency changes, discount codes?)
2. Can you share the error logs or screenshot? (will help pinpoint exact location)
3. What payment processor are you using? (Stripe, PayPal, custom?)

### User Responds

```
User: "1. We added tiered pricing (Basic $10, Pro $25, Enterprise custom)
2. Error in Stripe dashboard: 'Amount must be at least $0.50 USD'
3. Stripe"
```

### Claude Confirms Understanding

**Claude**: Ah! I understand the issue now:

**Problem:** When Enterprise pricing is "custom" (likely $0 or null), Stripe rejects it because amounts below $0.50 are invalid.

**Root Cause:** The new tiered pricing feature didn't handle the custom/enterprise tier case for Stripe payments.

**Success Criteria:**
- Custom/Enterprise tier allows checkout (maybe with "Contact us" flow)
- Other tiers (Basic $10, Pro $25) process normally
- No Stripe validation errors

Should I proceed with fixing this?

### User Approves

```
User: "Yes, fix it"
```

### implementation-planner Activates (Quick Fix)

**Claude**: Since this is a bug fix, here's a quick plan:

---

# Implementation Plan: Fix Stripe Payment Validation

## Success Criteria
- [ ] Enterprise/custom tier bypasses Stripe or uses placeholder amount
- [ ] Basic and Pro tiers process normally
- [ ] No more Stripe validation errors

## Components
| File | Type | Purpose |
|------|------|---------|
| `src/checkout/checkout.service.ts` | Modify | Add validation for custom pricing |
| `src/checkout/types.ts` | Modify | Update pricing types if needed |

## Tasks

### Phase 1: Fix (15 min)
- [1.1] Add check: if price is custom/null, redirect to "Contact sales" (10 min)
- [1.2] Test Basic and Pro tiers still work (5 min)

### Phase 2: Verification (10 min)
- [2.1] Test checkout with each tier (5 min)
- [2.2] Verify Stripe dashboard shows no errors (5 min)

## Verification
```
✅ Basic tier ($10) → Stripe processes successfully
✅ Pro tier ($25) → Stripe processes successfully
✅ Enterprise tier → Shows "Contact sales for pricing" modal
✅ Stripe dashboard → no validation errors
```

---

Let me fix this now...

---

## Scenario 3: Performance Improvement

### Initial Request

```
User: "The app is slow, fix it"
```

### requirements-clarifier Activates

**Claude**: I want to understand the performance issue properly:

**Problem:**
1. What specifically is slow? (page load, API response time, database queries?)
2. How slow is it? (2 seconds, 10 seconds, "it times out"?)
3. When is it slow? (always, only under load, specific pages/features?)
4. How many users/requests are we talking about? (10 concurrent, 1000+?)

**Environment:**
5. Where is the app deployed? (local, dev server, production?)
6. What's your tech stack? (helps me know where to look)

### User Responds

```
User: "1. API response time is slow
2. Some endpoints take 5-10 seconds
3. Happens when we have >50 concurrent users
4. Production, using Node.js/Express, PostgreSQL"
```

### Claude Asks More Questions

**Claude**: Got it, this sounds like a database/connection pooling issue under load. A few more:

**Specifics:**
1. Which endpoints are slow? (all endpoints, or specific ones like /reports, /search?)
2. Have you noticed any patterns? (slower at certain times of day, after deployment?)
3. Do you have database query logging or profiling data?

**Targets:**
4. What's your target response time? (under 1 second, under 500ms?)
5. Timeline: is this urgent (users complaining) or can we investigate properly?

### User Responds

```
User: "1. /reports and /search are the slowest
2. No patterns, consistent slowness under load
3. No profiling data yet
4. Under 1 second would be great
5. Urgent, customers are complaining"
```

### Claude Confirms Understanding

**Claude**: I understand. This is an urgent performance issue:

**Summary:**
- `/reports` and `/search` endpoints slow (5-10s) under load (50+ users)
- Node.js/Express + PostgreSQL stack
- Need response time < 1 second
- Urgent (customers affected)

**Likely causes** (need profiling to confirm):
- Missing database indexes on reports/search queries
- N+1 query problems (fetching related data one-by-one)
- No connection pooling (default Postgres connection limit)
- No caching for frequently-accessed data
- Large result sets without pagination

**Success Criteria:**
- `/reports` and `/search` respond in < 1 second under 50 concurrent users
- Database queries optimized
- Appropriate caching in place

Should I investigate and create a plan?

### User Approves

```
User: "Yes, but make it quick"
```

### implementation-planner Activates (Optimized for Speed)

**Claude**: Quick investigation + targeted fixes:

---

# Implementation Plan: Performance Fix (Urgent)

## Success Criteria
- [ ] Response time < 1s for /reports and /search
- [ ] Handles 50+ concurrent users
- [ ] Quick wins implemented today

## Investigation First (15 min)
- [0.1] Add query logging to identify slow queries (5 min)
- [0.2] Check database indexes (5 min)
- [0.3] Check connection pool settings (5 min)

## Quick Wins (45 min)
- [1.1] Add missing indexes (estimated from schema) (15 min)
- [1.2] Add connection pooling (pg-bouncer or app pool) (10 min)
- [1.3] Add pagination to /reports (10 min)
- [1.4] Add pagination to /search (10 min)

## Caching (30 min)
- [2.1] Add Redis cache for /reports (TTL 5 min) (15 min)
- [2.2] Add Redis cache for /search (TTL 1 min) (15 min)

## Verification (15 min)
- [3.1] Load test with 50 concurrent users (10 min)
- [3.2] Verify response times < 1s (5 min)

**Total: ~1.5 hours (urgent but thorough)**

## Notes
- Implementing quick wins first (indexes, pooling)
- Caching comes after (requires Redis setup)
- Can defer N+1 optimization to v2 if time permits
- Monitor after each change to measure improvement

---

Let me start with adding query logging to confirm the bottlenecks...

---

## Scenario 4: API Feature Request

### Initial Request

```
User: "Add a feature to export data as CSV"
```

### requirements-clarifier Activates

**Claude**: I want to understand what data needs to be exported:

**Data:**
1. What data should be exportable? (user list, orders, all data?)
2. Who should be able to export? (all users, admins only?)
3. Should it be real-time or can it be generated async? (large datasets take time)

**Format:**
4. Any specific CSV format requirements? (headers, date format, encoding?)
5. Should it include all columns or allow column selection?

**Access Control:**
6. Should exports be logged/audited? (know who exported what)

### User Responds

```
User: "1. Orders data
2. Admins only
3. Can be async if large
4. Standard CSV, UTF-8, ISO date format
5. All columns for now
6. Yes, log exports"
```

### Claude Confirms

**Claude**: Got it:

**Summary:**
- Admin-only CSV export of orders data
- Async generation for large datasets
- Standard CSV format, UTF-8, ISO dates
- All columns included
- Export logging for audit

Let me create the implementation plan...

---

# Implementation Plan: Admin CSV Export

## Success Criteria
- [ ] Admin can trigger CSV export via button
- [ ] Large exports process async (background job)
- [ ] Small exports download immediately
- [ ] All exports logged (admin, date, record count)

## Components
| File | Type | Purpose |
|------|------|---------|
| `src/admin/export.controller.ts` | New | Export endpoints |
| `src/admin/export.service.ts` | New | CSV generation, job queue |
| `src/admin/export.entity.ts` | New | Export log entity |
| `src/queue/export.queue.ts` | New | Background job processor |

[... detailed plan with phases ...]

---

## Scenario 5: Refactoring Request

### Initial Request

```
User: "Refactor the user service, it's a mess"
```

### requirements-clarifier Activates

**Claude**: I want to understand the refactoring goals:

**Current State:**
1. What makes it a "mess"? (too long, unclear logic, duplicated code?)
2. How many lines is it roughly? (helps scope the work)
3. What are the main problems you're experiencing? (hard to test, bugs, hard to add features?)

**Goals:**
4. What's the goal of refactoring? (readability, testability, performance?)
5. Any refactoring patterns to follow? (extract classes, design patterns?)
6. Any restrictions? (can't change public API, limited time?)

### User Responds

```
User: "1. 800 lines, hard to follow, lots of nested if-else
2. Code duplication, hard to test
3. Make it readable and testable
4. We use repository pattern elsewhere
5. Can't change the API (other services depend on it)"
```

### Claude Confirms

**Claude**: Understood:

**Summary:**
- Refactor 800-line user service
- Remove nested conditionals, eliminate duplication
- Make it testable (unit tests)
- Follow repository pattern (consistent with codebase)
- Keep public API unchanged (backward compatibility)

**Approach:**
1. Extract business logic into separate domain classes
2. Use repository for data access
3. Replace conditionals with strategy pattern where appropriate
4. Add comprehensive unit tests

Let me create a refactoring plan...

---

## Scenario 6: Combined Workflow

### Full Example: Clarify → Plan → Implement

This shows the complete workflow from vague request to working code.

```
═══════════════════════════════════════════════════════════
PART 1: INITIAL REQUEST (VAGUE)
═══════════════════════════════════════════════════════════

User: "Build a dashboard for the analytics data"

═══════════════════════════════════════════════════════════
PART 2: REQUIREMENTS CLARIFICATION
═══════════════════════════════════════════════════════════

Claude (requirements-clarifier skill activates):

I want to ensure I build the right dashboard for your needs:

**Understanding:**
1. What analytics data? (user signups, revenue, page views, custom events?)
2. Who is the dashboard for? (executives, product managers, marketers?)
3. What decisions should this dashboard help with? (budget allocation, product improvements, marketing campaigns?)
4. What's the most important metric to track? (the "one number that matters")

**Scope:**
5. Timeframe: When do you need this? (guides complexity)
6. Real-time or daily updates sufficient?
7. Any existing analytics stack? (Google Analytics, Mixpanel, custom database?)

User responds:
"1. User signups, revenue, active users
2. Product managers
3. Decisions about feature prioritization and resource allocation
4. Weekly active users (WAU) is the key metric
5. Need it in 2 weeks for a product review
6. Daily updates are fine (no need for real-time)
7. We have events in PostgreSQL, no BI tool yet"

Claude asks follow-ups:

**Visualization:**
1. What charts do you envision? (line charts for trends, bar charts for comparisons, tables for details?)
2. Any specific date ranges? (last 7 days, last 30 days, custom range?)

**Access Control:**
3. Who can access this dashboard? (everyone, PMs only, admins?)
4. Any data sensitivity concerns? (show all user data or aggregated only?)

User responds:
"1. Line charts for trends (30 days), metric cards for current values
2. Date range picker (7, 30, 90 days, custom)
3. PMs and execs only (authenticated)
4. Aggregated data only (no individual user data)"

Claude confirms understanding:

Perfect! Here's my understanding:

**Summary:**
- Dashboard for product managers and execs
- Key metrics: WAU, signups, revenue (line charts, 30-day trend)
- Date range selector (7/30/90/custom days)
- Data sourced from PostgreSQL events table
- Daily refresh (no real-time needed)
- PM/exec access only (authenticated)
- Aggregated data only (privacy)
- 2-week deadline

**Success Criteria:**
- PMs can view dashboard with key metrics
- Line charts show 30-day trends
- Date range filtering works
- Authentication restricts access
- Data loads in < 2 seconds

Does this match your vision?

User: "Yes, that's exactly it!"

═══════════════════════════════════════════════════════════
PART 3: IMPLEMENTATION PLANNING
═══════════════════════════════════════════════════════════

Claude (implementation-planner skill activates):

Here's the implementation plan:

# Implementation Plan: Analytics Dashboard

## Success Criteria
- [ ] Dashboard displays WAU, signups, revenue metrics
- [ ] Line charts show 30-day trends
- [ ] Date range selector works (7/30/90/custom)
- [ ] PM/exec role-based access
- [ ] Page loads in < 2 seconds
- [ ] Responsive design

## Components
| File | Type | Purpose |
|------|------|---------|
| `frontend/dashboard/DashboardPage.tsx` | New | Main dashboard component |
| `frontend/dashboard/MetricCard.tsx` | New | Display current metric value |
| `frontend/dashboard/TrendChart.tsx` | New | Line chart for trends |
| `frontend/dashboard/DateRangeSelector.tsx` | New | Date range picker |
| `api/dashboard/dashboard.controller.ts` | New | API endpoints |
| `api/dashboard/dashboard.service.ts` | New | Query aggregation logic |
| `api/dashboard/middleware/role.guard.ts` | New | Role-based access |

## Tasks

### Phase 1: Backend - Data Aggregation (2 hours)
- [1.1] Create SQL queries for metrics (WAU, signups, revenue) (45 min)
- [1.2] Add date range filtering to queries (30 min)
- [1.3] Create dashboard controller with endpoints (30 min)
- [1.4] Add role guard for PM/exec access (15 min)

### Phase 2: Backend - Optimization (1 hour)
- [2.1] Add database indexes for query performance (30 min)
- [2.2] Add caching for expensive queries (30 min)

### Phase 3: Frontend - Components (3 hours)
- [3.1] Create dashboard page layout (30 min)
- [3.2] Create MetricCard component (30 min)
- [3.3] Create TrendChart component (with Chart.js or Recharts) (60 min)
- [3.4] Create DateRangeSelector component (30 min)
- [3.5] Add responsive styling (30 min)

### Phase 4: Integration (1 hour)
- [4.1] Connect frontend to API endpoints (30 min)
- [4.2] Add loading states and error handling (30 min)

### Phase 5: Testing & Polish (1 hour)
- [5.1] Unit tests for backend queries (20 min)
- [5.2] Manual testing with different date ranges (20 min)
- [5.3] Performance testing (verify < 2s load) (10 min)
- [5.4] UI polish and accessibility check (10 min)

**Total: ~8 hours (within 2-week deadline)**

## Dependencies
- Frontend depends on Phase 1 completion
- Optimization can run parallel to Phase 3
- Testing depends on Phase 4 completion

## Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Query performance with large dataset | Add caching, limit date range to 90 days max |
| Chart library learning curve | Use Recharts (React-friendly, good docs) |
| Role management not implemented | Use simple role check in middleware, improve later |

## Verification
```
✅ PM user logs in → can access dashboard
✅ Regular user logs in → denied access
✅ Dashboard loads in < 2 seconds
✅ Date range 7/30/90 days works
✅ Custom date range works
✅ Charts display correctly
✅ Responsive on mobile
```

Does this plan work for your timeline?

User: "Looks good, let's start"

═══════════════════════════════════════════════════════════
PART 4: IMPLEMENTATION (Abbreviated)
═══════════════════════════════════════════════════════════

Claude: Starting with Phase 1 - Backend Data Aggregation...

[Several iterations of implementation follow...]

Claude: Phase 1 complete! Dashboard API endpoints are ready:
- GET /api/dashboard/metrics
- GET /api/dashboard/trends
- Both accept date range parameters
- Role guard implemented

Moving to Phase 3 - Frontend Components...

[More implementation...]

Claude: Dashboard is complete! Let me verify all success criteria...

═══════════════════════════════════════════════════════════
PART 5: COMPLETION & VERIFICATION
═══════════════════════════════════════════════════════════

Claude: Dashboard implementation complete!

**Verification:**
✅ PM users can access dashboard (role guard working)
✅ Displays WAU, signups, revenue metrics
✅ Line charts show 30-day trends
✅ Date range selector (7/30/90/custom) working
✅ Page loads in 1.2 seconds (under 2s target)
✅ Responsive on mobile devices

**Summary:**
- Created 7 new files (3 frontend, 4 backend)
- Added database indexes for performance
- Implemented caching for expensive queries
- Total time: 8.5 hours (within estimate)

The dashboard is ready for your product review! 🎉
```

---

## Key Takeaways

### How the Skills Work Together

1. **requirements-clarifier** asks progressive questions
2. Stops when it has enough context
3. Confirms understanding before proceeding
4. **implementation-planner** creates structured plan
5. Breaks down work into phases
6. Identifies dependencies and risks
7. User approves, then implementation begins

### Progressive Questioning Pattern

```
Vague request
    ↓
2-3 critical questions (problem, users, success)
    ↓
User responds
    ↓
2-3 targeted follow-ups (scope, constraints, preferences)
    ↓
User responds
    ↓
Confirm understanding + ask for approval
    ↓
Create plan
    ↓
Implement
```

### Why This Works

| Aspect | Traditional Approach | Skills Approach |
|--------|---------------------|-----------------|
| **Assumptions** | Makes guesses, may be wrong | Asks questions first |
| **Rework** | High (fixing wrong assumptions) | Low (built right the first time) |
| **User confidence** | Low (what will I get?) | High (saw the plan first) |
| **Time spent** | Wasted on wrong features | Invested in understanding |

---

## Quick Reference

### requirements-clarifier Activation Triggers

- "Add [feature]"
- "Build [something]"
- "Fix [vague problem]"
- "Create [functionality]"
- "Implement [feature]"

### implementation-planner Activation Triggers

- After requirements-clarifier completes
- "Plan this"
- "How should I implement [feature]?"
- "Create a plan for [feature]"
- "Break down [complex task]"

### Conversation Pattern

```
User (vague)
  ↓
Skill: questions
  ↓
User (answers)
  ↓
Skill: more questions
  ↓
User (answers)
  ↓
Skill: confirms + creates plan
  ↓
User: approves
  ↓
Implementation begins
```

---

**Summary**: These skills work by progressively gathering context through questions, confirming understanding, then creating detailed plans before any code is written. This prevents the common problem of building the wrong thing.
