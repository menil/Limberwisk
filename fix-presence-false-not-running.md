# AI Decision Record: ignore "not running" readings from app list changes

## Context & Goal
With 0.3.1, Limberwisk could decide Wispr Flow had quit while it was still running. The LED
stayed Blue and touches were swallowed until another app started or quit, or Limberwisk was
restarted. A field log showed such readings from the `runningApplications` KVO path, and a live
probe saw `runningApplicationsWithBundleIdentifier:` answer empty once in 2,975 queries for a
process that kept running. The cause inside macOS is unknown.

## Architecture & Key Decisions
- The KVO signal may only report that the app is running (launch detection, its purpose).
- Quits are reported only through `NSWorkspaceDidTerminateApplicationNotification`.
- Ignored readings are logged, so both false readings and missed quits can be seen in the field.

## Alternatives Considered & Rejected
- **Delayed re-check after an empty answer:** needs a timer and a guess at how long a wrong
  answer lasts.
- **Removing the KVO signal:** brings back the missed relaunch that 0.3.1 fixed.
- **Polling:** the spec rules out a polling loop for presence.

## Trade-off
A quit that posts no terminate notification goes unnoticed, and the next touch would relaunch
the app. A live test with a stand-in app saw both normal quits and force kills reported.
