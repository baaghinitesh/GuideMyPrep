# 10 — Guide My Prep SECURITY, RBAC & DATA PRIVACY SPECIFICATION

---

## 1. Security Architecture Overview

The **Guide My Prep Security Framework** enforces multi-layered defense-in-depth across authentication, authorization, perimeter network protection, immutable audit trails, and zero-egress data privacy:

```mermaid
graph TD
    Client[Incoming Client Request] --> RateLimiter[1. Rate Limiting 100/15min]
    RateLimiter --> Helmet[2. Helmet HTTP Security Headers]
    Helmet --> CORS[3. Strict CORS Origin Whitelist]
    CORS --> JWT[4. JWT Signature & Timestamp Verification]
    JWT --> RBAC[5. Granular RBAC Permission Matrix]
    RBAC --> Controller[6. Controller Business Execution]
    Controller --> Audit[7. Immutable Audit Trail Logging]
```

---

## 2. Authentication & Token Invalidation Lifecycle

### Password Hashing & Safe Retrieval
- All passwords are encrypted with `bcrypt` (12 salt rounds) in `server/models/User.js`.
- Passwords are excluded from database queries by default (`select: false`).
- Plain-text candidate DOB comparison uses normalized format strings to prevent exposure.

### Token Invalidation on Password Change
To prevent stolen or stale JWT tokens from accessing resources, `server/middleware/auth.js` checks token issuance time (`decoded.iat`) against the user's `passwordChangedAt` timestamp:

```javascript
if (user.passwordChangedAt) {
  const changedTimestamp = parseInt(user.passwordChangedAt.getTime() / 1000, 10);
  if (decoded.iat < changedTimestamp) {
    return res.status(401).json({
      success: false,
      message: 'Authentication token expired: Password was recently changed. Please log in again.'
    });
  }
}
```

### Self-Service Password Reset & Recovery Lifecycle
Guide My Prep enforces a secure, multi-channel password recovery architecture:
1. **Academic Fast-Track for Students & Parents**:
   - Verification combines the user's registered identifier (`Student ID`, `Mobile Phone`, or `Email`) with their official Date of Birth (`dob`).
   - Validated against MongoDB records using `user.matchesDob()`.
   - On match, a temporary 15-minute cryptographic reset ticket is granted, allowing immediate self-service password reset without dependency on external email delivery.
2. **Cryptographic Token & OTP Dispatch for Staff & Faculty**:
   - Generates a 64-character random token (`crypto.randomBytes(32).toString('hex')`) and a 6-digit numeric OTP.
   - Hashed with SHA-256 (`resetPasswordToken`, `resetPasswordOtp`) and stored with a strict 15-minute expiration (`resetPasswordExpires`, `resetPasswordOtpExpires`).
   - Raw tokens are never stored in plain text.
3. **Session Cleansing & Audit Trails**:
   - Setting a new password clears all reset tokens, hashes the password via `bcrypt` (12 rounds), and updates `passwordChangedAt = Date.now()`, instantly invalidating any previously issued JWTs.
   - Every stage (`PASSWORD_RESET_DOB_VERIFY`, `PASSWORD_RESET_REQUEST`, `PASSWORD_RESET_SUCCESS`) is immutably logged in `AuditLog` with client IP address and user identification.

---

## 3. Role-Based Access Control (RBAC) Matrix

### Master Admin Immunity Guarantee (Rule #5)
The primary administrative account (`admin@guidemyprep.com`) possesses irrevocable access. Middleware prevents administrative lockout:

```javascript
if (req.user.email === 'baaghinitesh@gmail.com') {
  return next(); // Master Admin has universal access
}
```

### Granular Staff Permissions Matrix (`requirePermission(resource, action)`)

| Resource | Master Admin | Center Manager | Senior Faculty | Counselor | Student / Parent |
|---|:---:|:---:|:---:|:---:|:---:|
| **Authentication & Users** | Full CRUD | Read / Toggle | Self | Self | Self |
| **Admissions Leads CRM** | Full CRUD | Full CRUD | Read-Only | Full CRUD | Denied |
| **Batches & Timetable** | Full CRUD | Full CRUD | Read-Only | Read-Only | Read-Only |
| **Students & SIS 360** | Full CRUD | Full CRUD | Read / Attendance | Read / Verify Doc | Self Portal Only |
| **Fee Billing Ledger** | Full CRUD | Full CRUD | Denied | Read-Only | Self Ledger Only |
| **Exams & OMR Testing** | Full CRUD | Full CRUD | Full Mark Entry | Read-Only | Self Scores Only |
| **DPP Study Worksheets** | Full CRUD | Full CRUD | Create / Evaluate | Read-Only | View / Submit |
| **Faculty Logs & Payroll** | Full CRUD | Full / Approve | Submit Own Log | Denied | Denied |
| **Immutable Audit Log** | Full Read | Denied | Denied | Denied | Denied |

---

## 4. Perimeter Defenses & Server Hardening

Configured in `server/server.js`:
- **Helmet Middleware:** Enforces `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Strict-Transport-Security`, and Content Security Policies.
- **CORS Whitelist:** Restricts cross-origin requests exclusively to trusted frontend origins (`CLIENT_URL`).
- **Express Rate Limiting:**
  - Production: Strict cap of 100 requests per 15-minute window per IP.
  - Development: 2,000 requests per 15-minute window.
- **Payload Size Capping:** Strict 10MB limit on JSON and URL-encoded bodies to prevent memory exhaustion attacks.
- **Production Error Masking:** Stack traces are stripped from production API error envelopes.

---

## 5. Immutable Audit Trail

All administrative and destructive operations (`DELETE`, `UPDATE`, `ROLE_CHANGE`, `OVERRIDE`, `VERIFY_DOC`) automatically write to the immutable `AuditLog` collection in MongoDB (`server/middleware/audit.js`):

```javascript
await AuditLog.create({
  action: 'UPDATE_STUDENT_FEE_CONCESSION',
  performedBy: req.user._id,
  targetResource: 'Student',
  targetId: studentId,
  ipAddress: req.ip,
  userAgent: req.headers['user-agent'],
  changes: { before: oldConcession, after: newConcession },
  reason: req.body.concessionReason || 'Administrative approval'
});
```

---

## 6. Zero-Egress Student Data Privacy Standards

1. **Client-Side OMR Processing:**
   - Raw photographs of student answer sheets are processed via OpenCV.js WebAssembly within the browser. Only digitized score arrays are sent to the backend.
2. **Strict iLoveAPI Boundary (Rule #7.1):**
   - `ILOVEAPI_SECRET_KEY` is reserved strictly and exclusively for compressing PDF worksheets and institutional circulars. Never used for images.
3. **Private Cloudflare R2 Object Store (Rule #7.3):**
   - The R2 bucket is private. Academic materials are accessed exclusively through short-lived presigned download URLs expiring after 300 seconds.

