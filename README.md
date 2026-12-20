<div align="center">

# WSN-Based Road Pothole Detection and Priority Monitoring

**A Contiki 3.0 / Cooja wireless sensor network that detects road damage from moving vehicles,
combined with YOLOv8 image detection to rank potholes for repair.**

[![CI](https://github.com/Lexanderous/wsn-pothole-detection-cooja/actions/workflows/ci.yml/badge.svg)](https://github.com/Lexanderous/wsn-pothole-detection-cooja/actions/workflows/ci.yml)
[![Contiki](https://img.shields.io/badge/Contiki-3.0-0b5394)](https://github.com/contiki-os/contiki)
[![Platform](https://img.shields.io/badge/mote-Tmote%20Sky-555555)](#how-the-system-works)
[![Python](https://img.shields.io/badge/python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![YOLOv8](https://img.shields.io/badge/YOLOv8s-mAP%4050%200.93-111F68)](#yolov8-detector)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

![Cooja running the network](results/screenshots/cooja_running_before_failure.png)

## Overview

Vehicles fitted with Tmote Sky motes sample road vibration, detect potholes, and report them through
a redundant roadside network of gateways to a sink. A monitoring server combines those reports with
YOLOv8 detections on dashcam images and produces a ranked list of repair sites.

Everything on the network side runs as real Contiki firmware on emulated Tmote Sky hardware in Cooja,
and every number in this README is computed from the raw simulation logs committed in
[`results/raw/`](results/raw/). CI re-derives the results tables from those logs and builds the
firmware on every push.

| Aspect | Summary |
|---|---|
| **Network** | 1 sink, 6 roadside gateways in redundant pairs, 2-8 mobile vehicles; IPv6 + RPL |
| **Evaluation** | 40 simulation runs (4 fleet sizes x with/without gateway failure x 5 seeds), 600 s each |
| **Delivery** | PDR of 84.9-99.4 %, mean end-to-end delay below 1.4 s |
| **Fault tolerance** | Recovery from a gateway failure in 20 of 20 failure runs, worst case 7.1 s |
| **Vision** | YOLOv8s, mAP@50 = 0.930 on 80 held-out pothole images |
| **Output** | Repair priority ranking that located all 5 simulated potholes |

The full [project report](deliverables/WSN_Pothole_Project_Report.pdf) and presentation are in
[`deliverables/`](deliverables/).

---

## How the system works

![Topology](results/figures/topology_rpl.png)

| Node | IDs | Role |
|---|---|---|
| Sink | 1 | RPL root, radio always on, logs every report for the server |
| Roadside gateways | 2-7 | Static RPL routers in redundant pairs; remove duplicates; batch up to 3 reports or flush after 2 s |
| Vehicles | 8-15 | Sample vibration at 10 Hz, send one report per 5 s window as a one-hop broadcast; RPL compiled out |

**Data path:** vehicle, one-hop broadcast, nearest gateways, multi-hop RPL tree, sink, monitoring
server. Dashcam images reach the server separately over 4G/Wi-Fi, where YOLOv8 runs.

```mermaid
flowchart LR
    V[Vehicles 8-15<br/>vibration + GPS] -- one-hop broadcast --> G[Gateways 2-7<br/>dedupe + batch]
    G -- RPL multi-hop --> S[Sink 1<br/>RPL root]
    S -- serial log --> M[Monitoring server]
    D[Dashcam images] -- 4G / Wi-Fi --> M
    M --> Y[YOLOv8s detector]
    Y --> R[Repair priority ranking]
    M --> R
```

### Design decisions

| Decision | Reason |
|---|---|
| **RPL, not AODV** | The gateway backbone is static and all traffic goes to one sink, which is what RPL's tree is built for. Contiki 3.0's IPv6 stack has RPL but no AODV. |
| **Vehicles are not routers** | RPL handles moving routers badly. Contiki 3.0's leaf mode does not stop a node advertising routes (gateways picked moving vehicles as parents in testing), so RPL is compiled out of the vehicle firmware. |
| **Six paired gateways, all wireless** | A single gateway leaves no alternate route, so one failure would cut off every node behind it. |
| **Images do not cross the WSN** | 802.15.4 frames carry at most 127 bytes, while YOLOv8 needs full images that vibration and GPS reports cannot provide. |

---

## Results

40 Cooja runs: 2, 4, 6 and 8 vehicles, each with and without a gateway failure at 300 s, 5 random
seeds each, 600 simulated seconds per run. Values are means across seeds.

| Vehicles | PDR, no failure | PDR, with failure | Delay, no failure | Hops | Throughput | Slowest re-parent after failure |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 2 | 99.4 % | 98.9 % | 1.36 s | 2.39 | 47 bit/s | 6.6 s |
| 4 | 94.3 % | 92.9 % | 0.80 s | 2.38 | 90 bit/s | 6.9 s |
| 6 | 90.6 % | 90.5 % | 0.79 s | 2.35 | 130 bit/s | 7.1 s |
| 8 | 84.9 % | 83.5 % | 0.77 s | 2.24 | 162 bit/s | 5.4 s |

<p align="center">
  <img src="results/charts/pdr_vs_vehicles.png" width="49%" alt="PDR against vehicle count"/>
  <img src="results/charts/delay_vs_vehicles.png" width="49%" alt="Delay against vehicle count"/>
</p>

**Interpretation**

- **PDR falls as vehicles increase** because vehicle broadcasts compete for the channel and have no
  acknowledgement or retransmission.
- **Delay is highest with 2 vehicles**, consistent with gateways more often waiting for the 2 s batch
  timer when traffic is light.
- **A gateway failure costs at most 1.4 PDR points**, which is within the seed-to-seed variation at
  4-8 vehicles, so it is not a statistically clear loss.
- **All 20 failure runs recovered**: the children of the removed gateway chose a new parent.

<p align="center">
  <img src="results/charts/pdr_timeline.png" width="49%" alt="PDR over time around the gateway failure"/>
  <img src="results/charts/power_by_role.png" width="49%" alt="Power draw by node role"/>
</p>

**Power and estimated lifetime** (2 x AA, 2500 mAh): vehicles 2.06-2.33 mW (134-152 days);
gateways 1.97-3.03 mW (103-159 days); the sink about 60 mW, assumed mains powered.

### YOLOv8 detector

YOLOv8s trained for 120 epochs on 582 training and 157 validation images, evaluated on 80 held-out
test images.

| Precision | Recall | mAP@50 | mAP@50-95 |
|:---:|:---:|:---:|:---:|
| 0.929 | 0.897 | 0.930 | 0.790 |

### Repair priority ranking

The server clusters reports from an 8-vehicle run by road position and scores each site:
vibration 30 %, image-estimated size 25 %, detection confidence 10 %, traffic 20 %,
road importance 15 %. All five simulated potholes were located.

| Rank | Position | Segment | WSN severity | YOLO size | Score |
|:---:|:---:|---|:---:|:---:|:---:|
| 1 | 47.9 m | Market road | High | Small | 75.7 |
| 2 | 102.9 m | Residential | High | Large | 74.5 |
| 3 | 77.0 m | Market road | Low | Medium | 65.9 |
| 4 | 125.0 m | Residential | Medium | Large | 65.9 |
| 5 | 21.0 m | School zone | Medium | Small | 64.6 |

### Limitations

- **Vibration and GPS are synthetic.** Cooja has no road or GPS model; the sampling, detection,
  networking and routing code does run on emulated Sky motes.
- **The ranking uses assumed inputs:** the image-to-site pairing and the traffic and road-importance
  values are illustrative.
- **AODV was not simulated.** The comparison is qualitative, so no measured advantage is claimed.
- **Battery lifetime is calculated** from duty cycle and Tmote Sky current figures, not measured.
- **UDGM is an idealised radio model** (50 m range, 90 % receive success).

---

## Getting started

### Requirements

| Component | Needed for |
|---|---|
| Windows with WSL, or Ubuntu 20.04 | Contiki 3.0 toolchain and Cooja |
| Python 3.9+ with [`requirements.txt`](requirements.txt) | Metrics, charts and report |
| Python with [`requirements-ml.txt`](requirements-ml.txt) and a CUDA GPU (or CPU, slower) | YOLOv8 training and ranking |

### First-time setup (Windows)

```powershell
wsl --install -d Ubuntu-20.04
```

Clone this repository, then from a Windows terminal in the repository folder:

```powershell
wsl -d Ubuntu-20.04 -u root -- bash setup_wsl.sh
wsl -d Ubuntu-20.04 -u wsn -- bash sync.sh
```

`setup_wsl.sh` installs Contiki 3.0, Cooja and the browser demo tools. `sync.sh` copies the firmware
into the Contiki tree (Contiki cannot build from paths containing spaces) and compiles it.

### Running the demo

Double-click `run_demo.bat` (gateway failure at 5:00), or run `run_demo.bat baseline` (no failure).

Keep the console window open. After about 25 seconds Cooja opens in a browser tab at
`http://localhost:6080/vnc.html` (a VNC session is used because WSLg may not draw Cooja's window).
Click **Start** in **Simulation control**; the speed limit in the same panel runs it faster.
The simulation pauses itself at 6:30.

| Sim time | What happens | Where to look |
|---|---|---|
| 0:00-1:00 | Gateways join the RPL tree | Mote output: `PARENT,4,2` |
| From 1:00 | Vehicles report | `TX`, `FWD`, `RX` lines; arrows in Network |
| 5:00 | One first-tier gateway is removed | Network; PowerTracker shows 14 motes |
| Seconds later | Its children switch parent | `PARENT` lines (type `PARENT` in Filter) |
| 6:30 | Simulation pauses | Simulation control |

For a manual failure, open the baseline demo, right-click a gateway (2-7) and choose **Remove**.

### Log format

Every log line is `time_us <TAB> node <TAB> message`, where the message is one of:

| Message | Fields |
|---|---|
| `TX` | vehicle, seq, peak mg, severity, x metres |
| `FWD` | gateway, records sent |
| `RX` | via node, hops, vehicle, seq, peak mg, severity, lat e6, lon e6 |
| `PARENT` | gateway, parent (0 = none) |
| `ENERGY` | node, CPU, LPM, TX, RX ticks |

---

## Reproducing the results

**Simulation** (inside Ubuntu 20.04, from the repository folder):

```bash
bash sync.sh
bash simulation/run_all.sh        # 40 headless runs, logs written to results/raw/
```

**Network analysis** (any OS):

```bash
pip install -r requirements.txt
python analysis/analyze.py        # results/summary.csv, per_run_metrics.csv and charts
python analysis/make_figures.py   # topology and RPL diagrams
python analysis/make_report.py    # deliverables/WSN_Pothole_Project_Report.pdf
```

**Machine learning:**

```bash
pip install -r requirements-ml.txt
python ml/train_yolo.py           # downloads the dataset, trains, evaluates on the test split
python ml/priority.py             # clusters WSN reports, runs YOLOv8, writes the ranking
```

The dataset and training runs are stored in `ml/work/` (git-ignored). Set `WSN_ML_WORK` to use
another folder and `WSN_ML_DEVICE=cpu` to run without a GPU. `analysis/update_ppt.py` regenerates the
slide deck through PowerPoint (Windows, `pywin32`) and needs the original deck in `WSN_DECK_DIR`.

## Repository layout

```
firmware/          sink.c, gateway.c, vehicle/vehicle.c and shared headers (Contiki 3.0, Tmote Sky)
simulation/        demo .csc scenarios, scenario generator, headless batch runner
analysis/          metrics, charts, diagrams, report and deck builders
ml/                YOLOv8 training, evaluation, priority ranking, trained weights and outputs
results/           raw Cooja logs, metrics tables, charts, figures, screenshots
deliverables/      project report (PDF) and presentation
run_demo.bat       starts the browser-based Cooja demo
demo_vnc.sh        runs Cooja on a virtual display served over noVNC
setup_wsl.sh       installs Contiki 3.0, Cooja and the demo tools
sync.sh            copies firmware into Contiki and builds it
```

## Authors

| Name | Role |
|---|---|
| **Harsh Gupta** | Co-author |
| **Debabrata Bhattacharya** ([@Lexanderous](https://github.com/Lexanderous)) | Co-author |

Course project for *Wireless Sensor Networks*, Department of Computing Technologies,
SRM Institute of Science and Technology, Chennai. Also published by Harsh Gupta at
[harshfiu/wsn-pothole-detection-cooja](https://github.com/harshfiu/wsn-pothole-detection-cooja).

If you use this work, please cite it using [`CITATION.cff`](CITATION.cff)
(GitHub's "Cite this repository" button).

## Acknowledgements

- Pothole images: [manot/pothole-segmentation](https://huggingface.co/datasets/manot/pothole-segmentation)
  (Roboflow export, CC BY 4.0). The dataset is not stored here; `ml/train_yolo.py` downloads it.
- [Contiki OS](https://github.com/contiki-os/contiki) and the Cooja network simulator.
- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics).

## License

Released under the [MIT License](LICENSE). The trained weights are derived from a CC BY 4.0 dataset;
see the dataset link above for its attribution terms.
