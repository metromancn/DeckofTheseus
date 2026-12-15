# Shipaton submission — Deck of Theseus

Copy-paste ready. Character counts are measured, not estimated.

---

## Elevator pitch (200 char limit)

**Use this one — 195 characters:**

```
A roguelike deckbuilder where you level a character, not just a deck. Draft cards, spend stat points, wear what drops, and climb eighteen floors to the Slime King. Native SwiftUI, iPhone and Mac.
```

It leads with the one thing that separates this from every other deckbuilder — the character sheet
— then says what you actually *do*, then where it runs.

**Or, narrative-led — 194 characters:**

```
A knight lost his kingdom to the Slime King. Rebuild him piece by piece — stats, gear, and deck — and climb eighteen floors to take it back. A pixel-art roguelike deckbuilder for iPhone and Mac.
```

This one gives a reason to care before it gives a genre, and "piece by piece" quietly earns the
title: a knight rebuilt out of new parts *is* the Ship of Theseus. Every system it names — stats,
gear, deck — reads as serving the premise rather than as a checklist.

### Alternatives

| Chars | Angle | Text |
|------:|-------|------|
| 192 | Second person | The Slime King took your kingdom. Rebuild your knight piece by piece — stats, gear, deck — and climb eighteen floors to take it back. A native SwiftUI roguelike deckbuilder for iPhone and Mac. |
| 185 | Genre-familiar | Slay-the-Spire tactics with an RPG character sheet. Draft cards, spend stat points, wear what drops, and climb to the Slime King. Hand-drawn pixel art, native SwiftUI on iPhone and Mac. |
| 181 | Art-forward | A pixel-art roguelike deckbuilder for iPhone and Mac. Build a deck and a character in the same run, read every enemy's honest telegraph, and climb eighteen floors to the Slime King. |

The 192 puts the reader inside it, which is warmer but slightly softer on what the game *is*.
The 185 names a comparison directly: fastest way to be understood, but spends your first eight
words on someone else's game. The 181 is friendliest to a reader who doesn't know the genre.

---

## About the project

