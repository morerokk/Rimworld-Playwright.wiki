# Settings

Programming user interfaces in RimWorld can be a bit tedious. Playwright comes with a few built-in helpers tailored towards both the Playwright designer and the scenario part editor. This page will focus on the Playwright designer side of things.

If you want to add settings to your Playwright component, this is fairly easy. Each component has a `DoSettingsContents` method that you can override. It has the following signature:

```csharp
public virtual void DoSettingsContents(Listing_AutoFitVertical listing);
```

`Listing_AutoFitVertical` is a specialized `Listing_Standard` class that is used in the Playwright designer's scrollviews, letting the scrollview shrink/grow automatically with its contents. You can use it like any other `Listing_Standard` and simply add labels, inputs or rects.

For an example of how to write a settings UI, let's take a look at one of the simpler examples, `PlanetkillerSpecialCondition`:

```csharp
public class PlanetkillerSpecialCondition : SpecialConditionComponent
{
    public override string Id => "SpecialConditions.Planetkiller";

    public int Days = 360;
    private string DaysBuffer = "360";

    public override void MutateScenario(Scenario scenario, List<ScenPart> scenarioParts)
    {
        scenarioParts.Add(ScenPartUtils.MakeGameConditionPlanetkillerPart(Days));
    }

    public override void DoSettingsContents(Listing_AutoFitVertical specialConditionContentListing)
    {
        // Days input
        specialConditionContentListing.Label("Playwright.Components.SpecialConditions.Planetkiller.Days".Translate());
        specialConditionContentListing.IntEntry(ref Days, ref DaysBuffer, 1, 1);
        // Years/days summary
        int years = Days / 60;
        int days = Days % 60;
        specialConditionContentListing.Label("Playwright.Components.SpecialConditions.Planetkiller.YearsAndDays".Translate(years, days));
    }

    public override void ExposeData()
    {
        base.ExposeData();
        Scribe_Values.Look(ref Days, nameof(Days));
        DaysBuffer = Days.ToString();
    }
}
```

Simply override the `DoSettingsContents` method, and you can put whatever you want in there. Use `ExposeData` to save any values that need to be saved with your component, to be loaded later. The editor will automatically make sure that there is enough space:

<img alt="Planetkiller settings" src="https://github.com/user-attachments/assets/2c29224b-b6b4-43b5-b41d-89cf8e6b6a73" />

## Dealing with changing height

As the name implies, `Listing_AutoFitVertical` automatically measures height. During the Layout UI event, a very tall `Rect` is used to render inside of, and the actually used height is remembered for the Repaint event. You probably don't need to worry about this, but if you run into problems while integrating this in your own UI, remember that this Rect may sometimes temporarily be very tall.