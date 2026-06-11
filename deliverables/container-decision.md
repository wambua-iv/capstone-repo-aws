
| Metric       | Virtual Machine | Managed k8s |  Serverless containers |
| ------------ | --------------- | ----------- | ---------------------- |
| Operational requirement |OS maintenance is customer responsibility. Patching and  runtime updates|Though cluster management is handled by the provider there is need for an understanding of kubernetes | Infrastructure abstraction takes  the underlying node patching and scaling responsibility to the provider |
| Scaling     | Minutes required to provision and boot cold VM instances into a target auto-scaling cluster. | Highly reactive pod scaling (seconds) utilizing Horizontal Pod Autoscaling (HPA). | Rapid horizontal scale-out based directly on incoming HTTP request volume thresholds. |
| Cost efficiency | There is a risk of over-paying beacuase of overprovisioning to accommodate traffic spikes | For a small deployment basesline the cost of cluster management outweighs the benefits of a kubernetes cluster |  
Payment is done for resources consumed. Scaling benefits ensures resources are provisioned only when in use. |
