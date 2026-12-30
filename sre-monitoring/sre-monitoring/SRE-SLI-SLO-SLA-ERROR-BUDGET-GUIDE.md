# SRE SLI, SLO, SLA and Error Budget Guide

## 1. Introduction

Reliability is the ability of a system to provide its expected functionality consistently.

SRE teams use SLI, SLO, SLA, and Error Budgets to measure and manage service reliability.

## 2. What is SLI?

SLI stands for Service Level Indicator.

It is a measurable metric that indicates service performance or reliability.

Common SLIs:

- Availability
- Request success rate
- Response latency
- Error rate
- Throughput

Example:

If 9,900 out of 10,000 requests succeed:

SLI = (Successful requests / Total requests) × 100

SLI = (9,900 / 10,000) × 100

SLI = 99%

## 3. What is SLO?

SLO stands for Service Level Objective.

It is the reliability target defined for an SLI over a specific time period.

Example:

- Service availability target: 99.9%
- Measurement period: 30 days

This means the target is to successfully serve 99.9% of eligible requests during that period.

## 4. What is SLA?

SLA stands for Service Level Agreement.

It is a formal agreement between a service provider and customer defining service expectations and consequences if commitments are not met.

Example:

A service provider may offer a 99.9% monthly availability commitment with defined service credits for eligible outages.

## 5. Difference Between SLI, SLO, and SLA

| Term | Meaning | Example |
|---|---|---|
| SLI | Actual measurement | 99.95% availability |
| SLO | Internal reliability target | 99.9% availability |
| SLA | Customer agreement | 99.9% availability commitment |

## 6. What is an Error Budget?

An Error Budget is the amount of unreliability allowed by an SLO.

Formula:

Error Budget = 100% - SLO

Example:

SLO = 99.9%

Error Budget = 100% - 99.9%

Error Budget = 0.1%

For a 30-day period:

30 days × 24 hours × 60 minutes = 43,200 minutes

Allowed downtime equivalent:

43,200 × 0.001 = 43.2 minutes

Therefore, a 99.9% availability SLO allows approximately 43.2 minutes of unavailability in a 30-day period, assuming time-based availability measurement.

## 7. Availability Calculation

Formula:

Availability = (Total Time - Downtime) / Total Time × 100

Example:

Total measurement time = 1,000 minutes

Downtime = 5 minutes

Availability = (1,000 - 5) / 1,000 × 100

Availability = 99.5%

## 8. Common Availability Targets

| Availability | Approximate downtime per 30 days |
|---|---:|
| 99% | 7 hours 12 minutes |
| 99.9% | 43 minutes 12 seconds |
| 99.95% | 21 minutes 36 seconds |
| 99.99% | 4 minutes 19 seconds |

These are approximate values for a 30-day period.

## 9. Prometheus SLI Examples

### Request success ratio

Assume the application exposes `http_requests_total` with a `status` label.

```promql
sum(rate(http_requests_total{status=~"2.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

This calculates the proportion of successful HTTP 2xx requests over the selected time window.

### Request error ratio

```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

This measures the proportion of HTTP 5xx responses.

### Request latency

If the application exposes a Prometheus histogram named `http_request_duration_seconds_bucket`:

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

This estimates the 95th percentile request latency.

Note: These queries require application metrics with the specified names and labels. They are examples, not metrics already verified in the beginner monitoring setup.

## 10. Error Budget Management

When the error budget is healthy:

- Continue planned feature releases.
- Maintain reliability monitoring.
- Review service performance.

When the error budget is nearly exhausted:

- Review recent incidents.
- Prioritize reliability improvements.
- Reduce risky releases where appropriate.
- Improve testing and deployment safety.

When the error budget is exhausted:

- Follow the organization's agreed release policy.
- Prioritize restoring reliability.
- Review outstanding corrective actions.

## 11. Practical SRE Example

Scenario:

An application has a 99.9% monthly availability SLO.

During the month:
- Measurement period: 30 days
- Allowed downtime: 43.2 minutes
- Actual downtime: 20 minutes

Remaining downtime budget:

43.2 - 20 = 23.2 minutes

The remaining error budget is approximately 53.7% of the original budget.

## 12. Interview Questions

### Q1. What is an SLI?
A measurable indicator of service reliability, such as availability, latency, or request success rate.

### Q2. What is an SLO?
A target value for an SLI over a defined measurement period.

### Q3. What is an SLA?
A formal agreement between a provider and customer defining service commitments.

### Q4. What is an error budget?
The permitted amount of unreliability under an SLO.

### Q5. What happens when the error budget is exhausted?
The team follows its reliability policy, typically prioritizing reliability improvements and reducing risky releases.

### Q6. What is the difference between availability and latency?
Availability measures whether the service is usable. Latency measures how long it takes to respond.

### Q7. Why are SLOs important?
They provide measurable reliability targets and help teams balance feature delivery with system stability.

## 13. Project Documentation Status

This document provides SRE reliability concepts, formulas, Prometheus query examples, and interview preparation.

The calculations are illustrative. Actual project SLOs require verified application metrics and an agreed measurement methodology.

**End of SRE SLI, SLO, SLA and Error Budget Guide**
