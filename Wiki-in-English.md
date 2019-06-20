# 1. XuperUnion

## 1.1 Introduction

XuperUnion is the first open source project under the XuperChain system and the underlying solution for building a super union network. It introduces a highly flexible blockchain architecture with great transaction performance. 

Through the creative XuperModel model, it implements the parallel execution and verification of smart contracts. Through the self-developed WASM virtual machine, it achieves the ultimate optimization at the instruction set level. In terms of architecture, modular and pluggable design provides high flexibility for users to build their blockchain solutions for various business scenarios. With the unique XuperBridge technology, multi-language virtual machines can be plugged in to support rich contract development languages. 

In terms of network capabilities, XuperUnion has the ability to deploy globally, communication between nodes is based on encrypted P2P network, supports large-scale nodes, and the underlying ledger supports fork management, automatic convergence consistency, and TDPOS algorithm ensures rapid consensus under large-scale nodes. In terms of account security, XuperUnion has a built-in multiple private keys protected account system that supports flexible strategies such as weight accumulation and set operations.

# 2. Key Concepts
## 2.1 XuperUnion
XuperUnion is a modular and pluggable blockchain architecture with highlight features on high performance, solid security, high scalability, multi-language smart contract development and good flexibility.

## 2.2 Super Node
Super node is a distributed computing and storage architecture for XuperChain nodes. The entity of the super node can be an organization, a company or a government department. The internal of the super node is a distributed network but it represented as a single node in XuperChain network. The super node participates in the accounting right competition to ensure the efficiency of the whole network operation. Super node technology utilize supercomputer and distributed architecture, break through the single machine limitation, solve the blockchain network computing power and storage problems, and make the node have unlimited computing power and storage power.

### 2.2.1 Storage 

Super node stores complete information on all historical transactions. As a result, how to support PB-level capacity is very challenging.

XuperUnion's underlying KV storage engine has the following main features:

- Transactional table system: flattening by prefix encoding, support for multi-chain + multi-table, and guarantee atomicity of cross-chain transactions;

- Multi-disk technology: realizes the virtual mapping layer of KV storage engine to the underlying file system, supports single-machine multi-disk storage, and supports large-capacity data storage;

### 2.2.2 Computing

Under the non-POW consensus mechanism, the main computational load of the super node is transaction up-chain and contract execution. Many blockchain software implements the execution of the transaction and the execution of the contract serially. The optimization to the extreme can only use a single core, and the utilization of hardware is very low. Super nodes use a combination of multi-core parallel computing and distributed computing to improve computational efficiency.

- Multi-core parallel computing: XuperUnion constructs N DAGs for transactions to be packaged through smart contract dependencies. Each DAG's trading and contract execution runs on multiple CPU cores in parallel. Nodes with no path dependencies inside DAG can also be executed in parallel, which can maximize CPU utilization and break the system throughput bottleneck. Parallel chain and reversible sidechain techniques can also effectively utilize multicore concurrency;

- Distributed Computing: XuperUnion builds a distributed scheduling cluster for future transaction execution. In-chain parallel transactions and multi-chain transactions can be distributed to the scheduling cluster to take advantage of the scalability of distributed computing.

## 2.3 Intra-chain parallelism

The implementation of recently blockchain technology is to package everything and execute it sequentially. As smart contracts become more complex, high concurrency will be difficult to achieve if smart contracts are executed sequentially. Sequential execution of smart contracts does not take full advantage of multi-core and distributed computing power, resulting in wasted resources.

XuperUnion builds the interdependent things in the contract into DAG diagrams for easy execution. Control the concurrency of transactions based on the generated DAG graph, maximize resource utilization, and improve contract efficiency.

## 2.4 XuperModel

