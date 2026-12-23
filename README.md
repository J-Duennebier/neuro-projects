# Neuro projects

Small computational neuroscience projects that work towards one question: how
do networks of real neurons learn and remember? They start with a single model
neuron (01), move to real neurons in a mouse (02) and to brain rhythms in the
EEG of meditating people (03). Next comes a network that stores memories (04).
Each project has its own folder with a notebook, figures and a README.

**Work in progress.** Project 02 is complete in its second version. Next, I am
revising projects 01 and 03 in the same way and preparing project 04.

| | Project | Result | Status |
|---|---|---|---|
| <img src="01-neuron-models/figures/fI_lif_vs_hh.png" width="220" alt="f-I curves of the LIF and HH neuron"> | **01 · [From RC circuit to spike](01-neuron-models/)**<br>How does a neuron turn an input current into spikes? LIF and Hodgkin-Huxley models, f-I curves | The LIF neuron starts firing at 0 Hz once the current passes its rheobase; the Hodgkin-Huxley neuron stays silent up to 6.0 µA/cm² and then jumps straight to 56 Hz. | version 1 (Nov 2026), revision planned |
| <img src="02-mouse-neuropixels/figures/fano_clockwork_or_dice.png" width="220" alt="LIF neuron vs. real neuron, and Fano factors"> | **02 · [How real neurons fire](02-mouse-neuropixels/)**<br>How differently do real neurons fire from the LIF ideal? And what is the LIF missing? Neuropixels recordings from mice, PSTH, Fano factor, LIF with noise | In all 13 sessions, real neurons vary more than random spiking at a fixed rate (median Fano factor 1.87 in the main session; LIF 0.015). Noise alone does not bring the LIF neuron there; an input current that changes does. Most of the visual-cortex response comes when the mouse turns a wheel, not with the picture alone. | complete, version 2 (Dec 2026) |
| <img src="03-meditation-eeg/figures/regions_per_person.png" width="220" alt="Meditation minus mind wandering, one dot per person"> | **03 · [Meditation and mind wandering in the EEG](03-meditation-eeg/)**<br>Can an EEG tell whether a meditator is absorbed in meditation or whether their mind has wandered off? Reanalysis of a published dataset, power spectra, cluster test, classifier | In experts, the published pattern (more theta and alpha before meditation reports) comes back in direction and rough size, but not in strength (theta p = 0.04; published p < 0.02). | version 1 (Nov 2026), revision planned |
| | **04 · A network that stores memories**<br>How can a network recall a memory from a fragment? Hopfield network with Hebbian learning | – | in preparation |

## Running the notebooks
```bash
python -m venv .venv
.venv\Scripts\activate        # Windows; on macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```
Then open a project's notebook in Jupyter or VS Code and run all cells. Figures
are written to the project's `figures/` folder.

## How this was built
I built all three projects with Claude Code (Anthropic's AI coding assistant)
as pair programmer. Claude drafted most of the code. I chose the topics and the
questions, checked the results against theory, the textbook or the original
paper, and decided how to read them; the "What I learned" sections are in my own
words. Each project ended with a mock interview on its figures and methods. Each
project README says in a few sentences what was mine.
