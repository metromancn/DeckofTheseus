## Inspiration

Watching others play *Slay the Spire* was what first got me interested in deckbuilders, and when I had the chance to make a game of my own, I knew I wanted to start there. I also wanted to use pixel art because I have always loved the look of arcade and retro games.

At the same time, I did not want to simply recreate *Slay the Spire*. One thing kept sticking with me while playing it: your deck changes dramatically over the course of a run, but your character does not. I started wondering what it would feel like if both evolved together.

That question became the main inspiration behind *Deck of Theseus*. I wanted the player's knight to change through the journey just as much as the deck does, through new stats, armor, and equipment, alongside new cards.

The name came naturally from that idea. By the end of the game, the knight may have a different deck, different stats, and different armor from when the journey began. The knight who takes back the kingdom is no longer quite the knight who lost it, which reminded me of the Ship of Theseus paradox.

## What it does

In *Deck of Theseus*, each run takes you through eighteen floors of a slime-infested castle, with the Slime King, the one who stole your kingdom, waiting at the top. Every floor pushes you closer to taking it back, one card battle at a time.

Combat is built around a deck of cards. Each turn, you gain energy that can be spent on cards to attack, defend, or apply buffs and debuffs. Winning battles does more than move you to the next floor. It also gives you stat points, letting you decide what kind of knight you want to build as the run unfolds. What each stat does can be found out by holding on the name, with a description bubble summarizing its use.

That build is constantly shaped by what you find along the way. Enemies can drop weapons and armor across three rarities, rest sites let you heal or draft new cards, and shops let you spend the gold earned from defeating slimes on additional cards and relics. Because all of these systems affect one another, a card you draft on floor four might change which stats are worth investing in by floor ten, while a lucky legendary drop might push you toward a completely different deck than the one you originally planned.

The result is that no two knights develop in quite the same way. Every run leaves you with a different combination of cards, stats, weapons, armor, and relics. By the end, you are playing a different version of the knight from the one who first entered the castle.

Death does not always have to mean the end of the run. Once per run, the player can spend ten Gems to revive with partial health and continue climbing. Gems can be purchased with real money.

The story unfolds alongside the run through short dialogue scenes between the knight and the slime enemies, gradually revealing more about the journey to confront the Slime King.

## How I built it

> I did not write any of the code for *Deck of Theseus*. The entire game was built with Claude Code.

What I did was design it, draw it, test it, and direct it. Every sprite, background, and piece of UI art was drawn by me in Pixelorama. I also designed the cards, enemies, stat systems, floor progression, narrative, and monetization.

My role ended up being much closer to a game director and art director than a programmer. I would describe what I wanted to Claude, test what it built, figure out what was not working, and then explain what needed to change. That process repeated constantly, and many parts of the game came from solving problems I only noticed once I could actually play them.

The combat screen is a good example. Early in development, the character sprites simply floated in the middle of the arena. It worked, but visually they felt disconnected from the castle and from the story. I realized they needed an actual environment to exist in, so I drew a new combat background and a floor for the characters to stand on, then worked with Claude to integrate it into the game.

That created another problem. Once fights included multiple enemies, there was no longer enough room to place every health bar underneath its character. That led to another redesign, with enemy health bars moved to the top of the screen. A lot of the game was built this way: make something, play it, find the problem, redesign it, and communicate the next version back to Claude.

The final game runs on iPhone, iPad, and Mac, with RevenueCat's Test Store handling the purchase.

## Challenges I ran into

One of the biggest challenges was debugging a game whose code I could not actually read. Because *Deck of Theseus* was built through Claude Code, everything I knew about the game came from testing and playing it myself. When something went wrong, I could only describe what I was seeing, rather than trace the problem back to a specific piece of code.

That meant every bug started as an observation. I would reproduce the issue, figure out exactly when it happened, describe the behavior to Claude, test the fix, and repeat the process if it was still not right. I often understood what was wrong from the player's perspective without knowing what caused it internally or how Claude eventually solved it. This made testing especially important, since playing the game was my main way of understanding whether everything was actually working.

Licensing was another challenge I had not expected. All of the music and sound effects in the game came from Freesound, which meant I had to learn how different Creative Commons licenses worked and what each one required. I kept track of every audio file I downloaded, its creator, and its license, then added a credits screen so the required attribution would be included in the game.

It was a very different kind of problem from designing cards or balancing combat, but it became an important part of actually turning the project into something I could release.

## Accomplishments that I'm proud of

First of all, I am proud that I actually finished the game. Taking it from an idea to something complete and playable was a long and often tedious process. By the end, it was no longer just a prototype. It had a narrative, enemies, working gameplay systems, music, monetization, and a full run that could actually be completed.

I am especially proud of the stat system. While play-testing, I noticed that I kept investing in the same stats, mainly Strength (STR) and Dexterity (DEX), while the others felt much less useful. Instead of simply changing the numbers to make every stat scale more easily, I tried to give each one a reason to exist. For example, Charisma (CHA) improves the options available in shops during a run. This made choosing stats feel less like finding the biggest number and more like deciding what kind of build I wanted to create.

I am also happy with how I implemented monetization. Reviving can be useful, but I did not want it to remove the challenge of the game. By limiting revives to once per run, players can get a second chance without being able to repeatedly revive their way through the same run. I wanted the purchase to feel meaningful while still making victory something the player has to earn.

And finally, the art. I drew every single pixel myself. Every character, enemy, background, card, and piece of UI came from something I made, and seeing all of those separate drawings come together into an actual game is probably the part I am most personally proud of.

## What I learned

I learned that directing a game is a skill of its own, and I was not very good at it when I started.

My early requests to Claude were often vague, so I would get back something that was technically what I asked for, but not what I had actually imagined. Over time, I became much better at communicating what was wrong and what I wanted the game to feel like.

One of the biggest things I learned was to describe the problem instead of immediately trying to prescribe the solution. For example, saying, "the enemies are too close together, and their intent icons overlap," was much more useful than simply saying, "move the enemies farther apart" (and yes this actually happened during my chats with Claude). The first version explains the actual issue and gives Claude enough context to work out an appropriate solution, rather than forcing it toward the first fix I happened to think of.

I also learned that making a game involves much more than designing and building gameplay. Licensing turned out to be a much bigger part of the process than I expected. Using music and sound effects meant learning how Creative Commons licenses work, keeping track of attribution requirements, and understanding why a proper credits screen matters when releasing something publicly.

## What's next for Deck of Theseus

Expanding the narrative is definitely something I want to focus on the next update. Right now, the story is fairly simple: a knight loses his kingdom and fights his way through the castle to take it back. In future updates, I want the world to feel much more alive than that.

I would also like to introduce recurring characters beyond just the knight and the slimes, with characters who appear more than once and actually play a role in the story. I also want to tell more of the narrative through new dialogue scenes, interactions during combat, and additional acts beyond the current run, such as an Act 2.

Expanding the story would also give me room to introduce more enemy types, new encounters, and different environments, so each part of the game feels more distinct.

I also want to keep adding pixel art throughout the game. My goal is to push the retro feeling even further, not just through the character sprites, but through the environments, UI, effects, and story scenes, so the player feels like they have stepped into a small arcade-era fantasy world.
