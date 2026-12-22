## Bug 1: Missing comma in ServiceRequest schema
- File: src/models/ServiceRequest.js
- Why it happened: The priority field definition lacked a trailing comma before status, causing a syntax error.
- Fix: Added the missing comma after the priority schema definition.

## Bug 2: Assignment instead of comparison in requireAdmin
- File: src/middleware/auth.js
- Why it happened: Using `=` inside `if (req.user.role = 'admin')` overwrote the role and always passed non-admin users.
- Fix: Changed the operator to strict equality (`===`).

## Bug 3: Missing ownership check on GET /api/requests/:id
- File: src/routes/requests.js
- Why it happened: The route returned any found request without verifying whether the caller was the owner or an admin.
- Fix: Added an `isOwnerOrAdmin` check that returns `403` for unauthorized users.

## Bug 4: Incorrect unresolved filter in category stats
- File: src/routes/requests.js
- Why it happened: Filtering with `$ne: 'Resolved'` mistakenly included `Closed` requests in unresolved counts.
- Fix: Filtered aggregation to open statuses (`Submitted`, `Assigned`, `In Progress`).

## Bug 5: Stack trace leaked in error responses
- File: src/middleware/errorHandler.js
- Why it happened: The error handler included `err.stack` and raw server messages in JSON responses.
- Fix: Removed `stack` and returned a generic message for `500`-level errors.

## Bug 6: Untrimmed assignee name on request assignment
- File: src/routes/requests.js
- Why it happened: `PATCH /:id/assign` saved `assignedTo` without trimming surrounding whitespace.
- Fix: Stored `assignedTo.trim()` before saving the request.

## Bug 7: Missing authorization/workflow edge-case review
- File: src/routes/requests.js
- Why it happened: Endpoint behavior for non-owner access and status transitions needed strict alignment with README rules.
- Fix: Verified route guards and request updates against the README specification without altering paths or response shapes.

## Warning 1: Duplicate Mongoose schema index on email
- File: src/models/User.js
- Why it happened: Email declared `unique: true` on the field and also called `userSchema.index({ email: 1 }, { unique: true })`.
- Fix: Removed the duplicate `userSchema.index` call.
