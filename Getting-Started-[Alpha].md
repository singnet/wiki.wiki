Some of the following workflows are currently a little clumsy; we are working on a set of tools that will make these processes easier. For a detailed sequence diagram of these workflows, see [this](https://github.com/singnet/wiki/blob/master/img/sequence1.png).

## AI Service Owner/Creator
The following illustrates the steps necessary to accomplish some common tasks as an owner of a SingularityNET Alpha service
including how to create an Agent for your service and publish it onto the network.

While [creating an agent](#creating-an-agent) and providing a wallet for the Daemon to use to transact on the blockchain (by providing either a private key or an hdwallet mnemonic and index) are required to enable the full functionality of the SingularityNET Alpha, the Daemon can be run with a configuration that disables the blockchain. This may be ideal in situations where a developer wants to test the passthrough functionality of the Daemon without bootstrapping the blockchain aspects.

[Registering an agent](#registering-an-agent) is required to expose a given service on the Dapp, but is not otherwise required to run a fully-functional service on the SingularityNET Alpha.

### Running the Example Service and Daemon
See [these](https://github.com/singnet/alpha-service-example#with-singularitynet-daemon) instructions

### Running the Daemon with Your Own Service
The Daemon is currently implemented such that it will work as intended for any service that exposes JSON-RPC over an HTTP endpoint. 
You could either implement a Service in the language of choice or use our example as a template for creating a Python-based service.

Given a service running locally and listening for JSON-RPC on HTTP port 5001, follow these steps to get the daemon up and running with your service

1. (Prerequisite) Install [python 3.6.5+](https://www.python.org/downloads/)
2. Install snetd-alpha by running `pip3 install snetd-alpha` in your terminal
3. Create a daemon configuration file as described [here](https://github.com/singnet/alpha-service-example#singularitynet-daemon-configuration)
  - `PASSTHROUGH_ENDPOINT` should be set to `"http://127.0.0.1:5001"` and `PASSTHROUGH_ENABLED` should be set to `true` given the above assumption
  - `BLOCKCHAIN_ENABLED` should only be set to `true` if you plan on [creating an agent](#creating-an-agent) on the blockchain and providing the daemon with a wallet that it can use to transact on the blockchain by setting a valid `PRIVATE_KEY` or `HDWALLET_MNEMONIC` and `HDWALLET_INDEX`
4. Run `snetd --config-path <config_path>` where `<config_path>` is the path to your daemon configuration file

### Creating an Agent
Creating an agent requires issuing a transaction against the AgentFactory instance on the network. We aim to make this 
process more convenient in the future through the use of a CLI.
1. Navigate to [MyEtherWallet](https://www.myetherwallet.com/) in your browser
2. Select the Kovan network using the dropdown menu at the top right of the page
3. Click the "Contracts" tab in the navigation banner near the top of the page
4. Copy the AgentFactory instance address for the Kovan network from the singnet/alpha-blockchain [README](https://github.com/singnet/alpha-blockchain#deployed-contracts) and paste it into the "Contract Address" field of MyEtherWallet form
5. Copy the AgentFactory ABI from [this](https://github.com/singnet/alpha-blockchain/blob/master/build/contracts/AgentFactory.json) JSON file and paste it into the "ABI / JSON Interface" field of the MyEtherWallet form
6. Click the "Access" button
7. Select "createAgent" from the "Read / Write Contract" dropdown
8. Enter a desired price in AGI for utilizing your service. Note that a provided integer x is interpreted as x * 10^(-8) AGI
9. Enter the endpoint on which your daemon is listening for requests (e.g. "http://127.0.0.1:5000"; note that the protocol and port are required)
10. Select the desired method for accessing your wallet
11. Click the "WRITE" button
12. Click through the dialogues to confirm, sign, and submit your transaction, and then click your transaction hash to view your pending transaction
13. Once your transaction is mined, the page should look like [this](https://kovan.etherscan.io/tx/0xfcdc0c22c7f1044a02231d758966a3f74f0edfea2d356d0ea33efc51c740ccd7); the "Internal Transactions" tab contains a create_0 row whose "To" column is the address of your new Agent instance

### Registering an Agent
Registering an agent requires issuing a transaction against the Registry instance on the network. We aim to make this process 
more convenient in the future through the use of a CLI.
1. Navigate to [MyEtherWallet](https://www.myetherwallet.com/) in your browser
2. Select the Kovan network using the dropdown menu at the top right of the page
3. Click the "Contracts" tab in the navigation banner near the top of the page
4. Copy the Registry instance address for the Kovan network from the singnet/alpha-blockchain [README](https://github.com/singnet/alpha-blockchain#deployed-contracts) and paste it into the "Contract Address" field of MyEtherWallet form
5. Copy the Registry ABI from [this](https://github.com/singnet/alpha-blockchain/blob/master/build/contracts/Registry.json) JSON file and paste it into the "ABI / JSON Interface" field of the MyEtherWallet form
6. Click the "Access" button
7. Select "createRecord" from the "Read / Write Contract" dropdown
8. Enter a desired name for your service; note that this name must be globally unique
9. Enter the address for your Agent instance
10. Select the desired method for accessing your wallet
11. Click the "WRITE" button
12. Click through the dialogues to confirm, sign, and submit your transaction, and then click your transaction hash to view your pending transaction

## Consumer
The following illustrates the steps necessary to accomplish some common tasks as a consumer of SingularityNET services.

### Browsing Agents in the Registry
The easiest way to browse the Agents in the Registry is by using the Alpha DApp.
1. Navigate to the SingularityNET Alpha [dapp](http://alpha.singularitynet.io)
2. Browse through the list of registered Agents

### Calling a Service Using the Dapp
The DApp can currently only interact with services that match the API of the example service. This will change in the
future as we support a generic mechanism to declaratively describe a service's API. In the interim, steps [10, 13] are 
specific to the example service's input and output format.
1. Get [Ether](https://github.com/kovan-testnet/faucet) and [AGI](https://faucet.singularitynet.io/) on the Kovan network
2. Navigate to the SingularityNET alpha [dapp](http://alpha.singularitynet.io)
3. Click the "Create Job" button to the right of the "Alpha TensorFlow Agent"
4. Click the "Create Job Contract" button at the bottom of the "Job" pane
5. Unlock MetaMask and click the "SUBMIT" button in the "CONFIRM TRANSACTION" dialogue
6. Click the "Approve AGI Transfer" button at the bottom of the "Job" pane
7. Click the "SUBMIT" button in the "CONFIRM TRANSACTION" dialogue
8. Click the "Fund Job Contract" button at the bottom of the "Job" pane
9. Click the "SUBMIT" button in the "CONFIRM TRANSACTION" dialogue
10. Use the file uploader to upload an image of your choice
11. Click the "Call Agent API" button at the bottom of the "Job" pane
12. Click the "Sign" button in the "CONFIRM TRANSACTION" dialogue
13. View the predictions and confidences for the image classification in the "Job" pane

### Calling a Service Using the SDK
Coming soon.
