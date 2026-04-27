# Playwright Wiki

Playwright is an alternative scenario editor for [RimWorld.](https://rimworldgame.com/)

This wiki is meant for developers who want to do one of the following:

- [Adding content to the Playwright Designer through another mod, such as an addon, an optional dependency in your own mod, or a compatibility layer between Playwright and another mod](https://github.com/morerokk/Rimworld-Playwright/wiki/Addon-API)
- [Resolving a compatibility issue between Playwright and another mod](https://github.com/morerokk/Rimworld-Playwright/wiki/Resolving-mod-incompatibilities)

## Parts

There are two parts to Playwright: the Playwright Designer, and the Scenario Parts added by Playwright.

### Designer

The Playwright Designer is basically a scenario generator that outputs RimWorld custom scenarios, meaning they can be selected, edited or even published to the workshop. The Playwright designer is a custom editor window accessible in the main menu, which lets players pick and customize the following categories:

- Origin (exactly 1)
- Boons (any amount)
- Factions (any amount)
- Win Conditions (any amount)
- Special Conditions (any amount)

Each category has a myriad of possible components associated with it, and addon mods can add as much of these components as they like.

The Designer automatically compiles all of the player's choices down into a Scenario, and saves it as a regular RimWorld custom scenario. In short, everything done in the Playwright Designer will have to be molded to fit the scenario-shaped hole, and everything done by the designer should also be doable manually in the scenario editor. The Designer is merely a convenience.

If you want the Designer to do something that Rimworld's scenarios do not support by default, that's where custom scenario parts come in:

### Scenario Parts

At the other end of the scenario-shaped hole is Playwright's scenario parts. If possible, these should be designed to be usable separately in Rimworld's own scenario editor. If they aren't usable separately, consider making them hidden or prefixing their name with `(internal)`. It's okay to have scenario parts that seem overly specific or don't have much to configure (vanilla RimWorld does this a lot, but you should make things configurable where possible).

While scenario parts in Playwright are meant to expand upon the vanilla game's toolbox of scenario parts and features, they are also meant to facilitate the Playwright Designer's features. For example, the Designer lets players customize which factions are allies/neutral/enemies. Since the base game lacks the scenario parts to make that happen, Playwright adds a few parts that can be used to set a faction's starting or natural goodwill.

On the other hand, the Designer also lets players disable vanilla win conditions, such as the Royal Ascent or Archonexus quests. These are handled by simply reusing Rimworld's own "Disable incident" scenario parts.

In short: if you want to add components to the Designer, but there are no scenario parts that accomplish what you want to do, you will also have to write custom scenario parts for the designer to add.