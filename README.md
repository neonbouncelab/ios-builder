# ios-builder

Builds a private Godot project for iOS on a GitHub-hosted macOS runner and uploads it to TestFlight.

The workflow runs only when started manually. Required repository secrets:

- `GAME_REPO_TOKEN`: fine-grained token with read-only Contents access to the game repository
- `APPLE_TEAM_ID`, `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`: App Store Connect API key
- `ADS_CFG` (optional): contents of `ads.cfg`
