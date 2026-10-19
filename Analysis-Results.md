Running notes on what the forecasts show, newest first.

> **Provisional.** Krovanh and Dujuan are scored against the JMA *preliminary*
> position tables. Every number here will be recomputed when the JMA
> post-analysis table covers them, expected around the turn of the year.
> Definitions and decisions live in the repository:
> [docs/design.md](https://github.com/s-sasaki-earthsea-wizard/WeatherNext2-typhoon-Krovanh/blob/main/docs/design.md)
> and
> [docs/requirements.md](https://github.com/s-sasaki-earthsea-wizard/WeatherNext2-typhoon-Krovanh/blob/main/docs/requirements.md).

# 2026-10-19: shape, clock and the stall, without thresholds

The 10-17 section split each position error into a road (distance to the
observed path) and a clock (how early or late on it). Two questions
followed. Dujuan's S-shaped track looks far better to the eye than its km
error says: can the shape be scored on its own? And can "the storm stalled"
be defined without a box on the map, a speed limit and a duration?

## Each member's shape and clock, side by side

![Each member's shape against the observed path and its clock on it, three ways of summarising the clock](images/2026-10-19-shape-and-clock.png)

The horizontal axis is the shape: the Chamfer distance between the
member's track and the observed path, the mean distance from each point of
one to the nearest point of the other, taken both ways. Nothing is paired
in time. Both tracks are interpolated first, so a fast storm's sparse
six-hourly rows do not count against it, and positions past either end of
the path are left out, since they are timing. The vertical axis is the clock
on the road, summarised three ways because no one summary serves every
storm: the median over the forecast, the value at 72 h, and the trend with
lead time (k - 1 for a member moving along the road at k times the storm's
speed).

| Member medians | Shape (Chamfer) | Clock, median | Clock trend |
|---|---|---|---|
| Krovanh | 113 km | -6.2 h | -0.32 h/h |
| Dujuan | 82 km | +2.2 h | +0.16 h/h |
| Peipah | 66 km | +1.3 h | -0.02 h/h |

Shape alone hardly separates the storms. Krovanh's members that end west of
or inside the observed box are as close in shape as Dujuan's (medians 73
and 90 km against Dujuan's interquartile range of 61-100 km). The clock
trend does separate them: every one of Krovanh's 40 members runs slower
than the storm along the road before the loop, and the other two storms
centre on zero. So to the eye Dujuan is good because its shape is good, and
in km it is poor because its clock is half a day fast; both have to be said.

Time-warped alignment (DTW) was tried for both shape and clock and set
aside: once a member leaves the road, every way of ending the alignment
makes the clock of its tail drift (ahead if tied to the path's end, late at
-1 h per hour if not), and restricted to positions on the road it gives the
same clock as the simpler nearest-point reading.

## Directedness: when the motion stops going anywhere

A stalled storm does not stop; it wanders. Read over a window of six-hourly
steps the way a drifting Brownian particle is read,

    Pe = |sum of the steps|^2 / sum |step - mean step|^2

compares the net displacement (drift) with the scatter of the steps
(diffusion): a Péclet number for the track. The scatter is measured from the
same steps, so no diffusion coefficient is assumed. Two further choices
would each have added an assumption, so neither is made. The reference is
not the value a random walk would give but the observed storm's Pe over the
same window. And no single window is chosen: every window from 18 to 36 h is
drawn together, as a scalogram.

![Members' directedness against the storm's at the same time, by window length](images/2026-10-19-directedness.png)

Red means the members moved less directedly than the storm at that moment,
blue more.

* **Krovanh**: blue up to the morning of 09-04, red from the evening of
  09-04 on, at every window length (28 of 30 cells, a median 69% of members
  below the storm). The storm stalled on 09-04 while the members kept
  going; they slowed once it had started to move again.
* **Dujuan**: close to the storm throughout. The best-matching shift of the
  members' curve is 12-18 h early, the same half day as its clock; the few
  red cells sit at the turn on 09-19 and 09-20.
* **Peipah**: the members wander more than the storm on its very straight
  approach from the south (09-03 to 09-04). Its tropical phase is too short
  for a matching shift at windows of a day or more.

What it cannot tell apart: a stall and a loop both lower the ratio, one by
shrinking the net displacement, the other by turning it round.

This measure replaces an earlier, box-and-speed definition of a stall that
had suggested "members that pass straight through disappear after
formation". Under the directedness measure that does not reproduce: the old
rule counted slow but straight motion as a stall. The definition is
committed before more Krovanh members are run, so that they test it.

The code for this section is in
[PR #20](https://github.com/s-sasaki-earthsea-wizard/WeatherNext2-typhoon-Krovanh/pull/20)
(`make compare-storms`).

# 2026-10-17: Krovanh and two control storms

## What was run

Google DeepMind's WeatherNext 2 (checkpoint `WeatherNext2_<2025`, trained on
data through 2024, 0.25°) was initialized from ERA5 and run for 240 h with
8 members, at five initialization times 6 h apart around each storm's genesis.
All three storms postdate the training data. Only the storm centre is
compared, and only while the storm was a tropical storm.

| | Krovanh (T2624) | Dujuan (T2625) | Peipah (T2515) |
|---|---|---|---|
| Role | the subject | control: same year and pipeline, a textbook recurve at typhoon grade | control: same grade, genesis region and week of the year |
| Initializations | -12 to +12 h around formation | -12 to +12 h around formation | -12 to +12 h around the first depression row |
| Compared until | weakened to a depression, 09-07 00Z | became extratropical, 09-22 12Z | became extratropical, 2025-09-05 18Z |
| Reference | JMA preliminary table | JMA preliminary table | JMA post-analysis table |
| Observed speed | median 14 km/h; crawled and looped | 35-52 km/h (daily means) after its turn | 52 km/h on its last tropical day |

Fifteen cases, 120 member forecasts, cost about 30 USD of rented H100 time.

## Krovanh: the members split, and nobody loops

![Krovanh member tracks for the five initialization times](images/2026-10-17-krovanh-tracks.png)

Across the five initializations, 30 of 40 member tracks end north of the
observed track's box, recurving over Kyushu and Honshu; 4 end to the west,
toward the continent, 1 to the east and 5 inside it. No member reproduces the loop west of
Amami. The mean of the two groups would run between them, near the observed
loop, along a path no member took, so none of the across-case figures draws
an ensemble-mean track.

## The control storms follow theirs

![Dujuan member tracks](images/2026-10-17-dujuan-tracks.png)

![Peipah member tracks](images/2026-10-17-peipah-tracks.png)

Dujuan's members hug the observed track through the westward leg and the
turn north along 137.5E, and fan out to the north-east after it. Peipah's
follow the north-north-westward approach and the turn at 28.5N, then spread
along and north of the observed path over Japan.

## In km, the controls are not easier

![Mean member error and members within 200 km of the observed position, each storm's cases pooled](images/2026-10-17-error-by-storm.png)

| Mean member error | 48 h | 72 h | 96 h | 120 h |
|---|---|---|---|---|
| Krovanh | 173 km | 256 km | 441 km | 391 km |
| Dujuan | 117 km | 151 km | 375 km | 720 km |
| Peipah | 162 km | 257 km* | - | - |

\* Four of Peipah's five cases; its tropical phase ends at lead 66-90 h. At
66 h, the last lead all five reach: 207 km.

Pooled over each storm's 40 member forecasts, Peipah at 72 h is as far off
as Krovanh, and Dujuan is worse than Krovanh from about 100 h on. A km error
is not comparable across storms that move at different speeds: on a storm
moving at 50 km/h, six hours early is 300 km.

## Road and clock

Each forecast position is measured two ways against the observed track, as
a line on the map rather than a point in time:

* **Road**: the shortest distance to the observed path, at any time. Within
  200 km counts as on the path.
* **Clock**: the time at which the observed storm passed the nearest point
  of the path, minus the forecast's valid time. Positive means ahead.

The usual split into along-track and cross-track components cannot do this
for Krovanh: it is taken against the observed direction of motion, which
rotates through the loop. Two exceptions are handled explicitly. A position
past either end of the path is counted apart, not as off the road. Where
Krovanh's path comes back on itself, two passes days apart are equally near,
so its clock is read only up to its northernmost point (09-04 06Z), where the
loop starts.

![Share of members on the observed path, and their clock along it](images/2026-10-17-road-and-clock.png)

| 96 h | mean error | on the path | clock of those on it |
|---|---|---|---|
| Krovanh | 441 km | 22 of 37 | not read (past the loop start) |
| Dujuan | 375 km | 38 of 39 | +14 h (31 of 38 ahead) |

* **Dujuan: right road, early clock.** Nearly every member stays on the
  observed road to 96 h. Across the turn (72 to 96 h) the clock swings from
  0 to +14 h: the members turn and accelerate about half a day early. Most
  of its large km error is timing.
* **Krovanh: the road splits at the stall.** Every member is on the road
  until about 66 h, already lagging by 8-12 h. Over 72-90 h, when the
  observed storm stalled and looped, the share on the road falls to about
  60%.
* **Peipah: right clock.** Members on the road keep time within 3 h. By 66 h
  a fifth are off the road and five more have run past the extratropical
  point.

The reading this suggests, still a hypothesis: where the steering flow is
strong (Dujuan and Peipah after recurving) the road is set and the error is
in the speed; where it is weak (Krovanh's stall) the road itself is
undetermined and the members choose. Checking it needs the steering flow in
the stored fields, which is the next step.

## The tracker follows the vortex, not the typhoon

![Track end of every member, relative to the end of the tropical phase](images/2026-10-17-track-ends.png)

Read against the end of the tropical phase, Krovanh's members seem to keep
the storm alive for three more days (median 75 h after the weakening). The
tracker follows a closed vortex, though, through the weakening and through
an extratropical transition. Against Krovanh's dissipation on 09-10 (press
reports), the median track end is 3 h late. Members that lost the storm
while it was still tropical are few: 4 of 40 for Krovanh, 3 of 39 for
Dujuan, 1 of 32 for Peipah. Dujuan and Peipah have no dissipation time to
compare with yet.

## Spread

The mean member error is 1.6-2.6 times the ensemble spread for Krovanh,
1.5-3.2 for Dujuan and 1.0-1.8 for Peipah. The ensemble is under-dispersive
for all three, as expected: every member starts from the same ERA5 state,
since the model perturbs itself and not the initial conditions.

## What this does not show

* Three storms, 8 members per case, one model checkpoint. The five
  initializations of a storm are not independent samples.
* No initial-condition uncertainty: the spread grows from zero, and at short
  lead the error is the size of ERA5's own position error (23-110 km against
  JMA for Krovanh).
* Reference tables: preliminary for 2026 storms. Peipah is the only one
  scored from its depression stage onward.
* Shares are over the members still tracking the storm. Peipah's tracker
  deleted broken tracks under its 60 h minimum duration (5-8 of 8 selected
  per case), which is the tracker's shortfall, not the model's.

## Reproduce

```bash
make evaluate-all CONFIG=configs/krovanh.yaml   # and dujuan, peipah
make compare-cases CONFIG=configs/krovanh.yaml  # one storm's cases side by side
make compare-storms                             # the storms side by side
```

The code for this page is in
[PR #19](https://github.com/s-sasaki-earthsea-wizard/WeatherNext2-typhoon-Krovanh/pull/19).

## Credits

Forecasts: WeatherNext 2, Google DeepMind, CC BY 4.0. Initial conditions:
ERA5, Copernicus Climate Change Service. Reference tracks: Japan
Meteorological Agency, preliminary and post-analysis typhoon position tables.
Coastlines: Natural Earth. Each figure carries its own credit line.
