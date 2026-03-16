# Implementing Custom Metrics in a Node.js Application with Prometheus

## Overview

Modern applications require more than basic infrastructure monitoring. While CPU, memory, and network metrics are useful, they often do not provide deep visibility into how an application is actually behaving.

This project demonstrates how to **implement custom application metrics in a Node.js application** and expose them for monitoring using **Prometheus** in a Kubernetes environment.

Instead of relying only on exporters, this project focuses on **instrumenting the application itself** so that meaningful metrics can be collected directly from the application runtime.

The application exposes metrics through a `/metrics` endpoint, which is then scraped by Prometheus using **Kubernetes Service Discovery with ServiceMonitor**.

---

## What This Project Demonstrates

This project helps understand how to:

- Implement **custom metrics in a Node.js application**
- Perform **application instrumentation**
- Expose metrics through a **Prometheus-compatible endpoint**
- Deploy the application on **Kubernetes**
- Use **Prometheus ServiceMonitor** for service discovery
- Visualize metrics such as HTTP request counts
- Build the foundation for **alerting using Alertmanager**

---

# Architecture

The monitoring flow in this project looks like this:

```
Node.js Application
       │
       │  (Custom Metrics Exposed via /metrics)
       ▼
Kubernetes Service
       │
       ▼
ServiceMonitor (Prometheus Operator)
       │
       ▼
Prometheus Server
       │
       ▼
Metrics Visualization / Alerting
```

Prometheus periodically scrapes the `/metrics` endpoint from the Node.js application pods and stores the metrics in its time-series database.

---

# What is Instrumentation?

**Instrumentation** is the process of adding monitoring capabilities directly inside application code.

Instead of depending only on external monitoring tools, the application itself exposes important runtime information such as:

- Number of requests
- Request latency
- Error counts
- Resource usage
- Business-level metrics

Instrumentation helps answer questions like:

- How many users are hitting an endpoint?
- Which APIs are slow?
- Are request volumes increasing or decreasing?
- How frequently errors occur?

Prometheus provides client libraries for multiple languages that make instrumentation straightforward.

In this project, **Node.js is instrumented to expose metrics in Prometheus format**.

---

# Prometheus Metric Types

Prometheus provides four primary metric types for collecting application data.

## 1. Counter

A **Counter** is a metric that only increases over time.

It can never decrease.

Common examples:

- Total HTTP requests
- Login attempts
- Number of processed jobs
- Total errors

Example:

```
http_total_requests
```

This metric keeps increasing as requests are processed.

---

## 2. Gauge

A **Gauge** represents a value that can increase or decrease.

It is typically used for values that fluctuate.

Examples:

- Current memory usage
- Number of active users
- Queue size
- CPU usage

Gauges represent the **current state of a metric**.

---

## 3. Histogram

A **Histogram** measures the distribution of values across predefined buckets.

It is often used to track **latency and response time distributions**.

Example use cases:

- HTTP request duration
- Database query latency
- Job execution time

Example question Histogram can answer:

- How many requests completed under 5ms?
- How many requests took longer than 500ms?

---

## 4. Summary

A **Summary** is similar to a histogram but focuses on **quantile calculations**.

It can answer questions like:

- 50th percentile latency
- 90th percentile latency
- 99th percentile latency

Summaries are useful when precise latency quantiles are needed.

---

# Project Setup

## Application

This project includes a **Node.js application** that exposes custom metrics.

The application exposes a `/metrics` endpoint that Prometheus can scrape.

Example endpoints:

```
/metrics
/health
/api
```

The `/metrics` endpoint returns metrics in **Prometheus text format**.

---

# Kubernetes Deployment

The application is deployed on **Kubernetes using Kustomize**.

After deployment, two pods run the application:

```
svc-a
svc-b
```

Each pod exposes the `/metrics` endpoint.

---

# Prometheus Service Discovery

Prometheus discovers application services using **ServiceMonitor**.

A ServiceMonitor defines:

- Target service
- Label selectors
- Metrics endpoint path
- Scraping interval

Example configuration concept:

```
path: /metrics
selector: app=nodejs-metrics
```

Once applied, Prometheus automatically starts scraping the metrics.

---

# Verifying Metrics in Prometheus

After deployment:

1. Access the Prometheus UI
2. Search for metrics such as:

```
http_total_requests
```

3. Run queries to visualize metrics
4. Observe how metrics change as requests hit the application

Prometheus then stores these metrics in its **time-series database**.

---

# Alerting Possibilities

Once metrics are available in Prometheus, they can be used to create alerts.

Example scenarios:

- Too many failed HTTP requests
- Request latency exceeding thresholds
- Sudden spike in traffic
- Application downtime

Alerts can be configured using **Alertmanager**.

---


# Key Takeaways

This project highlights the importance of **application-level observability**.

Infrastructure monitoring alone cannot always explain what is happening inside an application. By implementing instrumentation and exposing custom metrics, developers and DevOps engineers gain deeper insight into application behavior.

With Prometheus and Kubernetes, collecting and visualizing these metrics becomes seamless and scalable.

---

# Future Improvements

Possible improvements for this project include:

- Adding **Grafana dashboards**
- Implementing **Alertmanager rules**
- Adding **request latency histograms**
- Tracking **error rates**
- Integrating **distributed tracing**

---

# Technologies Used

- Node.js
- Prometheus
- Kubernetes
- Kustomize
- Prometheus Operator
- ServiceMonitor

---

# Conclusion

Custom metrics allow teams to move beyond basic monitoring and gain deeper insight into application performance and behavior.

By instrumenting applications and integrating them with Prometheus, organizations can build powerful observability systems that help detect issues early and maintain reliable production environments.

---

