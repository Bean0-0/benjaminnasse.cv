# Why I built Krilluminati

I’m competitive and I suck at spelling. If I’m going to lose at trivia, I’d at least like it to be because I didn’t know the answer.

In [Krillion](https://krillion.io/), you get a prompt like “Name a pizza topping” and type in your answer. I know pepperoni goes on pizza. I’d rather let Tab figure out where the double p goes.

So I wrote [Krilluminati](https://github.com/Bean0-0/krilluminati), a browser script that adds tab completion to the game. I type “pep,” hit Tab to fill in “pepperoni,” then press Enter to submit it.

## What happens on the second Tab?

Say I’m thinking of chorizo. I type “ch” and hit Tab, but the first suggestion is “cheese.” If I hit Tab again and the script searches for what’s in the box now, I’m stuck on cheese.

The trick was to [remember what I typed](https://github.com/Bean0-0/krilluminati/blob/f448b0b79d5d8fb1a1a446ac2ba7a4bb2f37ac10/src/helper.user.js.in#L426-L430). As long as I keep hitting Tab, the script keeps looking for matches to “ch.” If I go past chorizo, Shift+Tab takes me back.

## When I start typing again

There’s one wrinkle. The game needs to know when the text changes, so the script sends the same input event the browser sends when I type. My script listens for that event too.

I set a flag while Krilluminati fills in a word so it ignores its own edit. If I change “cheese” to “cho” myself, the script picks up where I left off. Now one Tab gets me to chorizo.
