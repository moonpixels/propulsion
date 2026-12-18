# Boundaries and callers

Adapt the JavaScript examples to the project's idioms.

## Give a capability a complete operation

When a request and a background import can both replace an avatar, keep HTTP validation and response mapping in the handler. Put image preparation, storage and safe replacement in the avatar module.

```js
// Before, each caller must know the sequence.
const image = await cropAndEncode(file);
const path = await storeImage(userId, image);
const previous = await replacePath(userId, path);
await scheduleCleanup(userId, previous);

// After, both callers rely on the same replacement contract.
await avatars.replace(userId, file);
```

Specify who owns compensation if the database write fails. Keep the current-path check in the deletion job because another upload can reuse a file before the job runs. The caller should only need to know which failures leave the old avatar active.

## Split by responsibility

For this capability, group replacement and removal together. Give image conversion and the queued deletion job their own files when they have distinct reasons to change. Keep conversion options and private helpers beside the conversion code. A new encoder should leave request handling and deletion untouched.

Keep a short sequence of decode, crop and encode calls together at one level. If pixel arithmetic obscures that sequence, extract the calculation locally. A directory per operation would scatter one responsibility.

## Separate coincident policies

When cancellation and rescheduling have independent notice periods, a shared `canModify` couples two decisions. Preserve equality at the boundary.

```js
// Before, both callers consult one accidental policy.
const canModify = (hours) => hours >= 24;

// After, each policy can change independently.
const canCancel = (hours) => hours >= 24;
const canReschedule = (hours) => hours >= 24;
```

If a contract mandates one notice period for every modification, give that decision one owner instead.

## Name the domain operation

Within `accounts`, prefer `accounts.register(input)` to `accounts.registerAccount(input)`. Keep the resource in `accounts.issueToken(input)` because the verb alone loses meaning.

When deleting a file, remove narration such as “Check the current path”. Retain “A queued deletion may run after the user reselects this file.”
