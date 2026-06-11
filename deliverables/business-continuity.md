

| Metric  | Target Specification |  Support |
| ------- | -------------------- | -------- |
| Recovery Time Objective (RTO) |  < 15 minutes |Prevents breaking of external supply chain agreements, allowing for services to be reinstated before causing disruption of dstribution logistics |
| Recovery Point Objective (RPO) | 0 seconds Zero Data loss |
Transactional data loss would result in a financial loss to the business in reimbusing customer missing transactions or create lack of trust in the business if customer data is lost |


### DR Strategy

**Warm Standby** architecture split across a primary active region and a secondary standby region,allows for minimizing infrastructure costs and ensuring a strict adherence to the 15 minute RTO .

**A synchronous cross region replication** for the database and data tier for zero RPO, the cost of active replication is covered by not lossing data.

**Failover Automation**  for regional outage, health-check probes alerts for global DNS routing layer, Ingress traffic near instant divert to the secondary region, while automated Infrastructure-as-Code to ensure ease of repeatability of the infrastructure deployment. 

### Automated Remediation Playbooks

```mermaid
sequenceDiagram
    participant CloudWatch
    participant K8s API
    participant Compute
    CloudWatch->> K8s API: Alert High CPU Usage 85%
    K8s API -->> Compute : Add Replica Count
    Compute -->> CloudWatch: Update Monitoring API
```


```mermaid
sequenceDiagram
    participant Ingress Load Balancer
    participant Control Plane
    participant Fault Node App
    Ingress Load Balancer ->> Control Plane: Probe Fails 5xx response
    Ingress Load Balancer ->> Control Plane: Evict Node from Routing
    Control Plane -->> Fault Node App: Terminate & Respawn pod
    Fault Node App -->> Ingress Load Balancer: Update Lifecycle to add new pod
```