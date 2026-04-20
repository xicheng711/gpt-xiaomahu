# Family sharing refactor plan

This patch focuses on fixing the structural problems in the original app:

1. Use the cloud room id as the single family id everywhere.
2. Scope local storage by room id.
3. Validate invite codes against the cloud, not local device cache.
4. Hydrate full room snapshots after join/create/switch.
5. Separate user profile from family profile.

## Recommended architecture

### Global user data
- user profile
- auth session
- push token
- active family id

### Per-family data
- family profile / elder profile
- check-ins
- diaries
- announcements
- medications
- briefings
- cached room snapshot

## Critical migration rules

- Never keep a locally generated creator family id after the server returns roomId.
- Never trust local lookup for invite code verification.
- Never read profile/checkin/diary from a global unscoped key once multi-family is enabled.
