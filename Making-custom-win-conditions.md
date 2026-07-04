# Win Conditions

Win Conditions are a bit of an oddball, since RimWorld has very rigid and strictly defined win conditions that tend to involve either finishing a major questline, or escaping the planet. This means that to make your own win conditions, you will probably have to make a custom ScenPart. You are free to implement your own win conditions in any way you wish of course, but this page will tell you the recommended way to do so.

## Making a ScenPart

For this purpose, Playwright provides an abstract ScenPart class: `Rokk.Playwright.ScenParts.ScenPart_WinCondition`, [which you can find in the source.](https://github.com/morerokk/Rimworld-Playwright/blob/master/Source/Playwright/ScenParts/ScenPart_WinCondition.cs)

Let's take a look at [WinCondition_Colony](https://github.com/morerokk/Rimworld-Playwright/blob/master/Source/Playwright/ScenParts/WinCondition_Colony.cs) as an easy example, which wins the game when the player has 30+ colonists:

```csharp
public class WinCondition_Colony : ScenPart_WinCondition
{
    public int Colonists = 30;
    private string ColonistsBuffer = "30";

    public override void DoEditInterface(Listing_ScenEdit listing)
    {
        // Initialize the draw helper for scenpart editors.
        // The "3" here is the number of rows that the editor should have.
        // helper.NextRect() gets a rect for the next row.
        // helper.Skip(1) leaves a 1-row gap.
        var scenPartRect = listing.GetScenPartRect(this, RowHeight * 3);
        var helper = new ScenPartDrawHelper(scenPartRect, RowHeight, 3);

        Widgets.IntEntry(helper.NextRect(), ref Colonists, ref ColonistsBuffer);
        if (Colonists < 1)
        {
            Colonists = 1;
            ColonistsBuffer = "1";
        }

        helper.Skip(1);

        if (Widgets.ButtonText(helper.NextRect(), "?"))
        {
            DoHelpButton();
        }
    }

    public override IEnumerable<string> GetSummaryListEntries(string tag)
    {
        if (tag == SummaryTag)
        {
            yield return "Playwright.ScenParts.WinCondition_Colony.Summary".Translate(Colonists);
        }
    }

    protected override void DoHelpButton()
    {
        Find.WindowStack.Add(new InfoPopupWindow("Playwright.ScenParts.WinCondition_Colony.Help".Translate()));
    }

    public override void Tick()
    {
        // Always run base.Tick(). This handles the fade to white countdown, and showing the credits once the fade is done.
        // You can skip running this if you want to use your own fade logic, or if you call WinGame() directly without fade.
        base.Tick();
        if (Won)
        {
            return;
        }

        // Winning is kind of rare (tends to only happen once per run after all).
        // When making a Win Condition, limit how often your check runs. This one runs once every 3000 ticks.
        // Try to stagger the numbers so you're not "doing nothing" most of the time,
        // and then suddenly checking a whole bunch of win conditions all on the same tick.
        // If your win condition checks are even slightly laggy, this would result in noticeable lagspikes.
        if (Find.TickManager.TicksGame % 3000 == 0)
        {
            int playerPawnCount = PawnsFinder.AllMapsCaravansAndTravellingTransporters_Alive_OfPlayerFaction
                .Count(p => !p.IsAnimal);

            if (playerPawnCount >= Colonists)
            {
                FadeOutAndWinGame(
                    "Playwright.ScenParts.WinCondition_Colony.WinIntro",
                    "Playwright.ScenParts.WinCondition_Colony.WinEnding",
                    "Playwright.ScenParts.WinCondition_Colony.WinColonists"
                );
            }
        }
    }

    public override void ExposeData()
    {
        // Always run base.ExposeData()! This handles saving the "Won" flag.
        base.ExposeData();
        Scribe_Values.Look(ref Colonists, nameof(Colonists));
        ColonistsBuffer = Colonists.ToString();
    }
}
```

And... that's it! The game will automatically call this scenario part's `Tick()` method. Every 3000 ticks, this ScenPart will check if the player has the required amount of colonists, and if so, will fade to white and win the game, rolling credits.

You can put absolutely any kind of win condition check in here that you want, and I find this the easiest way to do so. But if you are certain that your win condition involves some other event that you either call yourself or put in patches for, you may not need to override the `Tick()` method, and you can just handle it in your own code. See [WinCondition_SellItems](https://github.com/morerokk/Rimworld-Playwright/blob/master/Source/Playwright/ScenParts/WinCondition_SellItems.cs) for a good example of this.

### Credits text

The `FadeOutAndWinGame` method above expects a few translation keys to use, to determine the text to show in the win screen.

- `WinIntro`: the first text that the player sees, such as "You've defeated your enemies!".
- `WinEnding`: the last text that the player sees, an outro of sorts, such as "Having defeated all your enemies, no one is left to oppose you. You might stay here on this planet, or leave for greener, bloodier pastures. Only time will tell."
- `WinColonists`: the template text used to list out the "spotlight" colonists. If no spotlight colonists are provided, this text includes everyone (including tame animals). Example: "\n\nThese soldiers have won the battle, and the war:\n\n{0}"

You may want to provide your own list of pawns for the `spotlightPawns` parameter if you only want to show certain colonists here. For instance, the Royal Council win condition only lists colonists that have the royal title that counted for the win condition.

The `showLeftBehindPawns` parameter dictates if pawns that aren't in the spotlight should be shown under "These colonists were left behind". This defaults to false, as most win conditions don't involve leaving the planet, and so any non-spotlight pawns are simply excluded from the credits. "In memory of" is always shown by the game for dead colonists.

### ScenPartDrawHelper and the Help button

You may notice that a `ScenPartDrawHelper` is used in the above code for the scenpart edit interface. This is just a helper class to manage rects more easily. The code should be self-explanatory, you initialize it with the number of rows your scenpart editor will have (this can be a dynamic number if your scenpart has to grow/shrink), and you can get rects from it to use in widgets.

The `DoHelpButton()` method is abstract, and therefore you are required to extend it. You *could* make this a no-op and just not call it from your edit interface... but Rimworld's default scenario editor is quite anemic when it comes to explaining what a part does, how to use it, and if there are any edge cases. You are encouraged to use the help button to provide information to the player. The recommended way of doing this is by adding an `InfoPopupWindow` window to the stack, as seen in the above example.

## Making a Playwright component for your Win Condition

You _can_ make a Win Condition component so that your Win Condition scenpart is usable in the Playwright designer. This works the same way as adding any other component. Check the [Addon API](https://github.com/morerokk/Rimworld-Playwright/wiki/Addon-API) and [Making components with settings](https://github.com/morerokk/Rimworld-Playwright/wiki/Making-components-with-settings) pages for more information on how to do so.

The above `Colony` example has a Win Condition component equivalent in the [ColonyWinCondition](https://github.com/morerokk/Rimworld-Playwright/blob/master/Source/Playwright/Components/WinConditions/ColonyWinCondition.cs) class.