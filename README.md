# Kubernetes autoscaling experiments: load shedding and HPA scaling signals; HPA vs KEDA, CPU vs request rate

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23263354.svg)](https://doi.org/10.5281/zenodo.23263354)

This repository holds the experiments of an undergraduate (S1) thesis, *Analisis Pengaruh Load Shedding dan Jenis Sinyal
Penskalaan terhadap Responsivitas Horizontal Pod Autoscaler saat Beban Lonjakan pada Layanan Microservices di
Kubernetes*. It contains every request of every run, the code that produced the runs, and the analysis.

**Topik A** is the confirmatory experiment. It asks what decides whether the Kubernetes Horizontal Pod Autoscaler (HPA)
can still react when a load spike exceeds what one pod can serve: load shedding, where the metrics endpoint is served,
or where the request counter sits. The short answer:
- Without load shedding, an HPA on a request rate counted by the application gave no practical benefit over one fixed
  pod. An HPA on CPU did help.
- With load shedding, the rate HPA worked too. Whether CPU or request rate is better could not be concluded.

**K1** is the preliminary study. It compared the HPA with KEDA, and CPU with request-rate scaling. K1 was the experiment
of the thesis proposal. In its pilot, an HPA on request rate never scaled, and that observation led to topik A.

| | Topik A (confirmatory) | K1 (preliminary study) |
|---|---|---|
| Question | Do load shedding and the kind of scaling signal decide whether the HPA can react to a spike beyond the capacity of one pod? | Does it matter which metric (CPU or request rate) and which autoscaler (HPA or KEDA) does the scaling? |
| Platform | Amazon EKS 1.35, ap-south-1, November 2026 | Azure Kubernetes Service, Kubernetes 1.33.7, October 2026 |
| Runs | 101: 9 configurations in 19 randomized blocks, one spike pattern | 180: 2 services × 6 configurations × 3 load patterns × 5 repetitions |
| Data | [`experiment-results-topik-a/`](experiment-results-topik-a/README.md) | [`experiment-results-openloop/`](experiment-results-openloop/) |
| Design and log | [Part 23](thesis_blueprint/23-topik-a-shedding-sinyal-v0.md) (frozen, git tag `topik-a-prereg-v0.7`), [Part 24](thesis_blueprint/24-catatan-gerbang-topik-a.md) | [Part 08](thesis_blueprint/08-open-loop-study.md), [Part 12](thesis_blueprint/12-deviation-and-analysis-plan.md) |
| Release | version 2.0.0 ([DOI](https://doi.org/10.5281/zenodo.24915418)) | versions 1.0.0 and 1.1.0 (cited by the thesis) |

## Topik A: load shedding and HPA scaling signals (Amazon EKS)

The experiment tests one service: `shipping-rate-service`, a FastAPI service on one Uvicorn worker that calls
`carrier-mock-service`.
- **Load.** An open-loop spike to 1.5 times the capacity of one pod.
- **Runs.** 101 runs in 19 randomized blocks.
- **Platform.** Amazon EKS 1.35 in ap-south-1. The system under test, the load generator, the dependency and the
  monitoring each run on their own node group.
- **Pre-registration.** The hypotheses, the analysis and the decision rules were frozen before the campaign
  ([Part 23](thesis_blueprint/23-topik-a-shedding-sinyal-v0.md), git tag `topik-a-prereg-v0.7`).

### Design

| Configuration | Load shedding | What scales | Scaling signal |
|---|---|---|---|
| B1-mati | off | nothing (1 fixed pod) | — |
| CPU-mati | off | HPA | pod CPU from metrics-server (Resource metric) |
| laju-mati | off | HPA | requests received per second, counted by the application, through prometheus-adapter |
| laju-mati-T | off | HPA | as laju-mati, with the metrics endpoint served on a separate thread |
| B1-hidup | on | nothing (1 fixed pod) | — |
| CPU-hidup | on | HPA | pod CPU through Prometheus and prometheus-adapter |
| laju-hidup | on | HPA | as laju-mati |
| dilayani-hidup | on | HPA | requests served per second, counted after the shedding point |
| dilayani-mati | off | HPA | as dilayani-hidup; descriptive, 3 blocks |

*Mati* = off, *hidup* = on, *laju* = rate, *dilayani* = served.

- **Load shedding.** The outermost middleware answers 503 when more than K = 50 requests are in flight. The received
  counter sits before that check; the served counter sits after it.
- **Load.** The k6 spike runs 120 s at 9 req/s, ramps in 10 s to 67.5 req/s (1.5 × the 45 req/s one pod serves within
  the SLO), holds for 410 s, then has a 180 s tail. There is no connection reuse, and the timeout is 5 s.
- **HPA.** Default behaviour, 1 to 100 pods. The targets are 246m CPU, calibrated on the session's node, and 36 req/s per
  pod.
- **Outcome.** The fraction of bad requests: requests that failed or took longer than the 1,000 ms SLO, among the
  requests k6 started in the 420 s from the spike (k6 time 120–540 s).
- **Analysis.**
  - Differences are taken within blocks and estimated with Hodges–Lehmann.
  - Confidence intervals are exact, at each test's Holm step level (95–98.3%).
  - Holm corrects within each family of tests.
  - Tests are exact one-sided Wilcoxon signed-rank tests at α = 0.025.
  - δ = 0.0119 sets the size of a practical difference and the equivalence margin of H1b.
  - H3′ is an equivalence test with the margin m = 0.0290 (one HPA cycle).

```mermaid
flowchart LR
  k6["k6 Job<br/>open-loop spike"] --> svc["shipping-rate-service<br/>load shedding on or off"]
  svc --> dep["carrier-mock-service"]
  svc -- "/metrics<br/>received and served counters" --> prom["Prometheus"]
  cad["kubelet / cAdvisor<br/>pod CPU"] --> prom
  cad --> ms["metrics-server"]
  prom --> adapter["prometheus-adapter"]
  adapter --> hpaP["HPA, Pods metric<br/>laju-*, dilayani-*, CPU-hidup"]
  ms --> hpaR["HPA, Resource metric<br/>CPU-mati"]
  hpaP -- scale --> svc
  hpaR -- scale --> svc
```

### Results

All 101 runs passed the data-quality rules on the first attempt, and the analysis ran exactly as frozen. Numbers are
differences in the fraction of bad requests between two configurations, with their confidence intervals. The sources
are the [confirmatory analysis](thesis_blueprint/24-catatan-gerbang-topik-a.md) (§24.25) and the
[tables](experiment-results-topik-a/kampanye-S1/analysis/tables.md).

- **Without load shedding, an HPA on a request rate counted by the application gave no practical benefit** (H1b, H5).
  - One fixed pod, the rate HPA, and the rate HPA with metrics served on a separate thread all collapsed: the median
    bad fraction was 0.99 for each.
  - The rate HPA differed from the fixed pod by 0.0002 [−0.0002; 0.0006], inside the equivalence margin of ±0.0119.
  - Moving the metrics endpoint off the request path changed nothing measurable: 0.0000 [−0.0003; 0.0003].
- **With load shedding, the same rate HPA worked** (H1a). The bad fraction fell from 0.82 with one fixed pod to 0.11, a
  difference of 0.7103 [0.6924; 0.7282].
- **Without load shedding, the CPU HPA was more reliable than the rate HPA** (H2): 0.16 against 0.99, a difference of
  0.8187 [0.7360; 0.8413].
- **With load shedding, CPU against rate cannot be concluded** (H3′).
  - The difference was 0.0321 [0.0214; 0.0425] in favour of rate, about one HPA cycle.
  - The pre-registered equivalence margin was 0.0290, so the test showed neither equivalence nor a meaningful
    difference.
- **A counter placed after the shedding point could still scale, about one HPA cycle later** (H4a): 0.0298 [0.0107;
  0.0469]. The condition under which it was expected to fail was not met: the saturated rate per pod stayed above the
  trigger (ratio 1.098–1.118).

These results hold for one service, one load pattern, the tested thresholds, and one campaign session on one cluster.

Three steps of the experiment protocol were skipped; Part 24 discloses each with its date:
- the red-team review of the frozen plan;
- the launch checklist as a separate approval;
- the supervisor's approval in principle before the campaign, which was given afterwards.

All dated deviations, with their numbers in the thesis, are in
[`DEVIASI.md`](experiment-results-topik-a/DEVIASI.md).

## Preliminary study K1: HPA vs KEDA, CPU vs request rate (AKS)

K1 asks two questions: does it matter **which metric** an autoscaler scales on (CPU or request rate), and **which
autoscaler** does the scaling (the Kubernetes HPA or KEDA)? K1 was the experiment of the thesis proposal, *Analisis
Pengaruh Jenis Metrik Penskalaan dan Mekanisme Autoscaler (HPA vs KEDA) terhadap Responsivitas dan Efisiensi Resource
Aplikasi Microservices pada Kubernetes*. It is archived as versions 1.0.0 and 1.1.0, and the thesis now reports it as its
preliminary study.

### Results

180 runs under a fixed open-loop arrival schedule: 2 services × 6 configurations × 3 load patterns × 5 repetitions.
Medians over 5 runs; p-values from exact rank-sum tests with Holm correction
([full analysis](experiment-results-openloop/analysis/part12/report.md)).

- **Under spike load, request-rate scaling beats CPU scaling** (H2 vs H3 below). Shipping service: 90 vs 70 seconds over the latency SLO
  and 10.64% vs 5.19% failed requests (p = 0.024 each); auth service: 12.50% vs 7.73% failed requests (p = 0.048).
  Request rate starts scaling sooner: first scale-up after 35.2 vs 65.0 s (auth) and 19.7 vs 64.8 s (shipping).
- **HPA and KEDA are indistinguishable.** With the same request-rate metric and threshold, none of the 12 engine tests is
  significant (smallest p = 0.31).
- **Oscillating load defeats every autoscaler.** They close 4.0–32.0% (auth) and 23.1–61.5% (shipping) of the gap
  between 1 and 5 fixed pods, against 56.4–100% under gradual and spike load. Request-rate autoscalers scale back to one
  pod in every trough and meet each new peak on it.
- **CPU-based scaling repeats worse.** The run-to-run spread of seconds over SLO is larger for CPU-based configurations
  (median range 60 vs 20 s per cell, p = 0.0003). The HPA's CPU reading changed only about once a minute on this
  cluster, and all 23 scale-downs during a load peak came from the tuned CPU HPA under oscillating load.
- **Autoscaling saves reserved capacity, not CPU.** The autoscalers held 41.1–87.0% of the fixed 5-pod baseline's
  replica-seconds but used 64.3–102.8% of its CPU.

![Seconds over SLO for every run](experiment-results-openloop/analysis/part12/figures/a1_o1_per_run.png)

### Experiment design

| Config | What scales | Metric | Notes |
|---|---|---|---|
| B1 | Nothing | — | 1 fixed pod (lower bound) |
| B2 | Nothing | — | 5 fixed pods (upper bound) |
| H1 | HPA | CPU 80% | Kubernetes defaults |
| H2 | HPA | CPU 50% | Fast scale-up and scale-down |
| H3 | HPA via prometheus-adapter | Request rate | Same threshold and behaviour as K1 |
| K1 | KEDA Prometheus scaler | Request rate | Same query, threshold and behaviour as H3 |

H2 vs H3 isolates the metric, H3 vs K1 the engine, and H1 vs H2 the default vs tuned HPA. Every autoscaler runs 1–5 pods.
In this table *K1* is the KEDA configuration. The study takes the same name from *Kampanye 1* (campaign 1).

- **Services:** `auth-service` is CPU-bound (bcrypt); `shipping-rate-service` mostly waits on three calls to
  `carrier-mock-service`.
- **Load:** k6 `ramping-arrival-rate`: auth 2→30 req/s, shipping 10→105 req/s, gradual, spike and oscillating
  12-minute schedules, 5 s timeout, no connection reuse. Each pod sheds load above a fixed number of requests in flight.
- **Outcomes** over k6 time 120–540 s: seconds over the SLO (10 s bins whose p95 exceeds 1.5 s for auth, 1.0 s for
  shipping), failed requests, goodput, time to scale and resource use. The shipping SLO was set on 2026-10-11, after the
  results, by the rule already used for auth (the 5-pod baseline's p95 in the closed-loop campaign under its heaviest
  pattern, rounded up to 100 ms); the pre-registered 1.2 s gives the outputs in
  [`part12-slo-awal/`](experiment-results-openloop/analysis/part12-slo-awal/report.md), where one planned test
  (shipping, gradual, H1 vs H2 on seconds over SLO) is not significant.
- **Platform:** AKS, 3 × Standard_D4as_v5, Kubernetes 1.33.7, Prometheus scraping every 15 s, KEDA as an AKS add-on.

```mermaid
flowchart LR
  k6["k6 Job<br/>open-loop arrivals"] --> svc["Service under test<br/>1–5 pods"]
  svc --> dep["PostgreSQL or carrier-mock"]
  svc -- "/metrics" --> prom["Prometheus"]
  prom --> adapter["prometheus-adapter"] --> h3["H3: HPA on request rate"]
  prom --> keda["K1: KEDA"]
  ms["metrics-server"] --> h12["H1, H2: HPA on CPU"]
  h3 -- scale --> svc
  keda -- scale --> svc
  h12 -- scale --> svc
```

### How the data was protected

- All 180 runs passed the instrument, start-state, observability and calibration checks; every run of a pattern received
  exactly the same arrivals (for example 54,274 requests per shipping spike run).
- All 187 raw per-request files match the checksums recorded inside the k6 pod at capture.
- The analysis plan was committed before the last three repetitions ran; departures from the plan are documented with
  timestamps in [Part 12](thesis_blueprint/12-deviation-and-analysis-plan.md). Three later changes are dated in the
  script headers and commit messages: the O1 bin fix (2026-10-10), the shipping SLO (2026-10-11) and the exploratory
  analyses X1–X5 (2026-10-11), which the report labels as not planned.
- The dataset is tagged [`openloop-dataset-v1`](../../releases/tag/openloop-dataset-v1).

An earlier closed-loop campaign (180 runs, August 2026, in `experiment-results/`) is kept as methodology background: its
load generator slowed down with the server and hid overload, which is why K1 switched to open-loop load.

## Reproduce

### Topik A

The analysis needs no cluster, only Python 3 (tested with 3.12) with numpy, scipy and matplotlib:

```bash
pip install numpy scipy matplotlib
python scripts/k2/k2_analysis.py report experiment-results-topik-a/kampanye-S1
python scripts/thesis_topik_a_outputs.py --out <dir>
python scripts/thesis_topik_a_figures.py --out <dir>
```

1. **The frozen confirmatory analysis** rewrites `kampanye-S1/analysis/`. In a clean checkout it reproduces `tables.md`
   byte for byte. In `results.json` and `cache/`, only the `_stamp` lines differ; they hold the modification time of the
   raw files.
2. **The numbers of the thesis results chapter** take about three minutes, because the script reads the raw k6 files
   once.
3. **The five figures of that chapter** come from the third command.

The last two commands give the same output that the thesis uses.

The experiment itself needs an EKS cluster. The tooling is in `scripts/k2/aws/` and `infrastructure/k2/`, and the run
log is in [Part 24](thesis_blueprint/24-catatan-gerbang-topik-a.md).

### K1

The analysis needs no cluster. With Python 3 (tested with 3.12), numpy and matplotlib:

```bash
pip install numpy matplotlib
python scripts/analyze_openloop_campaign.py
python scripts/analyze_openloop_campaign.py --original-slo --no-figures
python scripts/thesis_bab4_outputs.py
```

1. **The first command** reads every run's per-request k6 data. It writes `report.md`, `runs.csv`, `results.json` and
   the figures to `experiment-results-openloop/analysis/part12/`.
2. **The second** does the same with the pre-registered SLOs, into `part12-slo-awal/`.
3. **The third** writes the K1 results chapter to `experiment-results-openloop/analysis/thesis/` and runs no new
   statistical test. That chapter was BAB 4 while K1 was the main study of the thesis.

The output is deterministic: in a clean checkout the three commands reproduce every committed file byte for byte.

The experiment needs a Kubernetes cluster with KEDA, prometheus-adapter and Prometheus. The manifests are in
`infrastructure/kubernetes/`; the runner is `scripts/run-pilot-openloop.sh`, and the commands are in
[Part 08 §8.15](thesis_blueprint/08-open-loop-study.md). One run takes about 20 minutes.

## Repository layout

| Path | Study | Contents |
|---|---|---|
| `backend/` | both | FastAPI services of the e-commerce application under test (auth, shipping-rate, carrier-mock, product, cart, order, payment) and the API gateway. Topik A tests `shipping-rate-service` with `carrier-mock-service` |
| `frontend/` | — | Next.js storefront, not used by the experiments |
| `experiment-results-topik-a/` | topik A | **Thesis dataset:** campaign session S1 (101 runs; account identifiers masked, see its README), session checks, the confirmatory analysis, and the deviation list |
| `scripts/k2/`, `infrastructure/k2/` | topik A | Runner, checks, data-quality rules, frozen analysis, tests, manifests, Helm values, and the EKS and kind tooling. The name comes from Kampanye 2 (K2), whose tooling topik A reused. `scripts/k2/gke/` and the GKE example configs have been unused since the move to EKS on 2026-10-29 |
| `scripts/thesis_topik_a_outputs.py`, `scripts/thesis_topik_a_figures.py` | topik A | Numbers and figures of the thesis results chapter |
| `experiment-results-openloop/` | K1 | **K1 dataset:** 180 runs, calibration ladders, analysis and figures |
| `experiment-results-openloop-smoke/` | K1 | Open-loop smoke test (9 runs) |
| `experiment-results-pilot-openloop/` | K1 | Open-loop pilot (20 runs) |
| `experiment-results/` | K1 | Closed-loop campaign (180 runs, August 2026) |
| `experiment-results-calibration/` | K1 | Closed-loop calibration runs |
| `experiment-results-archive/` | K1 | Superseded closed-loop runs |
| `infrastructure/kubernetes/` | K1 | Deployments, monitoring, k6 jobs, and the six configurations in `experiments/` |
| `infrastructure/kind/` | K1 | Local kind cluster |
| `scripts/` (other files) | K1 | Experiment runners, validators and the analysis |
| `pilot-openloop-report.md` | K1 | Report of the open-loop pilot |
| `infrastructure/terraform/` | — | Early Terraform scaffolds, not used by either study (topik A used eksctl) |
| `monitoring/` | — | Prometheus, Grafana and Loki configuration files |
| `thesis_blueprint.md`, `thesis_blueprint/` | all | Research log: designs, decisions, gate records, findings, provenance and validity ([index](thesis_blueprint.md)) |

## Cite

Topik A (data, analysis and the scripts behind the results chapter of the thesis) is archived as version 2.0.0:

> Wijaya, I. K. (2026). *Kubernetes autoscaling experiments: load shedding and HPA scaling signals; HPA vs KEDA, CPU vs
> request rate* (Version 2.0.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.24915418

For K1 the thesis cites version 1.1.0, the first release that holds the scripts and outputs behind the K1 results:

> Wijaya, I. K. (2026). *Kubernetes autoscaling: HPA vs KEDA, CPU vs request rate* (Version 1.1.0) [Software].
> Zenodo. https://doi.org/10.5281/zenodo.23304398

Version 1.0.0 (the same raw data, analysed before the changes listed under K1) is
https://doi.org/10.5281/zenodo.23263355.

The concept DOI [10.5281/zenodo.23263354](https://doi.org/10.5281/zenodo.23263354) always resolves to the latest
version. GitHub's "Cite this repository" button uses [CITATION.cff](CITATION.cff).

## License

Apache License 2.0 (see [LICENSE](LICENSE)).
