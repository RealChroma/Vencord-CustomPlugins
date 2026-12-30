# Custom Vencord v1.0.11

- Updates **OrionQuests to 4.12.0** at `264351f12276f6b37beed17ee6ec56715ad50c5d`:
  - Looks up game executables where Discord moved them in December 2026.
  - Quests for the same game share one play session, and quests accepted during a run are picked up without waiting for the current ones to finish.
  - Quests you already accepted keep running when Discord temporarily blocks accepting new ones.
  - The 25-minute timeout now counts from the last progress instead of from the start.
  - Achievement quests now send the quest ID with their progress.
- Syncs **NitroSniper** with upstream `f6b2d92ca6d4588b01b347c87c8d4d11d71e1ab0`. A failed gift redemption no longer blocks the queue, and webhook messages link to the right server.
- Updates Vencord to **1.15.23** at upstream commit `39263b01c71bc93d0c31dab5df4d28dfc99f29aa`. This includes many plugin fixes and stops Discord from switching to its new Phoenix client by default, where Vencord does not load.
- Custom Vencord Manager **v0.1.8** is unchanged. Select **Check for updates** to install this release.

## Verification

- All 258 Orion regression tests passed. TypeScript, first-party source lint, and the standalone Windows build passed.
- The release ZIP passed validation. Install, verification, and uninstall passed with isolated Discord Stable, PTB, and Canary fixtures.
- NitroSniper has no automated tests, and live Discord account behavior remains untested.

Automated quests and gift redemption violate Discord's Terms of Service and can get accounts restricted.

The source ZIP corresponds to customized Vencord commit `9daca41e12cc7dfc6b51dea5af3166a65628f746`.
