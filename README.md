# Binary Clock Graph — Sparkworks project

## Contents

- `Hours.dc.html`
- `Lights.dc.html`
- `Main.dc.html`

# Enshrouded-Clock---Sparkworks

Building Clock in Enshrouded – A Sparkworks Project

## Introduction

I've enjoyed the building system in Enshrouded for at least 300h by now, for me it is the best building game out there. With the introduction of Sparkworks, I thought it's time to get everything one step further.

So I decided to take on a slightly unusual project: a fully functional 12-hour clock, built using Sparkworks. Shoutout to that friend who all of a sudden goes "What if we could..."

The goal was to create a clock with moving hour and minute indicators, a custom clock face, and logic that would keep everything kind of synchronized.

This turned out to be quite a journey. I had to figure out how to represent twelve different positions, how to build counters using logic gates, how to handle resets, and how to make the hour and minute hands work together without interfering with each other.

In this thread, I want to walk through the entire process, explain the reasoning behind the design, and hopefully help anyone interested in experimenting with Sparkworks.

Don't worry, I'll get into more details soon :D

### 1. Planning the clock

Before touching Sparkworks, I needed to figure out how the clock itself would work.

A traditional clock has twelve positions, with the minute hand completing one full revolution every hour and the hour hand advancing once per hour.

I decided to represent each of those twelve positions as one step in a counter.

Each position therefore represents five minutes:

```text
Position 1: 5 minutes
Position 2: 10 minutes
...
Position 11: 55 minutes
Position 12: 60 minutes / 00 minutes
```

The hour counter would advance once the minute counter completed its full revolution.

This gave me the basic architecture: two independent twelve-position counters, with the minute counter controlling when the hour counter advances.

### 2. Understanding binary counters

The next challenge was representing twelve different positions using Sparkworks.

Instead of building twelve separate states using complicated combinations of switches, I decided to use binary counters.

Four bits are enough to represent sixteen different combinations, which gives us more than enough room for our twelve clock positions.

The counter uses the following sequence:

```text
1 - 0001
2 - 0010
3 - 0011
4 - 0100
5 - 0101
6 - 0110
7 - 0111
8 - 1000
9 - 1001
10 - 1010
11 - 1011
12 - 1100
```

I chose to start at 0001 rather than 0000, making the twelve clock positions easier to associate with their respective binary states.

https://github.com/user-attachments/assets/05d8ff53-6650-4a41-a0c3-c5551872d7eb

### 3. Building the counters

With the binary representation established, I could start building the actual counters.

I created two separate counters:

The minute counter, which advances through the twelve positions. (for demonstration purpose - 1 real time second for 5min on the clock)

The hour counter, which advances once every time the minute counter completes a revolution. (so every 12 seconds)

Both counters follow the same twelve-state sequence.

The important part was making sure that reaching position 12 correctly triggers the transition back to position 1, without accidentally continuing into states 13, 14, 15 or 16.

### 4. Translating binary states into clock positions

Having a counter is only half the job. I also needed a way to identify which of the twelve positions was currently active.

This is where AND detectors come in.

Each detector checks for one specific four-bit combination. When the counter matches that combination, the corresponding output is activated.

I used Save Signal and Use Signal channels to connect the logic to the clock's lights.

To keep the two systems separate, I assigned:

Channels 1–12 to the minute counter.

Channels 21–32 to the hour counter.

This allowed each position to activate its corresponding lights independently and even further (because, well... OCD) keep the graph slightly cleaner.

### 5. Making the clock hands

One of the more interesting parts was designing the actual clock hands.

I wanted the minute hand to be longer than the hour hand, but I also wanted them to share part of their visual representation.

Each clock position has five lights:

Two lights shared by both hands.

Three additional lights used exclusively by the minute hand.

The shared lights are activated through an OR gate, combining the corresponding minute and hour signals.

This way, either hand can illuminate the shared portion without interfering with the other.

The result is a longer minute hand and a shorter hour hand, with both able to point to the same position when necessary. (well, in this case you can't really tell the difference visually anyway :D)

### 6. The clock face

Once the logic was working, I could focus on the actual clock face.

The mechanism itself occupies a 28 × 28 block area, but I wanted the finished clock to have enough room for Roman numerals and decorative details around the perimeter.

I used a larger circular layout, with a dark backing, bronze details and turquoise luminous accents.

The Roman numerals were made using books, giving the face a more distinctive fantasy aesthetic.

I wanted the decoration to complement the mechanism rather than overwhelm it.

## The finished result

After working through the counters, signal routing, reset logic, and the clock face, the result was somehow a functional twelve-hour clock.

[Night, Morning, Day](https://images.steamusercontent.com/ugc/14442651491757721713/2B6DFD63B2143BB3AB086265AB27970F4F7680B9/?imw=5000&imh=5000&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=false)

## Final thoughts

Some extra details can be improved to make this even more visually pleasing. For the sharp eyes, you might have noticed that the hours counter actually advances AFTER minutes counter completes a revolution (specifically when it actually hits 05min). 

Of course, this currently works more as a playtime counter rather than a clock? However, from what I investigated, it's doable to make this clock display the actual in game time, if you tweak a bit the day/night cycle of the game. Making the day/night cycle equal, set how much time you want for it, then calculate the final time for each of the 12 representations on the clock (day+night cycle divided by 12 and update the master clock from the graph - also don't forget about the delays needed for the reset of the counter, if that is messed up, the counter goes to 16 instead of 12, and visually won't be pleasing :D ). The only downside of this is you'll have to manually synchronize the clock. I have not actually tested this yet, but having a Turn ON switch (lever) that starts the master clock might help you with it, and perhaps the best moment to turn it on is in the morning when you hear the audio Q of the rooster and day/night cycle starts :D 

In addition, I noticed that clock state is saved when leaving the session (if you are not playing on a server and one of you is the host) which, if I am right, the only moment when a manual synch is needed, is when one of you "accidentally" sleeps ^^ 

Hopefully the devs would be willing to introduce an actuall in game clock node or something similar in the future versions of Sparkworks (fingers crossed).

Thanks for reading, Flameborns!
