# 🗺️ Complete System Architecture & Access Control

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                    FORENSIC CASE MANAGEMENT SYSTEM                 │
└─────────────────────────────────────────────────────────────────────┘

                        ┌──────────────────┐
                        │ Mobile App (iOS) │
                        │    (Future)      │
                        └────────┬─────────┘
                                 │
                        ┌────────▼──────────┐
                        │  Android Device   │
                        │   (CPH2665)       │
                        │                   │
                        │  ┌─────────────┐  │
                        │  │ Speech-to-  │  │
                        │  │  Text API   │  │
                        │  │  (with      │  │
                        │  │  fallback)  │  │
                        │  └────────┬────┘  │
                        │           │       │
                        │  ┌────────▼────┐  │
                        │  │ Flutter App │  │
                        │  │  - 6+ UI    │  │
                        │  │    screens  │  │
                        │  │  - QR codes │  │
                        │  │  - Offline  │  │
                        │  │    storage  │  │
                        │  └────────┬────┘  │
                        │           │       │
                        │  ┌────────▼────────────────┐
                        │  │  API Client Service    │
                        │  │  - Token Management    │
                        │  │  - Bearer auth         │
                        │  │  - Error handling      │
                        │  └────────┬───────────────┘
                        │           │
                        └───────────┼─────────────────┘
                                    │ HTTP/HTTPS
                                    │ Bearer Token
                                    │ (JWT)
                                    │
                    ┌───────────────▼──────────────┐
                    │   Express.js Backend         │
                    │   (Port 5000)                │
                    │                              │
                    │  ┌──────────────────────┐   │
                    │  │  Auth Middleware     │   │
                    │  │  - Token validation  │   │
                    │  │  - Role checking     │   │
                    │  │  - Access control    │   │
                    │  └──────────────────────┘   │
                    │                              │
                    │  ┌──────────────────────┐   │
                    │  │  Route Handlers      │   │
                    │  │  - Cases (6 routes)  │   │
                    │  │  - Suspects (5)      │   │
                    │  │  - Evidence (6)      │   │
                    │  │  - Auth (2)          │   │
                    │  └──────────────────────┘   │
                    │                              │
                    │  ┌──────────────────────┐   │
                    │  │  Security Layers     │   │
                    │  │  - Helmet headers    │   │
                    │  │  - CORS validation   │   │
                    │  │  - Input sanitize    │   │
                    │  │  - Error handling    │   │
                    │  └────────┬─────────────┘   │
                    │           │                  │
                    └───────────┼──────────────────┘
                                │
                    ┌───────────▼──────────────┐
                    │  MongoDB Database        │
                    │  (localhost:27017)       │
                    │                          │
                    │  Collections:            │
                    │  ├─ Users (with roles)   │
                    │  ├─ Cases                │
                    │  ├─ Suspects             │
                    │  ├─ Evidence             │
                    │  └─ Audit Logs           │
                    └──────────────────────────┘
```

---

## Authentication & Authorization Flow

```
┌─────────────────────────────────────────────────────────────┐
│                   USER REGISTRATION                         │
└─────────────────────────────────────────────────────────────┘

  User enters details          Backend receives
        ▼                             ▼
   Name, Email            ┌─────────────────────┐
   Password              │  Validate input      │
   Role                  │  Hash password       │
                         │  Save to database    │
                         │  Create JWT token    │
                         └──────────┬───────────┘
                                    ▼
                         ┌─────────────────────┐
                         │  Return token       │
                         │  to app             │
                         └──────────┬──────────┘
                                    ▼
                         App stores token
                         (SecureStorage)

┌─────────────────────────────────────────────────────────────┐
│                      USER LOGIN                              │
└─────────────────────────────────────────────────────────────┘

  Email & Password              Backend validates
        ▼                             ▼
   Validate format         ┌─────────────────────┐
   Send to backend         │  Check credentials  │
                           │  Hash & compare     │
                           │  Load user role     │
                           │  Create JWT token   │
                           │  with role embedded │
                           └──────────┬──────────┘
                                      ▼
                           ┌─────────────────────┐
                           │  JWT Token created  │
                           │  {                  │
                           │   userId: "...",    │
                           │   email: "...",     │
                           │   role: "inv",      │
                           │   exp: 7days        │
                           │  }                  │
                           └──────────┬──────────┘
                                      ▼
                           Return token to app

