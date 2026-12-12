# 02 · How real neurons fire

*Version 2 (December 2026), revised from version 1 (November 2026): error
bands over trials, a response window that includes the VISp peak, the timing of
each area and its link to the movement, a test of whether the extra variability
of real neurons is a slow drift, a figure of the drift over the session, checks
with face and wheel movements, and a comparison with the original study.*

## Question
How differently do real neurons fire from the textbook ideal of the LIF model:
how often, and how regularly?

## Key result
![LIF neuron vs. real neuron in the 0.5 s before the picture, and Fano factors of 304 neurons](figures/fano_clockwork_or_dice.png)

Driven by a constant current, the leaky integrate-and-fire (LIF) neuron of
[project 01](../01-neuron-models/) fires like clockwork: at 2.1 nA (33 Hz) its
spike count in a 0.5-s window changes by at most one spike, and its Fano factor
is 0.015. A neuron in the mouse's primary visual cortex with almost the same rate
(32 Hz) has F = 2.67. Over all 304 neurons that fire at least 2 Hz, the median
is 1.87, and 88 % lie above 1, the value for a Poisson process. Real neurons are
not only far from clockwork; their counts vary even more than random spiking at
a fixed rate would allow, which suggests that the rate itself changes from trial
to trial. These changes are mostly fast, from one trial to the next or within a
trial, not a slow drift over the session.

## Data
Neuropixels recordings from mice doing a visual task (Steinmetz et al., 2019),
in the preprocessed version of Neuromatch Academy. A striped picture appears on
the left and/or right screen, and the mouse turns a wheel to bring the picture
with the higher contrast to the centre; without a picture it should hold the
wheel still. Probes record spikes in many brain areas at once.

