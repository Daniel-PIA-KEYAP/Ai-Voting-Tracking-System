# Ai-Voting-Tracking-System

## Population Update Authority (Locked Requirement)

### Absolute rule (code and database enforcement)

Only the **National Census Team** can update ward population data.

- Candidates: **NO** access
- Users: **NO** access
- Government Authorities: **NO** access
- LLG Administrators: **NO** access

Any unauthorized attempt to access the population update endpoint must be rejected and logged as a security violation.

### 3-way authentication required for Census Team account setup

National Census Team members must complete 3-way authentication setup before accessing population update functionality:

1. Strong password (minimum 12 chars with uppercase, lowercase, number, and symbol; store as bcrypt hash)
2. SMS OTP to registered government phone (phone number encrypted at rest)
3. Biometric (Face ID/Fingerprint) **or** FIDO2 hardware key (WebAuthn credential stored)

### Required role model

```sql
CREATE TABLE roles (
    id INT PRIMARY KEY,
    role_name VARCHAR(50) UNIQUE NOT NULL
);

INSERT INTO roles (id, role_name) VALUES
(1, 'user'),
(2, 'candidate'),
(3, 'census_team'),
(4, 'government_authority');
```

Population update authorization must map to `role_id = 3` (`census_team`) only.

### Required endpoint protection behavior

- Protect population update endpoints with a census-only authorization guard.
- Return `403 Forbidden` for non-census roles.
- Log every unauthorized attempt (user, role, endpoint, IP, timestamp) in a security violations store.

### Candidate dashboard reminder content

> ⚠️ Population data for all wards is managed **exclusively** by the National Census Team using 3-way authentication.  
> Candidates and users cannot update population numbers.  
> For census data questions, contact: `census@nsb.gov.pg`

### Summary of permissions

| Action | User | Candidate | Government Authority | National Census Team |
|---|---|---|---|---|
| View population data | ✅ Read only | ✅ Read only | ✅ Read only | ✅ Full access |
| Update ward population | ❌ | ❌ | ❌ | ✅ (with 3-way auth) |
| Create census team account | ❌ | ❌ | ❌ | ✅ (admin only) |
| View candidate dashboard | ❌ | ✅ | ❌ | ❌ |
| Follow/unfollow candidates | ✅ | ❌ | ❌ | ❌ |