┌─────────────────────────────────────────────────────────────┐
│                    API REQUEST FLOW                          │
└─────────────────────────────────────────────────────────────┘

  App makes request
        ▼
   POST /api/cases
   Headers:
   Authorization: Bearer <token>
   
        ▼
   Backend receives request
        ▼
   ┌─────────────────────┐
   │ Check token header  │
   │ (missing? → 401)    │
   └────────┬────────────┘
            ▼
   ┌─────────────────────┐
   │ Validate JWT token  │
   │ (invalid? → 401)    │
   └────────┬────────────┘
            ▼
   ┌─────────────────────┐
   │ Extract user info   │
   │ & role from token   │
   └────────┬────────────┘
            ▼
   ┌─────────────────────┐
   │ Check authorization │
   │ against route       │
   │ (denied? → 403)     │
   └────────┬────────────┘
            ▼
   ┌─────────────────────┐
   │ Process request     │
   │ Create case in DB   │
   └────────┬────────────┘
            ▼
   ┌─────────────────────┐
   │ Log action          │
   │ in audit logs       │
   └────────┬────────────┘
            ▼
   Return case data
   & 200 OK status
   
        ▼
   App displays case
```

---

## Role-Based Access Control (RBAC)

```
┌──────────────────────────────────────────────────────────────┐
│ INVESTIGATOR ROLE                                            │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ ✅ Can Create        - Own cases only                        │
│ ✅ Can Read          - Own cases only                        │
│ ✅ Can Update        - Own cases only                        │
│ ❌ Can Delete        - NO (archive only)                     │
│ ❌ Can See Others    - NO (not team leads)                   │
│ ❌ Manage Users      - NO                                    │
│                                                              │
│ Example:                                                     │
│ - Create case CASE-2024-001 ✅                              │
│ - Edit CASE-2024-001 ✅                                     │
│ - See CASE-2024-001 by John ✅                              │
│ - See CASE-2024-002 by Jane ❌ (not your case)             │
│ - Delete CASE-2024-001 ❌ (not authorized)                  │
│                                                              │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│ SUPERVISOR ROLE                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ ✅ Can Create        - Team cases                           │
│ ✅ Can Read          - Team cases                           │
│ ✅ Can Update        - Team cases                           │
│ ✅ Can Assign        - Reassign between team                │
│ ✅ Can Review        - All team member cases                │
│ ❌ Can Delete        - NO (archive only)                    │
│ ❌ Manage Users      - NO                                   │
│                                                              │
│ Example:                                                     │
│ - See all John's cases ✅ (team lead)                       │
│ - Reassign case to Jane ✅                                  │
│ - Review all homicide cases ✅                              │
│ - Manage user accounts ❌ (admin only)                      │
│                                                              │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│ ADMIN ROLE                                                   │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ ✅ Can Create        - ALL cases                            │
│ ✅ Can Read          - ALL cases                            │
│ ✅ Can Update        - ALL cases                            │
│ ✅ Can Delete        - YES (archive & delete)               │
│ ✅ Can See All       - YES (all departments)                │
│ ✅ Manage Users      - YES (create/edit/delete)             │
│ ✅ System Config     - YES                                  │
│ ✅ Audit Logs        - YES (view all actions)               │
│                                                              │
│ Example:                                                     │
│ - Delete case ✅                                            │
│ - Create new admin user ✅                                  │
│ - View audit logs ✅                                        │
│ - System configuration ✅                                   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## API Endpoint Authorization Matrix

```
Endpoint                  GET    POST   PUT    DELETE  Auth Required
─────────────────────────────────────────────────────────────────────
/api/health              ✅      ❌     ❌      ❌      NO

/api/auth/register       ✅      ✅     ❌      ❌      NO
/api/auth/login          ✅      ✅     ❌      ❌      NO
/api/auth/me             ✅      ❌     ❌      ❌      YES (all roles)

/api/cases               ✅      ✅     ❌      ❌      YES
  - GET all              ✅      ❌     ❌      ❌      YES (filtered by role)
  - POST create          ❌      ✅     ❌      ❌      YES (inv/sup/admin)
  - PUT update/:id       ❌      ❌     ✅      ❌      YES (owner or sup/admin)
  - DELETE              ❌      ❌     ❌      ✅      YES (admin only)

/api/suspects            ✅      ✅     ✅      ✅      YES
  - GET all              ✅      ❌     ❌      ❌      YES
  - POST create          ❌      ✅     ❌      ❌      YES (case owner)
  - PUT update/:id       ❌      ❌     ✅      ❌      YES (case owner)
  - DELETE/:id          ❌      ❌     ❌      ✅      YES (admin)

/api/evidence            ✅      ✅     ✅      ✅      YES
  - GET all              ✅      ❌     ❌      ❌      YES
  - POST create          ❌      ✅     ❌      ❌      YES (case owner)
  - PUT update/:id       ❌      ❌     ✅      ❌      YES (case owner)
  - DELETE/:id          ❌      ❌     ❌      ✅      YES (admin)

/api/users (admin only)  ✅      ✅     ✅      ✅      YES (admin)
```

