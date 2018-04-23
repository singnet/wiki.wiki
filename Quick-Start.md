# Quick Start

## Alpha

### Components

#### Contracts
The following contracts (in combination with the SingularityNET ERC-20 token) comprise the on-chain components of the alpha SingularityNET implementation.

##### AgentFactory ([code](https://github.com/singnet/alpha-blockchain/blob/master/contracts/AgentFactory.sol))
* Network singleton (one instance per network)
* Creates all Agent instances on the network
* Maintains a list of all Agent instances that have been created

##### Agent ([code](https://github.com/singnet/alpha-blockchain/blob/master/contracts/Agent.sol))
* Service singleton (one instance per service)
* Creates all Job instances associated with a given service on the network
* Authority on the current price of each service invocation
* Authority on the current endpoint for the service
* Maintains an index of all Job instances that have been created for the given service
* Exposes events that are utilized by the daemon to track Job state
* Daemon's primary callee for blockchain interactions and transactions (e.g. validateJobInvocation, completeJob)

##### Registry ([code](https://github.com/singnet/alpha-blockchain/blob/master/contracts/Registry.sol))
* Network singleton
* Maintains a mapping from name to Agent instance addresses
* Name records are claimed on a first-come-first-serve basis
* Name records can be updated or permanently deprecated by owner
* Exposes listRecords function that is utilized by the dapp to display and interact with named services
* Not strictly required; a consumer can interact with a service using a known Agent instance address

##### Job ([code](https://github.com/singnet/alpha-blockchain/blob/master/contracts/Job.sol))
* One instance per service invocation
* Acts as escrow for payment for the given service invocation
* Authority on the price for the given service invocation
* Consumer's primary callee for blockchain interactions and transactions (e.g. fundJob)

#### Dapp ([code](https://github.com/singnet/alpha-dapp))

#### Daemon ([code](https://github.com/singnet/alpha-daemon))

#### Service ([example code](https://github.com/singnet/alpha-service-example))