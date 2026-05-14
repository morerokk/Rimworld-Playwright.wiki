# Making Addons

Playwright comes with an Addon API to make it easier to add new content, or even to register your own functions to be called when certain things happen in the Playwright designer.

[A great example of this](https://github.com/morerokk/Rimworld-Playwright/tree/master/Source/Compat/Playwright.Compat.MortsCorporationFaction) can be found in Playwright's own compatibility layer for [The Corporation - Mort's Factions](https://steamcommunity.com/sharedfiles/filedetails/?id=2974334010). This compatibility layer adds a new Origin, Boon and Win Condition if The Corporation is installed.

Start by adding Playwright.dll as a reference in your C# project.

## Component Creation

Let's say you want to make a custom component. The code will look something like this:

```csharp
public class CorporateOrigin : OriginComponent
{
    // ID's must be unique, so prefix it with something distinct
    public override string Id => "Origins.Compat_MF_Corporate";
    // Only available if Royalty is also installed. This is redundant for this particular mod but serves as an example.
    public override bool IsAvailable => ModsConfig.RoyaltyActive;
    // Based on an existing scenario, this takes away a lot of work we need to do otherwise
    public override ScenarioDef BasedOnScenario => DefOfs.ScenarioDefOf.Playwright_MF_Corporate;

    // If overridden, this origin can add default-selected boons or other components, for things that should be "suggested" by the origin but not hard-required. Hard-required stuff probably has to go into the scenario XML's scenparts or added in MutateScenario().
    public override List<BoonComponent> DefaultBoons => new List<BoonComponent>() { new ExtraItemsBoon() };

    public override void MutateScenario(Scenario scenario, List<ScenPart> scenarioParts)
    {
        // Same thing as the base Empire origin, but with The Corporation from Mort's Factions - The Corporation instead.
        scenarioParts.Add(ScenPartUtils.MakeStartWithHonorPart(DefOfs.FactionDefOf.MF_Corporation, 7, true));
    }
}
```

The static class `Rokk.Playwright.Addons.ComponentRegistration` can be used to register new components, such as Origins, Boons, Factions, Win Conditions or Special Conditions. You should probably do this in a class marked with the `[StaticConstructorOnStartup]` attribute. For sake of documentation (and because this example doesn't use Defs or non-code assets in the constructor), let's keep it simple and do it in the mod's main file (usually `Core.cs`).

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

You also want to add translations to your mod's translation XML files, so that your origin has a name in the Designer. If your origin is based on an existing scenario of your own (whether this scenario is hidden or not), you only need the Origin's name. Otherwise, also fill provide a `Description` and `DescriptionShort`. Basing your Origin on a scenario is heavily recommended, but not required.
```xml
<?xml version="1.0" encoding="utf-8" ?>
<LanguageData>

 <Playwright.Components.Origins.Compat_MF_Corporate>Corporate</Playwright.Components.Origins.Compat_MF_Corporate>
 <!-- You only need to provide the following two keys if you didn't base this origin on a scenario. If you based this on a scenario but still want to provide a different text, override DescriptionTranslated and DescriptionShortTranslated in your origin component's code. -->
 <Playwright.Components.Origins.Compat_MF_Corporate.DescriptionShort>Corporate goons sent to fill out paperwork.</Playwright.Components.Origins.Compat_MF_Corporate.DescriptionShort>
 <Playwright.Components.Origins.Compat_MF_Corporate.Description>5 Corporate goons sent to fill out paperwork. The subsidiary of the megacorporation would like to see mountains of paperwork filled out.</Playwright.Components.Origins.Compat_MF_Corporate.Description>

</LanguageData>
```

And that's it! Your custom Origin is now usable in Playwright.

For Boons, Win Conditions and Special Conditions, providing a `DescriptionShort` and `Description` is mandatory by default, as the editor uses these to provide tooltips and descriptions in the component UI.

Keep in mind that the default translation keys for all components assume the format of `Playwright.Components.(id)`. You are free to override the `Description`, `DescriptionTranslated` and so forth virtual properties in your own component, if you don't need them or want to implement them differently.

You may notice that the `ComponentRegistration` API requires a constructed instance. That means your Component should be safe to construct, even if another DLC/Mod it depends on is not available (`IsAvailable` is false).

Registering Boons, Factions, Win Conditions and Special Conditions works largely the same way. A list of available methods:

- `RegisterOrigin(OriginComponent origin)`
- `RegisterBoon(BoonComponent boon)`
- `RegisterFaction(FactionComponent faction)`
- `RegisterWinCondition(WinConditionComponent winCondition)`
- `RegisterSpecialCondition(SpecialConditionComponent specialCondition)`

If you want to add settings to your component, [check the "Making components with settings" page.](https://github.com/morerokk/Rimworld-Playwright/wiki/Making-components-with-settings)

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
- `RegisterScenarioPreFaction(Action<PlaywrightStructure, Scenario, List<ScenPart>, bool> hook)`: Called right before the composer starts to handle factions.
- `RegisterScenarioPostFaction(Action<PlaywrightStructure, Scenario, List<ScenPart>, bool> hook)`: Called right after the composer has handled factions.
- `RegisterScenarioPreWinCondition(Action<PlaywrightStructure, Scenario, List<ScenPart>, bool> hook)`: Called right before the composer starts to process win conditions.
- `RegisterScenarioPostWinCondition(Action<PlaywrightStructure, Scenario, List<ScenPart>, bool> hook)`: Called right after the composer has finished processing win conditions.
- `RegisterPlaywrightWindowPreWindowContents(Action<PlaywrightWindow, PlaywrightStructure, Rect> hook)`: Called right before the Playwright window starts drawing to the screen. It is safe to call GUI code here if you need to, but this method is largely meant to auto-resolve conflicting or mutually exclusive settings (such as enforcing some custom setting that may only be enabled on 1 component at a time).
- `RegisterPlaywrightWindowPostWindowContents(Action<PlaywrightWindow, PlaywrightStructure, Rect> hook)`: Called after the Playwright window has finished drawing to the screen. It is safe to call GUI code here if you need to, but this method is largely meant to auto-resolve conflicting or mutually exclusive settings (such as enforcing some custom setting that may only be enabled on 1 component at a time).
- `RegisterPlaywrightDefaultStructure(Action<PlaywrightStructure> hook)`: Called when a default Playwright structure is created, usually when the player opens the Playwright window. Use this to change, add or remove default selections (such as auto-selecting win conditions).
- `RegisterPlaywrightOriginChanged(Action<PlaywrightStructure, OriginComponent> hook)`: Called when the user selects a different Origin (which resets any other changed components back to the origin's defaults). This can primarily be used to remove certain default components, such as when your own Origin needs to disable the Ship to the Stars win condition by default. The user can still re-select this condition manually if they want to.

The `bool` parameter in the above functions is used to determine if this is a "dry run" of the Scenario generation. A "dry run" is used to show the scenario's summary as preview in the Playwright designer, it means the Scenario isn't actually being made and saved yet. If true, the currently being generated scenario is only being used for preview purposes. If false, the user has clicked the "Create Scenario" button and this is a real scenario that's being saved. How useful that is, is up to you. The parameter has been provided for posterity, ideally you would not need to check for it so that the scenario summary always remains accurate.

## Handling known errors

Sometimes you run into a known edge case or exceptional circumstance which means that your component or hook function can't do its work. For example, some Playwright components don't work properly with the "The Anomaly" scenario, due to its unique pawn configpage adding a ghoul.

Throwing a regular Exception here would be overkill, as this would spam errors and fail the scenario from being generated, with no helpful information displayed to the user. Instead, you can throw a `Rokk.Playwright.Exceptions.PlaywrightBuilderException`:

```csharp
public override void MutateScenario(Scenario scenario, List<ScenPart> scenarioParts)
{
    if (!scenarioParts.Any(part => part.someCondition))
    {
        throw new PlaywrightBuilderException("My Boon: A scenario part is not fooing the bar. Please deselect My Boon or select a different Origin.");
    }
    scenarioParts.Add(ScenPartUtility.MakeStartWithHonorPart(DefOfs.FactionDefOf.MF_Corporation, 7, 1f, PawnGenerationContext.PlayerStarter, true));
}
```

This will show a more helpful error message to the user directly and catch the error without letting the exception propagate.

This exception is gracefully caught and handled in the Playwright window review page, and when clicking "Create Scenario". You can throw this exception from any `MutateScenario` override and from any scenario-related hook function.

Any other exceptions are not caught, and will propagate and log an error as per usual.