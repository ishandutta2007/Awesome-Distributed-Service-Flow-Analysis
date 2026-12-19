<div align="center">
  <img src="assets/banner.svg" alt="Awesome Distributed Service Flow Analysis Banner" width="100%" />
</div>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Distributed-Service-Flow-Analysis/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Distributed-Service-Flow-Analysis?style=flat-square&color=gold" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Distributed-Service-Flow-Analysis/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007??label=Follow" /></a>
</p>

# 🚀 Awesome Distributed Service Flow Analysis

## 🌐 Top Distributed Service Flow Analysis Ecosystem

**Curated List of SaaS/Commercial Observability Products & Open-Source GitHub Projects**  
*Focused on Distributed Tracing, Dynamic Service Dependency Maps, eBPF Network & Service Flow Visualization, Request Latency Waterfalls & Microservice Bottleneck Diagnostics*  

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Distributed Service Flow Analysis** and **Microservice Observability**. These tools automatically discover microservice topologies, visualize real-time upstream/downstream request flows, trace distributed transaction spans across asynchronous queues and databases, highlight error propagation and tail-latency bottlenecks, and correlate application-level traces with kernel eBPF network telemetry.

**Examples** include Dynatrace Service Flow Analysis, Datadog Service Map, Honeycomb, ServiceNow Cloud Observability (formerly Lightstep), New Relic, Cisco AppDynamics, IBM Instana, Groundcover, Grafana Cloud, and Chronosphere.

**Open-source emphasis**: This section is heavily expanded with major active projects for self-hosting, OpenTelemetry distributed tracing backends, eBPF zero-instrumentation service maps (Cilium Hubble, Coroot, Pixie), service mesh observability consoles (Kiali, Linkerd Viz), and trace waterfall visualizers — ideal for SREs, distributed systems engineers, DevOps teams, and platform architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global Application Performance Monitoring (APM), distributed tracing, and observability market is valued at approximately **$11.2B–$12.1B in 2026** (up from ~$9.4B–$10.3B in 2025), growing at an estimated **11%–16% CAGR** driven by Kubernetes adoption, multi-cloud microservices, and AI/LLM workload tracing.

