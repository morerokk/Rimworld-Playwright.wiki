While I try to avoid incompatibilities between Playwright and other mods as much as possible, sometimes it still happens that something Playwright is doing conflicts with another mod.

As Playwright's Designer does not touch any code outside of its editor window, the culprit is likely in one of the `ScenPart`s or Harmony patches added by Playwright. This will probably require manual Harmony patching to resolve, though most of that is outside of the scope of this wiki. In short, find out what doesn't work, manually duct tape over the part that isn't working, or even disable one of Playwright's own patches (or the right patch category) if necessary.

In the most extreme case, one of Playwright's scenparts or components may need to be disabled entirely.

It would be greatly appreciated if the core of the issue could be fixed in Playwright itself (through a PR or a code suggestion), but patching it in a separate mod or in your own mod is perfectly fine too.