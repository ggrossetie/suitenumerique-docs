# Authentication in local development

This guide explains how authentication works when you run Docs locally, and
how to create or manage users for development.

If you just want to log in, jump to [Creating a new user](#creating-a-new-user)
and use the default `impress` / `impress` account.

## Two separate systems

Docs development relies on **two completely independent authentication systems**.
Mixing them up is the most common source of confusion.

| | Keycloak (the realm) | Django admin |
| --- | --- | --- |
| Purpose | Log into the **Docs application** | Manage backoffice data |
| Type | OpenID Connect (OIDC) identity provider | Django's built-in admin site |
| URL | `http://localhost:8083/realms/impress` (login) / `http://localhost:8080` (admin console) | `http://localhost:8071/admin` |
| Default credentials | `impress` / `impress` (realm user) | created with `make superuser` |
| Admin console login | `admin` / `admin` | the superuser's `admin_email` + password |

> [!IMPORTANT]
> The Django superuser (`make superuser`) **cannot** log into the Docs
> application. Application login always goes through Keycloak. Conversely,
> Keycloak realm users only appear in the Django database **after** their first
> successful login (see [How the link works](#how-django-and-keycloak-users-are-linked)).

## How login works

When you open <https://localhost:3000> and sign in:

1. You are redirected to **Keycloak** (`realms/impress`) to authenticate.
2. Keycloak validates the credentials and returns an OIDC token plus the
   `userinfo` response to the Docs backend.
3. The backend's OIDC authentication backend
   ([`core/authentication/backends.py`](../../src/backend/core/authentication/backends.py))
   looks up — or creates — the matching Django user.

The relevant OIDC endpoints are configured in
[`env.d/development/common`](../../env.d/development/common) (`OIDC_OP_*`),
and the realm itself is defined in
[`docker/auth/realm.json`](../../docker/auth/realm.json).

## How Django and Keycloak users are linked

The join key between a Keycloak account and a Django `User` is the OIDC **`sub`**
claim — a stable, opaque identifier issued by Keycloak. It is stored on the
`User.sub` field
([`core/models.py`](../../src/backend/core/models.py)).

On each login, `UserManager.get_user_by_sub_or_email(sub, email)` resolves the
user as follows:

1. **Match by `sub`** — if a user with that `sub` exists, return it.
2. **Fallback to email** (only if no `sub` match):
   - if `OIDC_FALLBACK_TO_EMAIL_FOR_IDENTIFICATION=True`, match by email
     (case-insensitive) and attach this `sub` to the existing user;
   - otherwise, if the email already exists and
     `OIDC_ALLOW_DUPLICATE_EMAILS=False`, login is rejected with a
     `DuplicateEmailError`.
3. **No match** — a new Django user is created on the fly, with the `sub`,
   `email`, and claims (`full_name`, `short_name`).

Note the two distinct email fields on the `User` model:

- `email` — the email coming from the OIDC token (Keycloak).
- `admin_email` — used **only** to log into the Django admin site.

A single `User` row can therefore carry both an OIDC identity (for the app) and
admin credentials (for the Django admin), as long as the `sub` matches.

## Creating a new user

### Default development users

The realm ships with these accounts (see
[`docker/auth/realm.json`](../../docker/auth/realm.json)):

| username | password | email |
| --- | --- | --- |
| `impress` | `impress` | `impress@impress.world` |
| `user-e2e-chromium` | `password-e2e-chromium` | `user.test@chromium.test` |
| `user-e2e-webkit` | `password-e2e-webkit` | `user.test@webkit.test` |
| `user-e2e-firefox` | `password-e2e-firefox` | `user.test@firefox.test` |

### Option 1 — Edit `realm.json` (recommended for development)

This is the most reliable method because the realm is **re-imported from this
file every time the Keycloak database is recreated** (see
[Why changes don't persist](#why-changes-in-the-keycloak-console-dont-persist)).

1. Add a user to the `users` array in
   [`docker/auth/realm.json`](../../docker/auth/realm.json):

   ```json
   {
     "username": "alice",
     "email": "alice@example.com",
     "firstName": "Alice",
     "lastName": "Doe",
     "enabled": true,
     "credentials": [
       {
         "type": "password",
         "value": "alice"
       }
     ],
     "realmRoles": ["user"]
   }
   ```

2. Recreate Keycloak so the realm is re-imported with a fresh database:

   ```bash
   docker compose down
   make run
   ```

3. Log into <https://localhost:3000> with `alice` / `alice`.

### Option 2 — Keycloak admin console

Useful for quick, throwaway experiments:

1. Open <http://localhost:8080> and log in with `admin` / `admin`.
2. Select the **`impress`** realm (top-left dropdown).
3. Go to **Users → Add user**, fill in username/email, then set a password under
   the **Credentials** tab (turn **Temporary** off).

> [!WARNING]
> Users created this way are **not persisted across container recreation**
> (see below). For a user you want to keep, use Option 1.

### Option 3 — Self-registration

The development realm has `registrationAllowed: true`, so you can also click
**Register** on the Keycloak login page to create an account yourself.

## Why changes in the Keycloak console don't persist

The `kc_postgresql` service in [`compose.yml`](../../compose.yml) has **no volume**
mounted on `/var/lib/postgresql/data`, so Keycloak's database is ephemeral.
Combined with the `--import-realm` flag, every time the containers are recreated
(`docker compose down` then `up`, a rebuild, etc.) the database starts empty and
`realm.json` is re-imported from scratch.

As a result, anything you change directly in the Keycloak admin console is lost
on the next recreation — `realm.json` is effectively the source of truth.

If you need the Keycloak database to survive restarts, add a volume to the
`kc_postgresql` service:

```yaml
kc_postgresql:
  image: postgres:14.3
  volumes:
    - ./data/kc_postgresql:/var/lib/postgresql/data
```

Once the database is persisted, `--import-realm` only imports the realm when it
does not already exist, so your console changes will no longer be overwritten.

## The Django admin

To access the Django admin (backoffice), create a superuser:

```bash
make superuser
```

Then open <http://localhost:8071/admin> and log in with the `admin_email` and
password you set. This account is independent from Keycloak.

## Troubleshooting

- **"I can log into `/admin` but not the app"** — you are using Django superuser
  credentials. Application login uses Keycloak; use a realm user such as
  `impress` / `impress`.
- **My new Keycloak user disappeared** — it was created in the admin console and
  wiped on container recreation. Add it to `realm.json` instead (Option 1).
- **Login rejected with a duplicate email error** — a different `sub` is trying
  to reuse an email already attached to another user. See
  [How the link works](#how-django-and-keycloak-users-are-linked) and the
  `OIDC_FALLBACK_TO_EMAIL_FOR_IDENTIFICATION` /
  `OIDC_ALLOW_DUPLICATE_EMAILS` settings.
