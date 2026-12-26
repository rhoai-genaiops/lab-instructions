# 🔍 Enable Monitoring

In the context of production GenAI systems, observability is your ability to understand what's happening inside your AI applications by examining the data it produces. Think of it like a teacher monitoring a classroom: you need to see if students are engaged, struggling, or succeeding.

Without observability, running AI in production is like flying blind, you only know something's wrong when users complain. With proper observability, you can spot problems before they impact students and fix issues quickly.

## The Three Pillars of Observability

Modern observability relies on three complementary data types:
  - **Metrics** 📊 - Quantitative measurements over time (response latency, request rate, error percentage, time for first token).

  - **Logs** 📝 - Detailed event records from your application (error messages, user requests, system events).

  - **Traces** 🔍 - Request paths through distributed services (how a student's question flows through Canopy's microservices, MCP tools, and LLMs).

Together, these three pillars give you complete visibility into Canopy's behavior. Let's see how to enable observability for Canopy!

## Red Hat AI Observability Stack

Red Hat OpenShift AI provides [centralized platform observability](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.0/html/managing_openshift_ai/managing-observability_managing-rhoai): an integrated, out-of-the-box solution for monitoring the health and performance of your OpenShift AI instance and user workloads. 

This pre-configured observability stack includes three core components: **OpenTelemetry Collector (OTC)** for standardized telemetry data ingestion, **Prometheus** for metrics storage and alerting, and **Red Hat build of Tempo** for distributed tracing. 

![Obsv 0](./images/obs0.png)

This architecture provides health metrics and alerts for OpenShift AI platform components while offering integration points for external observability tools like **Grafana**.

> **Pre-configured Infrastructure:** The RHOAI Observability stack, including the OpenTelemetry Collector, Prometheus, and Tempo, has been deployed and configured for this lab environment. Canopy components (UI, Backend) are instrumented to send telemetry data to these collectors automatically.

## 🔍 OpenTelemetry: The Standard for Observability

Red Hat OpenShift AI uses **OpenTelemetry** (OTel), the open-source standard for distributed tracing and metrics collection. OpenTelemetry provides:

* **Automatic instrumentation** for common frameworks (Flask, FastAPI, Express, etc.)
* **Manual instrumentation** for custom operations specific to your application
* **Vendor-neutral format** that works with any tracing backend
* **Integration with metrics and logs** for complete observability

## 🎯 Next Steps: Understanding Metrics

With the RHOAI Observability platform and OpenShift User Workload Monitoring configured, it is now collecting metrics from vLLM (token generation, latency, token usage) and Canopy UI/Backend (HTTP requests, response times). In the next section, you'll query these metrics in Prometheus, deploy Grafana for visualization, and interpret dashboards to understand your AI stack's performance.

Continue to **[Metrics](6-observability/2-metrics.md)** to explore what your AI stack is telling you about its performance.