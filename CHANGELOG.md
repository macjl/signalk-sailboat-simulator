# Changelog

## [0.6.0] - 2026-12-23

- Add `grounding.resetAfterMinutes` to return the simulated boat to its configured starting position and heading after continuous grounding protection. The default is `0` (disabled), so existing configurations keep their behavior.

## [0.5.1] - 2026-12-02

- Load both v1 polar tables and v2 polar sets, so selecting a v2 resource no longer stops the simulator with a polar format error.
- Follow the active sailplan in a v2 set immediately, including when switching between sailplans in the same resource.

## [0.5.0] - 2026-12-02

- Require `polar-math` 1.2.0 or newer within the 1.x series, and use its updated `polar-format` 2.x dependency.
- Update the repository lockfile to include the `fast-uri` 3.1.9 security fixes.

## [0.4.0] - 2026-09-15

- Update `polar-math` to 1.1.1 so sparse polar rows are supported and beat-angle handling includes its latest fixes.
- Disable polar extrapolation so the simulator follows explicitly entered speeds below the calculated beat angle instead of enforcing performance-oriented sailing limits.

## [0.3.1] - 2026-09-09

- Report polar loading and validation failures through the Signal K plugin error channel with their detailed cause.

## [0.3.0] - 2026-09-09

- Calculate simulated boat speed directly from the active `signalk-polar-management` polar resource via `polar-math`.
- Replace the `signalk-polar-performance-plugin` recommendation with `signalk-polar-management`.
- Stop requiring `performance.polarSpeed` as an input path.
- Keep the active polar cached for up to 60 seconds so edits made under the same resource id are picked up automatically.

## [0.2.0] - 2026-08-17

- Follow `steering.autopilot.output.turnRate` from `signalk-autopilot-emulator-v2` directly instead of deriving and rate-limiting turns from autopilot target headings.
- Remove simulator-side heading target and wind steering logic; the autopilot emulator is now responsible for producing the turn-rate output.
- Keep simulator steering based on true heading and publish `navigation.headingMagnetic` only when `navigation.magneticVariation` is available.

## [0.1.0] - 2026-08-14

- Initial public release.
- Add a testable sailing simulation engine driven by autopilot targets and `performance.polarSpeed`.
- Read true wind from the Signal K Weather API at the simulated position, with observation-first and closest-forecast fallback.
- Publish true and apparent wind values for polar performance calculations.
- Add optional grounding protection from `navigation.distanceToShore` and `navigation.shore.bearingTrue`.
- Add persisted runtime state so the simulated vessel resumes after Signal K restarts.
- Keep configuration focused on initial state, wind publishing, navigation publishing, grounding protection and persistence.
- Recommend the companion plugins used for a complete simulation setup.