I use one session (mouse "Cori"): 734 neurons (716 of them in seven identified
brain areas), 214 trials
(168 with a picture, 46 without), spike counts in 10-ms bins from 0.5 s before
to 2 s after the picture. The notebook
[`real_neurons.ipynb`](real_neurons.ipynb) downloads the data file (88 MB, Open
Science Framework) into `data/`; the data are not part of the repository.
Python 3.14, numpy, matplotlib (versions in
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
2. Downloaded the data and wrote the PSTH line myself
   (`rate = counts.sum(axis=0) / (K * bin_width)`). A units check caught a
   double division that gave 2500 Hz instead of 35 Hz.
3. Picked an example neuron in the primary visual cortex (VISp): the one whose
   rate rises most among the neurons that fire below 5 Hz before the picture.
   Drew its raster plot and PSTH.
4. Compared the mean response of six brain areas in trials with and without a
   picture, with error bands over trials. Checked when each area responds,
   whether the response depends on the mouse turning the wheel, and how many
   VISp neurons follow the picture and how many the movement.
5. Computed the Fano factor of every neuron in the 0.5 s *before* the picture,
   when all trials are the same condition, and compared it with the LIF neuron
   of project 01 at three currents. Checked it per area and for shorter windows.
6. Tested whether the extra variability is a slow drift over the session, and
   whether movements of the face or the wheel explain it.
7. Followed up two things I noticed: the response fades over the session, and
   VISp rises a little even without a picture.

## Results

### One neuron sees the picture
![Raster plot and PSTH of one VISp neuron](figures/visp_neuron_raster_psth.png)

The example neuron fires 2.7 Hz before the picture and 17.5 Hz in the first
response window (0.05–0.25 s); its PSTH peaks at about 35 Hz, 0.2–0.3 s after
the picture. Neurons like this are rare: only 31 of the 178 VISp neurons rise
by more than 2 Hz.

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

MOs and ACA respond clearly to the picture. CA3 does not, and LS hardly: its
small difference comes from a dip of the gray curve. In this window, VISp cannot
be told apart from SUB, because VISp also rises without a picture.

### When each area responds
The visual pathway runs from the eye through the thalamus to VISp, so VISp
should respond first. Measured by the time to reach half of the peak, the order
is the opposite: MOs 0.09 s, ACA 0.12 s, VISp 0.20 s. The first rise comes at
about the same time: 0.06 s in the 29 VISp neurons that respond early, 0.05 s in
MOs (neurons picked on half of the trials and timed on the other half).
Steinmetz et al. (2019) saw activity emerge first in visual cortex when they
averaged over many sessions; in this one session, a lead of VISp is not visible.

| Trials with a picture | VISp, 0.18–0.30 s | ACA, 0.05–0.15 s |
|---|---|---|
| mouse turns the wheel (128) | +3.0 ± 0.3 Hz | +1.3 ± 0.1 Hz |
| mouse holds still (40) | +0.1 ± 0.2 Hz | +0.2 ± 0.1 Hz |

Early on (0.05–0.15 s), the VISp average rises only weakly. Its large peak comes
when the mouse starts to turn the wheel (median reaction time 210 ms), and only
if it does, also within the trials with 100 % contrast (+3.2 vs. +0.1 Hz). So
most of the VISp response in this session goes with the movement, not with
seeing the picture. The split cannot tell the movement itself from engagement:
when the mouse holds still, it may also not have paid attention.

The neuron counts suggest why the movement part dominates the average. Only 32
of the 178 VISp neurons rise early with the picture (2 pass the same rule before
the picture), while 85 respond more strongly when the mouse turns the wheel
(about 30 expected by chance). A likely reason: a VISp neuron sees only a small
part of the visual field, so the picture can drive only a few of them, while
the movement reaches many. This fits Steinmetz et al. (2019), who found that
neurons in nearly all brain regions responded when the mouse started a
movement, and the finding that movements drive activity across the whole
cortex (Stringer et al., 2019; Musall et al., 2019).

MOs peaks at about 0.12 s, before most movements start, so it looks more like
preparing or choosing the movement than executing it. ACA responds early almost
only in the trials in which the mouse will turn the wheel. Steinmetz et al.
found neurons that encode the picture itself only occasionally in frontal areas
such as MOs and ACA, so much of their response here may be about the coming
action rather than the picture; this analysis cannot separate the two.

### Clockwork or dice?
The main figure is shown under "Key result" at the top. Left: the LIF neuron at
2.1 nA and the VISp neuron with the closest rate, in the 0.5 s before the
picture. Right: the Fano factors of all 304 active neurons.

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
lies between 1.44 (LS) and 2.39 (MOs). The Fano factor also grows with the
window length: 1.31 at 0.1 s, 1.60 at 0.25 s, 1.87 at 0.5 s. For a Poisson
process with a fixed rate it would stay at 1. It grows, but more slowly than in
proportion to the window. If the rate changed only from trial to trial and
stayed constant within each window, the extra part F − 1 would grow in
proportion to the window, from 0.31 at 0.1 s to 1.55 at 0.5 s. It reaches only
0.87. So the rate also changes within the window: changes much faster than the
window average out and add only a constant amount to F − 1, and only changes
about as slow as the window or slower make it grow.

These changes are not a slow drift over the session. Within blocks of 20
consecutive trials, where a slow drift hardly changes the rate, the median Fano
factor is still 1.67, and within blocks of 5 trials 1.61 (all 214 trials with
the same variance formula: 1.88). A slow drift explains only about a quarter of
the extra variance; most of it is fast and changes from one trial to the next or
even within a trial. As controls, the same calculation with the trials in random
order gives 1.84–1.87, and simulated Poisson neurons give 0.98–0.99. Averaged
over all active neurons, the rate before the picture stays between 6.7 and
7.3 Hz over the session, but single areas drift in opposite directions (below).
So the fading response and the extra variance are two different things: a slow
drift is there, but it is small compared with the fast changes.

Movements of the face explain little of the fast changes, at least as measured
here. Taking out the face motion energy (how much the video image of the face
changes from frame to frame) lowers the median Fano factor only from 1.88 to
1.81, about 8 % of the extra variance; with the pupil size added, to 1.77
(13 %). The mouse also moves the wheel a little before the picture, in 69 % of
the trials, but the wheel explains even less (1.85); face, pupil and wheel
together bring it to 1.74 (16 %). The count of 43 % of the neurons does go with
the face (5 % expected by chance), so the face matters for many neurons, but
only for a small part of their variance. This uses one number for the whole
face; Stringer et al. (2019) used many movement patterns from the face video.
What changes the rate so quickly stays open.

### Two open observations
**The response fades over the session.**
![Rate of the 31 responding VISp neurons before and after the picture over the session, and how often the mouse turns the wheel](figures/drift_over_session.png)

In thirds of the trials with a picture, the response of the 31 VISp neurons
falls from +8.3 to +4.4 to +1.3 Hz, while the mouse turns the wheel in 96 %,
77 % and 55 % of the trials. Most of this comes from the rate after the picture,
which falls from 16.6 to 10.8 Hz; the rate before it rises a little, from 8.3
to 9.5 Hz. The response falls while the mouse takes part less and less. This
points to engagement rather than the neurons getting used to the picture, but
it is a correlation: slow adaptation over many repetitions would also weaken
the response.

The rate before the picture drifts in whole areas, too. Over the three thirds of
all trials, it rises by 15–24 % in VISp, MOs and ACA (and by 18 % in SUB), falls
by 31 % in CA3 and stays flat in LS. Averaged over all neurons, these drifts
cancel.

**VISp rises a little without a picture** (about +1.8 Hz at 0.2 s, gray curve
above). My hypothesis was that the mouse expects a picture and learns this
expectation during the session. Then the bump should grow over the session. It
does not: +1.3 Hz in the first half of the trials without a picture, +1.0 Hz in
the second half. It is larger in the 12 trials in which the mouse turns the
wheel anyway (+2.1 Hz) than in the 34 in which it holds still (+0.8 Hz). The
mice were trained on the task before the recordings, so an expectation could be
there from the start; this check only rules out learning within the session.

The bump goes with a movement of the face. Without a picture, the face motion
energy rises from about 0.6 to 0.86 at 0.2 s, and trials with a larger rise have
a larger VISp bump (r = +0.50, p < 0.001; +1.6 vs. +0.8 Hz between the halves).
With a picture, the face moves much more and the VISp response at 0.15–0.25 s
follows it closely (r = +0.75). So the bump is probably the same
movement-related activity as the large VISp peak, only smaller. In the 34
trials in which the mouse also holds the wheel still, the link is weaker
(r = +0.41, p = 0.02). Why the mouse moves its face at about 0.2 s without a
picture stays open. Boredom would predict a face movement that grows over the
session and is not tied to a moment in the trial. The opposite is seen: the rise
is tied to about 0.2 s, and it is smaller in the second half of the trials
without a picture (+0.10 vs. +0.21), when the face also moves less overall. This
fits an expectation of the picture that fades as the mouse takes part less
better than boredom; with 23 trials per half, it is only a hint.

### How this fits the original study
Steinmetz et al. (2019) recorded about 30,000 neurons in 42 brain regions of
mice doing this task. They found that neurons in nearly all regions respond
when the mouse starts a movement; that neurons encoding the picture are common
in visual cortex, thalamus and superior colliculus but only occasional in
frontal areas such as MOs and ACA; and that activity before the picture predicts
whether the mouse takes part in a trial. This one session fits the first two
points: most of the VISp response goes with the movement, and the early ACA
response appears almost only when the mouse will turn the wheel. Averaged over
many sessions, they saw activity emerge first in visual cortex; in this one
session, a lead of VISp is not visible. Their engagement result fits two things
here: the response fades as the mouse takes part less, and the rate before the
picture rises in VISp, MOs and ACA, as expected if neocortical activity before
the picture is lower in engaged mice. With one session, this is a hint.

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
  of the visual field, its receptive field. Only the neurons whose receptive
  field contains the picture can respond to it, here 32 of the 178 in VISp.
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
  whether the animal moves and how alert it is. In this mouse, many more VISp
  neurons followed the movement (85 of 178) than the picture (32), so on average
  the movement part was larger.
- It surprised me that even the LIF neuron has a Fano factor above zero,
  although it should be perfectly deterministic. It makes sense, though: the
  windows cut its regular rhythm, so the count can be off by one spike, the
  ±1 count error I already knew from my physics studies. And it surprised me
  how different real neurons are from the LIF; I thought our model would be
  closer. My guess is that it becomes more accurate on average when you
  look at hundreds of thousands of neurons.
- I expected engagement to show up much more clearly in the data. I still have
  to learn to move from textbook thinking, where everything is clear and
  unambiguous, to research thinking, where nothing is clear and you can only
  rarely conclude something from something. It reminded me of my research for my
  bachelor thesis, where my formulations were always too certain: "X is caused
  by Y."

## Limits and next steps
- One session from one mouse (214 trials, 734 neurons), so I cannot say how
  general these numbers are.
- The LIF neuron is a deliberately extreme reference without any noise, not a
  realistic model of a cortical neuron.
- The interpretations (engagement, movement planning in MOs, movement in VISp)
  are correlations, not tested causes. The checks of the gray bump rest on few
  trials (12 vs. 34).
- The Fano factor depends on choices: the window length and the 2-Hz cut.
- Area averages mix responding and silent neurons.
- Next:
  - What makes the rate change so quickly from trial to trial? Face, pupil and
    wheel together explain about 16 %; the many movement patterns of the full
    face video, as in Stringer et al. (2019), may explain more.
  - Movement or engagement in VISp: align the activity to the start of the
    wheel movement instead of the picture.
  - Why does ACA respond to the picture?
  - Engagement or adaptation: compare late trials in which the mouse still
    turns the wheel with late trials in which it does not. Adaptation predicts
    that both are weak; engagement predicts that the engaged ones stay strong.
  - Repeat everything on the other 12 sessions in the same data file.

## How this was built
The code was drafted mostly by Claude Code (see the
[top-level README](../README.md)). My part: the PSTH line, where a units check
caught an error (2500 Hz instead of 35 Hz); which brain areas respond; the
observation that the response fades while the mouse turns the wheel less often;
and the expectation hypothesis for the bump without a picture. Claude coded the
checks for both observations and the timing check for the motor cortex.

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
