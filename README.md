# Enshrouded-Clock---Sparkworks

Building a Clock in Enshrouded – A Sparkworks Project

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
![Minutes counter graph](media/minutes-counter.png)

The hour counter, which advances once every time the minute counter completes a revolution. (so every 12 seconds)
![Hours counter graph](media/hours-counter.png)

Both counters follow the same twelve-state sequence.
The important part was making sure that reaching position 12 correctly triggers the transition back to position 1, without accidentally continuing into states 13, 14, 15 or 16.

### 4. Translating binary states into clock positions

Having a counter is only half the job. I also needed a way to identify which of the twelve positions was currently active.

This is where AND detectors come in.

Each detector checks for one specific four-bit combination. When the counter matches that combination, the corresponding output is activated.

I used Save Signal and Use Signal channels to connect the logic to the clock's lights.

To keep the two systems separate, I assigned:
```text
Channels 1–12 to the minute counter.
Channels 21–32 to the hour counter.
```
This allowed each position to activate its corresponding lights independently and even further (because, well... OCD) keep the graph slightly cleaner.

### 5. Making the clock hands

One of the more interesting parts was designing the actual clock hands.

I wanted the minute hand to be longer than the hour hand, but I also wanted them to share part of their visual representation.

Each clock position has five lights:

Two lights shared by both hands.

Three additional lights used exclusively by the minute hand.

The shared lights are activated through an OR gate, combining the corresponding minute and hour signals.

This way, either hand can illuminate the shared portion without interfering with the other.

![Watch lines graph](media/watch-lines.png)

The result is a longer minute hand and a shorter hour hand, with both able to point to the same position when necessary. (well, in this case you can't really tell the difference visually anyway :D)

### 6. The clock face

Once the logic was working, I could focus on the actual clock face.

The mechanism itself occupies a 28 × 28 block area, but I wanted the finished clock to have enough room for Roman numerals and decorative details around the perimeter.

I used a larger circular layout (48 x 48), with a dark backing, bronze details and turquoise luminous accents.

The Roman numerals were made using books, giving the face a more distinctive fantasy aesthetic.

I wanted the decoration to complement the mechanism rather than overwhelm it.
![Night, Morning, Day](media/enshrouded_clock_night_morning_day.png)

## The finished result
https://github.com/user-attachments/assets/2ca79137-d9ca-4805-b146-e8b7bc89b804

