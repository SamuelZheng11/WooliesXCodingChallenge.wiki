## Logging and Tests
Currently, this project does not have logging or unit/integration tests, Given more time TDD could have been performed and different levels of logging could have also been set up, but due to the time constraints, I was not able to do this.

## Token and URL Storage
Under normal circumstances, the resource URL would have been stored in something like Appsettings.json and retrieved from there. Like-wise with the participant `token` on Azure KeyVault. However, due to time constraints and connectivity issue I had with the KeyVault, they were stored in the repository

## API Fault Tolerance
I would have liked to introduce more error checking on the /trolleyTotal API. Null checks, Negative values, Use of products in specials with no price, Items in the trolley which do not have product listing for it, etc. At the time of development, I was concerned with solving the immediate issues hence the more traditional approach to development. Under normal circumstances I would have like to plan out the inputs and outputs then develop the endpoints using TDD to cover the previously mentioned cases. (Returning different 4xx responses)

In an ideal world, I would also like to have added a schema validator on each HTTP handler returning code 409 in the event that the payload/request is malformed.

## Branching and Merge Strategies
Under normal development environment, I would **NEVER** push directly onto master, instead of creating PRs for each feature change I make (that's why there is a `[JOB_NUMBER]` tag on each of the feature commits).

## Microservices & Cost-Effective Scalability
For the purposes of the assessment, I have put everything in one repository, as it makes it easier to see all the artefacts together. In practice (if I didn't use functions) I would have split each exercise into its own domain (each domain has their own service as they are all touching different domains, Ordering, Browsing, Authentication & Authorisation), ensuring that the only time resources are allocated is when that resource needs to be used (i.e. we do not have idle resources for the /api/user endpoint if the system upscales to accommodate high load for /api/trolleyTotal). I would then have an API Gateway (and potentially CDN's) out the front to service different requests, help performance via caching of static data and provide some help with DDOS attacks.