The reason why XuperUnion can support parallelism contract execution within the chain is due to its underlying self-developed XuperModel data model. XuperModel is a versioned storage model that supports read and write set generation. This model is an evolution of the Bitcoin utxo model. In Bitcoin's utxo model, each transaction needs to reference the output of the earlier transaction in the input field to prove the source of the funds. Similarly, in the XuperModel, the data read by each transaction needs to reference the data written by the previous transaction. In the XuperModel, the input to the transaction represents the data source that was read during the execution of the smart contract, which is the source of the transaction output. The output of the transaction represents the data that the transaction writes to the state database, which will be referenced when future transactions execute smart contracts, as shown in the following figure:

![XuperModel](https://imgsa.baidu.com/forum/w%3D580/sign=b6ed67bcb699a9013b355b3e2d940a58/4f0e422bc65c1038fa9e756abc119313b17e8912.jpg)

In order to get the read-write set of the contract at runtime, the XuperModel provides a smart cache for each contract that is pre-executed. The cache is read-only to the state database, which generates read-write sets and results for pre-execution of contracts. When the contract is validated, the verification node initializes the cache instance based on the transaction content. The node will execute the contract again, but at this point the contract can only read data from the read set. Similarly, write data will also take effect in the write set. When the verification of the generated write set and the write set carried by the transaction are consistent, the contract verification is passed, and the transaction is written into the ledger. The principle of the cache is as follows. The left part of the figure is the schematic diagram of the contract pre-execution, and the right part is the contract verification. Schematic diagram:

![XuperModelCache](https://imgsa.baidu.com/forum/w%3D580/sign=43f93601a7014c08193b28ad3a7a025b/9374b15d10385343512f3c899d13b07ecb808812.jpg)

## 2.5 XuperBridge

XuperBridge provides a unified chain access interface for all contracts. It is similar in abstract way to the Linux kernel corresponding to the application, the kernel code is a copy, and the application can be implemented in various languages, such as go, c. Analogy to contract is the function of various contracts, such as KV access, QueryBlock, QueryTx, etc. These requests are executed by communicating with XuperUnion, so that the various contract virtual machines implemented on them need only be purely stateless contract code execution.

![XuperBridge](https://imgsa.baidu.com/forum/w%3D580/sign=6afae5fbf8246b607b0eb27cdbfa1a35/414fe7ee76c6a7ef1ae8138ef3faaf51f2de6628.jpg)

# 3. Getting started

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
--/conf|xchain.yaml: configuration information of the xchain service, plugins.conf: configuration information of the plugin | prevent conflicts, modify the port number as needed during deployment
--/data|Data storage directory, Genesis block information, and examples of consensus and contract|
--/--/blockchain|book directory|
--/--/keys|Address of this node, uniqueness|
--/--/netkeys|Network ID of this node, uniqueness|
--/--/config|Founding consensus using tdpos mode, specifying a single address has the right to block |
--/logs|Program log directory|
--/plugins|so storage directory|
--/xchain|Service Binary Files|
--/xchain-cli|Client Tools|
--/wasm2c|wasm tools|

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


### 3.5.2 Building a TDPoS Consensus Network
3.5.1 is to build a multi-node network with SINGLE consensus. The miner node in the network is node. The XuperUnion system supports pluggable consensus, and by modifying the parameters of the Genesis block, a TDPoS chain can be created. The difference between the following creation block configuration and the single-node creation block configuration is the `config` configuration of the Genesis consensus parameter `genesis_consensus`. The detailed configuration of each configuration parameter is as follows:
   


```

{
    "version" : "1"
    , "predistribution":[
        {
            "address" : "mahtKhdV5SZP4FveEBzX7j6FgUGfBS9om"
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
                "timestamp": "1548123921000000000", // tdpos consensus initial time, declare the start timestamp of the tdpos consensus, it is recommended to set a timestamp that is not past.
                "proposer_num": "3", / / ​​The number of miners elected in each round, if a round of voting is not enough to select enough miners, the previous round of miners is reused by default.
                "period": "3000", / / ​​each miner's continuous out of the block interval
                "alternate_interval": "6000", // The time interval for switching miners in each round, which needs to be an integer multiple of period
                "term_interval": "9000", // the interval of the block when switching the wheel, that is, the time interval between the first block of the next miner and the last block of the miner in the next round, which needs to be the integer of the period.
                "block_num": "200", // The number of consecutive miners in each round during each round
                "vote_unit_price":"1",// When voting for a nominated candidate, the unit price of each ticket, ie one vote is equal to how many Xuper
/ / Specify the first round of the initial miners, the number of miners need to meet the number specified by the proposer_num, the specified initial miner needs to exist in the network, otherwise the system will not have a node when the node is out of the block
                "init_proposer": {
                        "1": ["RU7Qv3CrecW5waKc1ZWYnEuTdJNjHc43u","XpQXiBNo1eHRQpD9UbzBisTPXojpyzkxn","SDCBba3GVYU7s2VYQVrhMGLet6bobNzbM"]
                        }
                }
        }
}
   
   ```
After modifying the parameters of the creation block, delete the contents under ./data/blockchain, and re-create the chain with all three nodes:
   ```
   ./xchain-cli createChain
   ```
Start node first, then start node2 and node3. The TDPoS consensus cluster is successfully started.
  
### 3.5.3 Nominating candidates
``` bash
./xchain-cli transfer --to=dpzuVdosQrF2kmzumhVeFQZa1aYcdgFpN --name=$chain --desc=./nominate.json --amount=11000002266 --frozen=-1 -H=$host
```
Nominate.json
``` bash
{
  "module": "tdpos",
  "method": "nominate_candidate",
  "args": {
    "candidate": "nominate address"
    }
}
```
### 3.5.4 Vote
```bash
./xchain-cli transfer --to=dpzuVdosQrF2kmzumhVeFQZa1aYcdgFpN --desc=./vote.json --amount=$ballots --frozen=-1 --name=$chain -H=$host
```
Vote.json
``` bash
{
  "module": "tdpos",
  "method": "vote",
  "args" : {
    "candidates":["nominated address"]
    }
}
```
### 3.5.5 Cancellation of nomination && Cancellation of voting
```bash
./bin/xchain transfer --to Y4TmpfV4pvhYT5W17J7TqHSLo6cqq23x3 --desc=./revoke_demo.json --amount=1

```
Revoke_demo.json
``` bash
{
    "module": "proposal",
    "method": "Thaw",
    "args" : {
        "txid":"02cd75a721f2589a3ff6768b49650b46fa0b042f970df935b4d28a15aa19e49a" // txid at the time of nomination or voting, there must be only one input for the transaction initiated, and the address needs to be the same as the nomination or voting
     }
}
```
### 3.5.6 TDPOS result query
```bash
./xchain-cli tdpos -h
```
The prompts are as follows:

![tdposcommand line](https://imgsa.baidu.com/forum/w%3D580/sign=c0a70badebdde711e7d243fe97eecef4/6590b4fcfc039245c34d5aa78994a4c27c1e2579.jpg)

1. Query candidate information
``` bash
./xchain-cli tdpos query-candidates --name=$chain -H=$host


```
2. View the order of the blocks in a round
``` bash
./xchain-cli tdpos query-checkResult -t=30 --name=$chain -H=$host
```
3. Query nomination information: record of nomination initiated by an address
``` bash
./xchain-cli tdpos query-nominate-records --name=$chain -H=$host -a=dpzuVdosQrF2kmzumhVeFQZa1aYcdgFpN
```
4. Nominated inquiry: a record of a candidate being nominated
``` bash
./xchain-cli tdpos query-nominee-record --name=$chain -H=$host -a=TyYCWDJ1pyV8fA3VyPenCdFdcPmHnwMhx
```
5. A valid vote of a voter
``` bash
./xchain-cli tdpos query-vote-records --name=$chain -H=$host -a=dpzuVdosQrF2kmzumhVeFQZa1aYcdgFpN
```
6. A candidate is voted
``` bash
./xchain-cli tdpos query-voted-records --name=$chain -H=$host -a=TyYCWDJ1pyV8fA3VyPenCdFdcPmHnwMhx
```

### 3.5.7 Frequently Asked Questions
1. Port conflict: Note that if three nodes are deployed on one machine, the RPC listening port and the p2p listening port of each node need to be set differently to avoid conflicts.
2. The node public private key conflicts with the node netUrl: Note that the files under different ./data/keys in the network are different from the contents under ./data/netkeys. These two folders are the unique identifiers of the nodes in the network. Each node needs to be generated by itself, otherwise the network startup is abnormal.
3. Failure to link the bootNodes node at startup: Note that the bootNodes node must be started first, and then other nodes will be started. Otherwise, the network fails and the startup fails.
4. The gas you cousume is: XXXX, You need add fee. Add fuel cost by adding --fee XXXX parameter


## 4.1 Contract Example 1: Electronic Deposit Contract
Sample code see: contractsdk/go/example/eleccert.go
### 4.1.1 Introduction to Electronic Deposit Card
The application of electronic deposit certificate is mainly the trust problem in the deposit certificate solved by the blockchain, and the deposit certificate can be simply read and written.

### 4.1.2 Read and write operations in the electronic certificate contract
* Pass the deposit method to the blockchain through the invoke method
* Through the query method, get the certificate

### 4.1.3 Calling json file example
#### invoke
./xchain-cli native invoke -a 'The contents of the args field in json below' --method save -H localhost:37101 eleccert

```go
{
    "module_name": "native", // native or wasm
    "contract_name": "eleccert", // contract name
    "method_name": "save", // invoke or query
    "args": {
        "owner": "aaa", // user name
        "filehash": "the hash value of the deposit file",
        "timestamp": "timestamp of deposit"
    }
}
```

#### query
./xchain-cli native query -a 'args contents' --method query -H localhost:37101 eleccert

```go
{
    "module_name": "native", // native or wasm
    "contract_name": "eleccert", // contract name
    "method_name": "query", // invoke or query
    "args": {
        "owner": "aaa", // user name
        "filehash": "file hash value"
    }
}

\\ output
{
    "filehash": "file hash value",
    "timestamp": "File is stored in timestamp"
}
```

## 4.2 Contract Example 2: Digital Asset Trading
Sample code see: contractsdk/go/example/erc720.go
### 4.2.1 Introduction to ERC721
ERC721 is a digital asset contract, and the goods traded are non-homogenous goods.
Among them, each asset, that is, token_id is unique.
Similar to collectibles trading

### 4.2.2 What features does the ERC721 have?
* Inject your own token_id into the transaction pool via the initialize method
  * Note that token_id must be globally unique
* Execute different transaction functions through the invoke method
  * transfer: userA transfers one of its own collection token_id to userB
  * approve: userA grants the sale permission of one of its own collection token_id to userB
  * transferFrom: userB sells the token_id to the userC for userA.
  * approveAll: userA grants the sale rights of all of its collection token_id to userB
* Execute different query functions through the query method
  * balanceOf: the number of all collections of userA
  * totalSupply: the number of all collectibles in the trading pool
  * approvalOf: number of collectibles authorized by userA to userB

### 4.2.3 Example of calling json file
#### initialize
./xchain-cli wasm invoke -a 'The contents of the args field in json below' --method initialize -H localhost:37101 erc721
```go
{
    "module_name": "native", // native or wasm
    "contract_name": "erc721", // contract name
    "method_name": "initialize", // initialize or query or invoke
    "args": {
        "from": "dudu", // userName
        "supply": "1,2" // token_ids
    }
}
```

#### invoke
./xchain-cli native invoke -a 'args content' --method invoke -H localhost:37101 erc721
```go
{
    "module_name": "native", // native or wasm
    "contract_name": "erc721", // contract name
    "method_name": "invoke", // initialize or query or invoke
    "args": {
        "action": "transfer", // action name
        "from": "dudu", // usera
        "to": "chengcheng", // userb
        "token_id": "1" // token_ids
    }
}

{
    "module_name": "native", // native or wasm
    "contract_name": "erc721", // contract name
    "method_name": "invoke", // initialize or query or invoke
    "args": {
        "action": "transferFrom", // action name
        "from": "dudu", // userA
        "caller": "chengcheng", // userB
        "to": "miaomiao", // userC
        "token_id": "1" // token_ids
    }
}

{
    "module_name": "native", // native or wasm
    "contract_name": "erc721", // contract name
    "method_name": "invoke", // initialize or query or invoke
    "args": {
        "action": "approve", // action name
        "from": "dudu", // userA
        "to": "chengcheng", // userB
        "token_id": "1" // token_ids
    }
}
```

#### query
./xchain-cli native query -a 'args contents' --method query -H localhost:37101 erc721
```go
{
    "module_name": "native", // native or wasm
    "contract_name": "erc721", // contract name
    "method_name": "query", // initialize or query or invoke
    "args": {
        "action": "balanceOf", // action name
        "from": "dudu" // userA
    }
}

{
    "module_name": "native", // native or wasm
    "contract_name": "erc721", // contract name
    "method_name": "query", // initialize or query or invoke
    "args": {
        "action": "totalSupply" // action name
    }
}

{
    "module_name": "native", // native or wasm
    "contract_name": "erc721", // contract name
    "method_name": "query", // initialize or query or invoke
    "args": {
        "action": "approvalOf", // action name
        "from": "dudu", // userA
        "to": "chengcheng" // userB
    }
}
```


## 5.1 How to upgrade the software
When the version is upgraded, you need to pull the latest code and recompile it. Then replace all the plugins folder, binary file xchain, and xchain-cli and restart them. Note that you need to start the bootNodes node first.
## 5.2 Configuration File Description
The XuperUnion configuration file has three priority levels for reading by default:
 - Default configuration: All configuration items in the system have default configuration information, which is the lowest priority configuration;
 - Configuration file: By reading the configuration file, you can override the default parameter configuration in the system. The default configuration file is ./conf/xchain.yaml;
 - Startup parameters: There are some parameters that support the setting of the startup parameters. This setting mode has the highest priority and will overwrite the configuration items in the configuration file.

```
    Log:
      Filepath: logs // log output directory
      Filename: xchain // log file name
      Console: true // whether to promise the console log
      Level : trace // log level, debug < trace < info < warn < error < crit

    tcpServer:
      Port: :57404 // Node RPC service listening port

    P2pv2:
      Port: 47404 // The port on which the node p2p network listens
      bootNodes: /ip4/127.0.0.1/tcp/47401/p2p/QmXRyKS1BFmneUEuwxmEmHyeCSb7r7gSNZ28gmDXbTYEXK // The node joins the netUrl of the seed node of the network link

    Miner:
      Keypath: ./data/keys //node address directory

    Datapath: ./data/blockchain //book storage directory

    Utxo:
      Cachesize: 5000 //Utxo memory cache size setting
      tmplockSeconds: 60 //GenerateTx temporary lock period, the default is 60 seconds
```

## 5.3 Description of each module
|Module|Function description|
|---|---|
|consensus| consensus module |
|crypto| cryptography module |
|kv|Data Management Module|
|permission|Accounts and Permissions Module|
|vat| Generate a transaction with a specified height |
|cmd| client command line |
|contract | Smart Contract Module |
|data| Configuration files required for binary files |
|pluginmgr| Plugin Management Module |
|common| Universal Function Modules |
|ledger| Account Book Module|
|p2pv2| p2p network module |
|xmodel| read-write set module |
|core| Chain Business Logic Module |
|pb|proto definition|
|server | rpc interface implementation |
|utxo| utxo virtual machine module|
|xvm| virtual machine module |


## 6.1 Node rpc interface (see: pb/xchain.proto for details)

|API|Features|
|:---|:----|
|rpc PostTx(TxStatus) returns (CommonReply)|Verify a transaction and forward it to a nearby network node|
|rpc BatchPostTx(BatchTxs) returns (CommonReply)|Verify a batch of transactions and forward them to nearby network nodes |
|rpc QueryAcl(AclStatus) returns (AclStatus)|Query contract account/contract method Acl|
|rpc QueryTx(TxStatus) returns (TxStatus)|Query a transaction|
|rpc GetBalance(AddressStatus) returns (AddressStatus)|Query available balances|
|rpc GetFrozenBalance(AddressStatus) returns (AddressStatus)|Query frozen balances|
|rpc GetBlock(BlockID) returns (Block)|Get a specific block from the current ledger|
|rpc GetBlockChainStatus(BCStatus) returns (BCStatus)|Get the latest block data of the ledger|
|rpc GetBlockChains(CommonIn) returns (BlockChains)|Get all the chain names|
|rpc GetSystemStatus(CommonIn) returns (SystemsStatusReply)|Get System Status|
|rpc GetNetURL(CommonIn) returns (RawUrl)|Get the url of a node in the blockchain network|
|rpc SelectUTXO(UtxoInput) returns(UtxoOutput)|Query whether the balance corresponding to an address/contract account is sufficient |

## 6.2 Developer Interface (see details: contractsdk/pb/contract.proto)

|API|Features|
|:---|:----|
|rpc PutObject(PutRequest) returns (PutResponse)|Generate a read plus a write|
|rpc GetObject(GetRequest) returns (GetResponse)|Generate a read request|
|rpc DeleteObject(DeleteRequest) returns (DeleteResponse)|Generate a read plus a special write |
|rpc NewIterator(IteratorRequest) returns (IteratorResponse)|Read the iteration key |
|rpc QueryTx(QueryTxRequest) returns (QueryTxResponse)|Query transaction|
|rpc QueryBlock(QueryBlockRequest) returns (QueryBlockResponse)|Query Block|
|rpc ContractCall(ContractCallRequest) returns (ContractCallResponse)|Contract Call|
|rpc Ping(PingRequest) returns (PingResponse)|Detect whether it is alive|

## 7.1 The XuperUnion system architecture diagram is as follows:

![XuperUnion System Architecture](https://imgsa.baidu.com/forum/w%3D580/sign=7529da7f38d12f2ece05ae687fc3d5ff/775ecda0cd11728b49d5378ac6fcc3cec2fd2c79.jpg)


## 8.1 Is XuperUnion completely anonymous?
XuperUnion includes regular AK and contract accounts. Creating a normal AK is free, and creating a contract account requires consumption of Gas. It is completely anonymous for AK operations, and contract accounts are usually tied to several contracts, and the anonymity is worse than AK.

## 8.2 What is the time for XuperUnion to release?
XuperUnion supports pluggable consensus algorithms, and the default consensus algorithm is TDPOS. For the TDPOS consensus algorithm, the block time is determined by period, alternate_interval, term_interval. Term_interval indicates the time interval for replacing the wheel. The alternate_interval indicates the different candidate replacement interval in each round. The period indicates the internal candidate block interval of the same candidate.
For the Pow algorithm, the block time is determined indirectly by configuring the block difficulty. For the Single algorithm, the block time depends on the configuration parameters in the configuration file.

## 8.3 Is XuperUnion safe?
XuperUnion generates a random number and generates a private key and corresponding public key through an elliptic curve algorithm. After SHA256 hashing the public key, use Ripemd160 to generate a hash digest, then use base58 to generate an address, and the public key cannot be used to derive the private key. The address cannot derive the public key. Anonymity is better. At the same time, XuperUnion has developed and implemented a set of permission system based on contract account. Through multi-private key protection, the rich permission model guarantees the security of contract calls.

## 8.4 XuperUnion transaction timing chart
The flow chart of the transaction is as follows:
![Transaction flow_chart](https://raw.githubusercontent.com/Xuper-Deps/materials/master/images/posttx.jpg)

The transaction timing chart is as follows:

![Transaction flow](https://github.com/ToWorld/xuperchain-image/blob/master/Transaction-flow.png)

In XuperUnion, Transaction is divided into ordinary Transaction and Contract Transaction. The normal Transaction includes SelectUTXO+PostTx, and the contract Transaction includes PreExec (pre-execution) + SelectUTXO+PostTx.

## 9.1 Vocabulary

|vocabulary|definition|
|---|---|
|Transaction|The smallest unit of operation for making state changes to the blockchain. Usually expressed as ordinary transfer and smart contract calls. |
| Block (Creation Block, Normal Block, Configuration Block, Current Block) | The smallest acknowledgment unit in the blockchain, consisting of zero or more transactions, and the transactions in one block are all valid. Either all will not take effect. Creation block: The first block on the blockchain, which determines system-level parameters such as allocation rules and consensus algorithms. Configuration block: When you need to upgrade the blockchain system level configuration, the configuration block takes effect. |
| ledger | storage block data, transaction data. |
|UTXO|A method of balance accounting. Used to store balance data for an account. |
| Blockchain | A DAG consisting of several blocks. From the data structure, the blockchain is a DAG. |
|System Chain | The first blockchain instance in a blockchain network. |
| Parallel Chains | Sub-chains derived from the system chain to solve scalability problems. |
| Cross-chain | Communication operations between different blockchains, with the goal of realizing the value interconnection of the blockchain world and solving scalability problems. |
| Account (User Account, Contract Account) | An on-chain identifier for local or custom permissions. A local identifier is called a user account and is usually assigned a public key and a private key; an on-chain identifier for a custom right is called a contract account, and usually one or more keys or multiple accounts are assigned. |
|Key pair (public key, private key)|Private key and the corresponding public key generated by the private key. Private keys are often used for signing, and public keys are often used for authentication. |
|Address|The smallest unit that is tied to user data. The address can be a contract account or a string of length 33 generated by the public key. |
|Signature (Ordinary Signature, Multi-Signature)|A mechanism for identifiable identity verification using cryptographic hash function one-way irreversible and anti-collision characteristics. |
| Consensus | A mechanism for confirming the correctness of transaction sets in a block and the order in which transactions are traded. |
| Entrusted Equity Proof | A consensus algorithm that elects a limited number of nodes in a blockchain network to represent and rotate out of block accounting. |
| Smart Contracts (System Level, User Contracts) | A transaction agreement that is processed by a computer and enforces contract terms. The overall goal is to meet established conditions of the agreement, such as payment, mortgage, and confidentiality agreements. |
| Permissions (License) | A security mechanism that verifies that a set or group of operations is properly authorized by evaluating signature permissions. |
|Virtual Machine|The operating environment of the smart contract. Usually includes contract context management. |
| Longest Chain | The largest branch in the blockchain. |
|DAG|Directed acyclic graph. |
|Double consumption | The same data is consumed multiple times at the same time. |
|Final Consistency|There is a moment when the entire system is in a consistent state. The blockchain satisfies the final consistency. |
|Initiator|The account that initiated the transaction, usually a user account or contract account. |
| Witness | Elected as a block node in the current cycle. |
| Node | A node in a blockchain network. |
|Epoch|In the entrusted equity proof consensus algorithm, one round of outbound time is one cycle. |
| Proposal | A mechanism for upgrading the blockchain system level configuration. |
| Query|Query the data in the blockchain according to the key. |
| Peer-to-Peer Network | Nodes in the network directly interconnect and interact with information without the need for third parties. |
| Byzantium (Byzantine problem, Byzantine fault tolerance) | Byzantine question: A problem caused by evil nodes in a system that requires consensus. Byzantine fault tolerance: In a system that requires consensus, even if there is a bad node, the ability to ensure the normal operation of the system. |
| State Transfer System | A system that maintains state changes. A blockchain is generally considered to be a state transfer system in which the state typically includes books, balances, and contract data. |
| Read-write set | A technique used to support concurrent execution of smart contracts. |

