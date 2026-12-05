# Virtual Metering-Based PV Hosting Capacity Map (HCM)

**A data-driven hosting capacity mapping platform for intelligent distribution network planning and operation.**

Developed by **GrID LAB, Hongik University, Republic of Korea.**

## Live Demonstration

- [English Version](https://jongha0617.github.io/Hosting-Capacity-Map-Web/)
- [한국어 버전 (Korean Version)](https://jongha0617.github.io/Hosting-Capacity-Map-Web/kr.html)

## Research Background

The increasing penetration of rooftop photovoltaic (PV) systems introduces challenges to distribution networks, including voltage rise, reverse power flow, and transformer overloading.

Accurate assessment of PV hosting capacity (HC) is essential for identifying available connection capacity and maintaining reliable network operation. However, conventional model-based assessment requires detailed electrical network information and repeated power flow calculations, which can limit its scalability and computational efficiency.

This research investigates a virtual metering-based approach to voltage inference and PV hosting capacity assessment, with the objective of supporting efficient and accessible distribution network planning.

## Proposed Framework

The proposed framework integrates data-driven voltage inference, hosting capacity estimation, and GIS-based visualization.

### 1. Virtual Metering-Based Voltage Inference

Data-driven models infer voltage profiles at service transformer locations using available operational and environmental information.

The framework aims to reduce reliance on direct voltage measurements at individual transformer locations.

### 2. PV Hosting Capacity Estimation

Voltage-constrained PV hosting capacity is estimated using inferred voltage profiles and voltage sensitivity information.

The final annual hosting capacity map incorporates both voltage and transformer thermal constraints through a hybrid assessment framework.

### 3. Interactive Model Ensemble

The platform supports seven data-driven estimation models:

| Model Category | Model |
|---|---|
| Linear model | Linear Regression (LR) |
| Tree-based models | GBM, LightGBM |
| Temporal model | LSTM |
| Graph-based model | GAT |
| Spatiotemporal model | LSTM-GAT |
| Physics-informed graph-based model | PINN-GAT |

Users can select individual models or combine multiple models through a performance-based weighted ensemble.

The hosting capacity results are interactively updated according to the selected model combination.

### 4. GIS-Based Hosting Capacity Mapping

The estimated annual hosting capacity is integrated into an interactive geographical information system (GIS), allowing users to explore available PV connection capacity alongside distribution network topology and asset information.

## System Configuration

The demonstration platform is based on a modified IEEE 123-node distribution test feeder.

| Parameter | Configuration |
|---|---|
| Distribution network | Modified IEEE 123-node test feeder |
| Primary buses | 130 |
| Primary distribution lines | 126 |
| Transformer-phase locations | 95 |
| Temporal resolution | 15 minutes |
| HC assessment period | 365 days |
| Displayed HC | Annual minimum hosting capacity |
| Estimation models | 7 |
| Supported model combinations | 127 |
| Visualization | Feeder, street, and satellite maps |
| Supported languages | English and Korean |

## Key Features

- Transformer-phase-level PV hosting capacity visualization
- Interactive model selection and weighted ensemble
- Immediate hosting capacity updates
- Transformer and bus search
- Phase-based asset filtering
- Distribution network topology visualization
- Transformer rating and asset information
- Electrical supply path visualization
- GIS-based spatial hosting capacity screening

## Practical Applications

The proposed HCM provides a research demonstration of how data-driven hosting capacity assessment can support practical distribution network applications, including:

- Preliminary screening of new PV interconnection requests
- Identification of available PV hosting capacity
- Assessment of potential PV installation locations
- Identification of potential network reinforcement needs
- Distribution network planning and asset management
- Support for renewable energy integration strategies

By integrating data-driven assessment with an interactive GIS interface, the platform connects computational research with practical distribution network decision support.

## Research Demonstration and Limitations

The current platform represents a research prototype rather than an operational utility system.

The IEEE test feeder is synthetically positioned within the geographical environment of Pflugerville, Texas, USA. The displayed asset locations do not represent actual utility infrastructure.

The annual demonstration incorporates retrospective model-performance-based ensemble weights and model-based constraint information. Further validation using real utility data and prospective assessment procedures is required before operational deployment.

The displayed hosting capacity values are intended for research and preliminary screening purposes and do not constitute formal PV interconnection approval.

## Research and Development

**GrID LAB**

Department of Electronic and Electrical Engineering

Hongik University, Republic of Korea

Research areas:

- Distribution network analysis
- Virtual metering
- Data-driven power system modeling
- PV hosting capacity assessment
- Intelligent distribution network management
