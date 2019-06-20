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