Structurally, the sector exhibits a **hybrid dynamic**: it is **concentrated at the top** among a handful of unified enterprise platform giants (such as Datadog, Dynatrace, Cisco AppDynamics, and New Relic) that capture the majority of enterprise wallet-share, while remaining **highly fragmented across the long tail** of specialized niches, cost-efficient challengers, and OpenTelemetry/eBPF open-source ecosystems.

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cisco AppDynamics (Flow Maps)](https://appdynamics.com)** | Enterprise APM platform automatically discovering business transaction flow maps, node health, and baseline latency deviations across hybrid environments. | **$6/mo per CPU core** (Infrastructure, billed annually); $33/mo per core (Premium); $50/mo per core (Enterprise) | **30-day free trial** (AppDynamics Pro); no permanent free tier | **Cisco:** ~$480B–$513B market cap (~$63B–$67B annual revenue) |
| **[IBM Instana](https://instana.com)** | Automated real-time observability platform offering 1-second granularity metrics, automatic distributed tracing without code changes, and dynamic dependency graph mapping. | **$23.10/MVS/mo** (SaaS) or ~$0.04/MVS-hr (pay-per-use); $385.20/MVS/yr (Self-Hosted) | **14-day full-featured free trial** + instant sandbox demo; no permanent free tier | **IBM:** ~$240B–$255B market cap (~$67.5B–$69.8B annual revenue) |
| **[ServiceNow Cloud Observability (formerly Lightstep)](https://servicenow.com)** | Distributed tracing and service health platform engineered for high-scale microservice architectures to analyze critical paths, deployment regressions, and cross-service latency dependencies. | **Custom enterprise quotes** (usage-based on Active Time Series, Span GB, Logs GB); *Note: reached EOL March 1, 2026* | **30-day free trial** (historically for Incident Response) or shared trial pool (1 GB logs/day, 3-day retention); no permanent free tier | **ServiceNow (parent):** ~$200B+ market cap |
| **[Datadog Service Map & APM](https://datadoghq.com)** | Interactive, real-time microservice dependency graph generated from distributed APM traces, displaying request throughput, p99 latency, error rates, and upstream/downstream blast radius. | **$31–$36/host/mo** (APM Pro; includes 150 GB ingested spans & 1M indexed spans/host/mo) | **14-day free trial** (full APM); permanent free tier is Infrastructure Monitoring only (up to 5 hosts, 1-day retention; excludes APM) | **Datadog:** ~$59B–$65B market cap (~$1.2B+ quarterly revenue) |
| **[Dynatrace Service Flow Analysis](https://dynatrace.com)** | AI-powered end-to-end transaction flow visualizer automatically mapping every service, queue, and database call in real time with response-time breakdown, failure rates, and Davis AI root-cause detection. | **~$7/mo** (~$0.01/hr per host Foundation); ~$29/mo (~$0.04/hr Infrastructure); ~$58/mo (~$0.01/memory-GiB-hr for 8 GiB Full-Stack) | **15-day free trial** + public sandbox; no permanent free tier | **Dynatrace:** ~$13B–$14.2B market cap (~$2.02B ARR) |
| **[Grafana Cloud (Traces & Service Graph)](https://grafana.com)** | Managed observability platform uniting Grafana Tempo distributed tracing, Prometheus service-graph metrics, and interactive node-graph visualizations. | **$19/mo** platform fee + usage (Pro; $8/mo per extra user); $25,000/yr commit (Enterprise) | **Permanent free tier:** 10,000 active metric series, 50 GB each logs/traces/profiles per month, 3 active users, 14-day retention | **Grafana Labs:** ~$9B valuation ($600M+ ARR) |
| **[New Relic Service Maps & Distributed Tracing](https://newrelic.com)** | Full-stack observability suite providing dynamic topology maps, cross-application trace waterfalls, database call breakdowns, and anomalous span detection. | **$0.40/GB** data ingest ($0.60/GB Data Plus) beyond free 100 GB; Core users $49/mo; Full Platform users $10–$349+/mo | **Permanent free tier:** 100 GB/mo data ingest, 1 Full Platform user, unlimited Basic users, 8-day retention, 500 synthetic checks/mo | **New Relic:** $6.5B acquisition valuation (~$925M–$967M annual revenue) |
| **[Chronosphere](https://chronosphere.io)** | Cloud-native observability platform built on M3 and OpenTelemetry helping high-scale engineering teams analyze microservice dependencies, trace critical paths, and control telemetry cardinality. | **Custom enterprise pricing** based on persisted writes (data points per second - DPPS); no public self-serve tiers | **Guided enterprise POC/pilot** (time-limited, scoped); no public self-serve free tier or trial | **Chronosphere:** ~$3.35B–$3.4B acquisition by Palo Alto Networks (~$160M prior ARR) |
| **[Groundcover](https://groundcover.com)** | eBPF-powered cloud-native observability platform delivering zero-instrumentation distributed tracing, live service flow maps, and Kubernetes pod-to-pod latency analysis. | **~$30/mo** starting tier (billed per host/node rather than GB ingested) | **Free tier / trial** (no credit card required), limited to small-scale testing / single-cluster visibility | **Groundcover:** $500M valuation (~$160M total funding) |
| **[Honeycomb](https://honeycomb.io)** | High-cardinality observability and distributed tracing platform built on OpenTelemetry enabling engineers to slice complex service flows, query wide events, and isolate tail-latency anomalies. | **$150/mo** (Pro: 50M events/mo, 250M time-series data points/mo, 100 triggers, 2 SLOs, SSO) | **Permanent free tier:** 20M events/mo, 100M time-series data points/mo, unlimited seats & queries, 2,000 EPS cap | **Honeycomb:** ~$480M last private valuation (~$147M total funding, ~$27M–$43M+ est. ARR) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending):*

- **[Netdata](https://github.com/netdata/netdata)** [![GitHub Repo stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  Real-time, zero-configuration open-source monitoring agent featuring eBPF network connection tracking and interactive per-second service communication diagnostics.

- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub Repo stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  Open-source, OpenTelemetry-native APM platform built on ClickHouse offering interactive service maps, trace flamegraphs, p99 latency distributions, and exception correlation.

- **[Apache SkyWalking](https://github.com/apache/skywalking)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/skywalking?style=social&color=white)](https://github.com/apache/skywalking/stargazers)  
  Comprehensive open-source APM and observability platform featuring automatic service topology discovery, distributed tracing, and bottleneck diagnostics for microservices and service meshes.

- **[Jaeger](https://github.com/jaegertracing/jaeger)** [![GitHub Repo stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers)  
  CNCF graduated open-source distributed tracing platform originally created at Uber featuring system architecture dependency diagrams, critical-path trace waterfalls, and trace comparison tools.

- **[Zipkin](https://github.com/openzipkin/zipkin)** [![GitHub Repo stars](https://img.shields.io/github/stars/openzipkin/zipkin?style=social&color=white)](https://github.com/openzipkin/zipkin/stargazers)  
  Lightweight, battle-tested open-source distributed tracing system designed to gather timing data and render dependency diagrams to troubleshoot microservice latency bottlenecks.

- **[Pinpoint](https://github.com/pinpoint-apm/pinpoint)** [![GitHub Repo stars](https://img.shields.io/github/stars/pinpoint-apm/pinpoint?style=social&color=white)](https://github.com/pinpoint-apm/pinpoint/stargazers)  
  Large-scale open-source APM tool written in Java/PHP/Python providing automatic distributed call-stack tracing and server map topology visualization.

- **[Linkerd Viz](https://github.com/linkerd/linkerd2)** [![GitHub Repo stars](https://img.shields.io/github/stars/linkerd/linkerd2?style=social&color=white)](https://github.com/linkerd/linkerd2/stargazers)  
  Lightweight, security-first CNCF service mesh featuring a built-in real-time traffic topology dashboard displaying live mTLS service-to-service success rates and latency percentiles.

- **[HyperDX](https://github.com/hyperdxio/hyperdx)** [![GitHub Repo stars](https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social&color=white)](https://github.com/hyperdxio/hyperdx/stargazers)  
  Open-source developer-friendly observability platform built on ClickHouse and OpenTelemetry correlating end-to-end distributed traces, service maps, logs, and browser session replays.

- **[Coroot](https://github.com/coroot/coroot)** [![GitHub Repo stars](https://img.shields.io/github/stars/coroot/coroot?style=social&color=white)](https://github.com/coroot/coroot/stargazers)  
  Open-source eBPF-powered observability and root-cause analysis platform automatically constructing live service maps, tracing requests, and pinpointing latency or error spikes with zero instrumentation.

- **[Pixie (CNCF)](https://github.com/pixie-io/pixie)** [![GitHub Repo stars](https://img.shields.io/github/stars/pixie-io/pixie?style=social&color=white)](https://github.com/pixie-io/pixie/stargazers)  
  Open-source Kubernetes observability tool using eBPF to automatically capture full-body HTTP, gRPC, MySQL, PostgreSQL, Redis, and Kafka service flows and flame graphs without code changes.

- **[Grafana Tempo](https://github.com/grafana/tempo)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/tempo?style=social&color=white)](https://github.com/grafana/tempo/stargazers)  
  High-scale, open-source distributed tracing backend requiring only object storage (S3/GCS/MinIO) and featuring a built-in metrics-generator that produces live Service Graph node maps.

- **[OpenTelemetry Collector (`opentelemetry-collector-contrib`)](https://github.com/open-telemetry/opentelemetry-collector-contrib)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers)  
  Vendor-neutral open-source telemetry pipeline including the `servicegraph` and `spanmetrics` connectors to automatically compute service-to-service topology metrics from distributed traces.

- **[Cilium Hubble](https://github.com/cilium/hubble)** [![GitHub Repo stars](https://img.shields.io/github/stars/cilium/hubble?style=social&color=white)](https://github.com/cilium/hubble/stargazers)  
  CNCF eBPF-based network, service, and security observability platform built on Cilium that automatically renders live L3/L4/L7 service dependency maps and HTTP/gRPC/DNS flow telemetry without sidecars.

- **[DeepFlow](https://github.com/deepflowio/deepflow)** [![GitHub Repo stars](https://img.shields.io/github/stars/deepflowio/deepflow?style=social&color=white)](https://github.com/deepflowio/deepflow/stargazers)  
  High-performance open-source observability platform combining eBPF auto-tracing with OpenTelemetry and WASM plugins to map full-stack service flows across cloud and Kubernetes networks.

- **[Uptrace](https://github.com/uptrace/uptrace)** [![GitHub Repo stars](https://img.shields.io/github/stars/uptrace/uptrace?style=social&color=white)](https://github.com/uptrace/uptrace/stargazers)  
  Open-source OpenTelemetry APM and distributed tracing tool powered by ClickHouse providing fast trace waterfalls, service dependency graphs, and SQL-like span querying.

- **[Kiali](https://github.com/kiali/kiali)** [![GitHub Repo stars](https://img.shields.io/github/stars/kiali/kiali?style=social&color=white)](https://github.com/kiali/kiali/stargazers)  
  Flagship open-source observability console and service flow visualizer for Istio service meshes, providing interactive real-time traffic flow graphs, health badges, and fault-injection validation.

- **[Retina (Microsoft)](https://github.com/microsoft/retina)** [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/retina?style=social&color=white)](https://github.com/microsoft/retina/stargazers)  
  CNCF cloud-native, eBPF-based distributed network observability platform for Kubernetes capturing packet drops, DNS latency, and pod-to-pod flow metrics across nodes.

- **[Skydive](https://github.com/skydive-project/skydive)** [![GitHub Repo stars](https://img.shields.io/github/stars/skydive-project/skydive?style=social&color=white)](https://github.com/skydive-project/skydive/stargazers)  
  Open-source real-time network topology and protocol analyzer capturing distributed packet flows, container interfaces, and SDN overlays into an interactive graph.

- **[Beyla (Grafana Beyla)](https://github.com/grafana/beyla)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/beyla?style=social&color=white)](https://github.com/grafana/beyla/stargazers)  
  Open-source eBPF auto-instrumentation tool that inspects Linux kernel sockets to automatically emit OpenTelemetry distributed traces and RED metrics for HTTP/gRPC services without code changes.

- **[Caretta](https://github.com/groundcover-com/caretta)** [![GitHub Repo stars](https://img.shields.io/github/stars/groundcover-com/caretta?style=social&color=white)](https://github.com/groundcover-com/caretta/stargazers)  
  Lightweight open-source eBPF tool built by Groundcover that instantly maps all service-to-service network dependencies inside a Kubernetes cluster and visualizes them in Grafana.

- **[OpenSearch Data Prepper & Trace Analytics](https://github.com/opensearch-project/data-prepper)** [![GitHub Repo stars](https://img.shields.io/github/stars/opensearch-project/data-prepper?style=social&color=white)](https://github.com/opensearch-project/data-prepper/stargazers)  
  Open-source OpenTelemetry collector and analytics suite visualizing service maps, trace groups, and latency distributions in OpenSearch Dashboards.

- **[Aspecto / Malabi](https://github.com/aspecto-io/malabi)** [![GitHub Repo stars](https://img.shields.io/github/stars/aspecto-io/malabi?style=social&color=white)](https://github.com/aspecto-io/malabi/stargazers)  
  Open-source OpenTelemetry-based trace assertion testing framework enabling developers to verify microservice interaction flows in integration tests.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Distributed-Service-Flow-Analysis&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Distributed-Service-Flow-Analysis&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Distributed Service Flow Analysis**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing new tools or updates via Pull Requests
- 📢 **Sharing** it with your team, SREs, and distributed systems community

If you'd like to support my open-source work, you can also buy me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)**! ☕
