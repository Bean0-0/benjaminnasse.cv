# Why BalatroAP kept disconnecting

Even with just one difficulty available, Balatro could pick the wrong one. You’d press Play, lose the connection, and land back at the main menu.

[BalatroAP](https://github.com/BurndiL/BalatroAP) connects Balatro to Archipelago, where players in different games can unlock items for each other. The bug showed up with Steamodded 26, when Balatro’s modding framework took over the deck and difficulty menu. I fixed it in [my fork of BalatroAP](https://github.com/Bean0-0/BalatroAP).

## How a menu choice broke the connection

Balatro calls its difficulty levels stakes. White comes first, then Red. Archipelago lets you pick which ones to include in a room. The simplest way to see the bug was to include only Red.

The menu still defaulted to White. It passed that choice to the game in `stake_choice`, which overrode the value BalatroAP had set in `stake`.

In Archipelago, a “location” is a task that can earn someone an item. In Balatro, one such task is beating the boss at the end of a stage. BalatroAP uses the stage number, deck, and difficulty to calculate the location ID it sends to the server. There was no location for White in a Red-only room. The server dropped the connection, and the mod reloaded the profile.

## Red is first, but it’s still level two

There’s a slightly odd-looking check in my test for that room. It expects the game to start on stake 1 and then checks that the stake’s level is 2. Red is the first entry in the room’s list, but it keeps its original level when the mod calculates the location ID.

I changed the picker to use the room’s list of stakes. [When a run starts](https://github.com/Bean0-0/BalatroAP/blob/254439b0a9b855f43b7432252f288e5e7c75fd31/run_select.lua#L44-L72), the mod finds the selected stake by name in that list and passes the same position in both fields. Before asking about a location, the mod now checks that its ID appears in the server’s list of remaining locations.

## The missing decks

One of the trickier bugs would have passed a test that counted the decks. The mod had all 15 in its list. Only the two unlocked decks appeared on screen.

Steamodded builds each deck preview out of cards. BalatroAP filters out locked cards as they enter play, and the preview went through [the same filter](https://github.com/Bean0-0/BalatroAP/commit/09c56bd125709746f6eeaaf12e496ccf562d635e). I let previews through, kept each deck’s artwork visible, and put a padlock on the top card. Clicking a locked deck leaves your selection alone.

My [offline test](https://github.com/Bean0-0/BalatroAP/blob/254439b0a9b855f43b7432252f288e5e7c75fd31/tests/run_select.lua#L123-L189) runs Steamodded’s own menu code with 15 decks. You start with Blue and Ghost. The test goes through both pages, checks the artwork on all 15 decks, and tries clicking the 13 locked ones.

Then the test simulates another player unlocking the Yellow Deck while the menu is open. It sends the same notification twice. The menu should refresh once, and Yellow should have its usual artwork without the padlock.
