# Firebase Security Specification

## Data Invariants
- **User Integrity**: A user document must accurately reflect the authenticated user's UID.
- **Ownership Bound**: Resources like `games` and `videos` represent ownership via `creatorUid`, which must match the request's UID on creation.
- **System Control**: `global_settings` can only be modified by admins.
- **Username Uniqueness**: Handled by the application logic using the `users_by_username` collection, but rules must ensure only the user can write to their entry.

## The Dirty Dozen (Payloads to Reject)

1.  **Identity Theft (User)**: Creating a user document with a different `uid` than the auth token.
2.  **Shadow Field Injection**: Adding an unauthroized `isAdmin` field to a user document.
3.  **Privilege Escalation**: Modifying `robux` or `drovis` (currency) directly from the client.
4.  **Orphaned Resource**: Creating a `game` without a `creatorUid`.
5.  **Ownership Spoofing**: Creating a `game` with a `creatorUid` belonging to someone else.
6.  **State Hijacking (Game)**: Updating another user's game.
7.  **Resource Poisoning**: Sending a 2MB string as a `username`.
8.  **ID Poisoning**: Using a document ID containing malicious scripts or excessive length (>128 chars).
9.  **Unauthorized Administrative Access**: Any non-admin attempting to write to `global_settings`.
10. **Global Write**: Attempting to write to a non-existent collection (Default Deny).
11. **PII Leak**: A non-friend/non-admin attempting to read sensitive user fields (if split).
12. **Timestamp Fraud**: Providing a client-side `createdAt` that doesn't match `request.time`.

## Test Runner Plan
We will use `@firebase/rules-unit-testing` or similar if requested, but for now we follow the "Eight Pillars" to ensure these are impossible by definition in the rules.

## Conflict Report

| Collection | Identity Spoofing | State Shortcutting | Resource Poisoning |
| :--- | :--- | :--- | :--- |
| users | BLOCKED (isOwner) | BLOCKED (isValidUser) | BLOCKED (size checks) |
| games | BLOCKED (isDocOwner) | BLOCKED (isValidGame) | BLOCKED (size checks) |
| videos | BLOCKED (isDocOwner) | BLOCKED (isValidVideo) | BLOCKED (size checks) |
| studio_maps | BLOCKED (isOwner) | N/A | BLOCKED (size checks) |
