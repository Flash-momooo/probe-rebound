# When Probe Accuracy Rebounds: How Case Selection Can Reverse Source Rankings

Research materials for the study by **Mengwang Liu, Bao Guo and Yunfeng Zhang**.

**[Download data and code (ZIP, 258.2 MB)](https://github.com/Flash-momooo/probe-rebound/releases/download/v1.1/02_Data_and_Code.zip)** · [Release v1.1](https://github.com/Flash-momooo/probe-rebound/releases/tag/v1.1) · [Earlier materials (v1.0)](https://github.com/Flash-momooo/probe-rebound/releases/tag/v1.0)

Use the release asset `02_Data_and_Code.zip`, not GitHub's automatic source archive. This release corresponds to manuscript revision V11. It contains generated records, saved measurements, analysis code and figure sources, without model checkpoints.

## What changes when a probe selects cases?

A probe can read an old film record incorrectly just after an edit, while a probe one block later gets it right. We call that transition a **recovery**. To test which source better predicts the later score, we exchange prefixes between runs that disagree about the old record. We score each swap once and change only which cases count as recoveries.

![Gemma-2-9B-IT, mapping A. With the same scored swaps, shared selection favors the edited last token and split selection favors the prefix.](figures/figure-1.png)

**Gemma-2-9B-IT, mapping A.** The dots mark the fraction of selected cases in which the latest record supports the candidate. The ticks are the predicted fractions at which the two source predictions would tie. The two selections fall on opposite sides of their respective thresholds.

## Fixed scores, different selections

In **576 new film groups**, each row below covers 9,216 recipients. Shared probes train on the eraser's development groups; split probes train on disjoint groups. Both selectors use the same scored swaps. Positive `G` favors the prefix, negative `G` the edited last state. A and B identify the output code for support.

| Model | Code | All G | Shared n | Shared G | Split n | Split G |
| --- | :---: | ---: | ---: | ---: | ---: | ---: |
| Gemma-2-9B-IT | A | -0.063 | 4,026 | **-0.073** | 2,666 | **+0.153** |
| Gemma-2-9B-IT | B | -0.087 | 4,111 | **-0.145** | 2,767 | **+0.066** |
| Qwen3-14B | A | +0.197 | 4,197 | +0.191 | 2,537 | +0.259 |
| Qwen3-14B | B | +0.154 | 3,709 | +0.155 | 2,388 | +0.229 |

The ranking switched in Gemma under both mappings. Qwen favored the prefix under both selectors. These are relative prediction errors for a probe score, not shares of information or changes in answer accuracy. See `source/data/newrank.tex` for the simultaneous intervals on the selected estimates and the paired differences. Groups, not individual recipients, are the resampling units.

- **Forecasts.** From 72 earlier groups we forecast the support share at which the two errors would tie. The four Gemma tie points were within 1.1 percentage points of the forecasts. We did not predict how many cases each selector would retain.
- **Transfer.** On 192 other groups, changing only the dates preserved all eight rankings. With new wording alone, the original curves predicted just one of four Gemma rankings even given the measured support shares (post hoc).
- **Fixed vs. reselected cases.** In Qwen B with split selection, rewording reduced the prefix lead from 0.201 to 0.044 on the original cases. Reselecting recoveries yielded 0.458. The direction of the change reversed; the prefix remained ahead in both sets.

## Reproduce the results

Extract the release ZIP into a fresh directory and run the following from its root. The numerical replay was checked with Python 3.12 and NumPy 1.26.4. It runs offline on CPU using saved measurements. Keep assertions enabled.

```sh
cd confirmation/ACL_Probe_Confirmation_20261226
python -B reproduce.py
cd ../..
python -B scripts/tables.py --exp confirmation/ACL_Probe_Confirmation_20261226 --out rebuilt
```

The first command verifies the frozen inputs and replays both models' analysis, including the post hoc wording checks. The second rebuilds 12 LaTeX fragments and the Figure 1 inputs. Compare `rebuilt/source/data/` with `source/data/new*.tex` and `rebuilt/handdrawn/evidence.json` with `handdrawn/evidence.json`.

| Location inside the release | What to look for |
| --- | --- |
| `README.md` | Full replay instructions and table index |
| `confirmation/ACL_Probe_Confirmation_20261226/` | Protocol, local hash lock, frozen forecasts, saved scores and analysis |
| `source/data/` | Table inputs and the fixed-membership example in Section 6.3 |
| `supplement/README.md` | Earlier experiments, including independent fitting and record-order tests |
| `handdrawn/` and `art/` | Editable graphics, plotting code and third-party notices |
| `SHA256SUMS.txt` | File checksums for the extracted archive |

The lock is a local record, not external preregistration. Fresh inference requires separate access to each model under its provider's terms.

## Verify the download

SHA-256 of `02_Data_and_Code.zip` (258,221,348 bytes):

```text
4952c6bab0aa625c9c0511db2ab2ac94f9f8e6f8623c8773fbb0a0ffd4e88126
```

The [v1.0 download](https://github.com/Flash-momooo/probe-rebound/releases/download/v1.0/02_Data_and_Code.zip) remains available to reproduce the earlier version.
