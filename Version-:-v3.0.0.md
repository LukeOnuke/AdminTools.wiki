# Major release 3.0.0

## New features
- Option to override the say command so that it displays a bit prettier that by default.
- Option to notify everybody in chat of logging in and logging out.
- Splash screen and preloader
- New thread manager system.

## Optimisiations
- Reduced RAM usage by 2.2MB (whole 2%)!

## Bug fixes
- Nullpointer is no longer thrown when a server has no icon.
- Tick threads get properly shut down and do not become "zombie threads".
- Settings are now shown properly at all times.
- Fixed a crash that would occur by switching from the status tab to an other tab 32+ times in a small time span