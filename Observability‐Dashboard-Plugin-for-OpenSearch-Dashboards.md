Welcome to the dashboards-observability wiki!

# Observability Plugin for OpenSearch Dashboards

## Introduction

The Observability-Observability plugin for OpenSearch Dashboards is a feature-rich tool designed to bring Telemetry Observability signals into OpenSearch. It leverages the capabilities of Event Analytics, Trace Analytics, and Metrics Analytics, providing a comprehensive view of your application's performance and reliability.

## Features

The Observability plugin aggregates and visualizes multiple types of telemetry data, including logs, metrics, and traces, creating a unified view of system behavior.
This data helps developers and system administrators observe their applications in real-time, identify performance bottlenecks, detect anomalies, and diagnose system failures.

### Event Analytics

[Event Analytics](https://opensearch.org/docs/latest/observing-your-data/event-analytics/) provides real-time insights into system logs and event data. It allows users to create custom dashboards to visualize patterns and trends in their event data, with advanced filtering and search capabilities for pinpointing specific events or time periods.

![trace_log_correlation](https://github.com/opensearch-project/dashboards-observability/assets/48943349/b7300bad-1d9d-4c80-9c1a-dfe050cb1435)

### Trace Analytics

[Trace Analytics](https://opensearch.org/docs/latest/observing-your-data/trace/index/) offers detailed insights into the journey of requests as they travel through various microservices in a distributed system. It collects, aggregates, and visualizes trace data, helping developers understand the latency of individual services and identify bottlenecks that affect overall system performance.

<img width="1084" alt="ta-trace" src="https://github.com/opensearch-project/dashboards-observability/assets/48943349/baa17bf1-c3d4-4fb0-80e0-5d8bfe8d567e">

### Metrics Analytics

[Metrics Analytics](https://opensearch.org/docs/latest/observing-your-data/prometheusmetrics/) is dedicated to collecting, aggregating, and visualizing system and application metrics. It provides insights into the health of the infrastructure, resources utilization, and the performance of the application, enabling operators to proactively identify issues and prevent potential system outages.

<img width="1393" alt="metrics2" src="https://github.com/opensearch-project/dashboards-observability/assets/48943349/cfb759ab-765f-4e18-b12a-ece271f0e9f3">

## Integration with OpenTelemetry

OpenTelemetry is a CNCF project designed to generate, collect, and describe telemetry data from distributed systems. The Observability plugin for OpenSearch Dashboards leverages OpenTelemetry's data collection capabilities, allowing users to send data from their applications to OpenSearch.
> For additional information on setting-up OpenTelemetry Collector with OpenSearch see the [OpenTelemetry Demo app](https://github.com/opensearch-project/opentelemetry-demo).

The plugin supports the OpenTelemetry Protocol (OTLP) using the [Simple Schema for Observability ](https://github.com/opensearch-project/opensearch-catalog/tree/main/docs/schema/observability), making it compatible with a wide range of instrumentation libraries and observability tools.

This allows developers to continue using their existing OpenTelemetry-based observability stack, with the added benefit of advanced analytics and visualization capabilities provided by OpenSearch Dashboards.
> For additional information see [OpenSearch OpenTelemetry Example Architecture ](https://github.com/opensearch-project/opentelemetry-demo/blob/main/.github/architecture.md)

## Start Using Today

The Observability plugin for OpenSearch Dashboards enhances the power of OpenSearch with advanced observability features. By leveraging OpenTelemetry, it allows users to visualize and analyze telemetry data in a unified, user-friendly interface, thereby helping to improve the performance, reliability, and observability of distributed systems.