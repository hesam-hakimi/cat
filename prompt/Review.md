**Almost ready.** Thanks, good work. The start-up check now works, the packaged `dev` configuration can no longer turn mock identity on, SpruceX is allowed, and the new access test really checks the groups. Only three start-up tests are left.

**Still needed**

1. **Add the missing start-up tests**
   - Now: the app correctly stops at start-up for a non-development label and for an unknown label, but only the missing-label case has a start-up test.
   - Do: in the same style as your missing-label start-up test, add:
     - mock identity on with `AUTH_ENV=production`: start-up fails with the "only permitted in development environments" message, and `/health` is never served;
     - mock identity on with an unknown label (for example `AUTH_ENV=unknown-label`): the same;
     - mock identity off, with no label and no real sign-in settings: start-up succeeds and `/health` returns 200.
   - Done when: the three tests pass at your head, and the first two fail if the start-up check is removed.
   - Ref: P-01

Please do not rebase yet; I will tell you the merge order.
