# Why I built Krilluminati

I’m competitive and I suck at spelling. If I’m going to lose at trivia, I’d at least like it to be because I didn’t know the answer.

In [Krillion](https://krillion.io/), you get a prompt like “Name a pizza topping.” You type in an answer, and the more obscure it is, the more points you get.

I built [Krilluminati](https://github.com/Bean0-0/krilluminati) so I could type “pep,” hit Tab and let it finish spelling “pepperoni” for me.

Then I looked at the answer sheet. Pepperoni was worth 10 points. I could’ve typed “egg” instead of “pep” and picked up 85 points without even hitting Tab.

## What’s an egg worth?

I looked for “egg” in the other prompts and found it under “Name a food you have to shell or crack open before eating.” This time it was worth 10 points.

I wondered how often changing the question made that big a difference. Across 693 prompts in the [sample I used](https://github.com/Bean0-0/krilluminati/blob/f448b0b79d5d8fb1a1a446ac2ba7a4bb2f37ac10/data/puffer-source.json), I counted 73 answers that landed in both the 10-point and 85-point groups. I ignored capitalization and counted each answer once.

“Air conditioner” was one of them. It’s worth 10 points for “Name a device made to blow air” and 85 for “Name a place people keep or store cash.”

## Did more people guess egg or clams?

Back on the pizza question, egg, clams and hot honey were all worth 85 points. The sample gives me ten toppings in that group, but it doesn’t say how many people guessed each one.

That matters when two answers start with the same letters. If I type “ch,” should Tab give me “cheese,” “chicken” or “chorizo”? I put the common answers first and gave the rarest match its own spot above the list. When two answers have the same score, I use submission counts to break the tie if I have them.

In multiplayer, I count the answers I see the game accept. If I join halfway through a round, I miss the earlier answers. If I reconnect, I might count one twice.

So I know exactly what an egg was worth on a pizza. I still don’t know if it beat clams.

I used a partial sample from KrillionHQ’s [Krillion Daily Dive Dataset](https://github.com/StruggleYang/krillion-dataset) (2026), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
