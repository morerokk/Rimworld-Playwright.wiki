# Settings

Programming user interfaces in RimWorld can be tough, and also very tedious. Playwright comes with a few built-in helpers tailored towards both the Playwright designer and the scenario part editor. This page will focus on the Playwright designer side of things.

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

It's quite possible (and common) for a component's settings listing to change its height, such as when adding/removing items from lists, or dealing with text changes. Whenever the height of your UI changes, you can call the `Invalidate()` or `InvalidateGroup()` methods on the listing to recalculate the height. A good example of this can be found in the [Extra Animals](https://github.com/morerokk/Rimworld-Playwright/blob/master/Source/Playwright/Components/Boons/ExtraAnimalsBoon.cs) Boon source code.

But for this page, let's look at a simple example component instead:

```csharp
public class ExampleBoon : BoonComponent
{
    public override string Id => "Boons.Example";

    public List<int> Numbers = new List<int>();

    protected override void DoSettingsContents(Listing_AutoFitVertical boonContentListing, OriginComponent origin)
    {
        if (boonContentListing.ButtonText("Playwright.Components.Boons.Example.Add".Translate()))
        {
            Numbers.Add(1);
            boonContentListing.InvalidateGroup();
            SoundUtils.PlayAdd();
        }

        DoNumbersContents(boonContentListing);
    }

    private void DoNumbersContents(Listing_AutoFitVertical boonContentListing)
    {
        Texture2D deleteTex = TextureUtils.DeleteButtonTex;
        // Read a copy of the list so we can remove items inside the loop
        foreach (int number in Numbers.ToList())
        {
            // Get a rect from the listing to use for the delete button. Height is 0f so that it doesn't actually reserve any space
            Rect deleteButtonRect = boonContentListing.GetRect(0f);
            deleteButtonRect.height = 35f;

            boonContentListing.Label(number);

            if (PlaywrightDrawHelper.DrawButtonInTopRight(deleteButtonRect, deleteTex, 0f, 0.4f))
            {
                Numbers.Remove(number);
                SoundUtils.PlayRemove();
                // Tell the designer that we messed with the height of other things
                boonContentListing.InvalidateGroup();
                // If you are sure that only the height of this component's settings will change
                // (and the scenario summary won't, for instance), you can call Invalidate() instead, but InvalidateGroup() is always safe to use instead.
                // boonContentListing.Invalidate();
            }
        }
    }

    public override void MutateScenario(Scenario scenario, List<ScenPart> scenarioParts)
    {

    }

    public override void ExposeData()
    {
        base.ExposeData();
        Scribe_Collections.Look(ref Numbers, nameof(Numbers), LookMode.Value);
    }
}
```

It will look like this in the editor:

<img alt="Example boon settings" src="https://github.com/user-attachments/assets/df663176-eaad-4cda-8158-ec98731abe0a" />

Pressing the button will add a number to the list, and correctly expand the settings contents to fit. Likewise, pressing the remove button will remove the number from the list and shrink the contents to fit. This can be done by calling `InvalidateGroup()` on the listing whenever the content has been changed. This will refresh the automatically calculated height of all the editor components. You can call `Invalidate()` instead if it's *only* your own editor that has changed.

If your editor changes are likely to have made changes to the scenario summary text (such as adding more parts or changing the text in a part), you should call `InvalidateGroup()` and not `Invalidate()`.

It's safe to call these invalidate methods often, as Rimworld draws the UI twice in a row for each redraw. Just make sure you aren't calling this every draw, or else the UI will never get a chance to lock in its measurements. Most invalidate method calls should be as the result of user interaction.