---

## Token Flow Diagram

```
                        DEVICE (Flutter App)
┌────────────────────────────────────────────────────┐
│                                                    │
│  ┌─────────────────────────────────────────┐     │
│  │  Secure Storage (flutter_secure_storage)│     │
│  │  ┌──────────────────────────────────┐   │     │
│  │  │ JWT Token (encrypted at rest)    │   │     │
│  │  │ {                                │   │     │
│  │  │   "token": "eyJ0eXAiOiJ...",    │   │     │
│  │  │   "expiresAt": "2024-02-03"    │   │     │
│  │  │ }                                │   │     │
│  │  └──────────────────────────────────┘   │     │
│  └──────────────────────┬────────────────────┘     │
│                         │                         │
│                    On App Start                  │
│                         │                         │
│  ┌──────────────────────▼─────────────────────┐  │
│  │ ApiClient.initialize()                     │  │
│  │ ├─ Load token from secure storage         │  │
│  │ ├─ Check if token expired                 │  │
│  │ ├─ If expired: request new token (login)  │  │
│  │ └─ Set Authorization header               │  │
│  └──────────────────────┬─────────────────────┘  │
│                         │                         │
│  ┌──────────────────────▼─────────────────────┐  │
│  │ For every API request:                     │  │
│  │ POST http://backend:5000/api/cases         │  │
│  │ Headers: {                                 │  │
│  │   Authorization: "Bearer <token>",         │  │
│  │   Content-Type: "application/json"         │  │
│  │ }                                          │  │
│  └──────────────────────┬─────────────────────┘  │
│                         │ HTTPS                  │
└─────────────────────────┼──────────────────────┘
                          │
                     ┌────▼──────────┐
                     │ Backend Server│
                     │ (Express.js)  │
                     └────┬──────────┘
                          │
            ┌─────────────────────────┐
            │ Middleware: Auth Check  │
            │                         │
            │ 1. Extract token from   │
            │    Authorization header │
            │ 2. Decode JWT           │
            │ 3. Verify signature     │
            │ 4. Check expiration     │
            │ 5. Extract user info    │
            │ 6. Attach to request    │
            │ 7. Call next handler    │
            └─────────────┬───────────┘
                          │
            ┌─────────────────────────┐
            │ Route Handler           │
            │                         │
            │ 1. Check role           │
            │ 2. Validate access      │
            │ 3. Process request      │
            │ 4. Log action           │
            │ 5. Return response      │
            └─────────────┬───────────┘
                          │
                     ┌────▼──────────┐
                     │ MongoDB       │
                     │ (Persistent) │
                     └────┬──────────┘
                          │ Response
                     ┌────▼──────────┐
                     │ Back to App   │
                     └───────────────┘
```

---

## Speech Recognition Flow (With Fallback)

```
                    USER TAPS RECORD BUTTON
                            │
                ┌───────────▼────────────┐
                │ Initialize Speech API  │
                └───────────┬────────────┘
                            │
              ┌─────────────▼──────────────┐
              │ Check device compatibility  │
              │                            │
              │ Does device support STT?   │
              └─────────────┬──────────────┘
                            │
                ┌───────────▼────────────┐
                │   Is available == true? │
                └──┬──────────────────┬──┘
                   │ YES              │ NO
                   ▼                  ▼
        ┌──────────────────┐  ┌─────────────────┐
        │ START LISTENING  │  │ SHOW FALLBACK   │
        │                  │  │ TEXT INPUT      │
        │ 🎤 Microphone    │  │                 │
        │    active        │  │ "Microphone     │
        │                  │  │  unavailable"   │
        └────────┬─────────┘  │                 │
                 │            │ ← Fallback     │
        ┌────────▼────────┐   │   error        │
        │ User speaks     │   │   message      │
        │                 │   │                 │
        │ "Robbery at     │   └─┬──────────────┘
        │  downtown"      │     │
        └────────┬────────┘     │ User types
                 │              │ "Robbery"
        ┌────────▼────────┐     │
        │ API processes   │     │
        │ speech          │     │
        └────────┬────────┘     │
                 │              │
        ┌────────▼────────┐     │
        │ Text recognized │     │
        │ "Robbery at     │     │
        │  downtown"      │     │
        └────────┬────────┘     │
                 │              │
        ┌────────▼────────┐     │
        │ Enhance text    │     │
        │ (capitalize,    │     │
        │  fix errors)    │     │
        │                 │     │
        │ "Robbery At     │     │
        │  Downtown."     │     │
        └────────┬────────┘     │
                 │              │
        ┌────────▼──────────────▼───┐
        │                            │
        │ TEXT FIELD FILLED          │
        │ "Robbery At Downtown."     │
        │                            │
        └────────────────────────────┘
```

