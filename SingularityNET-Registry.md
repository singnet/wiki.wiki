# SingularityNET Registry

## Overview

The SingularityNET Registry is a smart contract on the Ethereum blockchain that stores Organizations, Services, and Type Repositories. Service developers use the Registry to expose information about their services to the outside world and consumers can use the Registry to find services to use. The [SingularityNET DApp](https://github.com/singnet/alpha-dapp) reads from the Registry to display services for discovery and demo purposes. The Registry also allows tagging of services and type repositories to enable searching and filtering.

The source, ABI, and deployment information for the Registry is located in the [singnet/platform-contracts](https://github.com/singnet/platform-contracts) repo.

## Data Model

The Registry stores four main pieces of data: Organizations, Services, Type Repositories, and Tags. It supports CRUD on all of these and contains a number of view functions for retrieving data.

### Organization
An Organization is an umbrella for Services to be grouped together and is the top of the Registry's data hierarchy. Service developers can (and should) register an Organization and then put all of their Services underneath it. 

Organizations have a name, an owner address, a collection of member addresses, a collection of Services, and a collection of Type Repositories. Services and Type Repositories registered under a given Organization are said to be owned by that Organization. The list of members is a primitive access management structure; members of an organization can do everything except change the organization owner and delete the organization.

### Service 
A Service record represents a single AI service and contains the necessary information for any consumer to call that AI service. 