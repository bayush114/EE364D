# Hierarchical Federated Learning Framework

**UT Austin senior design · Distributed machine learning · Research prototype**

A testbed for exploring how network topology and communication scheduling affect federated learning. The implementation combines configurable Flower clients, a custom aggregation strategy, a scheduling simulation, and an experiment dashboard.

## System overview

```mermaid
flowchart LR
  UI["React dashboard"] --> API["Flask API"]
  API --> Server["Flower coordinator"]
  Scheduler["Chunk scheduler"] --> Server
  Server <--> C1["Training client"]
  Server <--> C2["Training client"]
  Server <--> C3["Training clients …"]
  Server --> Metrics["Metrics and logs"]
  Metrics --> API
```

## Engineering highlights

- **Distributed training:** Flower clients train PyTorch models (including CNNs and ResNets) on partitioned data.
- **Aggregation:** a custom Flower strategy controls client selection, fit configuration, and metric aggregation.
- **Communication scheduling:** a scheduler assigns segments/chunks; client utilities flatten, split, and restore weights.
- **Experiment visibility:** the React/Cytoscape dashboard visualizes network topology; the Flask API exposes experiment controls, metrics, logs, and schedules.
- **Testbed:** client Dockerfile and original networking/setup scripts are included for the multi-node experiment environment.

## Repository map

| Path | Responsibility |
| --- | --- |
| [client/](client/) | Training, dataset partitioning, model definitions, weight chunking |
| [server/](server/) | Coordinator, strategy, scheduler, metrics API |
| [ui/](ui/) | React dashboard and topology visualization |
| [usage.txt](usage.txt) | Original testbed setup notes |
| [requirements.txt](requirements.txt) | Historical Python dependencies |

## Reproducing the experiments

This is archived academic research code, not a standalone production service. The original environment used Python 3.10 and configured networked nodes. Start by reviewing `usage.txt`, `server/config.py`, and `server/clients.csv`; substitute your own test-environment settings and review dependencies before running. Do not run the networking scripts on a machine whose network configuration you need to preserve.

The UI has its own package manifest:

```bash
cd ui
npm ci
npm start
```

The original distributed experiment and its metrics have not been independently reproduced in the documentation refresh. The historical source and commit authorship are preserved. This was collaborative academic work; see the commit history for attribution.

**Original repository:** [bayush11/EE364D](https://github.com/bayush11/EE364D).
