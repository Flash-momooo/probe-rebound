# When Probe Accuracy Rebounds, Which Tokens Predict the Score?

Research materials for the study by Mengwang Liu, Bao Guo and Yunfeng Zhang.

[Download data and code (ZIP)](https://github.com/Flash-momooo/probe-rebound/releases/download/v1.0/02_Data_and_Code.zip) · [Release v1.0](https://github.com/Flash-momooo/probe-rebound/releases/tag/v1.0)

When a probe recovers the old order of two films after an edit, does its score follow the edited token or the preceding context? We give those sources conflicting histories and compare their predictions in both swap directions. The archive includes the measurements from Gemma-2-9B-IT and Qwen3-14B and the analysis of how selecting recovery cases affects the comparison.

## Replaying the results

Download **02_Data_and_Code.zip** from the release assets, not GitHub's automatic source archive. Extract into a fresh directory. With Python 3.11+ and NumPy, run from the extracted directory:

```sh
cd supplement
python chain/link.py replay-chain
python tables.py replay-tables
```

These commands reconstruct case linkage and table fragments from saved measurements. They do not retrain the probes or run the language models. See `supplement/README.md` for the full procedure. Keep the archived inputs unchanged for integrity checks.

| Inside the ZIP | Contents |
| --- | --- |
| `supplement/selection/README.md` | Recovery criteria, paired comparisons and stratification |
| `supplement/independent/README.md` | Independent fitting, archived scores and collection from checkpoints |
| `supplement/refit/README.md` | Cross-order refits and CPU replay |
| `art/README.md`, `handdrawn/` | Figure sources and third-party licenses |
| `SHA256SUMS.txt` | Individual file checksums |

The archive does not include language model checkpoints. Fresh inference requires separate model access under the respective providers' terms. The protocol locks are local records, not an external registration.

## Integrity

SHA-256 of `02_Data_and_Code.zip`:

```text
f23df6f5ce32dc51ee4b8da7fbe5e2122134addd535b3eb82a655c2635dc63ff
```
