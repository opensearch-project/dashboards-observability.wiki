Welcome to the OpenSearch Observability wiki!

This page will collect and group all the relevant ideas, proposals, features, functionality and discussions related to the Observability plugin in OpenSearch

# Topics

## Observability Schema
The Observability schema is following the [OpenTelemetry Protocol convention](https://github.com/open-telemetry).

The [Catalog](https://github.com/opensearch-project/opensearch-catalog) repository is the home the the schema management and mapping components.

OpenSearch [Simple Schema for Observability ](https://github.com/opensearch-project/opensearch-catalog/tree/main/docs/schema/observability) is responsible of translation from the OTEL schema to the physical index [mapping templates](https://github.com/opensearch-project/opensearch-catalog/blob/main/docs/schema/observability/README.md).


---
## Integrations

The Integrations project provides a quick and easy launching point for users of OpenSearch and OpenSearch Dashboards to visualize and understand their data using pre-canned, opinionated dashboards and assets.

To get started, check out:

- The [Integrations RFC](https://github.com/opensearch-project/OpenSearch-Dashboards/issues/3412).
- The [OpenSearch Catalog](https://github.com/opensearch-project/opensearch-catalog/blob/main/docs/catalog-rfc.md), where the standard schemas used by integrations are stored and maintained, as well as standard tooling for working with and developing integrations.
- The integrations code base, currently being merged into `main`.

---

### Trace Analytics 

...
---
### Observability Service Analytics 
...
---
### Metrics Analytics 
...
---

### Logs Analytics 
...
---

## Observability Signals Correlations
In order to be able to correlate information across different signal (represented in different indices) we introduced the notion of correlation into the schema. This information is represented explicitly in both the declarative schema file and the physical mapping file

This information will enable the knowledge to be projected and allow for analytic engine to produce a join query that will take advantage of these relationships. The correlation metadata info is exported in the following way:

### Observability Correlation Example:

**Schema related:**
In JSON Schema, there is no built-in way to represent relationships directly between multiple schemas, like you would find in a relational database. However, you can establish relationships indirectly by using a combination of $id, $ref, and consistent property naming across your schemas. For example the [logs.schema](https://github.com/opensearch-project/opensearch-catalog/blob/main/schema/observability/logs/logs.schema) file contains the next $ref references for the traceId & spanId fields that belong to the traces.schema.
```
  ...   
    "traceId": {
      "$ref": "https://opensearch.org/schemas/observability/Span#/properties/traceId"
    },
    "spanId": {
      "$ref": "https://opensearch.org/schemas/observability/Span#/properties/spanId"
    },
  ...
```

We can observe that the traceId field is defined by referencing to the [Span](https://github.com/opensearch-project/opensearch-catalog/blob/main/schema/observability/traces/tracegroups.schema) schema and explicitly to the #/properties/spanId field reference location.

---

## Observability OpenTelemetry Demo
...
---

