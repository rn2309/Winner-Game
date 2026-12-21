GOLD WINNER GAME — MULTIPLAYER MVP

1. In Supabase SQL Editor, run supabase_additional_setup.sql.
   This creates the profiles table used to show member names and replaces
   the completion insert policy with an unambiguous ownership check.

2. Host this folder as a static website (HTTPS required for email sign-in).
   The project URL and publishable key are already configured in index.html.
   The publishable key is intended for browser use; never put a secret/service-role key here.

3. In Supabase Authentication > URL Configuration:
   - Set Site URL to the final hosted app URL.
   - Add the same URL to Redirect URLs.

4. Open the hosted app, sign in by email magic link, create a challenge,
   then share the displayed invite code with friends.

Notes:
- This is an MVP. Each member can edit only their own goals and completions.
- Challenge members can view one another's goals and completion history.
- Existing local browser progress is migrated when the signed-in user creates
  their first challenge. It is not automatically merged when joining an existing one.
- Real-time push updates are not enabled yet; use Refresh to reload friends' progress.
