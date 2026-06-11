Service Level Indicators
				             Total valid requests 
	Availability = 	-----------------------------
				             Total number of requests

	Latency = 		percentage to request with over 100ms latency


| Metric |SLO threshold | Application Boundary |
| ------ |------------- | -------------------- | 
| Availability | >= 99.9% | Successful transcattion processing without server side errors (5xx)[about 999 success rate of every 1000 transaction workload]|
| Latency | =< 100ms (P95) | Have 95% percent of purchase transaction having a round trip of less the 100ms |

Error Budgets:
	Availability = 100% - 99.9% in a month
			0.1% of 43200 minutes
			43.2 minutes of permisible downtime in a month

	Latency = 100% - 95% transcations breaching 100ms latency
			5% of transcations with over 100ms latency



#### Alert policies with noise-reduction
	
 	Alert Aggregation: Alerts are grouped by service and environment instead of generating 	separate notifications for individual resources. 
	Muting upstream failures: if an upstream service is dependent on a failed service, silence 	error from the upstream resources, preventing attention fatigue over multiple cascading 	errors 

#### Escalation Path 

 	Alert triggers =>  Tier 1: Primary On-Call SRE  Receive an automated alert notification 	via 	voice/SMS dispatch.
	No ACK within 10 Mins => Tier 2: Secondary / Lead Engineer - auto-escalation to the 	secondary engineer if no acknowlegdement in 10 minutes
	
	No ACK within 15 Mins => Tier 3: Incident Commander/ Tech Director - If the incident 	remains unacknowledged, it triggers a critical breach alert to the VP of Technology and the 	Principal Architect. 
