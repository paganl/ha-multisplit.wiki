<html><head></head><body><p>The room feedback card shows which rooms hold their heat and which do not, and how each room was kept over a period: how comfortable it was, how hard its unit worked, and how fast it loses heat. It is for whoever runs the system, not for the people in the rooms.</p>
<p>It reads the integration's telemetry through the <code>multisplit.room_report</code> service. It changes nothing.</p>
&lt;img src="https://raw.githubusercontent.com/paganl/ha-multisplit/main/docs/images/room-feedback-card.png" alt="The room feedback card with three rooms ranked and one opened to show its detail" width="460"&gt;
<p><em>The rooms and figures in this picture are invented.</em></p>
<h2>Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#requirements">Requirements</a></li>
<li><a href="https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#adding-the-card">Adding the card</a></li>
<li><a href="https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#reading-the-ranking">Reading the ranking</a></li>
<li><a href="https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#reading-a-rooms-detail">Reading a room's detail</a></li>
<li><a href="https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#rooms-that-are-still-learning">Rooms that are still learning</a></li>
<li><a href="https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#notes-under-a-room">Notes under a room</a></li>
<li><a href="https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#choosing-the-range">Choosing the range</a></li>
<li><a href="https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#options">Options</a></li>
<li><a href="https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#who-can-see-it">Who can see it</a></li>
<li><a href="https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#what-the-figures-cannot-tell-you">What the figures cannot tell you</a></li>
<li><a href="https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#troubleshooting">Troubleshooting</a></li>
</ul>
<h2>Requirements</h2>

  |  
-- | --
Integration version | 0.8.8 or later. Use 0.8.10 or later: it fixes Past target, which was always zero before.
Telemetry | Switched on, which it is unless you turned it off. The card has nothing to read otherwise.
Time | A room needs six hours in total with its unit off before it gets a heat-loss figure. See Rooms that are still learning.


<h2>Who can see it</h2>
<p>The card has no access check of its own. Whoever can see the dashboard or view it sits on can see the card.</p>
<p>To restrict it, use Home Assistant's own controls: put the card on a dashboard that is set to admin only, or on a view whose visibility is limited to chosen users.</p>
<p>The card cannot change anything. The reason to restrict it would be that its figures show when rooms are in use.</p>
<h2>What the figures cannot tell you</h2>
<ul>
<li><strong>Energy.</strong> Nothing here knows what a degree of heating cost. "Loses heat twice as fast" is a good guide to relative cost, not a measurement of it.</li>
<li><strong>The sun.</strong> A resting room warmed through its window looks better insulated than it is. Compare over days, not hours.</li>
<li><strong>An open window with no sensor.</strong> Without a window or door sensor on the room, airing it counts as heat loss. A room that is aired every day will rank worse than its walls deserve.</li>
<li><strong>Cooling.</strong> The figures are heating-season ones. Time cooling is not reported yet, and the heat-loss figure only counts time when the room is warmer than outdoors.</li>
<li><strong>Why.</strong> The card shows that a room loses heat quickly. It does not say whether that is a draught, a window, thin insulation or a door left open.</li>
</ul>
<h2>Troubleshooting</h2>
<p><strong>"Custom element not found: multisplit-room-feedback-card"</strong></p>
<ol>
<li>Open <code>http://&lt;your-home-assistant&gt;:8123/multisplit_static/multisplit-room-feedback-card.js</code> in the browser.</li>
<li>If you see JavaScript, the card is being served and the page has not loaded it. Do a hard refresh of the dashboard (Cmd+Shift+R on a Mac, Ctrl+Shift+R on Windows). In the mobile app: Settings → Companion app → Debugging → Reset frontend cache.</li>
<li>If you get <em>404 Not Found</em>, Home Assistant is not serving the card. Check the integration is at 0.8.8 or later, then restart Home Assistant. A restart is needed, not a reload of the integration.</li>
</ol>
<p><strong>The log says "the name multisplit-schedule-card has already been used"</strong></p>
<p>A browser tab was left open across an upgrade. It is harmless, and refreshing the page clears it. Version 0.8.9 stops it being logged.</p>
<p><strong>Every room says "Learning"</strong></p>
<p>Expected at first. See <a href="https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#rooms-that-are-still-learning">Rooms that are still learning</a>. The figure starts being collected from version 0.8.6.</p>
<p><strong>"Multi-split climate control is not running…"</strong></p>
<p>The integration is not set up, is disabled, or failed to start. Check it under Settings → Devices &amp; services.</p>
<p><strong>"There is no telemetry file yet" or "No records fall in that range"</strong></p>
<p>Telemetry is switched off, has only just been switched on, or does not cover the range chosen. Check it under Configure → Advanced → Telemetry, or pick a longer range.</p>
<p><strong>Past target is always 0%</strong></p>
<p>Update to 0.8.10 or later. Earlier versions measured it against the wrong temperature.</p>
<p><strong>Unserved is always 0 h</strong></p>
<p>Normal while every room wants heat. See the <a href="https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#reading-a-rooms-detail">detail table</a>.</p>
<p><strong>One room ranks much worse than expected</strong></p>
<p>Open it and check, in this order: whether it has a note about being read through the indoor unit's own sensor; how many hours of resting time the figure stands on; and whether it has a window sensor. If the room is aired regularly and has no sensor, that airing is being counted as heat loss.</p>
<h2>See also</h2>
<ul>
<li>The <strong>Room feedback</strong> section of the <a href="https://github.com/paganl/ha-multisplit#room-feedback">README</a>, which also covers the cool-down rate sensor, the <code>multisplit.room_report</code> service and the command-line report.</li>
<li>The <a href="https://github.com/paganl/ha-multisplit/blob/main/ROADMAP.md">roadmap</a>, for what room feedback still needs: cooling, night and day figures, which way a room faces, blinds, energy.</li>
</ul></body></html>The room feedback card shows which rooms hold their heat and which do not, and how each room was kept over a period: how comfortable it was, how hard its unit worked, and how fast it loses heat. It is for whoever runs the system, not for the people in the rooms.

