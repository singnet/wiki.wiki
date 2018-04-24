* [Quick Start](#quick-start)
   * [Alpha](#alpha)
      * [Component Overview](#component-overview)
         * [Contracts](#contracts)
            * [AgentFactory (<a href="https://github.com/singnet/alpha-blockchain/blob/master/contracts/AgentFactory.sol">code</a>)](#agentfactory-code)
            * [Agent (<a href="https://github.com/singnet/alpha-blockchain/blob/master/contracts/Agent.sol">code</a>)](#agent-code)
            * [Registry (<a href="https://github.com/singnet/alpha-blockchain/blob/master/contracts/Registry.sol">code</a>)](#registry-code)
            * [Job (<a href="https://github.com/singnet/alpha-blockchain/blob/master/contracts/Job.sol">code</a>)](#job-code)
         * [Daemon (<a href="https://github.com/singnet/alpha-daemon">code</a>)](#daemon-code)
         * [Dapp (<a href="https://github.com/singnet/alpha-dapp">code</a>)](#dapp-code)
         * [Service (<a href="https://github.com/singnet/alpha-service-example">example code</a>)](#service-example-code)

# Quick Start

## Alpha

### Component Overview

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

#### Daemon ([code](https://github.com/singnet/alpha-daemon))
* Associated with a given Agent instance on the network and a given wallet to use for transacting on the blockchain
* Acts as liaison between consumer and service
* Passes requests through to service if they are accompanied by a valid Job instance address and consumer signature (valid meaning the Job instance is in the FUNDED state and the signature validates against the Job instance address)
* Completes each service invocation on-chain after returning service's response (updating Job instance state to COMPLETED and transferring AGI from the Job instance to the service owner)
* Utilizes events emitted from Agent instance to maintain a local cache of known Job instances associated with this service and their states

#### Dapp ([code](https://github.com/singnet/alpha-dapp))
* Provides a user interface for exploring the list of named services in the registry
* Enables interaction with the example service using MetaMask and the known API schema of the example service

#### Service ([example code](https://github.com/singnet/alpha-service-example))
* Services consumer's requests passed through by the daemon
* Need not be aware of the blockchain for any reason
