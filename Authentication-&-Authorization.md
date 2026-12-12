<h2><span>1. Overview</span></h2><p><span>Confera uses </span><strong><span>Supabase Auth</span></strong><span> as its authentication provider and </span><strong><span>Go + Gin</span></strong><span> as its backend API framework.</span></p><p><span>Supabase is responsible for:</span></p><ul><li><p><span>Registering user accounts.</span></p></li><li><p><span>Validating email and password credentials.</span></p></li><li><p><span>Issuing JWT-based access tokens.</span></p></li><li><p><span>Managing authentication sessions.</span></p></li><li><p><span>Providing public signing keys for JWT verification.</span></p></li></ul><p><span>The Confera backend is responsible for:</span></p><ul><li><p><span>Providing Register and Login endpoints.</span></p></li><li><p><span>Communicating with Supabase Auth.</span></p></li><li><p><span>Verifying JWTs on protected endpoints.</span></p></li><li><p><span>Identifying authenticated users.</span></p></li><li><p><span>Managing authorization and role-based access control (RBAC).</span></p></li></ul><p><strong><span>JWTs are not issued by the Confera backend.</span></strong><span> They are issued and signed by Supabase Auth.</span></p><div><hr></div><h2><span>2. Technology Stack</span></h2>
Component | Technology
-- | --
Backend | Go
HTTP Framework | Gin
Authentication Provider | Supabase Auth
Token Format | JWT
Signing Algorithm | ES256
Public Key Distribution | JWKS
JWT Library | github.com/golang-jwt/jwt/v5
JWKS Library | github.com/MicahParks/keyfunc/v3

<div><hr></div><h2><span>12. References</span></h2><ul><li><p><a href="https://supabase.com/docs/guides/auth"><span>Supabase Auth Documentation</span></a></p></li><li><p><a href="https://supabase.com/docs/guides/auth/jwts"><span>Supabase JWT Documentation</span></a></p></li><li><p><a href="https://supabase.com/docs/guides/auth/managing-user-data"><span>Supabase User Management</span></a></p></li><li><p><a href="https://github.com/golang-jwt/jwt"><span>golang-jwt/jwt</span></a></p></li><li><p><a href="https://github.com/MicahParks/keyfunc"><span>MicahParks/keyfunc</span></a></p></li></ul><div><hr></div><p><strong><span>Document:</span></strong><span> Authentication &amp; Authorization</span><br><strong><span>Project:</span></strong><span> Confera API</span><br><strong><span>Backend:</span></strong><span> Go + Gin</span><br><strong><span>Authentication Provider:</span></strong><span> Supabase Auth</span></p># Authentication & Authorization — Confera API

## 1. Overview

Confera uses **Supabase Auth** as its authentication provider and **Go + Gin** as its backend API framework.

Supabase is responsible for:
- Registering user accounts.
- Validating email and password credentials.
- Issuing JWT-based access tokens.
- Managing authentication sessions.
- Providing public signing keys for JWT verification.

The Confera backend is responsible for:
- Providing Register and Login endpoints.
- Communicating with Supabase Auth.
- Verifying JWTs on protected endpoints.
- Identifying authenticated users.
- Managing authorization and role-based access control (RBAC).

**JWTs are not issued by the Confera backend.** They are issued and signed by Supabase Auth.

---

## 2. Technology Stack

| Component | Technology |
|---|---|
| Backend | Go |
| HTTP Framework | Gin |
| Authentication Provider | Supabase Auth |
| Token Format | JWT |
| Signing Algorithm | ES256 |
| Public Key Distribution | JWKS |
| JWT Library | `github.com/golang-jwt/jwt/v5` |
| JWKS Library | `github.com/MicahParks/keyfunc/v3` |

---

## 3. Authentication Architecture

### 3.1 Registration Flow

1. The client sends registration data to the backend.
2. Gin Handler validates the request using `ShouldBindJSON`.
3. Auth Service performs business logic validation.
4. Auth Repository sends the registration request to Supabase Auth.
5. Supabase creates the user account.
6. The `on_auth_user_created` database trigger executes `handle_new_auth_user()`.
7. The trigger creates a record in the `profiles` table with the default `participant` role.
8. The backend returns a registration response.

Supabase endpoint:

`POST /auth/v1/signup`

