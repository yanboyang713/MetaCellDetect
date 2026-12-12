# MetaCellDetect

## Metamorphic Testing-Based Anomaly Detection for Cellular Sidelink Networks

Boyang Yan (rhe9cf), Valli Arunachalam (vzf5uk), and Mason Baldwin (fsw5nx)  
Wireless Sensing for the Internet of Things, University of Virginia

## Overview

This repository contains the project implementation and experiments for MetaCellDetect, an interpretable anomaly detection framework for cellular sidelink networks.

MetaCellDetect is a research project on interpretable anomaly analysis for cellular sidelink networks using distance-aware metamorphic relations. The checked-in prototype uses [ns-3.37](https://www.nsnam.org/) to simulate a static Wi-Fi ad hoc topology, collect packet and queue events, store records in PostgreSQL, and visualize selected event counts in a notebook. The current code does not implement the cellular sidelink stack or evaluate the proposed metamorphic relations.

The project materials describe a linear topology with one ground station and three unmanned aerial vehicles (UAVs), candidate relations for eight PHY/MAC metrics plus a burstiness indicator, and exploratory event-count heat maps. The raw records behind the report figures are not included, so they do not establish comparative detector performance. Integrating [OpenAirInterface (OAI)](https://openairinterface.org/) sidelink and its RFSimulator is planned future work; it has not yet been implemented. RFSimulator is of interest as a route toward repeatable software-side validation before over-the-air experiments.

This work was completed for the University of Virginia course *Wireless Sensing for the Internet of Things*.

## Group Repository and Contributions

- [GitHub repository](https://github.com/yanboyang713/MetaCellDetect.git)
- [Contributor activity](https://github.com/yanboyang713/MetaCellDetect/graphs/contributors)

## Project Materials

- [Final report (PDF)](final_report/final-report.pdf)
- [Final report source (LaTeX)](final_report/final-report.tex)
- [Project slides (PDF)](slides/MetaCellDetect.pdf)
- [Project slides (PowerPoint)](slides/MetaCellDetect.pptx)

## Repository Layout

- `setup-ns3.sh`: downloads and builds ns-3.37, then links this repository's `src/` and `scratch/` directories into the ns-3 tree
- `scratch/anomalyPrediction/anomalyPrediction.cc`: main experiment program
- `scratch/aodvExample.cc`: additional ns-3 example code
- `src/database/`: database support module
- `src/sha256/`: SHA-256 utility module
- `src/nodeInfo/`: node metadata helper module
- `src/timestamp/`: timestamp helper module
- `python/python.ipynb`: notebook workspace for data analysis.

## Prerequisites

The current dependency list appears to target an Arch Linux environment:

```bash
paru -S cmake python dpdk qt5-base openmpi sqlite libxml2 boost boost-libs glib2 libpcap gsl gtk3 goocanvas python-gobject python-cairo python-pygraphviz ipython clang llvm castxml python-pygccxml python-cxxfilt python-setuptools python-pip python-wheel git mercurial doxygen graphviz imagemagick python-sphinx texlive-bin wget
```

You will also need standard build tools and internet access for downloading ns-3 and fetching `libpqxx` during the build.

## Setup

Run the setup script from the repository root:

```bash
chmod +x setup-ns3.sh
./setup-ns3.sh
```

The script will:

1. Download `ns-allinone-3.37` if it is not already present
2. Extract the archive
3. Build ns-3
4. Symlink this repository's `scratch/` files into the ns-3 `scratch/` directory
5. Symlink this repository's `src/` modules into the ns-3 `src/` directory

## Running Experiments

After setup completes, move into the generated ns-3 directory and run the experiment from there.

Example:

```bash
cd ns-allinone-3.37/ns-3.37
./ns3 run "anomalyPrediction --pcap=false --printRoutes=true --numOfUAVs=3 --time=3 --step=1 --EnableMonitor=true --hostname=test --dataRate=1Mbps"
```

## Notes

- `setup-ns3.sh` is the project setup script for ns-3
- The database module uses `libpqxx` for PostgreSQL connectivity
- This repository supports the MetaCellDetect course project and related research experiments.