It reads the integration's telemetry through the `multisplit.room_report` service. It changes nothing.

<img src="https://raw.githubusercontent.com/paganl/ha-multisplit/main/docs/images/room-feedback-card.png" alt="The room feedback card with three rooms ranked and one opened to show its detail" width="460">

*The rooms and figures in this picture are invented.*

## Contents

- [[Requirements](https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#requirements)](#requirements)
- [[Adding the card](https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#adding-the-card)](#adding-the-card)
- [[Reading the ranking](https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#reading-the-ranking)](#reading-the-ranking)
- [[Reading a room's detail](https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#reading-a-rooms-detail)](#reading-a-rooms-detail)
- [[Rooms that are still learning](https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#rooms-that-are-still-learning)](#rooms-that-are-still-learning)
- [[Notes under a room](https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#notes-under-a-room)](#notes-under-a-room)
- [[Choosing the range](https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#choosing-the-range)](#choosing-the-range)
- [[Options](https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#options)](#options)
- [[Who can see it](https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#who-can-see-it)](#who-can-see-it)
- [[What the figures cannot tell you](https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#what-the-figures-cannot-tell-you)](#what-the-figures-cannot-tell-you)
- [[Troubleshooting](https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#troubleshooting)](#troubleshooting)

## Requirements

| | |
| --- | --- |
| **Integration version** | 0.8.8 or later. Use 0.8.10 or later: it fixes *Past target*, which was always zero before. |
| **Telemetry** | Switched on, which it is unless you turned it off. The card has nothing to read otherwise. |
| **Time** | A room needs six hours in total with its unit off before it gets a heat-loss figure. See [[Rooms that are still learning](https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#rooms-that-are-still-learning)](#rooms-that-are-still-learning). |

Nothing needs installing. The card ships with the integration, in the same way as the schedule card.

## Adding the card

On a dashboard, choose **Add card** and pick **Multi-split room feedback**, or add it by hand:

```yaml
type: custom:multisplit-room-feedback-card
```

If Home Assistant says *Custom element not found*, see [[Troubleshooting](https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#troubleshooting)](#troubleshooting).

## Reading the ranking

Each room has one headline figure: **how long it holds its heat**, in hours. Rooms are listed best first.

**What the figure is.** The time the room would take to lose about two thirds of its lead over the outdoor temperature, with its unit off and its window shut. A room at 21° when it is 5° outside has a 16° lead; a room that "holds for 40 h" would take about 40 hours to fall to roughly 10°.

**Why this figure.** It is the one number that compares rooms fairly. A room cools faster on a cold night than a mild one, so the plain rate of cooling depends on the weather. This figure has the weather divided out, so it describes the room: its insulation, its glazing, its draughts.

**The bar** is the room's figure as a share of the best room's. The best room's bar is full.

**The line under the bar** compares the room with the best one:

- *Holds its heat best.* — this is the best room.
- *Loses heat 2× as fast as Office.* — at the same temperature difference, this room loses heat at twice the rate. As a rule of thumb, it costs about twice as much to keep warm.
- *Holds its heat as well as Office.* — no meaningful difference.

The card does not colour rooms as good or bad. That would need a line drawn somewhere, and where the line belongs depends on the house. It states the ratio and leaves the judgement to you.

## Reading a room's detail

Tap a room to open it. Tap it again to close it. On a computer, hovering over any figure shows a one-line explanation.

| Figure | What it is | How to read it |
| --- | --- | --- |
| **In its band** | Share of the time the room was inside the comfort band it had been asked for. A small tolerance applies: the controller's own deadband. | Higher is better. A low figure means the room spent time too cold or too warm. |
| **Heating** | Share of the time the room's unit was heating. | Between two rooms asked for the same temperature, the one with the higher figure is working harder to get there. |
| **Warm-up** | Degrees gained per hour while the unit was heating. | Low for the weather suggests an undersized unit, a leaky room, or a unit held back because another room on the same outdoor unit needed more. |
| **Cool-down** | Degrees lost per hour with the unit off and the window shut, as observed. | This moves with the weather. Use the headline "holds for" figure to compare rooms. |
| **Past target** | Of the time the unit was heating, the share when the room was already above the temperature it was heating to. | Heat the room did not need. Not expected to be zero: a unit is run a little past its target on purpose so that it can then rest. Compare rooms. |
| **Unserved** | Hours the room wanted heating or cooling and its outdoor unit was not providing that mode. | Normally zero in a heating season, when every room wants the same thing. It appears in spring and autumn, when one room wants cooling while another on the same outdoor unit wants heating. |
| **Window open** | Hours the room's window or door sensor read open. | This time is left out of the heat-loss figure. It reads zero for a room with no sensor configured, whether or not the window was open. |
| **On record** | Hours of telemetry the figures cover for this room in the chosen range. | About 168 for seven days when nothing is missing. Less means Home Assistant or the recorder was off for part of the time, or the telemetry does not go back that far. It is much the same for every room, because rooms are recorded together. |

Below the figures, one line says what they stand on:

- **Cool-down from N h with the unit off** — how much resting time is behind the heat-loss figure. More is more reliable.
- **Outdoors averaged N°** — the mean outdoor temperature over the period.
- **Read from …** — which sensor the room's temperature came from.

## Rooms that are still learning

A room with too little resting time shows a grey bar and a line such as *Learning · 2.1 of 6 h resting* instead of a figure. It is listed after the ranked rooms.

Resting time is time when all of these are true:

- the room's unit is observed to be **off** (not merely idle at its setpoint),
- its window or door sensor, if it has one, reads shut,
- its temperature reading can be trusted,
- the room is warmer than it is outdoors.

How quickly a room gets there depends on how it is used. A unit that is off overnight gets there in a night. A unit that only rests between heating runs may take several days. A unit that is never switched off will never get a figure.

The six hours can be changed under **Settings → Devices & services → Multi-split climate control → Configure → Advanced → Feedback**. A lower number gives figures sooner, and noisier ones.

The rest of a learning room's detail — in band, heating, warm-up and so on — is available straight away.

## Notes under a room

A line with an orange bar beside it is a caveat about that room's figures.

| Note | What it means |
| --- | --- |
| **Read through the indoor unit's own sensor…** | The room has no temperature sensor of its own, so the reading comes from inside the indoor unit. That reads warm while the unit is heating and for a few minutes after it stops, which flatters every figure the room has. Give the room its own sensor. |
| **Only N h with the unit off… so no cool-down figure is shown** | The room has not rested for long enough in this range. Try a longer range. |
| **Its unit was never seen off…** | There is no resting time at all in this range. |
| **The unit's state is known for only N% of the time…** | Part of the range was recorded before version 0.8.6, when telemetry did not record what each unit was actually doing. Figures that depend on it cover only the newer part. |

Notes that are not about one room appear under the list, for example *There is no telemetry file yet.*

## Choosing the range

The buttons at the top set the period: **7 days**, **30 days** or **Everything** on file.

The card asks for the report when it opens, when you change the range and when you press the refresh button in the corner. It does not update by itself while it sits on screen.

The line at the bottom shows the dates the figures actually cover and how many telemetry records that was. If the dates are narrower than the range you chose, the telemetry does not go back that far.

"Everything" is limited by how much telemetry is kept. The file is rotated when it reaches its size limit, and the report reads the current file and the one before it.

## Options

```yaml
type: custom:multisplit-room-feedback-card
days: 30
rooms:
  - office
  - bedroom
title: Heat loss by room
```

| Option | Default | |
| --- | --- | --- |
| `days` | `7` | The range the card opens on. Any number above zero. Use `null` to open on everything on file. |
| `rooms` | every room | A list of room keys to show. A room's key is what it was given when it was set up, for example `living_room`. |
| `title` | `Room feedback` | The heading. |

## Who can see it

The card has no access check of its own. Whoever can see the dashboard or view it sits on can see the card.

To restrict it, use Home Assistant's own controls: put the card on a dashboard that is set to admin only, or on a view whose visibility is limited to chosen users.

The card cannot change anything. The reason to restrict it would be that its figures show when rooms are in use.

## What the figures cannot tell you

- **Energy.** Nothing here knows what a degree of heating cost. "Loses heat twice as fast" is a good guide to relative cost, not a measurement of it.
- **The sun.** A resting room warmed through its window looks better insulated than it is. Compare over days, not hours.
- **An open window with no sensor.** Without a window or door sensor on the room, airing it counts as heat loss. A room that is aired every day will rank worse than its walls deserve.
- **Cooling.** The figures are heating-season ones. Time cooling is not reported yet, and the heat-loss figure only counts time when the room is warmer than outdoors.
- **Why.** The card shows that a room loses heat quickly. It does not say whether that is a draught, a window, thin insulation or a door left open.

## Troubleshooting

**"Custom element not found: multisplit-room-feedback-card"**

1. Open `http://<your-home-assistant>:8123/multisplit_static/multisplit-room-feedback-card.js` in the browser.
2. If you see JavaScript, the card is being served and the page has not loaded it. Do a hard refresh of the dashboard (Cmd+Shift+R on a Mac, Ctrl+Shift+R on Windows). In the mobile app: Settings → Companion app → Debugging → Reset frontend cache.
3. If you get *404 Not Found*, Home Assistant is not serving the card. Check the integration is at 0.8.8 or later, then restart Home Assistant. A restart is needed, not a reload of the integration.

**The log says "the name multisplit-schedule-card has already been used"**

A browser tab was left open across an upgrade. It is harmless, and refreshing the page clears it. Version 0.8.9 stops it being logged.

**Every room says "Learning"**

Expected at first. See [[Rooms that are still learning](https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#rooms-that-are-still-learning)](#rooms-that-are-still-learning). The figure starts being collected from version 0.8.6.

**"Multi-split climate control is not running…"**

The integration is not set up, is disabled, or failed to start. Check it under Settings → Devices & services.

**"There is no telemetry file yet" or "No records fall in that range"**

Telemetry is switched off, has only just been switched on, or does not cover the range chosen. Check it under Configure → Advanced → Telemetry, or pick a longer range.

**Past target is always 0%**

Update to 0.8.10 or later. Earlier versions measured it against the wrong temperature.

**Unserved is always 0 h**

Normal while every room wants heat. See the [[detail table](https://claude.ai/chat/164f3039-1824-455d-94a5-d3e06b445c78#reading-a-rooms-detail)](#reading-a-rooms-detail).

**One room ranks much worse than expected**

Open it and check, in this order: whether it has a note about being read through the indoor unit's own sensor; how many hours of resting time the figure stands on; and whether it has a window sensor. If the room is aired regularly and has no sensor, that airing is being counted as heat loss.

## See also

- The **Room feedback** section of the [[README](https://github.com/paganl/ha-multisplit#room-feedback)](https://github.com/paganl/ha-multisplit#room-feedback), which also covers the cool-down rate sensor, the `multisplit.room_report` service and the command-line report.
- The [[roadmap](https://github.com/paganl/ha-multisplit/blob/main/ROADMAP.md)](https://github.com/paganl/ha-multisplit/blob/main/ROADMAP.md), for what room feedback still needs: cooling, night and day figures, which way a room faces, blinds, energy.