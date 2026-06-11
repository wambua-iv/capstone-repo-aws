```mermaid
flowchart TB
￼id1(Telemetery Ingress)--> id2(AI Detection Engine)
	id1 --> id3(Predictive Log Insights) 
    id2 --> id4
    id3 --> id4(Intelligent Log Monitoring/ Root Cause Analysis Systems)
    id4 --> id5(Augumented AI momnitoring System )
```

Augmenting the metric-driven human defined alert thresholds by overlaying a statistical anaomly detectction and log-insight machine learning directly into the directly into the telementry pipeline to accelerate Root Cause Analysis
The AI monitoring system pulls data from the real time telemetry system not to affect latency to the core application.


### Modelling AI behaviour

	Anomaly Detection to detect false positives, predicting regular e-commerce patterns like 	more increased holiday ingress traffic and differentiate with actual errors 

	Predictive Log Insights, ingested logs are tokenized, newly collected logs are compared to 	already existing tokens to check for deviations.

 Cross domain Correlation and Intelligent RCA systhesis: AI can be utilized to correlate information across service domains and microservices using timestamps to trace dependancy failure 

### MLOps-readiness plan for a demand-forecasting model:

	Data Lifecycle: collection of data from historical Meridian cold data from cold storage (AWS S3 Data Lake),  this can allow for compressin of modelling data and batch processing