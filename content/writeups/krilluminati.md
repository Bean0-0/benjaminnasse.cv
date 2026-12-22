# Why I built Krilluminati

I’m competitive and I suck at spelling. So I built autocomplete for a trivia game. Once I had the data, I wanted to see what other people were guessing.

In [Krillion](https://krillion.io/), you get a prompt like “Name a pizza topping.” The more obscure your answer, the more points you get. I built [Krilluminati](https://github.com/Bean0-0/krilluminati) so I could type a few letters, hit Tab to cycle through matching answers, and press Enter when I’d picked one.

## What’s an egg worth?

For “Name a food you have to shell or crack open before eating,” an egg is worth 10 points. On a pizza, it’s worth 85.

I got curious about how often the same answer made that jump. Across 693 prompts in the [sample I used](https://github.com/Bean0-0/krilluminati/blob/f448b0b79d5d8fb1a1a446ac2ba7a4bb2f37ac10/data/puffer-source.json), I counted 73 answers that landed in both the 10-point and 85-point groups. I ignored capitalization and counted each answer once.

One answer I didn’t expect was “air conditioner.” It’s worth 10 points if you need something that blows air. It’s worth 85 if you need a place people keep cash.

## How many people actually said it?

The sample lists ten examples of 85-point pizza toppings, including egg, clams and hot honey. It doesn’t tell me how many people guessed each one. Did more people say clams or egg?

That’s the kind of thing I want to know when I’m deciding what should come up first when I hit Tab. I put the common answers first and gave the rarest match its own spot above the list. When two answers are worth the same number of points, I use the submission counts to break the tie if I have them.

In multiplayer, I can only count answers the script sees the game accept. If I join halfway through a round, I miss the earlier answers. If I reconnect, I might count one twice. I can tell you exactly what an egg was worth on a pizza. I still can’t tell you whether it beat clams.

I used a partial sample from KrillionHQ’s [Krillion Daily Dive Dataset](https://github.com/StruggleYang/krillion-dataset) (2026), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
