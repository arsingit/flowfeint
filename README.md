# FlowFeint

Your medical-IoT intrusion detector scores 99% in the lab. FlowFeint shows what it scores against an attacker who is trying to hide.

<p align="center">
  <video src="https://github.com/user-attachments/assets/14b05952-603b-4102-89ac-7aa5a36ffffa" width="560" controls muted></video>
</p>

FlowFeint is an offline auditing tool for machine-learning intrusion detectors used on Internet of Medical Things (IoMT) networks. You give it a trained detector and a table of network-flow records; it attacks the detector the way a real intruder could, under rules that a sender actually obeys, and returns a report plus a hardened version of the model. It never touches a live network and never generates attack traffic.

![FlowFeint app](images/app.png)

A 50-second walkthrough is shown above, and an interactive replay of a recorded audit is in [`demo/index.html`](demo/index.html) (open it in a browser, or serve the repo with GitHub Pages).

![FlowFeint workflow](images/workflow.png)

## What it answers

A detector that catches 99% of attacks in a clean test set can still be easy to slip past once an attacker adjusts traffic they control: padding packets, delaying a flow, changing a source port. Most published evasion results change fields no real sender controls, so they are hard to act on. FlowFeint only allows changes a sender can make, with the dependent flow fields recomputed and every adversarial flow checked for validity, so the numbers mean something.

It reports, for any detector and flow table:

- detection on unmodified traffic (recall, macro-F1, MCC, false-alarm rate),
- evasion rate under a feasibility-constrained attacker and, side by side, an unconstrained one, at three budgets,
- which single field does the damage,
- how a small amount of training-label poisoning affects detection,
- a hardened model retrained on feasible adversarial flows, with its cost in false alarms and speed,
- a score out of 100: the share of detected attack flows that stay detected under the constrained test at the worst of three budgets (an observed result under this protocol, not a guarantee).

![Audit report](images/report.png)

## Who it is for

Security researchers, students, and the security teams at device makers and vendors who build or evaluate these detectors. It is a testing rig, closer to a crash-test than to an antivirus. A hospital running a closed commercial product cannot audit that product without the model file; the vendor's own team can.

## The finding behind it

On FlowIoMT, four lightweight detectors with an MCC of 0.99 or more lose almost all recall on reconnaissance flows when the stress test may change only what a sender controls, and padding the sent bytes does most of it. Retraining on those records restores recall on a random split, most of all for boosted trees, but under a split in file order thresholds chosen on validation data do not transfer to test. On a second dataset, WUSTL-EHMS-2020, the same relative budget gives the constrained test almost nothing while the unconstrained one finds a lot. That budget allows no padding there, because 99.4% of its flows send exactly 496 bytes; given the padding allowed on FlowIoMT, the decision tree and the MLP are evaded almost completely and the two ensembles mostly hold. Whether sender constraints change the verdict depends on the detector, the data and how the budget is scaled, which is the reason to measure it and to state budgets in absolute units.

These are benchmark-level results on feature tables. They are not operational bypass rates: nothing here was replayed on a network.

![Evasion by attacker and budget](images/evasion.png)

## Using it

```
flowfeint audit  --model detector.joblib --data flows.csv
flowfeint train  --data flows.csv
flowfeint demo
```

Input is a CSV with the columns `Dur, Proto, Sport, Dport, SrcPkts, DstPkts, SrcBytes, DstBytes` and a `label` column (1 for attack, 0 for benign). The output is an HTML report, a JSON file with every number, and the hardened model. `demo` runs on a bundled sample in under a minute. A rendered sample report is in [`examples/sample_report.html`](examples/sample_report.html).

## Getting the tool

The source is kept in a private repository. Compiled releases will be posted under [Releases](../../releases). For access to the source for research use, open an issue or contact the author.

## Paper and data

The method and results are described in the paper "A Sender-Constrained Audit of Lightweight IoMT Intrusion Detectors: Verdicts That Depend on Benchmark and Budget" (submitted to IEEE SaTC 2027). Aggregated result files are in [`results/`](results) and the log of every deviation from the registered plan is in [`docs/deviation_log.md`](docs/deviation_log.md). Datasets used: FlowIoMT (https://sites.usnh.edu/wlu/datasets/flowiomt/) and WUSTL-EHMS-2020 (https://research.engineering.wustl.edu/~jain/ehms/index.html). FlowFeint does not redistribute either dataset.

## Scope

FlowFeint works on feature tables, offline. It does not craft or send packets, and it is not itself a detector. It is a way to test one.
