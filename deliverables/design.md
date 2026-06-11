| Workload         | Production Blueprint |  Rationale                                                  |
|----------------- | ------------------------------- | ----------------------------------------------------------- |
Web tier           | Auto Scaling Group C family ec2 | The compute optimized instances of the C family ec2 will  handle the compute intensive nature of HTTP, while Auto Scaling groups would facilitate handling traffic spikes |
Nightly Batch Jobs |Serverless Compute: AWS Batch    | Provides a long running compute jobs that can run for long hours if needed, taking advantage of Spot instances, and custom hardware. Support for multi step jobs |
Internal ERP Tool  |Single Zone General purpose ec2. | General-purpose (m family) instances to server  compute/memory requirements for administrative functions predictably.|
