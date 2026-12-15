---
title: "GameServerKings' Global Game-Hosting Network on Bare-Metal Kubernetes"
sidebar_label: "GameServerKings"
architecture:
  organization: GameServerKings
  summary: Global game-hosting network running VictoriaMetrics on bare-metal Kubernetes for DDoS mitigation and high-performance game server monitoring.
  industries:
    - Game Hosting
    - Dedicated Server Hosting
  tags:
    - kubernetes
    - observability
    - bare-metal
    - time-series
  projects:
    - Kubernetes
    - VictoriaMetrics
  sourceUrl: https://github.com/cncf/endusers/issues/2167
  published: 2026-12-15
  updated: 2026-12-15
---

import CNCFProjectCard from '@site/src/components/CNCFProjectCard';

> Submitted by the community via [reference architecture issue #2167](https://github.com/cncf/endusers/issues/2167). Documentation is distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Relevant CNCF projects

  <CNCFProjectCard name={"Kubernetes"} href={"https://www.cncf.io/projects/kubernetes/"} logo={"/img/cncf-projects/kubernetes-kubernetes-icon-color.svg"} since={"2019"} version={"1.30"} description={"Kubernetes is the foundation for our global game-hosting network, orchestrating bare-metal servers across multiple regions for game server deployment and DDoS mitigation."} />

  <CNCFProjectCard name={"VictoriaMetrics"} href={"https://www.victoriametrics.com/"} logo={"/img/cncf-projects/victoriametrics-victoriametrics-icon-color.svg"} since={"2021"} description={"VictoriaMetrics serves as the primary time-series database for monitoring 570K samples/sec across 15.4M active series with 21-day retention on 1.42 TB disk."} />

## Organisation

GameServerKings operates a global network of bare-metal servers running Kubernetes to host game servers and provide DDoS mitigation services. The organization focuses on delivering high-performance game hosting with low latency and robust security measures.

## Architecture Overview

Our architecture consists of a VictoriaMetrics cluster deployed on bare-metal Kubernetes, collecting metrics from game servers and infrastructure components via Prometheus. The data flow follows: game servers → Pushgateway → vminsert → vmstorage → vmselect, enabling scalable time-series storage and querying for DDoS mitigation and game performance monitoring.

The cluster runs on dedicated bare-metal hardware to achieve optimal performance for the high-frequency metrics required in game hosting scenarios. Kubernetes provides the orchestration layer for managing VictoriaMetrics nodes across multiple regions.

### Data Flow

```
game servers → pushgateway → vminsert → vmstorage → vmselect
```

- **vminsert**: Ingests metrics from pushgateway, performs sampling and deduplication
- **vmstorage**: Stores time-series data on local disk with replication across nodes
- **vmselect**: Query layer for real-time and historical analysis of game metrics

### Scale

- **570K samples/sec** ingestion rate
- **15.4M active series** monitored
- **21-day retention** policy
- **1.42 TB** disk storage for long-term metrics
- **1.42T total samples** in the cluster

### Challenges

- High-frequency metric ingestion from thousands of game servers across global regions
- Maintaining low-latency metrics for real-time DDoS detection and mitigation
- Ensuring high availability of the VictoriaMetrics cluster across failure domains
- Balancing storage costs with the 21-day retention requirement for active series

## CNCF Projects in Use

Kubernetes provides the foundational orchestration for deploying and managing the VictoriaMetrics cluster across bare-metal nodes. VictoriaMetrics serves as the specialized time-series database optimized for the high-volume, low-latency requirements of game-hosting monitoring, enabling efficient storage and querying of 570K samples/sec across 15.4M active series.

## What has worked well

The bare-metal Kubernetes approach has delivered the performance needed for real-time game server monitoring and DDoS mitigation. VictoriaMetrics' compression and query performance have proven adequate for the 15.4M active series with 21-day retention on 1.42 TB disk.

## What has not worked well

The initial setup required careful tuning of VictoriaMetrics' storage configuration to balance query performance with disk utilization. The global distribution of bare-metal nodes introduced network latency considerations for cross-region metric querying.

## Glue / Custom Tooling

Custom scripts manage the VictoriaMetrics cluster lifecycle on bare-metal Kubernetes, including node provisioning, health checks, and automated scaling based on ingestion rate. Prometheus configurations are generated per-region to collect metrics from game servers and pushgateway instances.

## What's next

Plans include expanding monitoring coverage to additional game metrics, implementing alerting for DDoS detection thresholds, and evaluating long-term storage strategies for historical game performance data beyond the current 21-day retention period.