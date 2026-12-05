# secrets/

Local-only folder for RoadComms secrets. Everything here except this README and `*.example` files is git-ignored.

Keep a copy of every real secret in a password manager too — this folder is not backed up by git.

| File (planned) | What it holds |
| :--- | :--- |
| `supabase.env` | Supabase JWT secret, anon key, service-role key, Postgres password |
| `livekit.env` | LiveKit API key and secret |
| `AuthKey_XXXXXXXXXX.p8` | Apple push notification (APNs) key |
| `apple-signin.p8` | Sign in with Apple key |
| `server-ssh/` | SSH keys for the Oracle / Hetzner servers |

Commit only `*.example` files with placeholder values, e.g. `supabase.env.example`, so the required variables are documented.

The same secrets must be reused when moving servers (see README → Hosting), otherwise all users are logged out.