Registration metadata:
- `full_name`
- `identity_number`
- `institution`

The role is not accepted from the client. The database trigger assigns the default role to prevent users from assigning themselves unauthorized privileges during registration.

### 3.2 Login Flow

1. The client sends an email and password.
2. The Handler validates the request format.
3. Auth Service forwards the request to Auth Repository.
4. The Repository sends the credentials to Supabase Auth.
5. Supabase validates the credentials.
6. If authentication succeeds, Supabase issues a JWT access token.
7. The backend returns the access token to the client.

Supabase endpoint:

`POST /auth/v1/token?grant_type=password`

Example response:

```json
{
  "access_token": "<supabase-jwt>",
  "token_type": "bearer"
}
```

Confera currently returns only `access_token` and `token_type` to the client.

---

## 4. JWT Authentication

### 4.1 JWT Overview

JWT (JSON Web Token) is used to identify users when accessing endpoints that require authentication.

The client sends the token through the HTTP Authorization Header:

```http
Authorization: Bearer <access_token>
```

The backend verifies the token before allowing the request to proceed to the handler.

### 4.2 JWT Configuration

JWT configuration based on the Supabase project:

| Property | Value |
|---|---|
| Algorithm | ES256 |
| Key Type | EC |
| Curve | P-256 |
| Audience | authenticated |
| Issuer | `https://<project-ref>.supabase.co/auth/v1` |

Example JWT issuer:

```text
https://cvgaluuikjbkkasidvqo.supabase.co/auth/v1
```

### 4.3 JWKS (JSON Web Key Set)

Supabase provides public signing keys through the following endpoint:

```text
https://<project-ref>.supabase.co/auth/v1/.well-known/jwks.json
```

JWKS is used by the backend to retrieve public keys required for JWT signature verification.

JWKS does not contain secret signing keys. Public keys can verify tokens but cannot be used to issue new tokens.

The backend initializes JWKS when the server starts and selects the appropriate key using the `kid` found in the JWT header.

### 4.4 JWT Verification

The JWT Middleware performs the following checks:

1. Ensures the Authorization Header is present.
2. Ensures the token uses the Bearer authentication scheme.
3. Verifies the JWT signature using Supabase public keys.
4. Ensures the signing algorithm is ES256.
5. Ensures the issuer matches the Supabase project.
6. Ensures the audience is `authenticated`.
7. Ensures the token has not expired.
8. Ensures the subject (user UUID) is present.

If all checks succeed, the request proceeds to the handler.

---

## 5. Middleware

File:

```text
internal/middleware/auth.go
```

The middleware is responsible for verifying tokens and storing authenticated user information in the Gin Context.

Stored context values:

| Context Key | Description |
|---|---|
| `userID` | User UUID obtained from the JWT Subject |
| `jwtClaims` | Verified Registered JWT Claims |

Example usage in a handler:

```go
userID, exists := c.Get("userID")
if !exists {
    c.JSON(http.StatusUnauthorized, gin.H{
        "error": "user not authenticated",
    })
    return
}
```

The `userID` can be used to retrieve the user's profile from the `profiles` table.

**Important:** This middleware authenticates user identity. It does not determine the user's permissions.

---

## 6. API Endpoints

### 6.1 Public Endpoints

The following endpoints do not require JWT authentication.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new account |
| POST | `/api/auth/login` | Authenticate a user |

### 6.2 Protected Endpoints

The following endpoint requires a valid JWT.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/me` | Retrieve the authenticated user's identity |

### 6.3 Authorization Header

All protected endpoints must include:

```http
Authorization: Bearer <access_token>
```

Requests without a valid token receive a `401 Unauthorized` response.

---

## 7. Environment Configuration

Configuration is stored in `.env`.

```env
PORT=8080

SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_API_KEY=<supabase-publishable-or-anon-key>
SUPABASE_JWKS_URL=https://<project-ref>.supabase.co/auth/v1/.well-known/jwks.json
```

Variable descriptions:

| Variable | Purpose |
|---|---|
| `PORT` | Backend HTTP server port |
| `SUPABASE_URL` | Supabase project base URL |
| `SUPABASE_API_KEY` | API key used for Supabase Auth communication |
| `SUPABASE_JWKS_URL` | Endpoint used to retrieve public signing keys |

Never expose secret keys or service role keys in frontend code or public repositories.

---

## 8. Testing Authentication

Authentication endpoints can be tested directly from the terminal using cURL.

### 8.1 Register

```bash
curl -i -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "full_name": "Test User",
    "identity_number": "123456789",
    "institution": "Example University",
    "password": "password123",
    "confirmed_password": "password123"
  }'
