# Historical Cases (Context Only, Not Loaded in Sessions)

- **Hardcoded strings next to live i18n (T15, T16):** Operator UI used hardcoded strings while `@afk4/i18n` was active. Fix the root and use the catalog instead of adding more hardcode.
- **Fragmented strings & manual pluralization (L7):** Concatenated JSX fragments with custom `pluralRu` helpers break translation. Propose full-sentence ICU MessageFormat instead of copying the workaround.
- **Fake locale parity by copying Russian into English/Tajik (R2):** Turns CI green while shipping broken UI. Leave the gap visible or translate properly.
- **Role asymmetry discovered in production (T18):** "Submit work" button existed for the worker, while the foreman viewing an overdue task only had "Close without submission" with no note or photo. Always walk adjacent roles when building role-gated actions.
- **Separate tab breaking the user's core loop (T23, T24, T25):** Moving active POS orders to a separate tab forced cashiers into a multi-screen detour on every order. Trace the 5–8 step loop and count main-screen departures before proposing navigation changes.
- **Helpers without the rules (T8a):** In December 2026 the owner's interface skill was loaded in 5 of 14 interface sessions the owner started and in 0 of 27 started by another agent (counted by interface-limb tools/real_usage.ts). The briefs named files and output format, never a skill. Name the skills in the brief; do not hope the helper finds them.
- **The example taken for the list (L6):** "I meant not only the limiter, but many things in general", "the question was not only about cameras, it was about the whole project". Both times the agent had finished the one case named and stopped.
- **The patch offered as a fix (T13):** An app that had to stay closed was killed on a timer. The owner: "you made a crutch, I need a proper solution". Start from the cause and the full list of cases it must hold for.
- **The owner used as a pair of hands (T11a):** Repeated requests to type commands on the device while a remote connection was open. Check your own access first.
- **A full test run nobody needed (R1):** The cause of a failure was still unknown and the changed files were untouched, yet the whole suite ran again. Run what can change your mind.