*(For the long-form "Project details" field. Devpost's standard headings are used below — delete
any your form doesn't ask for.)*

### Inspiration

I wanted to play a deckbuilder that remembered I had a character. In most of them the deck is
everything and the person swinging the cards is a health bar. I'd been playing an RPG with the
opposite problem — a rich character sheet bolted to combat with no real decisions in it — so Deck
of Theseus puts both halves in one run.

The premise came out of that, and then the premise named the game. A knight has lost his kingdom
to the Slime King, and the run is you rebuilding him: stat by stat, piece of gear by piece of
gear, card by card, until he's strong enough to take it back. Which is the Ship of Theseus. By
floor eighteen almost nothing about him is what you started with — different stats, different
armour, a deck that shares maybe a third of its cards with the one you opened on. He wins back the
kingdom, and he isn't the knight who lost it.

That's why the systems are shaped the way they are. Stat points, equipment and drafting aren't
three features sitting next to each other; they're three ways of replacing a part of him.

### What it does

You climb Act 1 — the Slime Biome, eighteen floors between the knight and the throne he lost.
Fifteen fights, with rest sites, a card draft and two shops in between. Combat is energy-per-turn
card play with Block, statuses and targeting. Between fights you rebuild him: spend stat points,
equip what dropped, buy cards and relics, and decide what's worth selling.

Seven stats, each with an actual job — STR and DEX were the only ones worth taking in the first
build, so every other one got a real identity. INT grants extra max energy at thresholds, CON is
max HP, FTH drives healing and lifesteal, LCK affects drops and gold, CHA discounts the shop and
widens its stock. Stats feed crit, dodge and guard, which resolve visibly in combat as floating
text so you can see the rolls happening.

Statuses are one system shared by both sides. Vulnerable, Weak, Frail, Poison, Stun, Strength and
Thorns run through the same code for the player and every enemy, so anything you can suffer, an
enemy can — and the Spiked Slime's Thorns hurt you for attacking it exactly the way yours hurt it.

Enemies telegraph their next move with an icon above their head. It's deliberately coarse — you
learn *that* a debuff is coming, never which one — but the damage number is exact, computed
through the same function combat uses, after that enemy's own Strength and Weak. The telegraph
cannot lie to you, and that felt worth guaranteeing rather than approximating.

The story is told in scripted dialogue with portraits and full-screen backdrops — an opening
before the first fight, banter before certain enemies, and an epilogue that plays before the
victory screen rather than after it, so the run ends on the kingdom rather than on a results
table.

### How I built it

Native SwiftUI for iPhone and Mac from one codebase — no game engine. State is `@Observable`;
the whole game is `GameEngine` (rules) and `ContentView` (everything you see), with pixel-art
PNGs trimmed at render time.

Two decisions I'd defend:

**The arena is measured against its own artwork.** The background is drawn `.fill`, so how the
art lands on screen changes with window shape — the same painted stone floor sits at 0.62 of the
height on a Mac and 0.65 on a phone in landscape. Rather than guess a screen fraction, the layout
runs the same transform the image does and converts the art's own pixel coordinates into screen
points. The floor line is a constant measured off the artwork. The enemy line is then scaled to
fit the *visible* ledge, because a squarer window crops more off the sides while simultaneously
drawing bigger sprites.

**Health bars are docked along the top, fighting-game style** — player left, enemies stacked
right. Partly style, mostly arithmetic: three sprite-attached bars need about 450pt of a ledge
that's only 275pt wide. Detaching them is what let the sprites come down onto the painted floor
at all.

### RevenueCat integration

Gems are a premium currency owned by the *player* rather than the run — the balance survives
death, new runs and app launches, unlike the gold you earn inside a run. The purchase path is a
single function returning purchased / cancelled / failed; everything else in the game just asks
for a pack. Adding another pack is one array entry.

**What Gems buy is a second chance, not power.** When your HP hits zero the game offers to bring
you back for 10 Gems — 40% of max HP, debuffs cleared, Block reset — **once per run**. There are
no stat boosts for sale, no better cards, nothing that makes a paying run stronger than a free
one, and the act is completable without ever opening the shop. The once-per-run cap is the part
that matters: it's what stops it becoming a way to buy through a bad run, which is the failure
mode I wanted to design out rather than tune down.

The gem balance is reachable from everywhere including the title screen, so you never have to die
to find the shop.

### Challenges

The hardest bugs were all about **where** rather than what.

Enemies drifted around the arena, and only after combat had started. The cause was that a combat
flash — the floating "DODGE" or "CRIT!" over an enemy — is never cleared once set; only its
opacity animates away. It was a sibling in the sprite's stack, so an invisible "DODGE" kept ~85pt
of width forever against a ~79pt slime, spreading the line unevenly and shoving the far enemy off
the ledge. Which enemy drifted depended on which one you'd hit, and it fixed itself when a later,
shorter flash replaced it.

The one that would have been worst to ship: queue three attacks, and if the second one killed the
target, the third landed on the corpse and did nothing — card and energy both gone, silently.
Plays resolve from a queue and each carries the target you picked, so aim survives the wait; the
fix was recognising that aim at something already dead isn't aim worth preserving.

And frame rate: dragging a card rewrote state on the root view on every gesture callback, so
every frame of every drag re-evaluated a ~990-line view body — background, HUD, every sprite,
every bar, the rest of the hand. Nothing outside the card ever read that value. Moving it into
the card meant a drag redraws one card.

### Accomplishments

**Verifying things instead of eyeballing them.** Without a test target, I compiled the engine
standalone and asserted against it. When I suspected Thorns was broken, 200 simulated attacks
showed it firing 95% of the time and the misses were dodges — so the bug was that 3 damage is
invisible mid-animation, and the fix was labelling the flash, not touching the maths. Layout
geometry is asserted across four device shapes. Before submitting, 400 complete runs played
themselves end to end with invariants checked after every single card and enemy move: HP never
negative, energy never negative, no card ever lost from circulation.

### What I learned

That most of my hard bugs were layout bugs wearing a gameplay costume — the drifting enemies, the
intent icon landing on a slime's face, the health bars that wouldn't fit. And that when something
"doesn't work," it's worth checking whether it works and just can't be *seen*, because Thorns cost
me an afternoon before the answer turned out to be a missing label.

### What's next

Acts 2 and 3, a branching map instead of a linear climb, and a second biome — the current
repetition is an enemy-variety problem more than a systems one. Real art for the title screen and
the dialogue portraits, which are still placeholders.

---

## Built with

`swift` · `swiftui` · `xcode` · `revenuecat` · `ios` · `macos` · `aseprite` · `avfoundation`

---

## Notes for you (not for the form)

- **Screenshots to include, in this order:** a three-enemy fight showing the intent icons and the
  stacked HUD bars; the character/stats screen; a dialogue scene with the castle backdrop; the
  gem shop or revive prompt (the judges are RevenueCat).
- The thumbnail wants **3:2**. A cropped combat screenshot works; the title screen is mostly empty
  dark space and will read as a blank tile.
- If there's a "what would you do with more time" field, the honest answer is Act 2 — say that
  rather than listing polish.
- Only the Test Store is wired up, so don't claim live revenue anywhere in the form.
