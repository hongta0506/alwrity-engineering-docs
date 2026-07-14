# Secret Exposure Runbook

## Immediate rules

- Never copy credential values into docs, issues, chat, terminal history, screenshots, or evidence.
- Treat Git history, forks, CI artifacts, and deployed copies as exposed.
- File deletion does not replace credential rotation.

## Procedure

1. Identify secret type, environments, owner, and first known commit.
2. Notify security and service owners.
3. Revoke or disable exposed credential.
4. Rotate at authoritative provider (Clerk, Gemini, Stripe, etc.).
5. Update delivery mechanism (Render env vars, Vercel env vars).
6. Verify old credential is rejected and new one works.
7. Record incident ID, affected systems, timestamps, and rotation proof.

## Prevention

- Never commit `.env` files.
- Use platform secret management (Render/Vercel env vars).
- Enable GitHub secret scanning.
- Rotate keys on team member departure.