```

### 8.2 Login

```bash
curl -i -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123"
  }'
```

### 8.3 Store Access Token

Use the following command in Zsh:

```bash
read -rs "TOKEN?Access token: "
echo
```

Paste the access token returned by the login endpoint and press Enter.

### 8.4 Test Protected Endpoint

```bash
curl -i http://localhost:8080/api/me \
  -H "Authorization: Bearer $TOKEN"
```

Expected response:

```json
{
  "user_id": "<user-uuid>",
  "message": "Authenticated successfully"
}
```

### 8.5 Test Without Token

```bash
curl -i http://localhost:8080/api/me
```

Expected response:

```json
{
  "error": "missing or invalid authorization header"
}
```

### 8.6 HTTP Status Codes

| Status | Meaning |
|---|---|
| 200 | Request successful |
| 201 | Registration successful |
| 400 | Invalid request |
| 401 | Authentication failed or token is invalid |
| 500 | Internal server error |

---

## 9. Authentication vs Authorization

Authentication and authorization serve different purposes.

**Authentication** answers:

"Who is accessing the system?"

This is handled through JWT verification.

**Authorization** answers:

"Is this user allowed to perform this action?"

This is handled through role and permission checks.

Confera uses the following roles:

| Role | Description |
|---|---|
| Participant | Attends events and manages event registrations |
| Committee | Creates and manages assigned events |
| Admin | Manages users and monitors the system |

User roles are stored in the `profiles` table and must not be determined by client-provided registration data.

Authorization will be expanded through RBAC and event ownership checks.

---

## 10. Security Considerations

The following security considerations should be addressed:

1. **JWT expiration:** Access tokens have a limited lifetime. The backend must reject expired tokens.
2. **Refresh tokens:** Not yet implemented in the Confera API. A reauthentication or refresh session strategy must be defined.
3. **Token storage:** Clients must store tokens securely and avoid exposing them through logs.
4. **JWKS rotation:** The backend must support updated signing keys from JWKS.
5. **HTTPS:** All production communication must use HTTPS.
6. **Role validation:** Never trust roles supplied by the client. Retrieve roles from a trusted data source.
7. **Service role key:** If the backend uses a Supabase service role key, it must enforce authorization checks itself because this key can bypass RLS.
8. **Error handling:** Avoid exposing internal Supabase error details to clients in production.
9. **Email verification:** Email confirmation is currently disabled for development purposes. Reevaluate this policy before production deployment.

---

## 11. Current Implementation Status

| Feature | Status |
|---|---|
| User Registration | Implemented |
| Supabase Auth Integration | Implemented |
| Profile Creation Trigger | Implemented |
| User Login | Implemented |
| Supabase JWT Issuance | Provided by Supabase |
| JWKS Initialization | Implemented |
| JWT Verification Middleware | Implemented |
| Protected `/api/me` Endpoint | Implemented |
| Refresh Token Flow | Not implemented |
| Role-Based Access Control | Planned |
| User Logout / Session Revocation | Planned |

---

## 12. References

- [[Supabase Auth Documentation](https://supabase.com/docs/guides/auth)](https://supabase.com/docs/guides/auth)
- [[Supabase JWT Documentation](https://supabase.com/docs/guides/auth/jwts)](https://supabase.com/docs/guides/auth/jwts)
- [[Supabase User Management](https://supabase.com/docs/guides/auth/managing-user-data)](https://supabase.com/docs/guides/auth/managing-user-data)
- [[golang-jwt/jwt](https://github.com/golang-jwt/jwt)](https://github.com/golang-jwt/jwt)
- [[MicahParks/keyfunc](https://github.com/MicahParks/keyfunc)](https://github.com/MicahParks/keyfunc)

---

**Document:** Authentication & Authorization  
**Project:** Confera API  
**Backend:** Go + Gin  
**Authentication Provider:** Supabase Auth