<div align="center">

# Waveform or Rhythm?
### A BPE Tokenisation Benchmark for EEG

<p>
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg">
  <img alt="Python" src="https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12-blue">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-2.x-ee4c2c">
  <img alt="MNE-Python" src="https://img.shields.io/badge/MNE--Python-1.x-4e8fc4">
  <a href="https://izvestswsu.elpub.ru/jour/article/view/1767"><img alt="Published article" src="https://img.shields.io/badge/paper-published-green"></a>
  <img alt="Reproducibility" src="https://img.shields.io/badge/reproducibility-full%20code%20%2B%20134%20result%20logs-brightgreen">
</p>

<p><b>Nasybullin A. A., Kornaev A. V.</b> · Innopolis University · 2026</p>

<p>
  <i>Proceedings of the Southwest State University</i> (Известия Юго-Западного государственного университета)<br/>
  2026, vol. 30, no. 3, pp. 189–209 · <a href="https://izvestswsu.elpub.ru/jour/article/view/1767">Published article (in Russian)</a> · <a href="https://doi.org/10.21869/2223-1560-2026-30-3-189-209">DOI 10.21869/2223-1560-2026-30-3-189-209</a>
</p>

</div>

---

## TL;DR

The benchmark compares byte pair encoding (BPE) of amplitude-quantised EEG with standard classifiers on six datasets. BPE reached 85.1% accuracy on Sleep-EDF, close to EEGNet's 85.3%. On SSVEP it reached 8.7%, near the 8.3% chance level, while a frequency-based classifier reached 65.4%. Motor imagery results varied across the two cohorts.

---

## Method at a glance

<div align="center">
  <img src="images/fig1_pipeline.png" alt="EEG BPE pipeline overview" width="88%"><br/>
  <sub><b>Pipeline (Fig. 2 in the article).</b> Each EEG channel is amplitude-quantised before BPE learns a vocabulary of adjacent sample patterns. The classifiers use a token histogram, sliding-window histograms, or a token sequence.</sub>
</div>

---

## The one figure that tells the story

<div align="center">
  <img src="images/fig2_benchmark.png" alt="Amplitude vs frequency benchmark" width="80%"><br/>
  <sub><b>Benchmark (Fig. 3 in the article).</b> Classification accuracy for the BPE variants and baselines listed below. The labels show the difference in percentage points. Mental arithmetic is a mixed paradigm.</sub>
</div>

## Headline results

| Dataset | Coding | BPE variant and accuracy | BPE κ | Baseline and accuracy | Gap |
|---|---|---|---|---|---|
| **Sleep-EDF** | amplitude | BPE_WindowedSeq_CNN **85.1%** | **0.688** | VQ + LogReg 85.9% | **−0.8 pp** |
| **P300** | amplitude | BPE_Windowed_LogReg **72.6%** | 0.258 | EEGNet 88.0% | −15.4 pp |
| Mental Arithmetic | mixed | BPE_Hist_LogReg 60.5% | 0.209 | PSD 68.2% | −7.7 pp |
| BCI-IV-2a | frequency | BPE_WindowedSeq_CNN 30.6% | 0.074 | EEGNet 45.1% | −14.5 pp |
| PhysioNet-MI | frequency | BPE_Windowed_LogReg 42.7% | 0.236 | EEGNet 58.2% | −15.5 pp |
| SSVEP | frequency | BPE_CW_Transf 8.7% | 0.004 | SSVEP-FFT 65.4% | **−56.7 pp** |

