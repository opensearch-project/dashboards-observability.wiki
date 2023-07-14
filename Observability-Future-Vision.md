## What is Observability ?
Observability is the ability to measure a system’s current state based on the data it generates, such as logs, metrics, and traces. Observability relies on telemetry derived from instrumentation that comes from the endpoints and services.

Observability telemetry signals (logs, metrics, traces) arriving from the system would contain all the necessary information needed to observe and monitor.

Modern application can have a complicated distributed architecture that combines cloud native and microservices layers. Each layer produces telemetry signals that may have different structure and information.

Using [Simple Schema's Observability](https://github.com/opensearch-project/opensearch-catalog/tree/main/docs/schema/observability) telemetry schema we can organize, correlate and investigate system behavior in a standard and well-defined manner.

## Telemetry Signals
Observability telemetry schema defines the following components - logs, traces and metrics.

Logs provide comprehensive system details, such as a fault and the specific time when the fault occurred. By analyzing the logs, one can troubleshoot code and identify where and why the error occurred.

Traces represent the entire journey of a request or action as it moves through all the layers of a distributed system. Traces allow you to profile and observe systems, especially containerized applications, serverless architectures, or microservices architecture.

Metrics provide a numerical representation of data that can be used to determine a service or component’s overall behaviour over time.

In many occasions, correlation between the logs, traces and metrics is mandatory to be able to monitor and understand how the system is behaving. In addition, the distributed nature of the application produces multiple formats of telemetry signals arriving from different components ( network router, web server, database)

For such correlation to be possible the industry has formulated several protocols ([OTEL](https://github.com/open-telemetry), [ECS](https://github.com/elastic/ecs), [OpenMetrics](https://github.com/OpenObservability/OpenMetrics)) for communicating these signals - the Observability schemas.

## Data Correlation
In order to be able to correlate information across different signal (represented in different indices) we introduced the notion of correlation into the schema. This information is represented explicitly in both the declarative schema file and the physical mapping file

This information will enable the knowledge to be projected and allow for analytic engine to produce a join query that will take advantage of these relationships.

The next ensemble of issues is reflecting our efforts to achieve the data correlation goals for the Observability plugin within OpenSearch 

- [Trace Correlations](https://github.com/opensearch-project/dashboards-observability/issues?q=is%3Aopen+is%3Aissue+label%3ACorrelation)
- [Metrics Correlations](https://github.com/opensearch-project/dashboards-observability/issues?q=is%3Aopen+is%3Aissue+label%3Ametrics)
  - [Exemplars](https://github.com/opensearch-project/sql/issues?q=is%3Aopen+is%3Aissue+label%3Ametrics)
- Joins 
  - [PPL](https://github.com/opensearch-project/sql/issues?q=is%3Aopen+is%3Aissue+label%3Acorrelation)
  - [Core](https://github.com/opensearch-project/OpenSearch/issues/7082)
  - [Dashboards](https://github.com/opensearch-project/OpenSearch-Dashboards/issues/4553)

Our vision for data correlations in Observability can be visualized in the following diagrams:
<img width="861" alt="correlation diagram" src="https://github.com/opensearch-project/dashboards-observability/assets/48943349/225e78e1-0942-46b0-8f67-97f9412a1c4c">
