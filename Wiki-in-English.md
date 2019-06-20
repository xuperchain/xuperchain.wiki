## 1.1 Introduction
XuperUnion is the first open source project under the Xuperchain system and the underlying solution for building a super union network. Its main feature is high performance. Through the creative XuperModel model, it implements the parallel execution and verification of smart contracts. Through the self-developed WASM virtual machine, it achieves the ultimate optimization at the instruction set level. In terms of architecture, its pluggable design allows users to easily select the solution that suits their business scenario. With the unique XuperBridge technology, multi-language virtual machines can be plugged in to support a rich contract development language. In terms of network capabilities, XuperUnion has the ability to deploy globally, communication between nodes is based on encrypted P2P network, supports large-scale nodes, and the underlying ledger supports fork management, automatic convergence consistency, and TDPOS algorithm ensures rapid consensus under large-scale nodes. . In terms of account security, XuperUnion has a built-in multiple private keys protected account system that supports flexible strategies such as weight accumulation and set operations.

## 2.1 Concepts
XuperUnion is designed with a modular plug-in design that features high performance, security, high scalability, multi-language development, smart contracts and flexibility.

## 2.2 Super Node
In the actual network, the entity of the super node can be an organization, a company or a government department, and the external presentation is a node. The internal is a distributed network capability, and the super node participates in the accounting right competition to ensure the efficiency of the whole network operation. Utilize supercomputer and distributed architecture, break through the single machine limitation, solve the blockchain network computing power and storage problems, and make the node have unlimited computing power and storage power.

### 2.2.1 Storage 
SuperNodes store complete information on all historical transactions, and how to support PB-level capacity is very challenging.

XuperUnion's underlying KV storage engine has the following main features:

 - Transactional table system: flattening by prefix encoding, support for multi-chain + multi-table, and guarantee atomicity of cross-chain transactions;
 - Multi-disk technology: realizes the virtual mapping layer of KV storage engine to the underlying file system, supports single-machine multi-disk storage, and supports large-capacity data storage;

### 2.2.2 Computing
Under the non-POW consensus mechanism, the main computational load of the supernode is transaction up-chain and contract execution. Many blockchain software implements the execution of the transaction and the execution of the contract serially. The optimization to the extreme can only use a single core, and the utilization of hardware is very low. Super nodes use a combination of multi-core parallel computing and distributed computing to improve computational efficiency.
 - Multi-core parallel computing: XuperUnion constructs N DAGs for transactions to be packaged through smart contract dependencies. Each DAG's trading and contract execution runs on multiple CPU cores in parallel. Nodes with no path dependencies inside DAG can also be executed in parallel, which can maximize CPU utilization and break the system throughput bottleneck. Parallel chain and reversible sidechain techniques can also effectively utilize multicore concurrency;
 - Distributed Computing: XuperUnion builds a distributed scheduling cluster for future transaction execution. In-chain parallel transactions and multi-chain transactions can be distributed to the scheduling cluster to take advantage of the scalability of distributed computing.

## 2.3 Intra-chain parallelism
The implementation of the lower blockchain technology is to package everything and execute it sequentially. As smart contracts become more complex, high concurrency will be difficult to achieve if smart contracts are executed sequentially. Sequential execution of smart contracts does not take full advantage of multi-core and distributed computing power, resulting in wasted resources.
XuperUnion mines the interdependent things in the contract into DAG diagrams for easy execution. Control the concurrency of transactions based on the generated DAG graph, maximize resource utilization, and improve contract efficiency.

## 2.4 XuperModel
The reason why XuperUnion can support parallelism within the contract chain is due to its underlying self-developed XuperModel data model. XuperModel is a versioned storage model that supports read and write set generation. This model is an evolution of the Bitcoin utxo model. In Bitcoin's utxo model, each transaction needs to reference the output of the earlier transaction in the input field to prove the source of the funds. Similarly, in the XuperModel, the data read by each transaction needs to reference the data written by the previous transaction. In the XuperModel, the input to the transaction represents the data source that was read during the execution of the smart contract, which is the output source of the transaction. The output of the transaction represents the data that the transaction writes to the state database, which will be referenced when future transactions execute smart contracts, as shown in the following figure:

