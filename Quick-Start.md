# Quick Start

<!-- toc -->

- [Alpha](#alpha)
  * [Component Overview](#component-overview)
    + [Contracts](#contracts)
      - [AgentFactory ([code](https://github.com/singnet/alpha-blockchain/blob/master/contracts/AgentFactory.sol))](#agentfactory-codehttpsgithubcomsingnetalpha-blockchainblobmastercontractsagentfactorysol)
      - [Agent ([code](https://github.com/singnet/alpha-blockchain/blob/master/contracts/Agent.sol))](#agent-codehttpsgithubcomsingnetalpha-blockchainblobmastercontractsagentsol)
      - [Registry ([code](https://github.com/singnet/alpha-blockchain/blob/master/contracts/Registry.sol))](#registry-codehttpsgithubcomsingnetalpha-blockchainblobmastercontractsregistrysol)
      - [Job ([code](https://github.com/singnet/alpha-blockchain/blob/master/contracts/Job.sol))](#job-codehttpsgithubcomsingnetalpha-blockchainblobmastercontractsjobsol)
    + [Daemon ([code](https://github.com/singnet/alpha-daemon))](#daemon-codehttpsgithubcomsingnetalpha-daemon)
    + [Dapp ([code](https://github.com/singnet/alpha-dapp))](#dapp-codehttpsgithubcomsingnetalpha-dapp)
    + [Service ([example code](https://github.com/singnet/alpha-service-example))](#service-example-codehttpsgithubcomsingnetalpha-service-example)
  * [Workflows](#workflows)
    + [Service Owner Workflows](#service-owner-workflows)
      - [Running the Example Service](#running-the-example-service)
      - [Running the Daemon](#running-the-daemon)
      - [Running Your Own Service](#running-your-own-service)
      - [Creating an Agent](#creating-an-agent)
      - [Registering an Agent](#registering-an-agent)

<!-- tocstop -->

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

### Workflows
Some of the following workflows are currently a little clumsy; we are working on a set of tools that will make these processes easier.

#### Service Owner Workflows
The following illustrate the steps necessary to accomplish some common tasks as a service owner.

##### Running the Example Service

##### Running the Daemon

##### Running Your Own Service

##### Creating an Agent
Creating an agent requires issuing a transaction against the AgentFactory instance on the network. We aim to make this process more convenient in the future through a CLI.
1. Navigate to [MyEtherWallet](https://www.myetherwallet.com/) in your browser
2. Select the desired network using the dropdown menu at the top right of the page
3. Click the "Contracts" tab in the navigation banner near the top of the page
4. Copy the AgentFactory instance address for the desired network from the singnet/alpha-blockchain [README](https://github.com/singnet/alpha-blockchain#deployed-contracts) and paste it into the "Contract Address" field of MyEtherWallet form
5. Copy the AgentFactory ABI from [this](https://github.com/singnet/alpha-blockchain/blob/master/build/contracts/AgentFactory.json) JSON file and paste it into the "ABI / JSON Interface" field of the MyEtherWallet form
6. Click the "Access" button
7. Select "createAgent" from the "Read / Write Contract" dropdown
8. Enter a desired price in AGI for utilizing your service. Note that a provided integer x is interpreted as x * 10^(-8) AGI
9. Enter the endpoint on which your daemon is listening for requests (e.g. "http://127.0.0.1:5000"; note that the protocol and port are required)
10. Select the desired method for accessing your wallet
11. Click the "WRITE" button
12. Click through the dialogues to confirm, sign, and submit your transaction, and then click your transaction hash to view your pending transaction
13. Once your transaction is mined, the page should look like [this](https://kovan.etherscan.io/tx/0xfcdc0c22c7f1044a02231d758966a3f74f0edfea2d356d0ea33efc51c740ccd7); the "Internal Transactions" tab contains a create_0 row whose "To" column is the address of your new Agent instance

##### Registering an Agent
Registering an agent requires issuing a transaction against the Registry instance on the network. We aim to make this process more convenient in the future through a CLI.
1. Navigate to [MyEtherWallet](https://www.myetherwallet.com/) in your browser
2. Select the desired network using the dropdown menu at the top right of the page
3. Click the "Contracts" tab in the navigation banner near the top of the page
4. Copy the Registry instance address for the desired network from the singnet/alpha-blockchain [README](https://github.com/singnet/alpha-blockchain#deployed-contracts) and paste it into the "Contract Address" field of MyEtherWallet form
5. Copy the Registry ABI from [this](https://github.com/singnet/alpha-blockchain/blob/master/build/contracts/Registry.json) JSON file and paste it into the "ABI / JSON Interface" field of the MyEtherWallet form
6. Click the "Access" button
7. Select "createRecord" from the "Read / Write Contract" dropdown
8. Enter a desired name for your service; note that this name must be globally unique
9. Enter the address for your Agent instance
10. Select the desired method for accessing your wallet
11. Click the "WRITE" button
12. Click through the dialogues to confirm, sign, and submit your transaction, and then click your transaction hash to view your pending transaction
