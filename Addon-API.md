# Making Addons

Playwright comes with an Addon API to make it easier to add new content, or even to register your own functions to be called when certain things happen in the Playwright designer.

[A great example of this](https://github.com/morerokk/Rimworld-Playwright/tree/master/Source/Compat/Playwright.Compat.MortsCorporationFaction) can be found in Playwright's own compatibility layer for [The Corporation - Mort's Factions](https://steamcommunity.com/sharedfiles/filedetails/?id=2974334010). This compatibility layer adds a new Origin if The Corporation is installed.

Start by adding Playwright.dll as a reference in your project to use these classes.

## Component Registration

Let's say you made a custom component:

```csharp
public class CorporateOrigin : OriginComponent
{
    // ID's must be unique, so prefix it with something distinct
    public override string Id => "Origins.Compat_MF_Corporate";
    // Only available if Royalty is also installed. This is redundant for this particular mod but serves as an example.
    public override bool IsAvailable => ModsConfig.RoyaltyActive;

    public override void MutateScenario(Scenario scenario, List<ScenPart> scenarioParts)
    {
        // Same thing as the base Empire origin, but with The Corporation from Mort's Factions - The Corporation instead.
        scenarioParts.Add(ScenPartUtility.MakeStartWithHonorPart(DefOfs.FactionDefOf.MF_Corporation, 7, true));
    }
}
```

The static class `Rokk.Playwright.Addons.ComponentRegistration` can be used to register new components, such as Origins, Factions, Win Conditions or Special Conditions. A good place to do this is in your mod's main file (usually `Core.cs`).

```csharp
using Rokk.Playwright.Addons;

public class Core : Mod
{
    public Core(ModContentPack content) : base(content)
    {
        // Register your components with ComponentRegistration if you have any
        ComponentRegistration.RegisterOrigin(new CorporateOrigin());
    }
}
```

You also want to add translations to your mod's translation XML files, so that your origin has a name and description in the Designer.
```xml
<?xml version="1.0" encoding="utf-8" ?>
<LanguageData>

 <Playwright.Components.Origins.Compat_MF_Corporate>Corporate</Playwright.Components.Origins.Compat_MF_Corporate>
 <Playwright.Components.Origins.Compat_MF_Corporate.Description>5 corporate goons sent down by a subsidiary of The Corporation to analyze the planet hands-on. The Subdirector of the subsidiary might be interested in mountains of paperwork, assessing whether it's worthwhile to send a freighter to this planet.</Playwright.Components.Origins.Compat_MF_Corporate.Description>
 <Playwright.Components.Origins.Compat_MF_Corporate.Description.Short>Corporate goons sent down by The Corporation to analyze the planet hands-on.</Playwright.Components.Origins.Compat_MF_Corporate.Description.Short>
 <Playwright.Components.Origins.Compat_MF_Corporate.Summary>- Choose 5 colonists (out of 10)
- Every colonist starts with a Full-Time Employee title with The Corporation.
- You are Allied with The Corporation by default.
- You are Enemies with The Cyberpunks by default.
- Start with some basic supplies.
- Random junk like steel and wood is scattered around the map.</Playwright.Components.Origins.Compat_MF_Corporate.Summary>
 <Playwright.Components.Origins.Compat_MF_Corporate.SuggestedIdeo>Corporate</Playwright.Components.Origins.Compat_MF_Corporate.SuggestedIdeo>

</LanguageData>
```

And that's it! Your custom Origin is now usable in Playwright.

Keep in mind that the default translation keys for all components assume the format of `Playwright.Components.(id)`. You are free to override the `Description`, `DescriptionTranslated` and so forth virtual properties in your own component, if you don't need them or want to implement them differently.

You may notice that the `ComponentRegistration` API requires a constructed instance. That means your Component should be safe to construct, even if another DLC/Mod it depends on is not available (`IsAvailable` is false).

Registering Boons, Factions, Win Conditions and Special Conditions works largely the same way. Here's a list:

- `RegisterOrigin(OriginComponent origin)`
- `RegisterBoon(BoonComponent boon)`
- `RegisterFaction(FactionComponent faction)`
- `RegisterWinCondition(WinConditionComponent winCondition)`
- `RegisterSpecialCondition(SpecialConditionComponent specialCondition)`

## Hook Registration

Let's suppose instead that you want to run some additional custom code. Maybe you need to do some extra processing which requires knowledge of multiple components at once, or other things about the player's selected options that don't fit in a single component. You *could* do this with Harmony if you wanted to, but Playwright also provides a native Hook API to run your own functions at specified points. You can find this in the `HookRegistration` class.

A simple example of such:
```csharp
using Rokk.Playwright.Addons;

public class Core : Mod
{
    public Core(ModContentPack content) : base(content)
    {
        // If you have any hooks, register them
        HookRegistration.RegisterScenarioPostMutated((playwrightStructure, scenario, parts, dryRun) =>
        {
            // Code you want to run after the scenario has been built, but before it gets saved
            // This example always removes the Ship win condition. You can modify the scenario in any way you wish here
            playwrightStructure.WinConditions.RemoveAll(winCondition => winCondition.Id == "WinConditions.Ship");
            // Uses the ScenPartUtility to add a new ScenPart that enables the Pursuing Mechanoids challenge
            // parts.Add(ScenPartUtility.MakePursuingMechanoidsPart());
        });
    }
}
```

There are various other types of hooks available in which you can pass your own methods:

- `RegisterScenarioPreMutated(Action<PlaywrightStructure, Scenario, List<ScenPart>, bool> hook)`: Called right after the composer has generated a blank scenario, and before it starts processing each component.
- `RegisterScenarioPostMutated(Action<PlaywrightStructure, Scenario, List<ScenPart>, bool> hook)`: Called after the composer has finished generating the scenario, but before it's saved to disk.
- `RegisterScenarioPreFaction(Action<PlaywrightStructure, Scenario, List<ScenPart>, bool> hook)`: Called right before the composer starts to handle factions. Is not run if the player has "Customize Factions" turned off.
- `RegisterScenarioPostFaction(Action<PlaywrightStructure, Scenario, List<ScenPart>, bool> hook)`: Called right after the composer has handled factions. Is not run if the player has "Customize Factions" turned off.
- `RegisterPlaywrightWindowPreWindowContents(Action<PlaywrightWindow, PlaywrightStructure, Rect> hook)`: Called right before the Playwright window starts drawing to the screen. It is safe to call GUI code here if you need to, but this method is largely meant to auto-resolve conflicting or mutually exclusive settings (such as enforcing some custom setting that may only be enabled on 1 component at a time).
- `RegisterPlaywrightWindowPostWindowContents(Action<PlaywrightWindow, PlaywrightStructure, Rect> hook)`: Called after the Playwright window has finished drawing to the screen. It is safe to call GUI code here if you need to, but this method is largely meant to auto-resolve conflicting or mutually exclusive settings (such as enforcing some custom setting that may only be enabled on 1 component at a time).
- `RegisterPlaywrightDefaultStructure(Action<PlaywrightStructure> hook)`: Called when a default Playwright structure is created, usually when the player opens the Playwright window. Use this to change, add or remove default selections (such as auto-selecting win conditions).

The `bool` parameter in the above functions is used to determine if this is a "dry run" of the Scenario generation. A "dry run" is used to show the scenario's summary as preview in the Playwright designer, it means the Scenario isn't actually being made and saved yet. If true, the currently being generated scenario is only being used for preview purposes. If false, the user has clicked the "Create Scenario" button and this is a real scenario that's being saved. How useful that is, is up to you. The parameter has been provided for posterity, ideally you would not need to check for it so that the scenario summary always remains accurate.