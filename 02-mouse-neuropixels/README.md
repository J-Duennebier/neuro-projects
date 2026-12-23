# 02 · How real neurons fire

**Status: complete (December 2026).** Ideas beyond this are listed under
[Limits and next steps](#limits-and-next-steps).

*Version 2 (December 2026), revised from version 1 (November 2026): new are the
timing of each area, trials without the task, the alignment to the wheel, the model
test and the Fano factor in all 13 sessions.*

## Question
How differently do real neurons fire from the textbook ideal of the LIF model:
how often, and how regularly? And which ingredient does the model need to fire
like them?

## Key result
![LIF neuron vs. real neuron in the 0.5 s before the picture, and Fano factors of 304 neurons](figures/fano_clockwork_or_dice.png)

Driven by a constant current, the leaky integrate-and-fire (LIF) neuron of
[project 01](../01-neuron-models/) fires like clockwork: at 2.1 nA (33 Hz) its
spike count in a 0.5-s window changes by at most one spike, and its Fano factor
is 0.015. A neuron in the mouse's primary visual cortex with almost the same rate
(32 Hz) has F = 2.67. Over all 304 neurons that fire at least 2 Hz, the median
is 1.87, and 88 % lie above 1, the value for a Poisson process. All 13 sessions
in the data file (4 mice) show the same: their medians lie between 1.40 and 2.54.
Real neurons are not only far from clockwork; their counts vary even more than
random spiking at a fixed rate would allow, which suggests that the rate itself
changes. These changes are mostly fast, from one trial to the next or within a
trial, not a slow drift over the session.

A test in the model supports this. With noise but the same mean current in every
trial, the LIF neuron stays below 1 (F = 0.68). Only when the current itself
changes does F rise above 1. A current that also wanders within the trial comes
closest to the data, but even this model, fitted at 0.1 and 0.5 s, misses the
windows in between by up to 0.14 ([figure](#which-ingredient-is-missing)).

In short, the real neurons in this session are

- **sparse**: only 32 of the 178 neurons in the visual cortex rise early with
  the picture (by more than 1 Hz),
- **delayed**: their first rise comes about 0.05–0.11 s after the picture,
  depending on which trials are used, because the signal has to travel from the
  eye to the cortex first,
- **noisy**: the same neuron fires differently in every trial,
- **mixed**: their rate depends not only on the picture but also on what the
  animal does. In the visual cortex, 85 of the 178 neurons respond more strongly
  (by more than 1 Hz) when the mouse turns the wheel (about 30 expected by
  chance, at most 79).

## Data
Neuropixels recordings from mice doing a visual task (Steinmetz et al., 2019),
in the preprocessed version of Neuromatch Academy. A striped picture appears on
the left and/or right screen, and the mouse turns a wheel to bring the picture
with the higher contrast to the centre; without a picture it should hold the
wheel still. It may start to turn as soon as the picture appears; a tone (the go
cue) 0.5–1.2 s later tells it that the wheel now moves the picture. After the
session, the same pictures were shown again without the task (passive trials).
Probes record spikes in many brain areas at once.

I use one session (mouse "Cori"): 734 neurons, 214 trials (168 with a picture, 46
without), spike counts in 10-ms bins from 0.5 s before to 2 s after the picture.
The areas compared are the six with at least 50 neurons. "Holds still" means that
the mouse gave no answer; the wheel can still move a little. The other 12
sessions in the file serve as a check of the main results.

The notebook [`real_neurons.ipynb`](real_neurons.ipynb) downloads the data file
(88 MB, Open Science Framework) into `data/`; the data are not part of the
repository. Python 3.14, numpy, matplotlib (versions in
[`requirements.txt`](../requirements.txt)).

Two tools from *Neuronal Dynamics* (Gerstner et al., 2014):

- **PSTH** (peri-stimulus time histogram), Sect. 7.2.2: the spike counts of
  K trials, summed per time bin and divided by K and the bin width Δt, give the
  firing rate over time.

  $$\nu(t) = \frac{1}{K\,\Delta t}\sum_{k=1}^{K} n_k(t) \qquad (7.9)$$

- **Fano factor**, Sect. 7.2.1: how much the spike count n in a window varies
  from trial to trial. Clockwork gives F = 0, a Poisson process F = 1.

  $$F = \frac{\langle(\Delta n)^2\rangle}{\langle n\rangle} = \frac{\text{variance of the count}}{\text{mean count}} \qquad (7.2)$$

## What I did
1. Worked through the PSTH and the Fano factor in *Neuronal Dynamics*
   (Sect. 7.2).
2. Downloaded the data and computed the firing rate over time (PSTH). A units
   check caught a multiplication by K Δt instead of a division, which gave
   2500 Hz instead of 36 Hz.
3. Picked an example neuron in the primary visual cortex (VISp), the one with the
   largest rise among those below 5 Hz before the picture, and checked whether it
   follows the picture or the wheel.
4. Compared six brain areas in trials with and without a picture: when each area
   responds, whether the response depends on the wheel, and what is left of it
   without the task.
5. Computed the Fano factor of every neuron in the 0.5 s *before* the picture,
   when all trials are the same condition, and compared it with the LIF neuron
   of project 01. Checked it per area, for shorter windows and in all 13 sessions.
6. Tested whether the extra variability is a slow drift, and whether movements of
   the face or the wheel explain it.
7. Tested in a model whether a changing rate is the missing ingredient, with a
   control and a prediction written down before the run.
8. Followed up two things I noticed: the response fades over the session, and
   VISp rises a little even without a picture.

## Results

### One neuron, 168 trials
![Raster plot of one VISp neuron, sorted by reaction time, and its firing rate with and without a wheel turn](figures/visp_neuron_raster_psth.png)

At first sight, this neuron sees the picture: its rate rises from 2.7 Hz before it
to 17.5 Hz after it (0.05–0.25 s). But it follows the wheel. At 0.2–0.3 s it
fires at 44.6 Hz when the mouse turns the wheel and at only 4.8 Hz when it holds
still, and its peak moves with the reaction time: 0.23 s for fast reactions,
1.28 s for late ones. Strong responses are rare: only 31 of the 178 VISp neurons
rise by more than 2 Hz.

### Which brain areas respond
![Rate change in six brain areas, trials with and without a picture](figures/areas_psth.png)

Rate change per area, ± 1 SEM over trials (168 with a picture, 46 without). The
SEM runs over trials, not neurons: the neurons are recorded at the same time and
often rise or fall together within a trial. The light stripe marks the response
window.

| Area | Picture minus no picture, 0.05–0.35 s |
|---|---|
| ACA, anterior cingulate cortex | +1.3 ± 0.2 Hz |
| MOs, secondary motor cortex | +0.9 ± 0.1 Hz |
| VISp, primary visual cortex | +0.7 ± 0.3 Hz |
| SUB, subiculum | +0.5 ± 0.4 Hz |
| LS, lateral septum | +0.3 ± 0.1 Hz |
| CA3, hippocampus | +0.2 ± 0.2 Hz |

MOs and ACA respond clearly in trials with a picture. CA3 does not, and LS hardly:
its small difference comes from a dip of the gray curve. In this window, VISp cannot
be told apart from SUB, because VISp also rises without a picture.

### When each area responds
The visual pathway runs from the eye through the thalamus to VISp, so VISp
should respond first. Measured by the time to reach half of the peak, the order
is the opposite: MOs 0.09 s, ACA 0.12 s, VISp 0.20 s. The first rises lie closer
together: about 0.08 s (0.05–0.11 s) in the VISp neurons that respond early and
0.06 s (0.04–0.07 s) in MOs. The ranges come from 200 random splits: neurons
picked on one half of the trials, timed on the other. Steinmetz et
al. (2019) saw activity emerge first in visual cortex when they averaged over
many sessions; in this one session, a lead of VISp is not visible.

| Rate change (Hz) | task, mouse turns the wheel (128) | task, mouse holds still (40) | passive, no task (150) |
|---|---|---|---|
| 32 early VISp neurons, 0.05–0.15 s | +2.9 ± 0.4 | +2.0 ± 0.5 | +1.2 ± 0.4 |
| all VISp neurons, 0.18–0.30 s | +3.0 ± 0.3 | +0.1 ± 0.2 | −0.3 ± 0.2 |
| MOs, 0.05–0.15 s | +1.2 ± 0.1 | +0.6 ± 0.1 | +0.7 ± 0.1 |
| ACA, 0.05–0.15 s | +1.3 ± 0.1 | +0.2 ± 0.1 | +0.4 ± 0.2 |

The VISp response has two parts:

- **Early**, a few neurons rise with the picture. They do so even when the mouse
  holds still and without the task. (They were picked in the task trials, so the
  passive trials are the fair test for them.)
- **Late**, the average has its large peak, but only when the mouse turns the
  wheel (median reaction time 210 ms), also within the trials with 100 % contrast
  (+3.2 vs. +0.1 Hz).

So most of the VISp response in this session goes with the movement, not with
seeing the picture. All six sessions with at least 20 VISp neurons, this one
included, show the same (late response +0.8 to +3.1 Hz with a wheel turn, +0.1
to +0.5 Hz without). This cannot tell the movement itself from engagement: when the
mouse holds still, or has no task, it may also not have paid attention.

Why does the movement part dominate the average? 32 of the 178 VISp neurons rise
by more than 1 Hz early with the picture (2 pass the same rule before the picture),
while 85 respond more strongly, also by more than 1 Hz, when the mouse turns the
wheel (about 30 expected by chance, at most 79). A likely reason: a VISp neuron sees
only a small part of the visual field, so the picture can drive only a few of them,
while the movement reaches many. This fits the finding that movements drive activity
across the whole cortex (Stringer et al., 2019; Musall et al., 2019).

MOs peaks at about 0.12 s, before most movements start, so it looks more like
preparing or choosing the movement than executing it. But part of its early
response is still there without the task, so it does not only prepare an action.
In ACA, little is left when the mouse does not turn the wheel.

### Clockwork or dice?
The main figure is shown under "Key result" at the top.

| | Rate | Count per 0.5 s | Fano factor |
|---|---|---|---|
| LIF, 2.01 nA | 19 Hz | 9 or 10 | 0.026 |
| LIF, 2.1 nA | 33 Hz | 16 or 17 | 0.015 |
| LIF, 3.0 nA | 91 Hz | 45 or 46 | 0.005 |
| real neurons (304) | ≥ 2 Hz | varies | median 1.87, 88 % > 1 |

The LIF neuron is fully deterministic. Its Fano factor is not exactly zero only
because the windows cut its regular rhythm at different points, so the count is
N or N+1. That variance is at most 0.25 for every current, while the mean count
grows with the rate, so F gets smaller at higher currents.

The real neurons vary more than a Poisson process. Per brain area, the median
lies between 1.44 (LS) and 2.39 (MOs). In all 13 sessions it lies above 1 (1.40 to
2.54), with 86–96 % of the neurons above 1.

**The rate also changes within a trial.** The Fano factor grows with the window
length: 1.31 at 0.1 s, 1.60 at 0.25 s, 1.87 at 0.5 s. It does so in every session.
For a Poisson process with a fixed rate it would stay at 1. If the rate changed
only from trial to trial, the extra part F − 1 would grow in proportion to the
window, from 0.31 to 1.55. It reaches only 0.87. This argument assumes Poisson-like
spiking: short bursts plus a constant rate per trial could give a similar curve. So
I checked it directly. If the rate stayed constant within a trial, two 50-ms pieces
of the same trial would be linked equally strongly at every distance. But the link
(covariance divided by the mean count) falls from 0.082 at 100 ms to 0.026 at
450 ms; with the pieces in random order it stays at about 0.07. Bursts are too short
to explain this.

**It is not a slow drift.** Within blocks of 20 consecutive trials, where a slow
drift hardly changes the rate, the median Fano factor is still 1.67 (all 214
trials with the same variance formula: 1.88). So a slow drift explains only about
a quarter of the extra variance. The controls behave as expected: 1.84–1.87 with
the trials in random order, 0.98–0.99 for simulated Poisson neurons.

**The face explains little of it.** Taking out the face motion energy (how much
the video image of the face changes from frame to frame) lowers the median only
from 1.88 to 1.81, about 8 % of the extra variance; face, pupil and wheel together
explain 16 %. The count of 43 % of the neurons does go with the face (about 9 % by
chance, at most 27 %, measured by shifting the face values in time), so the face
matters for many neurons, but only for a small part of their variance. This uses
one number for the whole face; Stringer et al. (2019) used many movement patterns.
What changes the rate so quickly stays open.

### Which ingredient is missing?
That the rate changes is so far an interpretation, not a test. Irregular spike
timing alone might be enough. In a real neuron I cannot switch an ingredient off to
check; in a model I can. So I took the LIF neuron of project 01, which fires like
clockwork, and added one ingredient at a time.

![Spikes of the noisy LIF models, and Fano factor against window length for the models and the real neurons](figures/fano_vs_window_models.png)

| | Ingredient | F at 0.1 s | 0.25 s | 0.5 s |
|---|---|---|---|---|
| **real neurons** (median) | ? | **1.31** | **1.60** | **1.87** |
| model 1, clockwork | no noise, constant current: F = 0 up to ±1 spike | 0.07 | 0.03 | 0.02 |
| model 2, control | noise, the same mean current in every trial | 0.72 | 0.70 | 0.68 |
| model 3, test | noise, a new mean current in every trial | 1.33 | 2.37 | 4.18 |
| model 4 | noise, a current that also wanders within the trial | 1.30 | 1.70 | 1.92 |

The noise is a random kick to the voltage in every time step (*Neuronal Dynamics*,
Sect. 8.1). Models 2–4 fire at about 7 Hz, the mean rate of the 304 real neurons,
in 5000 simulated trials each. The current of model 3 is set to match the data at
0.1 s, that of model 4 at 0.1 and 0.5 s; the other windows are not fitted.

*Prediction, written down before the run:* in model 2, F starts near 1 and falls
with the window, so it misses the data. In model 3, F lies above 1 and grows with
the window, but overshoots at 0.5 s. If model 2 had already reached the data, the
interpretation would have been refuted.

- **The control misses the data.** F stays below 1, also with weaker or stronger
  noise (0.64–0.86 for windows of 0.1–0.5 s). In this model, irregular timing alone
  is not enough. One part of the prediction was wrong: F is close to 1 only in very
  short windows (0.93 at 10 ms). After each spike, the voltage first has to climb
  back up from its reset value, which keeps the spikes apart and makes the counts
  more regular than dice.
- **A new current in every trial brings F above 1**, but the curve is too steep.
  The current stays the same for the whole trial, so the difference between a
  busy and a quiet trial adds up over the window.
- **Model 4 was added after seeing this.** Its current also wanders within the
  trial and forgets about two thirds of its old value in 70 ms (colored noise,
  Eq. 8.15). In a long window, high and low currents partly cancel, and the curve
  flattens. But the values at 0.1 and 0.5 s are fitted, so only the windows in
  between are a test, and there it lies up to 0.14 too high. A straight line fits
  the data better (at most 0.05 off): the real curve keeps rising where model 4
  flattens. A slower part is missing, such as the drift over the session.

So in the LIF neuron, a changing rate is the ingredient that brings F above 1. If
it changes only from trial to trial, the curve gets too steep, so part of the
change has to happen within a trial. This is not a proof for the mouse. The model
shows that a changing rate is enough, not that it is the only possible cause:
neurons that fire in bursts, for example, can also be less regular than a Poisson
process (Sect. 7.3). It also does not tell where the changes come from.

### Two open observations
**The response fades over the session, mostly because the mouse turns the wheel
later or not at all.**
![Rate of the 31 responding VISp neurons in three parts of the session, aligned to the picture and aligned to the start of the wheel movement](figures/response_aligned_to_wheel.png)

In a fixed window after the picture (0.05–0.25 s), the response of the 31 VISp
neurons that rise by more than 2 Hz falls from +8.3 to +4.4 to +1.3 Hz over the
three thirds of the trials with a picture. But these neurons follow the wheel, and
the behaviour changes, too:

| Trials with a picture | first third | second third | last third |
|---|---|---|---|
| turn within 0.3 s | 88 % | 50 % | 14 % |
| later turn | 9 % | 27 % | 41 % |
| no turn | 4 % | 23 % | 45 % |

Without a turn there is hardly a response (+0.6 Hz), and with a late turn it comes
after the window. In the trials with a turn, aligned to the start of the wheel
movement, it falls much less: +14.6 ± 0.8, +12.2 ± 0.8 and +10.3 ± 1.2 Hz. A smaller
loss in the response itself remains. Many of the late turns come after the tone and may be
a different kind of movement, so its cause stays open.

The rate before the picture drifts, too. From the first to the last third of all
trials, it is 15–24 % higher in VISp, MOs and ACA (and 18 % in SUB), 31 % lower in
CA3 and flat in LS. Only VISp and SUB rise steadily; MOs and ACA first fall (MOs by
18 %) and then rise. Averaged over all neurons, these drifts cancel.

**VISp rises a little without a picture** (about +1.8 Hz at 0.2 s, gray curve
above). My hypothesis was that the mouse expects a picture and learns this
expectation during the session. Then the bump should grow over the session. I see
no growth (+1.3 ± 0.5 Hz in the first half of the trials without a picture,
+1.0 ± 0.6 Hz in the second), but with 23 trials per half, a small one could be
missed. The mice were also trained before the recordings, so an expectation could
be there from the start. The hypothesis stays open.

The bump goes with movements of the face: trials in which the face moves more at
0.1–0.3 s have a larger bump (r = +0.50, p ≈ 0.001). So it may be the same
movement-related activity as the large VISp peak, only smaller. But this is a
correlation in 46 trials, and in the 34 in which the mouse holds the wheel still, it
is weaker (r = +0.41, p ≈ 0.02). The wheel does not settle it: +2.1 ± 0.8 Hz in the
12 trials with a turn and +0.8 ± 0.4 Hz in the 34 without can differ by chance
(p = 0.17), and most of these turns start only after the bump.

### How this fits the original study
Steinmetz et al. (2019) recorded about 30,000 neurons in 42 brain regions of
mice doing this task.

- **Movement:** they found that neurons in nearly all regions respond when the
  mouse starts a movement. Here, most of the VISp response goes with it.
- **Picture:** they found neurons that encode the picture often in visual cortex,
  thalamus and superior colliculus, but only occasionally in frontal areas such as
  MOs and ACA. Here, ACA hardly responds without a wheel turn; MOs does a little.
- **Engagement:** when mice were engaged, they found lower activity before the
  picture in the neocortex and higher activity in subcortical areas. This fits
  only partly here. As the mouse takes part less, the rate before the picture rises
  steadily in VISp, but MOs and ACA first fall, and LS, the clearly subcortical
  area, stays flat.

## What I learned
- What surprised me most is how irregular real neurons are. I did not know
  this was possible. It explains a lot about why the brain is so hard to measure
  and to squeeze into our mathematical models: nature is always a lot more
  complex.
- I found it really interesting that we can still see clearly that some of the
  mouse's neurons respond to the picture. It is strange to think that thinking
  is a computation somewhere.
- I was surprised how few neurons respond to the picture at all, and that it is
  not easy to see. I thought there is one clear area for visual processing, with
  lots of neurons responding, because that is how textbooks put it: this area
  processes this information. How exactly it happens, and which neuron does
  what, is always left out, because we cannot say it that precisely. Now I
  understand one reason: each neuron in the visual cortex sees only a small part
  of the visual field, its receptive field. That is one likely reason why only 32
  of the 178 neurons in VISp respond early to the picture here.
- Comparing the brain areas was interesting too: some areas did not respond to
  the picture at all. I would not have expected the motor cortex to respond. I
  would have said: if it fires, then because the mouse moves, not because of the
  picture. That the ACA responds as well seems strange to me; I do not
  understand it yet.
- I expected the visual cortex to respond first, because it is the first
  station in the chain. The picture should arrive there and only then move on
  to areas like ACA and MOs. The data showed the opposite: most of the response
  arrived in MOs after 0.09 s, but in VISp only after 0.20 s. At first I thought
  I had made a mistake. Then I learned that information in the brain does not
  only flow forward, from the eye to higher areas, but also backward. I did not
  know that VISp can be influenced by frontal areas like ACA and MOs, or by
  whether the animal moves and how alert it is. In this mouse, many VISp neurons
  followed the movement (85 of 178, about 30 expected by chance), so on average
  the movement part was larger.
- I was sure that my example neuron fires because of the picture. It surprised me
  that it follows the wheel instead: when the mouse turns later, the neuron also
  fires later. As I wrote in the last point, I did not know that the visual cortex
  gets more than the information from the eye. And I had not expected this
  influence to be so strong that a neuron in the visual cortex fires with a
  movement. It is also the main reason why the response seemed to fade over the
  session: we always looked at the same window after the picture and did not
  consider that the mouse might react later or not at all, so we missed the later
  responses.
- It surprised me that even the LIF neuron has a Fano factor above zero,
  although it should be perfectly deterministic. It makes sense, though: the
  windows cut its regular rhythm, so the count can be off by one spike, the
  ±1 count error I already knew from my physics studies. And it surprised me
  how different real neurons are from the LIF; I thought our model would be
  closer. My guess is that it becomes more accurate on average when you
  look at hundreds of thousands of neurons.
- I expected most of the extra variability to be a slow drift. Over so many
  trials, the mouse loses interest, because it has had enough reward, is bored or
  gets tired; that made sense to me. The slow drift is there, but most of the
  variability is fast, and that surprised me. I also did not know how much the
  state of a neuron can change: sometimes it is easy to make it fire and
  sometimes hard, so it fires faster at one moment and slower at another.
- I expected the movements of the face to explain about three quarters of the
  extra variability, but it is only about 8 %. I thought the experiment leaves
  little else that could have an influence: the mouse cannot run around or meet
  other mice. The face has so many muscles that I expected it to
  have the strongest effect back on the visual cortex. I also thought that a
  feeling might show on the face of a mouse, as it does in humans, and act back
  on the visual cortex in this way.
- I was sure that the control, the LIF neuron with noise but the same current in
  every trial, would not get above 1, and it did not. But I thought it would at
  least start at 1. It surprised me that even with noise, it fires more regularly
  than dice. Now I understand why: after every spike, the voltage first has to
  recharge, so the next spike cannot follow right away. I had not taken this into
  account in my prediction.
- I knew that model 3 would overshoot, but not by that much. What surprised me
  most in this test is that even model 4 does not match my data completely: it
  agrees at 0.1 s and 0.5 s, but for the windows in between, its Fano factor is a
  little too high. So the whole thing is even more complex than the four models I
  used here. It shows me how far reality is from the first few chapters of a
  textbook, which simplify a lot to introduce the ideas.
- I expected engagement to show up much more clearly in the data. I still have
  to learn to move from textbook thinking, where everything is clear and
  unambiguous, to research thinking, where nothing is clear and you can only
  rarely conclude something from something. It reminded me of my research for my
  bachelor thesis, where my formulations were always too certain: "X is caused
  by Y."

## Limits and next steps
- The timing and movement results rest mainly on one session of one mouse (214
  trials, 734 neurons). Only the Fano factor and the movement effect in VISp are
  checked in other sessions.
- The LIF neuron without noise is a deliberately extreme reference, not a
  realistic model of a cortical neuron. The noisy versions are still simple: one
  model neuron at 7 Hz is compared with the median of 304 very different neurons,
  and its current is fitted to the mean rate and to one or two of the windows.
- The interpretations (engagement, movement planning in MOs, movement in VISp)
  are correlations, not tested causes. The checks of the gray bump rest on few
  trials (12 vs. 34).
- The Fano factor depends on choices: the window length and the 2-Hz cut.
- Area averages mix responding and silent neurons.
- Next:
  - What makes the rate change so quickly? The many movement patterns of the full
    face video, as in Stringer et al. (2019), may explain more than one number.
  - Does model 4 fit better with two memory times, a fast and a slow one, and does
    it fit single neurons as well as the median?
  - Movement or engagement in VISp: look at wheel movements outside the task, for
    example before the picture. If VISp also rises there, the movement alone is
    enough.
  - Repeat the timing analysis on the other 12 sessions.

## How this was built
I built this project with Claude Code (Anthropic's AI coding assistant) as pair
programmer; the [top-level README](../README.md) describes how we work together.
Claude drafted most of the code; the questions, predictions and interpretation are
mine. I worked through the theory first and wrote down predictions before the main
tests. Two of the checks started from what I noticed in the data: that the
response fades while the mouse turns the wheel less often, and that the bump
without a picture could be an expectation.

## References
- Gerstner, W., Kistler, W. M., Naud, R., & Paninski, L. (2014). *Neuronal
  Dynamics: From Single Neurons to Networks and Models of Cognition.* Cambridge
  University Press. https://neuronaldynamics.epfl.ch
- Steinmetz, N. A., Zatka-Haas, P., Carandini, M., & Harris, K. D. (2019).
  Distributed coding of choice, action and engagement across the mouse brain.
  *Nature* 576, 266–273.
- Musall, S., Kaufman, M. T., Juavinett, A. L., Gluf, S., & Churchland, A. K.
  (2019). Single-trial neural dynamics are dominated by richly varied
  movements. *Nature Neuroscience* 22, 1677–1686.
- Stringer, C., Pachitariu, M., Steinmetz, N., Reddy, C. B., Carandini, M., &
  Harris, K. D. (2019). Spontaneous behaviors drive multidimensional, brainwide
  activity. *Science* 364, eaav7893.
- Neuromatch Academy, Computational Neuroscience course: preprocessed version
  of the Steinmetz data. https://compneuro.neuromatch.io