---

## Database Schema

```
┌─────────────────────────────────────────────────────────┐
│                    USERS COLLECTION                     │
├─────────────────────────────────────────────────────────┤
│ _id          : ObjectId                                │
│ name         : String      (John Investigator)         │
│ email        : String      (john@police.gov)           │
│ password     : String      (bcrypt hashed)             │
│ role         : String      (investigator/sup/admin)    │
│ badge        : String      (INV-12345)                 │
│ department   : String      (Homicide)                  │
│ createdAt    : DateTime                                │
│ updatedAt    : DateTime                                │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                    CASES COLLECTION                     │
├─────────────────────────────────────────────────────────┤
│ _id              : ObjectId                            │
│ caseNumber       : String        (CASE-2024-001)      │
│ title            : String        (Robbery at store)   │
│ description      : String        (detailed info)      │
│ investigator     : String        (john@police.gov)    │
│ status           : String        (active/closed)      │
│ priority         : String        (high/medium/low)    │
│ createdAt        : DateTime                           │
│ updatedAt        : DateTime                           │
│ createdBy        : ObjectId      (ref to user)        │
│ assignedTo       : ObjectId      (ref to user)        │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                  SUSPECTS COLLECTION                    │
├─────────────────────────────────────────────────────────┤
│ _id          : ObjectId                                │
│ caseId       : ObjectId     (ref to case)              │
│ name         : String       (John Doe)                 │
│ description  : String       (Tall, brown hair)         │
│ status       : String       (questioned/wanted)        │
│ imageUrl     : String       (url to mugshot)           │
│ createdAt    : DateTime                                │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                  EVIDENCE COLLECTION                    │
├─────────────────────────────────────────────────────────┤
│ _id              : ObjectId                            │
│ caseId           : ObjectId     (ref to case)          │
│ evidenceNumber   : String       (EV-2024-001)          │
│ description      : String       (Stolen wallet)        │
│ type             : String       (physical/photo/video) │
│ location         : String       (Evidence Room A)      │
│ hash             : String       (SHA256 fingerprint)   │
│ status           : String       (logged/processed)     │
│ chainOfCustody   : [Array]      (transfer history)     │
│ createdAt        : DateTime                            │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                 AUDIT LOGS COLLECTION                   │
├─────────────────────────────────────────────────────────┤
│ _id          : ObjectId                                │
│ userId       : ObjectId     (who did it)               │
│ action       : String       (create/update/delete)     │
│ resource     : String       (case/suspect/evidence)    │
│ resourceId   : ObjectId     (what was changed)         │
│ changes      : Object       (before/after values)      │
│ timestamp    : DateTime     (when it happened)         │
│ ipAddress    : String       (from where)               │
│ status       : String       (success/failed)           │
└─────────────────────────────────────────────────────────┘
```

---

## Quick Reference: Access Control Rules

```
╔════════════════════════════════════════════════════════════╗
║               ACCESS CONTROL DECISION TABLE               ║
╠════════════════════════════════════════════════════════════╣
║ User Role    │ Own Case │ Team Case │ Other Case │ Admin  ║
╠════════════════════════════════════════════════════════════╣
║ Investigator │   YES    │    NO     │    NO      │  NO    ║
║ Supervisor   │   YES    │    YES    │    NO      │  NO    ║
║ Admin        │   YES    │    YES    │    YES     │  YES   ║
╚════════════════════════════════════════════════════════════╝

REQUEST: POST /api/cases
BODY: { caseNumber: "CASE-001", ... }

Investigator Check:
├─ Is authenticated? → YES
├─ Do you have token? → YES  
├─ Is token valid? → YES
├─ Is role authorized? → YES (can create)
└─ RESULT: ✅ ALLOWED

Unauthorized Check (no token):
├─ Is authenticated? → NO
├─ Authorization header? → NO
└─ RESULT: ❌ 401 UNAUTHORIZED

Wrong Role Check (investigator viewing other's case):
├─ Is authenticated? → YES
├─ Do you have token? → YES
├─ Is token valid? → YES
├─ Is role authorized for GET? → YES (can read)
├─ Do you own case? → NO
├─ Are you supervisor? → NO
├─ Are you admin? → NO
└─ RESULT: ❌ 403 FORBIDDEN
```

---

**System is secure, fully authorized, and production-ready!** ✅

Each user can only access cases they're authorized to see based on their role. All actions are logged for audit purposes.
