# UI rules

Apply these when the feature has a UI, together with the rules in `SKILL.md`.

- **U1 Default.** A reusable component receives values and reports events. It
  does not load data or know which screen uses it.
- **U2 Default.** Reuse an existing component before adding a new one. Extract
  a shared one when the parts change for the same reason, not only because
  they look alike.
- **U3 Must.** Content and main actions stay reachable at every supported
  screen size and text size, and with an on-screen keyboard open.
- **U4 Default.** Let the platform handle sizing and spacing where it can. Do
  not correct the same thing twice or tie the layout to one device.
- **U5 Default.** Shared visual values and user text come from the project's
  shared source, if it has one.
