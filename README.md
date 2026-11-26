# metrics-opentelemetry

[![Rust](https://github.com/DoumanAsh/metrics-opentelemetry/actions/workflows/rust.yml/badge.svg)](https://github.com/DoumanAsh/metrics-opentelemetry/actions/workflows/rust.yml)
[![Crates.io](https://img.shields.io/crates/v/metrics-opentelemetry.svg)](https://crates.io/crates/metrics-opentelemetry)
[![Documentation](https://docs.rs/metrics-opentelemetry/badge.svg)](https://docs.rs/crate/metrics-opentelemetry/)
[![dependency status](https://deps.rs/crate/metrics-opentelemetry/0.24033.1/status.svg)](https://deps.rs/crate/metrics-opentelemetry/0.24033.1)

[OpenTelemetry](https://crates.io/crates/opentelemetry) integration for [metrics](https://crates.io/crates/metrics).

MSRV 1.85

## Versioning

This crate version scheme is as following: `0.<metrics><otel>.X`

- `metrics` - Will always match supported `metrics` version. Current is `0.24`
- `otel` - Will always match supported `opentelemetry` version. Current version is `0.33`

## Usage

Example of initialization using in memory exporter

```rust
use core::time;

use metrics_opentelemetry::{metrics, OpenTelemetryMetrics, OpenTelemetryRecorder};
use metrics_opentelemetry::opentelemetry::metrics::MeterProvider;
use opentelemetry_sdk::metrics::{InMemoryMetricExporter, PeriodicReader, SdkMeterProvider};
use opentelemetry_sdk::metrics::data::{MetricData, AggregatedMetrics, ResourceMetrics};

let exporter = InMemoryMetricExporter::default();
let reader = PeriodicReader::builder(exporter.clone()).with_interval(time::Duration::from_millis(100)).build();
let provider = SdkMeterProvider::builder().with_reader(reader).build();
let meter = provider.meter("app");
let metrics = OpenTelemetryMetrics::new(meter);
let recorder = OpenTelemetryRecorder::new(metrics);

// After installing recorder you're good to use `metrics` crate
metrics::set_global_recorder(recorder);

metrics::describe_counter!("requests_total", metrics::Unit::Count, "Total number of requests");
let get_requests = metrics::counter!("requests_total", "method" => "GET", "status" => "200");
let post_requests = metrics::counter!("requests_total", "method" => "POST", "status" => "201");

get_requests.increment(1);
post_requests.increment(2);
```

### metrics discrepancies

When using counters, OTEL instrumentation does not allow decrementing current value of the
counter.

When attempting to set absolute value below current value, it will not take effect and value shall remain the same (the latest highest value available)

### Datadog usage

When using OTEL receiver on Datadog it is recommended to configure OTEL SDK to use [Delta](https://docs.rs/opentelemetry_sdk/0.33.1/opentelemetry_sdk/metrics/enum.Temporality.html#variant.Delta) temporality which is what datadog's dogstatsd metrics system uses.

### Recommended setup

For my personal needs I created [tracing-opentelemetry-setup](https://crates.io/crates/tracing-opentelemetry-setup) to simplify setting up tracing and metrics via OTEL SDK in one crate.

`metrics-opentelemetry` is used in [with_metrics](https://docs.rs/tracing-opentelemetry-setup/latest/tracing_opentelemetry_setup/builder/struct.Builder.html#method.with_metrics) returning [metrics recorder](https://docs.rs/metrics/0.24.6/metrics/trait.Recorder.html) to install recorder that sends data points via OTEL SDK.
