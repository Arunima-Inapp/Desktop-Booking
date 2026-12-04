# F-003: withdrawn — merged into F-002

This FRD was withdrawn before the plan was committed, and `plan.json` does not reference it.

It planned "See a floor for a day and book a desk" separately from the closed-day calendar, with booking depending on the calendar. When TDD-001 was registered, §6.3 showed that adding a closed day also cancels the active reservations on that day — so closed days and booking change the same records together, and two FRDs with a one-way dependency between them would have formed a cycle.

The work now lives in [F-002](../F-002-manage-closed-days-and-public-holidays/frd.md), which covers the closed-day calendar, the floor-for-a-day view and the exclusive claim as one feature.