The published abstract also compares Sleep-EDF BPE with EEGNet (85.3%) and reports the windowed CNN on mental arithmetic (59.5%, κ = 0.189). The P300 row uses the BPE variant with the highest κ on this imbalanced dataset. [Published results, Table 2, p. 197](https://izvestswsu.elpub.ru/jour/article/view/1767)

Cross-subject validation, 5 random seeds `[42, 123, 456, 789, 2024]`, cohort sizes 9–109 subjects. See `results/logs/exp2_downstream_results.csv` for the raw numbers.

<details>
<summary><b>Method names: paper ↔ logs</b></summary>

The paper names methods by what they do; the logs and the code use the
identifiers. Both refer to the same thing — this table is the bridge in
either direction.

| in the logs and the code | in the paper |
|---|---|
| `BPE_Hist_LogReg` | token histogram + LogReg |
| `BPE_Hist_RF` | token histogram + RF |
| `BPE_Seq_CNN` | token sequence + CNN |
| `BPE_Windowed_LogReg` | windowed histograms + LogReg |
| `BPE_WindowedSeq_CNN` | windowed histograms + CNN |
| `BPE_CW_Transf` | channelwise Transformer |
| `VQ_LogReg` | VQ + LogReg |
| `PSD_LogReg` | PSD + LogReg |
| `Patching_LogReg` | patches + LogReg |
| `SSVEP_FFT_LogReg` | SSVEP FFT |
| `Spatial_BPE_RF` | spatial BPE + RF |

The identifier is what appears in the `classifier` column of
`results/logs/exp2_downstream_results.csv`, so that is the string to grep
for when checking a number against the paper.

</details>

### P300 sampling-rate correction in the published article

The EPFL P300 corpus is served by MOABB as BNCI2014-009, decimated to
**256 Hz**; the dataset registry carried **2048 Hz**, the rate of the
original EPFL recording. The value is passed to every baseline, and two
of them consume it, so two cells in the P300 column were wrong:

| | as submitted | corrected |
|---|---|---|
| `PSD_LogReg` on P300 | 65.6% / κ=0.130 | **64.0% / κ=0.102** |
| `Patching_LogReg` on P300 | 83.3% / κ=0.007 | **86.1% / κ=0.404** |

`PSD_LogReg` received the wrong rate through `welch(fs=...)`: at a
206-sample epoch the delta (1–4 Hz) and theta (4–8 Hz) bands selected zero
bins and came out identically zero, which is where a P300 lives.
`Patching_LogReg` received it through `patch_len = int(100 ms · fs/1000)`
= 204 samples against a 206-sample epoch, collapsing the whole epoch into
a single patch.

Table 2 of the published article (p. 197) and the repository logs both report
the corrected values. EEGNet remains the highest-accuracy P300 baseline at 88.0%.

The loader now checks the served epoch length against the registered rate
and raises rather than silently rescaling the spectrum.

---

## The amplitude/frequency dichotomy, side by side

<div align="center">
  <table>
    <tr>
      <td width="50%"><img src="images/fig5a_sleep.png" alt="Sleep-EDF amplitude paradigm" width="100%"></td>
      <td width="50%"><img src="images/fig5b_mi.png" alt="Motor imagery frequency paradigm" width="100%"></td>
    </tr>
    <tr>
      <td><sub><b>Sleep-EDF.</b> The example shows an N2 epoch with a marked K-complex and compares token frequencies for N2 and wake. Across all sleep stages, the windowed BPE CNN reached 85.1% accuracy and EEGNet reached 85.3%.</sub></td>
      <td><sub><b>Motor imagery, BCI-IV-2a.</b> The example compares left- and right-hand imagery. The windowed BPE CNN reached 30.6% accuracy, compared with 38.0% for PSD and 39.2% for CSP+LDA.</sub></td>
    </tr>
  </table>
</div>

---

## Extra findings

<table>
  <tr>
    <td width="55%" valign="top">
      <img src="images/fig6_zipf.png" alt="Zipf's law in EEG BPE vocabularies" width="100%"><br/>
      <sub><b>Vocabulary frequencies (Fig. 1 in the article).</b> Token rank and frequency on logarithmic axes for three vocabulary sizes on Sleep-EDF. The first 64 ranks form the base amplitude alphabet. The fitted slope at V=1024 was −1.83 (R² = 0.895).</sub>
    </td>
    <td width="45%" valign="top">
      <img src="images/fig10_token_interpretability.png" alt="K-complex morphology recovered by BPE" width="100%"><br/>
      <sub><b>Figure 10.</b> Event-triggered averaging on the most weighted BPE token for N2 sleep. Without any neurophysiological priors, BPE recovers the textbook <b>K-complex morphology</b> (~500 ms biphasic deflection). The tokeniser learns the same waveforms clinicians label.</sub>
    </td>
  </tr>
</table>

Three more things worth noting:

- **Merges carry real information.** Ablation A7 (Sleep-EDF): BPE adds **+18.0 pp** over raw amplitude bins and **+5.9 pp** over random merges — the merge order is not a wash.
- **PhysioNet-MI.** Windowed BPE with logistic regression reached 42.7% accuracy (κ = 0.236), second to EEGNet. Ablation A10 examines how this result changes when the cohort is reduced to nine participants.
- **BPE + PSD is not additive.** A K7 ensemble of BPE_Windowed and PSD on Mental Arithmetic reaches 68.3% — vs. 68.2% for PSD alone. When the frequency signal is strong, the amplitude channel has nothing new to say.

---

## Repository layout

```
.
├── LICENSE                     MIT
├── pyproject.toml              package metadata (eeg-bpe v1.0.0)
├── requirements.txt            pip dependencies
├── CITATION.cff                citation info
├── eeg_bpe/                    experiment code (26 .py files)
│   ├── bpe_engine.py           BPE train/apply (doubly-linked list + max-heap, O(n log n))
│   ├── quantization.py         adaptive / uniform / μ-law quantisers
│   ├── data_loading.py         6 dataset loaders + disk/memory cache
│   ├── classifiers.py          Conv1D, Transformer, ChannelwiseTransformer, WindHistCNN
│   ├── baselines.py            EEGNet, CSP+LDA, PSD, VQ, SSVEP-FFT, Patching, Chronos
│   ├── exp2_downstream.py      main classification experiment
│   ├── ablations.py            A1–A15 ablation runners
│   ├── config.py               constants: seeds, batch sizes, defaults
│   └── run_all.py              master runner
├── scripts/                    result-processing scripts
├── results/logs/               experiment result CSVs + JSONs (134 files)
├── data_download/              dataset download scripts (raw data NOT bundled)
├── images/                     figures reused in this README
└── CONTRIBUTING.md
```

---

## Reproducing the experiments

### Prerequisites

- Python 3.10 / 3.11 / 3.12
- MNE-Python, NumPy, SciPy, pandas, scikit-learn, PyTorch, statsmodels
- One CUDA GPU strongly recommended (all experiments were run on an **RTX 5070 Ti**)

```bash
pip install -e .              # installs the eeg_bpe package
# or:
pip install -r requirements.txt
```

### Download datasets

```bash
python -m data_download.download_bci_iv_2a
python -m data_download.download_physionet_mi
python -m data_download.download_sleep_edf
python -m data_download.download_epfl_p300
python -m data_download.download_mental_arithmetic
python -m data_download.download_ssvep_nakanishi
# or all at once:
python -m data_download.download_all
```

Datasets total ~12 GB; Sleep-EDF and PhysioNet-MI are the biggest.

### Quick smoke test (3 subjects · V=1024 · single seed)

```bash
python -m eeg_bpe.run_all --quick
```

Warm-run < 5 min on RTX 5070 Ti; cold-run ~3 h.

### Full benchmark (all subjects · V=4096 · 5 seeds)

```bash
python -m eeg_bpe.run_all
```

Wall time on RTX 5070 Ti: **4–8 hours**. Random seeds `[42, 123, 456, 789, 2024]`.

### Ablations and extensions

```bash
python -m eeg_bpe.ablations --all            # A1–A15 + K7 ensemble
python -m eeg_bpe.exp6_alt_tokenization      # alternative preprocessors
python -m eeg_bpe.exp8_csp_bpe               # CSP + BPE extension
python -m eeg_bpe.exp9_spatial_bpe           # spatial-BPE via k-means
```

Result CSVs land in `results/logs/ablation_A*.csv` and are consumed by
`scripts/generate_results_tables.py`.

### Aggregate result tables

```bash
python scripts/generate_results_tables.py
python scripts/key_findings.py
```

---

## Datasets used (all public)

| Dataset | Paradigm | Subjects | Reference |
|---|---|---|---|
| BCI-IV-2a | Motor imagery | 9 | Brunner et al. 2008 (Graz TU tech report) |
| PhysioNet-MI | Motor imagery | 109 | [10.1161/01.CIR.101.23.e215](https://doi.org/10.1161/01.CIR.101.23.e215) |
| Sleep-EDF | Sleep staging | 20 of 78 | [10.1109/10.867928](https://doi.org/10.1109/10.867928) |
| BNCI P300 | P300 ERP | 10 | [10.1016/j.jneumeth.2007.03.005](https://doi.org/10.1016/j.jneumeth.2007.03.005) |
| Mental Arithmetic | Mental load | 36 | [10.3390/data4010014](https://doi.org/10.3390/data4010014) |
| SSVEP | Steady-state VEP | 9 | [10.1109/TBME.2017.2694818](https://doi.org/10.1109/TBME.2017.2694818) |

Total: **193 subjects across 6 datasets and 5 paradigm types.**

---

## Cite as

```bibtex
@article{nasybullin2026waveform,
  author  = {Nasybullin, A. A. and Kornaev, A. V.},
  title   = {Waveform or Rhythm? A {BPE} Tokenisation Benchmark for {EEG}},
  journal = {Proceedings of the Southwest State University},
  year    = {2026},
  volume  = {30},
  number  = {3},
  pages   = {189--209},
  doi     = {10.21869/2223-1560-2026-30-3-189-209},
  url     = {https://izvestswsu.elpub.ru/jour/article/view/1767},
  language = {Russian}
}
```

See also [`CITATION.cff`](CITATION.cff).

---

## Contact

- Albert Nasybullin — `a.nasibullin@innopolis.university` — [ORCID 0009-0000-7265-4378](https://orcid.org/0009-0000-7265-4378)
- Alexey Kornaev — `a.kornaev@innopolis.ru` — [ORCID 0000-0001-5121-6045](https://orcid.org/0000-0001-5121-6045)

Innopolis University · Innopolis · Republic of Tatarstan · Russia

## License

MIT — see [LICENSE](LICENSE).