![XuperModel](https://imgsa.baidu.com/forum/w%3D580/sign=b6ed67bcb699a9013b355b3e2d940a58/4f0e422bc65c1038fa9e756abc119313b17e8912.jpg)

In order to get the read-write set of the contract at runtime, the XuperModel provides a smart cache for each contract that is pre-executed. The cache is read-only to the state database, which generates read-write sets and results for pre-execution of contracts. When the contract is validated, the verification node initializes the cache instance based on the transaction content. The node will execute the contract again, but at this point the contract can only read data from the read set. Similarly, write data will also take effect in the write set. When the verification of the generated write set and the write set carried by the transaction are consistent, the contract verification is passed, and the transaction is written into the ledger. The principle of the cache is as follows. The left part of the figure is the schematic diagram of the contract pre-execution, and the right part is the contract verification. Schematic diagram:

![XuperModelCache](https://imgsa.baidu.com/forum/w%3D580/sign=43f93601a7014c08193b28ad3a7a025b/9374b15d10385343512f3c899d13b07ecb808812.jpg)

## 2.5 XuperBridge
XuperBridge provides a unified chain access interface for all contracts. It is similar in abstract way to the Linux kernel corresponding to the application, the kernel code is a copy, and the application can be implemented in various languages, such as go, c. Analogy to contract is the function of various contracts, such as KV access, QueryBlock, QueryTx, etc. These requests are executed by communicating with xchain, so that the various contract virtual machines implemented on them need only be purely stateless. Contract code execution.
![XuperBridge](https://imgsa.baidu.com/forum/w%3D580/sign=6afae5fbf8246b607b0eb27cdbfa1a35/414fe7ee76c6a7ef1ae8138ef3faaf51f2de6628.jpg)


## 3.1 Compilation of XuperUnion
### 3.1.1 Preparing the environment
* Install go language compilation environment, version is 1.12 or higher
  * Download address: [@golang](https://golang.org/dl/)
* Install git
  * Download address: [@git](https://git-scm.com/download)
* Install g++
  * Version requires g++4.8.2 or higher

### 3.1.2 Compilation steps
* Use git to download the source to the local
  * git clone xchain address
* Excuting an order
```bash
Cd github.com/xuperchain/xuperunion
Make
```
  * Get output xchain and xchain-cli

## 3.2 Single node network

### 3.2.1 Starting a test network for single-node simulation
#### 3.2.1.1 Getting compiled output
In the current directory:
The main directories are data, logs, conf, plugins, and the binary files are xchain, xchain-cli, and wasm2c.

#### 3.2.1.2 Creating a directory
Directory name|function|remarks
-----|:--:|---:
Node/|root node directory|
-----/conf|xchain.yaml: configuration information of the xchain service, plugins.conf: configuration information of the plugin | prevent conflicts, modify the port number as needed during deployment
-----/data|Data storage directory, Genesis block information, and examples of consensus and contract|
-----/-----/blockchain|book directory|
-----/-----/keys|Address of this node, uniqueness|
-----/-----/netkeys|Network ID of this node, uniqueness|
-----/-----/config|Founding consensus using tdpos mode, specifying a single address has the right to block |
-----/logs|Program log directory|
-----/plugins|so storage directory|
-----/xchain|Service Binary Files|
-----/xchain-cli|Client Tools|
-----/wasm2c|wasm tools|

#### 3.2.1.3 Creating a chain
```bash
# Create xuper chain
./xchain-cli createChain
```
#### 3.2.1.3 Starting the service
```bash
#Start service node
Nohup ./xchain &
```
### 3.2.2 Observation block
```go
# check service health
./xchain-cli status -H 127.0.0.1:37101
```
### 3.2.3 Testing basic functions
#### 3.2.3.1 Creating a new account
```bash
# Create a normal user, including address, public key, private key
./xchain-cli account newkeys --output data/accounts/bob
# In the bob directory, you will see the file address, publickey, and privatekey generated.

# Create a contract account
## General way
./xchain-cli account new --desc account.des
Among them, the contents of account.des are as follows
{
    "module_name": "xkernel",
    "method_name": "NewAccount",
    "args" : {
        "account_name": "1111111111111111", //Description: a string of 16 digits
        "acl": "{\"pm\": {\"rule\": 1,\"acceptValue\": 0.6},\"aksWeight\": {\"AK1\": 0.3,\"AK2\" : 0.3}}"
    }
}
## Easy way
./xchain-cli account new --account 1111111111111111 // Description: A string of 16 digits
```
#### 3.2.3.2 Checking the balance
```bash
./xchain-cli account balance --keys data/accounts/bob -H 127.0.0.1:37101
```
#### 3.2.3.3 Transfer
```bash
# --keys From this address to --to address --amount money
./xchain-cli transfer --to czojZcZ6cHSiDVJ4jFoZMB1PjKnfUiuFQ --amount 10 --keys data/keys/ -H 127.0.0.1:37101
```
#### 3.2.3.4 Querying transaction information
```bash
# Query the transaction information of txid generated in the previous step
./xchain-cli tx query cbbda2606837c950160e99480049e2aec3e60689a280b68a2d253fdd8a6ce931 -H 127.0.0.1:37101
```
#### 3.2.3.5 Querying block information
```bash
# can query the block id information of the previous transaction
./xchain-cli block 0354240c8335e10d8b48d76c0584e29ab604cfdb7b421d973f01a2a49bb67fee -H 127.0.0.1:37101
```
#### 3.2.3.6 Initiating multi-signature transactions
```bash
# generate raw tx
### data/acl/addrs maintains all the address information related to the operation authority. By default, it reads from this address file and can specify its own file with parameters. This action will generate a tx.out file by default for subsequent commands.
## An address is initiated
./xchain-cli multisig gen --to YDYBchKWXpG7HSkHy4YoyzTJnd3hTFBgG --amount 100 --desc contract.desc -H 127.0.0.1:37101
## initiated from account
./xchain-cli multisig gen --to YDYBchKWXpG7HSkHy4YoyzTJnd3hTFBgG --amount 100 --desc contract.desc -H 127.0.0.1:37101 --from XC11111111111111@xuper
# parties can check whether the original transaction is ok before signing, view visual.out
./xchain-cli multisig check --input tx.out --output visual.out
#party signature generation signature file
./xchain-cli multisig sign --keys data/account/bob --output bob.sign
# Assembled into a complete tx with a signature, and update the ledger, and send it to the neighboring node. eg. The first parameter is the signature file of the initiator, and the second parameter is the signature file of all parties, all of which are comma separated.
./xchain-cli multisig send --tx tx.out a.sign,b.sign c.sign,d.sign
```
### 3.2.4 Frequently Asked Questions
* tdpos default consensus, xuper.json file is as follows:
```json
{
    "version" : "1"
    , "predistribution":[
        {
            "address" : "dpzuVdosQrF2kmzumhVeFQZa1aYcdgFpN"
            , "quota" : "100000000000000000000"
        }
    ]
    , "maxblocksize" : "128"
    , "award" : "1000000"
    , "decimals" : "8"
    , "award_decay": {
        "height_gap": 31536000,
        "ratio": 1
    }, "genesis_consensus":{
    "name": "tdpos",
    "config": {
        "timestamp": "1556444792000000000",
        "proposer_num": "1",
            "period": "3000",
                "alternate_interval": "3000",
                "term_interval": "6000",
            "block_num": "20",
            "vote_unit_price": "1",
            "init_proposer": {
            "1": ["dpzuVdosQrF2kmzumhVeFQZa1aYcdgFpN"]
            }
        }
    }
}
```
For details, please refer to 3.5.2


* Single consensus introduction

```json
{
    "version" : "1"
    , "predistribution":[
        {
            "address" : "dpzuVdosQrF2kmzumhVeFQZa1aYcdgFpN" // Genesis Block Producer Address
            , "quota" : "100000000000000000000" // initial currency amount
        }
    ]
    , "maxblocksize" : "128"
    , "award" : "428100000000" // Digging rewards
    , "decimals" : "8"
    , "award_decay": { // Digging block reward attenuation
        "height_gap": 31536000,
        "ratio": 1
    },"genesis_consensus":{
        "name": "single", // consensus mechanism
        "config": {
                        "miner":"dpzuVdosQrF2kmzumhVeFQZa1aYcdgFpN", // Miner Address
                        "period": "3000" // block production interval
                }
        }
}
```

## 3.3 Account and Rights Management
### 3.3.1 Creating a contract account
#### 3.3.1.1 Quickly create a contract account
./xchain-cli account new --account 1111111111111111
#### 3.3.1.2 Create a contract account according to the json file
./xchain-cli account new --desc account.json
The account.json template is as follows:
```json
{
    "module_name": "xkernel",
    "method_name": "NewAccount",
    "args" : {
        "account_name": "1111111111111111",
        "acl": "{\"pm\": {\"rule\": 1,\"acceptValue\": 0.6},\"aksWeight\": {\"AK1\": 0.5,\"AK2\" : 0.5}}"
    }
}
```

### 3.3.2 Management Contract Account/Contract Method ACL
#### 3.3.2.1 Reset the ACL of an account/contract method
Take the multisig command

Step1: Prepare the ACL json file. The json file has a new ACL configuration. The file name is acl_new.json.

Step2: Generate the original transaction for acl_new.json

------
> * First check if the balance of the contract account is sufficient: *
> *./xchain-cli account balance XC1111111111111111@xuper*

> * If not enough, you can transfer the current personal account (data/keys/address) assets to the contract account*
------
```
./xchain-cli multisig gen --desc acl_new.json --from XC1111111111111111@xuper
```

Step3: Sign the newly generated original transaction using the old acl permission model (assuming the members of the old permission model include bob and alice)
```
./xchain-cli multisig sign --keys data/account/bob --output bob.sign
./xchain-cli multisig sign --keys data/account/alice --output alice.sign
```

Step4: post the signed transaction
```
./xchain-cli multisig send --tx tx.out bob.sign,alice.sign bob.sign,alice.sign
```

#### 3.3.2.2 Querying an account's Acl
./xchain-cli acl query --account XC1111111111111111@xuper
#### 3.3.2.3 Querying a contract method for Acl
./xchain-cli acl query --contract contractName --method methodName
### 3.3.3 Frequently Asked Questions
#### 3.3.3.1 When creating a contract account and resetting the ACL of the contract account/contract method, the case of the configuration file:
```
a. Create a contract account, the configuration file is as follows:
{
    "module_name": "xkernel",
    "method_name": "NewAccount",
    "args" : {
        "account_name": "1111111111111111",
        "acl": "{\"pm\": {\"rule\": 1,\"acceptValue\": 0.6},\"aksWeight\": {\"AK1\": 0.5,\"AK2\" : 0.5}}"
    }
}
b. Reset the ACL of the contract account. The configuration file is as follows:
{
    "module_name": "xkernel",
    "method_name": "SetAccountAcl",
    "args" : {
        "account_name": "XC1111111111111111@xuper",
        "acl": "{\"pm\": {\"rule\": 1,\"acceptValue\": 0.6},\"aksWeight\": {\"AK1\": 0.5,\"AK2\" : 0.5}}"
    }
}
c. Reset the ACL of the contract method. The configuration file is as follows:
{
    "module_name": "xkernel",
    "method_name": "SetMethodAcl",
    "args" : {
        "contract_name": "math",
        "method_name": "transfer",
        "acl": "{\"pm\": {\"rule\": 1,\"acceptValue\": 0.6},\"aksWeight\": {\"AK1\": 0.5,\"AK2\" : 0.5}}"
    }
}
```

## 3.4 Smart Contract Development

### 3.4.1 Writing a contract
Reference source code examples contractsdk/cpp/example/counter.cc
          Contractsdk/go/example/counter/counter.go
Mainly implement any method of a struct to implement your own logic
### 3.4.2 wasm contract
#### 3.4.2.1 Deployment contract
##### 3.4.2.1.1 Compiling
Note that the contract compilation environment is consistent with the source build environment.
```bash
#c++ language smart contract
#Dependent docker environment
Cd contractsdk/cpp
Sh build.sh
```
In the current directory build, rename the compiled contract binary counter.wasm to counter and put it in a directory node/data/, which is arbitrary.

**Involved in the contract operation will consume gas, need to pay a tip, when you are not sure how much fee to spend at the beginning, you can first add no parameter --fee, execute the prompt need to consume the gas value, the second time specify >=gas Quantity, **

##### 3.4.2.1.2 Deployment
**Before the contract is used, the account used must be reserved in advance**
```bash
#方便方式
## Under the account, AK is your own, create a good account in advance, and ensure that there is money under the account.
Check if the contract account balance is sufficient: ./xchain-cli account balance XC1111111111111111@xuper
If not enough, you can transfer the assets of the current personal account (data/keys/address) to the contract account:
./xchain-cli transfer --to XC1111111111111111@xuper --amount 100000

# c语言 contract
./xchain-cli wasm deploy --account XC1111111111111111@xuper --cname counter -H localhost:37101 data/counter -a '{"creator":"xchain"}'
#Multi-signature scene
## Maintain the address of the cooperation required by data/acl/addrs in advance
# c语言 contract
./xchain-cli wasm deploy --account XC1111111111111111@xuper --cname counter -H localhost:37101 -m data/counter -a '{"creator":"xchain"}'
## Follow-up See 3.2.3.6 Subsequent check, sign, send scenarios for multi-signature transactions
```
#### 3.4.2.2 Calling the contract
```bash
# --method refers to the method in the contract sample
#c++ contract
./xchain-cli wasm query -a '{"key":"counter"}' --method get -H localhost:37101 counter
#方便方式
#c++ contract
./xchain-cli wasm invoke -a '{"key":"counter"}' --method increase -H localhost:37101 counter
#Multi-signature scene
#参考Deploying Multi-Signature Scenarios
./xchain-cli wasm invoke -a '{"key":"counter"}' --method increase -H localhost:37101 counter -m
```
```bash
### go language part
#编译
#go language smart contract, in the current smart contract directory
GOOS=js GOARCH=wasm go build
#方便方式
./xchain-cli wasm deploy --account XC1111111111111111@xuper --cname counter -H localhost:37101 -a '{"creator":"xchain"}' data/counter --runtime go
#Multi signature
./xchain-cli wasm deploy --account XC1111111111111111@xuper --cname counter -H localhost:37801 -m -a '{"creator":"xchain"}' data/counter
./xchain-cli wasm query -a '{"key":"counter"}' --method get -H localhost:37101 counter
./xchain-cli wasm invoke -a '{"key":"counter"}' --method increase -H localhost:37101 counter
```
### 3.4.3 Access Rights Management
ACL control of contract method See 3.3.3 Setting contract method permission example

## 3.5 Multi-node network construction
Before reading this section, please read Section 5.2, “Single Node Network”. Section 5.2 describes the creation of a single-node network. On this basis, build a multi-node network with SINGLE consensus. Other nodes only need to add the p2p network **bootNodes** configuration. If you want to build a chain of TDPoS consensus, you only need to modify the ** "genesis_consensus" ** configuration parameter in the Genesis block parameters. The relevant steps will be described in detail below.
### 3.5.1 p2p network configuration

1. Assume that a network of three nodes is built, and two nodes node2 and node3 are added on the basis of a single node;
2. Create a deployment path for node2 and node3, and build each node's own deployment directory according to 5.2.1.2.
3. Query the netUrl of the node and get the node netUrl
   ```
   ./xchain-cli netUrl get -H 127.0.0.1:37101
   ```
4. Add the node's netUrl to the bootNodes in the p2pv2 configuration of node2 and node3 as follows:
   ```
   p2pV2:
     // port is the port that the node p2p network listens to. If you deploy on a machine, note that the port configuration does not conflict. The node configuration is 47101, node2 and node3 can be set to 47102 and 47103 respectively.
     Port: 47102
// The node joins the link information of the seed node connected to the network.
     bootNodes:
       - "/ip4/127.0.0.1/tcp/47101/p2p/QmVxeNubpg1ZQjQT8W5yZC9fD7ZB1ViArwvyGUB53sqf8e"
   ```
5. Set the ports exposed by the node2 and node3 node RPC services.
   ```
   // port is the port that the RPC service listens on when the node starts. If you deploy on a machine, note that the port configuration does not conflict. The node configuration is :37101, node2 and node3 can be set to :37102 and :37103 respectively.
   tcpServer:
     Port: :37102
   ```
6. Start node2 and node3, check whether the service is normal:
   ```
   ./xchain-cli status -H 127.0.0.1:37102
   ./xchain-cli status -H 127.0.0.1:37103
   ```
   If the nodes are consistent in height, the network starts successfully.


