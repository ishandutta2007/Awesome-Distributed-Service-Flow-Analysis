# Awesome-Distributed-Service-Flow-Analysis

# Top Distributed Service Flow Analysis Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Distributed Tracing, Dynamic Service Dependency Maps, eBPF Network & Service Flow Visualization, Request Latency Waterfalls & Microservice Bottleneck Diagnostics*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Distributed Service Flow Analysis**. These tools automatically discover microservice topologies, visualize real-time upstream/downstream request flows, trace distributed transaction spans across asynchronous queues and databases, highlight error propagation and tail-latency bottlenecks, and correlate application-level traces with kernel eBPF network telemetry.

**Examples** include Dynatrace Service Flow Analysis, Datadog Service Map, Honeycomb, Lightstep (ServiceNow Cloud Observability), New Relic, AppDynamics, Instana, Jaeger, Kiali, and Groundcover (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, OpenTelemetry distributed tracing backends, eBPF zero-instrumentation service maps (Cilium Hubble, Coroot, Pixie), service mesh observability consoles (Kiali), and trace waterfall visualizers — ideal for SREs, distributed systems engineers, DevOps teams, and platform architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Service Flow Analysis](https://dynatrace.com)**  
  AI-powered end-to-end transaction flow visualizer automatically mapping every service, queue, and database call in real time with response-time breakdown, failure rates, and Davis AI root-cause detection.

- **[Datadog Service Map & APM](https://datadoghq.com)**  
  Interactive, real-time microservice dependency graph generated from distributed APM traces, displaying request throughput, p99 latency, error rates, and upstream/downstream blast radius.

- **[Honeycomb](https://honeycomb.io)**  
  High-cardinality observability and distributed tracing platform built on OpenTelemetry enabling engineers to slice complex service flows, query wide events, and isolate tail-latency anomalies.

- **[ServiceNow Cloud Observability (formerly Lightstep)](https://servicenow.com)**  
  Distributed tracing and service health platform engineered for high-scale microservice architectures to analyze critical paths, deployment regressions, and cross-service latency dependencies.

- **[New Relic Service Maps & Distributed Tracing](https://newrelic.com)**  
  Full-stack observability suite providing dynamic topology maps, cross-application trace waterfalls, database call breakdowns, and anomalous span detection.

- **[Cisco AppDynamics (Flow Maps)](https://appdynamics.com)**  
  Enterprise Application Performance Monitoring (APM) platform automatically discovering business transaction flow maps, node health, and baseline latency deviations across hybrid environments.

- **[IBM Instana](https://instana.com)**  
  Automated real-time observability platform offering 1-second granularity metrics, automatic distributed tracing without code changes, and dynamic dependency graph mapping.

- **[Groundcover](https://groundcover.com)**  
  eBPF-powered cloud-native observability platform delivering zero-instrumentation distributed tracing, live service flow maps, and Kubernetes pod-to-pod latency analysis.

- **[Grafana Cloud (Traces & Service Graph)](https://grafana.com)**  
  Managed observability platform uniting Grafana Tempo distributed tracing, Prometheus service-graph metrics, and interactive node-graph visualizations.

- **[Chronosphere](https://chronosphere.io)**  
  Cloud-native observability platform built on M3 and OpenTelemetry helping high-scale engineering teams analyze microservice dependencies, trace critical paths, and control telemetry cardinality.

## Open-Source GitHub Projects

- **[Jaeger](https://github.com)**  
  CNCF graduated open-source distributed tracing platform originally created at Uber featuring system architecture dependency diagrams, critical-path trace waterfalls, and trace comparison tools.

- **[Kiali](https://github.com)**  
  Flagship open-source observability console and service flow visualizer for Istio service meshes, providing interactive real-time traffic flow graphs, health badges, and fault-injection validation.

- **[Cilium Hubble](https://github.com)**  
  CNCF eBPF-based network, service, and security observability platform built on Cilium that automatically renders live L3/L4/L7 service dependency maps and HTTP/gRPC/DNS flow telemetry without sidecars.

- **[Coroot](https://github.com)**  
  Open-source eBPF-powered observability and root-cause analysis platform automatically constructing live service maps, tracing requests, and pinpointing latency or error spikes with zero instrumentation.

- **[Pixie (CNCF)](https://github.com)**  
  Open-source Kubernetes observability tool using eBPF to automatically capture full-body HTTP, gRPC, MySQL, PostgreSQL, Redis, and Kafka service flows and flame graphs without code changes.

- **[Grafana Tempo](https://github.com)**  
  High-scale, open-source distributed tracing backend requiring only object storage (S3/GCS/MinIO) and featuring a built-in metrics-generator that produces live Service Graph node maps.

- **[Apache SkyWalking](https://github.com)**  
  Comprehensive open-source APM and observability platform featuring automatic service topology discovery, distributed tracing, and bottleneck diagnostics for microservices and service meshes.

- **[SigNoz](https://github.com)**  
  Open-source, OpenTelemetry-native APM platform built on ClickHouse offering interactive service maps, trace flamegraphs, p99 latency distributions, and exception correlation.

- **[Zipkin](https://github.com)**  
  Lightweight, battle-tested open-source distributed tracing system designed to gather timing data and render dependency diagrams to troubleshoot microservice latency bottlenecks.

- **[OpenTelemetry Collector (`opentelemetry-collector-contrib`)](https://github.com)**  
  Vendor-neutral open-source telemetry pipeline including the `servicegraph` and `spanmetrics` connectors to automatically compute service-to-service topology metrics from distributed traces.

- **[HyperDX](https://github.com)**  
  Open-source developer-friendly observability platform built on ClickHouse and OpenTelemetry correlating end-to-end distributed traces, service maps, logs, and browser session replays.

- **[Uptrace](https://github.com)**  
  Open-source OpenTelemetry APM and distributed tracing tool powered by ClickHouse providing fast trace waterfalls, service dependency graphs, and SQL-like span querying.

- **[DeepFlow](https://github.com)**  
  High-performance open-source observability platform combining eBPF auto-tracing with OpenTelemetry and WASM plugins to map full-stack service flows across cloud and Kubernetes networks.

- **[Beyla (Grafana Beyla)](https://github.com)**  
  Open-source eBPF auto-instrumentation tool that inspects Linux kernel sockets to automatically emit OpenTelemetry distributed traces and RED metrics for HTTP/gRPC services without code changes.

- **[Odigos](https://github.com)**  
  Open-source zero-code distributed tracing control plane using eBPF and OpenTelemetry to automatically instrument applications and generate complete service flow traces across languages.

- **[Netdata](https://github.com)**  
  Real-time, zero-configuration open-source monitoring agent featuring eBPF network connection tracking and interactive per-second service communication diagnostics.

- **[Linkerd Viz](https://github.com)**  
  Lightweight, security-first CNCF service mesh featuring a built-in real-time traffic topology dashboard displaying live mTLS service-to-service success rates and latency percentiles.

- **[Retina (Microsoft)](https://github.com)**  
  CNCF cloud-native, eBPF-based distributed network observability platform for Kubernetes capturing packet drops, DNS latency, and pod-to-pod flow metrics across nodes.

- **[Caretta](https://github.com)**  
  Lightweight open-source eBPF tool built by Groundcover that instantly maps all service-to-service network dependencies inside a Kubernetes cluster and visualizes them in Grafana.

- **[Skydive](https://github.com)**  
  Open-source real-time network topology and protocol analyzer capturing distributed packet flows, container interfaces, and SDN overlays into an interactive graph.

### Additional Strong Open-Source Options

- **[Pinpoint](https://github.com)** — Large-scale open-source APM tool written in Java/PHP/Python providing automatic distributed call-stack tracing and server map topology visualization.
- **[Aspecto / Malabi](https://github.com)** — Open-source OpenTelemetry-based trace assertion testing framework enabling developers to verify microservice interaction flows in integration tests.
- **[OpenSearch Data Prepper & Trace Analytics](https://github.com)** — Open-source OpenTelemetry collector and analytics suite visualizing service maps, trace groups, and latency distributions in OpenSearch Dashboards.
