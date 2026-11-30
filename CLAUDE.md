# HoldPoint (QCS 2024 site companion)

- Capacitor app: source in src/, built by scripts/build.mjs into www/; Android project in android/.
- Tests: `node test/test_calc.js` (runs in CI) and `python3 test/test_app.py` (phone-sized browser smoke test with mocked network). Add tests for every new calculator or screen.
- GitHub Actions (build-apk.yml) builds on every push to main and publishes release v1.0.<run number> (HoldPoint-1.0.N.apk); keep-signing-key.yml keeps the signing key.
- Engineering content must be accurate: quote QCS 2024 clauses and units exactly, and never invent a standard or a number.

## Rules for all my apps
- Build every requested improvement in one update; ask only when something is truly needed (like credentials).
- Keep the in-app update check: when a newer release exists, the app offers it on opening.
- Never change the app id or the signing key.
- Never commit personal data (names, phone numbers, account or card numbers, balances, messages, emails). Tests use made-up data only.
- Don't publish a Claude artifact copy of the app; the APK from GitHub is the delivery.
- Before saying done: run the tests, screenshot new screens at phone size in light and dark mode, compile-check native code, and have the reviewer agent (.claude/agents/reviewer.md) read the change.
- Work on a branch and merge by pull request. A merge to main builds and publishes a new APK; a change that should not publish one (docs only) gets "[skip ci]" in the merge commit title.
- Finish with a short note: what changed, how to use it, and what could not be tested on a real phone (my test phone is a OnePlus 12R).
- Skills in .claude/skills/: android-apk-release (shipping) and app-update-qa (checks).
