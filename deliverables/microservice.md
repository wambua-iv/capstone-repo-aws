## Microservice Context Definitions

Catalog context: contains product attributes, categories, descriptions, and pricing. 
  > Microservice support Argument: Requires caching layer strategies at the edge to allow for fast access from multiple geographies.

Cart context: includes short-lived customer data representing checkout intent. 
  > Microservice support Argument: intergration with Redis to create a micro service context to support  high write/update frequencies automatically.

Ordering and inventory Context: This core transaction implentation  handling order state transitions during a purchase lifecycle (e.g., Created, Validated, Paid, Fulfilled) and tracking physical or virtual stock allocation, location mapping, and real-time reservation processing to prevent overselling.
  > Microservice support Argument: It acts as the primary event producer during checkout.

Payment Context: Processes credit cards, gift cards, and third-party provider integrations. 
  > Microservice support Argument: need for interfacing with third  party payment provider securely creates a requirement for separation of concern  of the payment context.


API-gateway policies for the public APIs:

To enforce a Zero Trust Architecture, the API Gateway would serve as the central policy Enforcement point. ensuring that only authenticated and verified requests pass into the private subnets.

[Public Client]----(Request + JWT) ===> [API Gateway] (Signature Validation )---( Decoded Context ) ===> [ Microservices ]
  >  [Signature Validation]public  key set fetched from the identity provider's standard JSON  Web Key Set (JWKS) endpoint.








