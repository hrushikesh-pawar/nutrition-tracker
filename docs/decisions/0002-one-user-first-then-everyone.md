# 2. Build v1 for one user, then open v2 to everyone

Date: 2026-12-24
Status: accepted

## Context

Decision 0001 assumed one user. The goal has since changed: the app is finished only when someone else can use it on their own phone. That needs logins, separate data for each person and targets each person can set. v1 is due on 10 January 2027, 17 days from this decision, and no app code exists yet.

## Decision

v1 is for me only, due 10 January 2027, but every log entry stores an owner from the start. v2 opens the app to everyone, due 24 January 2027. The project is not finished until v2 passes the test in [the plan](../plan.md).

- **v1 access:** Streamlit Community Cloud's private setting, "Only specific people can view this app".
- **v2 access:** Google login through Streamlit's built-in `st.login`, so the app never handles passwords.

## Options considered

- **One user now, everyone later, with no preparation:** the smallest v1, but adding people later means reworking saved data. Rejected.
- **Everyone by 10 January:** meets the goal straight away, but logins, privacy and a targets screen compete with the basic app for 17 days, and a mistake could expose someone's food log. Rejected.
- **One user now, with an owner on every log entry (chosen):** nearly as small as the first option, and v2 mostly adds logins and a targets screen.

## Consequences

- Easier: v1 stays small, and I find problems by using it daily before anyone else does.
- Harder: v2 must prove that one person can't see or change another person's food. This gets its own step in the plan.
- Community Cloud allows one private app at a time, so v1 uses that slot.
- Risk: stopping at v1. The plan's rule is that no other project starts until v2 is finished.
- The stack in decision 0001 stays the same.
