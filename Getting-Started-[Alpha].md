For a detailed sequence diagram of these workflows, see [this](https://github.com/singnet/wiki/blob/master/img/sequence1.png).

## AI Service Owner/Creator
The following illustrates the steps necessary to accomplish some common tasks as an owner of a SingularityNET Alpha service
including how to create an Agent for your service and publish it onto the network.

While [creating an agent](#creating-an-agent) and providing a wallet for the Daemon to use to transact on the blockchain (by providing either a private key or an hdwallet mnemonic and index) are required to enable the full functionality of the SingularityNET Alpha, the Daemon can be run with a configuration that disables the blockchain. This may be ideal in situations where a developer wants to test the passthrough functionality of the Daemon without bootstrapping the blockchain aspects.

[Registering an agent](#registering-an-agent) is required to expose a given service on the Dapp, but is not otherwise required to run a fully-functional service on the SingularityNET Alpha.

### Running the Example Service and Daemon
See [these](https://github.com/singnet/alpha-service-example#with-singularitynet-daemon) instructions

### Running the Daemon with Your Own Service
The Daemon is currently implemented such that it will work as intended for any service that exposes JSON-RPC over an HTTP endpoint. 
A developer can implement a service in the language of choice or use our example as a template for creating a Python-based service.

Given a service running locally and listening for JSON-RPC on HTTP port 5001, follow these steps to run the Daemon with your service

1. (Prerequisite) Install [python 3.6.5+](https://www.python.org/downloads/)
2. Install snetd-alpha by running `pip3 install snetd-alpha` in your terminal
3. Create a daemon configuration file as described [here](https://github.com/singnet/alpha-service-example#singularitynet-daemon-configuration)
  - `PASSTHROUGH_ENDPOINT` should be set to `"http://127.0.0.1:5001"` and `PASSTHROUGH_ENABLED` should be set to `true` given the above assumption
  - `BLOCKCHAIN_ENABLED` should only be set to `true` if you plan on [creating an agent](#creating-an-agent) on the blockchain and providing the Daemon with a wallet that it can use to transact on the blockchain by setting a valid `PRIVATE_KEY` or `HDWALLET_MNEMONIC` and `HDWALLET_INDEX`
4. Run `snetd --config-path <config_path>` where `<config_path>` is the path to your daemon configuration file

### Creating an Agent
1. (Prerequisite) Install [python 3.6.5+](https://www.python.org/downloads/)
2. Install snet-cli by running `pip3 install snet-cli` in your terminal
3. Create an agent by running `snet agent-factory create-agent <price> <endpoint>` in your terminal where `<price>` is the desired price for interacting with your service (a provided integer x is interpreted as x * 10^-8 AGI), and `<endpoint>` is the endpoint on which your daemon is listening for requests (protocol and port are required)
4. Take note of the AgentCreated event output which contains the address of your newly-created agent
5. If this is your first time using snet-cli, you will be walked through an interactive process for setting up an identity whose account will sign blockchain requests (and be the owning account of the agent)

### Registering an Agent
1. (Prerequisite) Install [python 3.6.5+](https://www.python.org/downloads/)
2. Install snet-cli by running `pip3 install snet-cli` in your terminal
3. Register your agent by running `snet registry create-record <name> <agent_address>` where `<name>` is the desired name for your agent (this must be unique within the registry) and `<agent_address>` is the address of your agent contract
4. If this is your first time using snet-cli, you will be walked through an interactive process for setting up an identity whose account will sign blockchain requests (the account which registers an agent must be the owning account of the agent)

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
1. (Prerequisite) Get [Ether](https://github.com/kovan-testnet/faucet) and [AGI](https://faucet.singularitynet.io/) on the Kovan network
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

### Calling a Service Using the CLI
1. (Prerequisite) Install [python 3.6.5+](https://www.python.org/downloads/)
2. (Prerequisite) Get [Ether](https://github.com/kovan-testnet/faucet) and [AGI](https://faucet.singularitynet.io/) on the Kovan network
3. Install snet-cli by running `pip3 install snet-cli` in your terminal
4. (Option 1) Find a service to call by listing the registry records:
   1. List the registry records by running `snet registry list-records`
   2. Select an agent from the list and run `snet set current_agent_at <agent_address>` where `<agent_address>` is the address of your selected agent
5. (Option 2) Select an agent from the registry using a registered name:
   1. Select the agent by running `snet registry query <name>` where `<name>` is the registered name of your desired agent (e.g. "Alpha TensorFlow Agent")
6. (Option 3) Set an agent using a known address
   1. Set the agent address by running `snet set current_agent_at <agent_address>` where `<agent_address>` is the known address of your desired agent
7. If this is your first time using snet-cli, you will be walked through an interactive process for setting up an identity whose account will sign blockchain requests (this account will pay for the service invocation in AGI)
8. Call the service by running `snet client call <method> <params>` where `<method>` is the desired method name exposed by the service (e.g. "classify" for the Alpha TensorFlow Agent), and `<params>` is a serialized JSON object containing the key-value pairs corresponding with the parameters expected by the target method (e.g. '{"image_type": "jpg", "image": <base_64_encoded_jpeg>}' for the Alpha TensorFlow Agent)

