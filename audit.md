# Codebase Audit Report — HealthPowr

**Auditor**: Senior Security Engineer  
**Date**: 2026-04-13  
**Status**: ✅ ALL ISSUES FIXED  

---

## Fix Summary

| ID | Issue | Severity | Status | Fix |
|----|-------|----------|--------|-----|
| CRIT-01 | Admin login via Client/Provider portals | 🔴 CRITICAL | ✅ FIXED | Strict equality role check — admin ≠ community_member, admin ≠ organization |
| CRIT-02 | Admin passkey in client JS bundle | 🔴 CRITICAL | ✅ FIXED | New Edge Function `verify-admin-passkey`; removed `VITE_ADMIN_PASSKEY` from `.env`; removed hardcoded fallback |
| CRIT-03 | Service role key in shared .env | 🔴 CRITICAL | ✅ FIXED | Removed from `.env`; documented to use `supabase secrets set`; created `.env.example` |
| CRIT-04 | Staff login no role enforcement | 🔴 CRITICAL | ✅ FIXED | Added `expectedRole: 'organization'` to `StaffAuthPage.tsx` signIn call |
| SEC-01 | CORS wildcard on Edge Functions | 🟠 HIGH | ✅ FIXED | Both Edge Functions now use `ALLOWED_ORIGIN` env var |
| SEC-04 | org_members INSERT too permissive | 🟠 HIGH | ✅ FIXED | Migration 024: restricted to org owner/admin or self-bootstrap |
| SEC-05 | organizations INSERT too permissive | 🟡 MEDIUM | ✅ FIXED | Migration 024: restricted to organization/admin roles |
| SEC-06 | conversations INSERT no validation | 🟡 MEDIUM | ✅ FIXED | Migration 024: `member_id = auth.uid()` required |
| SEC-07 | Error messages leak role info | 🟡 MEDIUM | ✅ FIXED | Generic "Account not found or unauthorized access." message |
| SEC-08 | Password change keeps other sessions | 🟡 MEDIUM | ✅ FIXED | `signOut({ scope: 'others' })` after password change |
| SEC-09 | No security headers | 🟡 MEDIUM | ✅ FIXED | `vercel.json` now includes X-Frame-Options, X-Content-Type-Options, etc. |
| RBAC-01 | Admin allowed through org gate | 🔴 HIGH | ✅ FIXED | Strict equality: `actualRole !== expectedRole` |
| RBAC-03 | Staff can self-promote role | 🟠 HIGH | ✅ FIXED | Migration 024: org_members UPDATE restricted to owner/admin |
| RBAC-04 | Staff can delete org members | 🟡 MEDIUM | ✅ FIXED | Migration 024: org_members DELETE restricted to owner/admin |
| RBAC-05 | Users can change own profile role | 🟡 MEDIUM | ✅ FIXED | Migration 024: trigger `prevent_role_self_change` blocks role changes |
| ROUTE-01 | Passkey bypass via sessionStorage | 🔴 HIGH | ✅ FIXED | Passkey validated server-side via Edge Function |
| AUTH-01 | Signup accepts admin role metadata | 🟡 MEDIUM | ✅ FIXED | Migration 024: `normalize_user_role` maps 'admin' → 'community_member' |
| AUTH-02 | JWT user_metadata trusted over profile | 🟡 MEDIUM | ✅ FIXED | Migration 024: `is_admin()`, `is_organization()`, `get_user_role()` trust profile first, then `app_metadata` only |

---

## Files Modified

| File | Changes |
|------|---------|
| `src/contexts/AuthContext.tsx` | Strict role equality; generic error messages |
| `src/pages/StaffAuthPage.tsx` | Added `expectedRole: 'organization'`; removed unused import |
| `src/pages/AdminPasskeyPage.tsx` | Server-side passkey validation via Edge Function |
| `src/routes/RequireAuth.tsx` | Strict role enforcement, no cross-portal access |
| `src/components/shared/AccountSettingsView.tsx` | Invalidate other sessions on password change |
| `.env` | Removed `VITE_ADMIN_PASSKEY`, `SUPABASE_SERVICE_ROLE_KEY`, unused keys |
| `vercel.json` | Added security headers |

## Files Created

| File | Purpose |
|------|---------|
| `supabase/functions/verify-admin-passkey/index.ts` | Server-side passkey validation Edge Function |
| `supabase/migrations/024_security_audit_fixes.sql` | RLS policy fixes, role protection triggers, JWT trust chain fix |
| `.env.example` | Safe environment variable template |

---

## Deployment Steps Required

### 1. Run the new database migration
```bash
# If using Supabase CLI:
supabase db push

# Or apply manually via Supabase SQL Editor:
# Copy contents of supabase/migrations/024_security_audit_fixes.sql
```

### 2. Deploy the new Edge Function
```bash
supabase functions deploy verify-admin-passkey
```

### 3. Set Supabase secrets
```bash
supabase secrets set ADMIN_PASSKEY=<your-strong-passkey>
supabase secrets set ALLOWED_ORIGIN=https://health-powr.vercel.app
```

### 4. Redeploy the frontend
```bash
# The updated .env no longer contains VITE_ADMIN_PASSKEY
# Vercel will pick up the new security headers from vercel.json
git add -A && git commit -m "fix: security audit — all critical issues resolved"
git push
```
