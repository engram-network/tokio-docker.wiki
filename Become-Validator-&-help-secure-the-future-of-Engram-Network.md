<div align="center">

## Welcome to the Engram Tokio Wikipage

![wiki_image](https://pub-7c5caa0541dc417e82b8681305c4b932.r2.dev/wiki_page.svg)

</div>

***

##### Our Instance
- Blockchain Explorer EL : [Blockscout](https://tokioscan-v2.engram.tech)
- Blockchain Explorer CL : [Validator Rewards Monitor](https://beaconscan-v2.engram.tech)
- Node Monitor : [Node Watch Clients](https://nodewatch.engram.tech)
- Consensus Private Monitor : [Kiren GUI](https://kiren.vercel.app/)
- Faucet PoW : [Mining Faucet](https://faucet-pow.engram.tech)
- Faucet Validator : [Dencun Faucet](https://faucet-tokio.engram.tech)
- Staking Launchpad : Under Developments See Here [Staking DAPPs](https://github.com/engram-network/validator-launchpad)
- Wagyu GUI : [[Coming Soon]](https://wagyuwallet.engram.tech)
- Bridge DAPPs : Under Developments See Here [Interchain Bridge](https://github.com/engram-network/hyperlane-bridge)

##### Metadata
- ChainID            : 131
- Deposit Network ID : 131
- Token Name         : GRAMt
- Deposit Contract   : 0x4242424242424242424242424242424242424242

```bash
Metadata
Status: Upcoming
Flavor: Permissionless (Proof-of-Stake), to replace Tokio
Linux Epoch time: 1700744400 
Execution Version: Sanghai
Merge: At Genesis (0)
Shanghai time: 1700129868 (Nov/16, 2023, 08:53:32 UTC)
Capella epoch: 0
Cancun time: 1707809928
Deneb epoch: 20000
```

##### RPC Endpoint
- Gateway [Full Node] : https://tokioswift.engram.tech
- Gateway [Archive Node] : https://tokio-archive.engram.tech

##### Other RPC Endpoint
- [Lyzo Stake](https://www.lyzo.one) [Full Node] : https://rpc-tokio.lyzo.one
- [Swiss Staking](https://swiss-node.engineer) [Archive Node] : https://rpc-testnet.swiss-node.engineer
- [Stryatum Validators](https://stryatum.com) [Archive Node] : https://tokio-rpc.stryatum.com
- [Engram Labs](https://engramlabs.org) [Archive Node] : https://rpcnet.engramlabs.org 

##### Consensus Endpoint API
- API Endpoint : https://beaconapi.engram.tech


## Setup Node
```bash
$ git clone https://github.com/engram-network/tokio-docker.git 
$ cd tokio-docker
$ git checkout dencun
$ chmod +x ./scripts/*.sh
$ ./scripts/install-docker.sh
$ ./scripts/install-asdf.sh
$ mkdir -p execution consensus
```

```bash
You can skip if you already have Docker & Other Tools
Note to developers before the hardfork to delete the consensus & execution folder to avoid crossing the old network to the new network.
```

## Setup Deposit Data
##### Prerequisites
Make sure you have ```eth2-val-tools``` and ```ethereal``` installed on your system.

wait until the binary installation is complete. and try to check

```sh
$ eth2-val-tools --help
$ ethereal version
```

Once everything required is fulfilled, you need to create a mnemonic phrase to prepare the deposit data.
```console
$ eth2-val-tools mnemonic 

"female more wash genuine pilot slim exit mosquito glimpse blue science garlic creek upset acquire"
```

Keep your mnemonic!
> **Not Your Key, Not Your Coin**

Obtain the following parameters in validator-deposit-data.sh:

```console
$ nano ./scripts/validator-deposit-data.sh
```

```bash
amount: The amount of tGRAM to deposit (e.g., 32000000000)
smin: source min value (e.g., 0)
smax: source max value (e.g., 1)
withdrawals-mnemonic: your mnemonic phrase from generate eth2-val-tools.
validators-mnemonic: your mnemonic phrase from generate eth2-val-tools.
from: address that was already funded from the faucet.
privatekey: your privatekey address that has funds from the faucet.
```

Run the following command to generate final the deposit data.

```bash
bash ./scripts/validator-deposit-data.sh
```

> **Wait for the deposit to be verified by smartcontract and check in explorer.**


## Generate Public Keys
This step refers to deposit-data. You need to add the mnemonic phrase you have created in eth2-val-tools to extract in staking-cli and prepare the deposit-data to the on-chain.

```
$ ./scripts/validator-build.sh
```

## Layout Staking Cli

```bash
$ ***Using the tool on an offline and secure device is highly recommended to keep your mnemonic safe.***

Please choose your language ['1. العربية', '2. ελληνικά', '3. English', '4. Français', '5. Bahasa melayu', '6. Italiano', '7. 日本語', '8. 한국어', '9. Português do Brasil', '10. român', '11. Türkçe', '12. 简体中文']:  [English]:

Choose English or Press Enter.

$ Please repeat the index to confirm: 

Type "0" since it is the minimum height the data deposit will be created at.

$ Please enter your mnemonic separated by spaces (" "). Note: you only need to enter the first 4 letters of each word if you'd prefer.:

Add your already created mnemonic phrase to be extracted into a public key.

$ Please choose the (mainnet or testnet) network/chain name ['mainnet-soon', 'devnet-1', 'devnet-3', 'devnet-4', 'devnet-5', 'testnet']:  [mainnet-soon]:

Choose testnet and Enter

$ Create a password that secures your validator keystore(s). You will need to re-enter this to decrypt them when you setup your Ethereum validators.:

Create your password with a minimum word of 8 letters/numbers and create a file with the name "password.txt" and save it in the "custom_config_data" folder
after completing creating a password you will be referred like this: 

███████╗███╗░░██╗░██████╗░██████╗░░█████╗░███╗░░░███╗  ████████╗░█████╗░██╗░░██╗██╗░█████╗░
██╔════╝████╗░██║██╔════╝░██╔══██╗██╔══██╗████╗░████║  ╚══██╔══╝██╔══██╗██║░██╔╝██║██╔══██╗
█████╗░░██╔██╗██║██║░░██╗░██████╔╝███████║██╔████╔██║  ░░░██║░░░██║░░██║█████═╝░██║██║░░██║
██╔══╝░░██║╚████║██║░░╚██╗██╔══██╗██╔══██║██║╚██╔╝██║  ░░░██║░░░██║░░██║██╔═██╗░██║██║░░██║
███████╗██║░╚███║╚██████╔╝██║░░██║██║░░██║██║░╚═╝░██║  ░░░██║░░░╚█████╔╝██║░╚██╗██║╚█████╔╝
╚══════╝╚═╝░░╚══╝░╚═════╝░╚═╝░░╚═╝╚═╝░░╚═╝╚═╝░░░░░╚═╝  ░░░╚═╝░░░░╚════╝░╚═╝░░╚═╝╚═╝░╚════╝░      
                                                                  
Creating your keys.
Creating your keys:               [####################################]  32/32          
Creating your keystores:          [####################################]  32/32          
Creating your depositdata:        [####################################]  32/32          
Verifying your keystores:         [####################################]  32/32          
```

## Configure Docker Compose
Change a few lines of code inside docker-compose.yml (if you want to use the default, and the execution options and beacon will adjust as well.)

```bash
identity=Huemint << Replace with your discord username (e.g: avenbreaks. don't add your hastag discord user or handle)
enr-address=13.210.210.210 << Replace with your public IPAddress
graffiti=Huemint << Replace with your unique name
```

After docker-compose.yml has been configured, Then run:

```bash
$ docker compose up -d
```

You will see the following:

```bash
$ docker compose up -d
[+] Running 4/4
 ⠿ Network tokio_default_default                           Created
 ⠿ Container striatum_init                                 Exited
 ⠿ Container striatum_el                                   Started
 ⠿ Container lighthouse_init                               Exited
 ⠿ Container lighthouse_cl                                 Started
 ⠿ Container lighthouse_vc                                 Started
```

you can inspect the logs of the different services launched. 

```bash
$ docker logs -f striatum_el 
```

see on striatum_el:

```bash
INFO [09-26|19:28:45.046] Forkchoice requested sync to new head    number=30729 hash=a38be3..648659 finalized=30652
INFO [09-26|19:28:57.045] Forkchoice requested sync to new head    number=30730 hash=eb3642..45f557 finalized=30652
INFO [09-26|19:29:09.046] Forkchoice requested sync to new head    number=30731 hash=b9fd32..3748bd finalized=30652
INFO [09-26|19:29:21.046] Forkchoice requested sync to new head    number=30732 hash=51ff7b..803756 finalized=30652
INFO [09-26|19:29:33.046] Forkchoice requested sync to new head    number=30733 hash=f80ac7..19e5f7 finalized=30652
```

```bash
$ docker logs -f lighthouse_cl
```

see on lighthouse_cl: 
```bash
INFO Subscribed to topics
INFO Sync state updated                      new_state: Evaluating known peers, old_state: Syncing Finalized Chain, service: sync
INFO Sync state updated                      new_state: Syncing Head Chain, old_state: Evaluating known peers, service: sync
INFO Sync state updated                      new_state: Synced, old_state: Syncing Head Chain, service: sync
INFO Subscribed to topics                    topics: ["/eth2/9c4e948f/bls_to_execution_change/ssz_snappy"]
INFO Successfully finalized deposit tree     finalized deposit count: 1, service: deposit_contract_rpc
```

```bash
$ docker logs -f lighthouse_vc
```

see on lighthouse_vc: 
```bash
INFO Connected to beacon node(s)             synced: 1, available: 1, total: 1, service: notifier
INFO All validators active                   slot: 32836, epoch: 1026, total_validators: 32, active_validators: 32
INFO Connected to beacon node(s)             synced: 1, available: 1, total: 1,
INFO Validator exists in beacon chain        fee_recipient: 0x617b…063d,
INFO Awaiting activation                     slot: 17409, epoch: 544, validators: 32, service: notifier
```

```console
The logs above show the validator "Awaiting activation" meaning your node is on a waiting list, at least 30 minutes - 2 hours until your node is approved.
```

```bash
When losing peers, logs will show up like this on consensus: 

striatum_el
WARN [10-03|04:50:47.133] Beacon client online, but no consensus updates received in a while. Please fix your beacon client to follow the chain! 
WARN [10-03|04:55:47.172] Beacon client online, but no consensus updates received in a while. Please fix your beacon client to follow the chain!

lighthouse_cl
INFO Oct 03 04:59:39.001 WARN Low peer count                          peer_count: 0, service: slot_notifier
WARN Oct 03 04:59:39.001 INFO Searching for peers                     current_slot: 78259, head_slot: 5248, finalized_epoch: 162, finalized_root: 0xa9c8…f1f7, peers: 0, service: slot_notifier
WARN Oct 03 04:59:39.001 WARN Syncing deposit contract block cache    est_blocks_remaining: initializing deposits, service: slot_notifier
```

## Available Features
- Merged Completed
- Capella Fork Activation
- Deneb Fork Activation  
- The Striatum JSON-RPC API is available at http://striatum_el:8545
- The Lighthouse client's REST APIs are available at http://lighthouse_cl:5052
- Engram Validator Deposit Adress `0x4242424242424242424242424242424242424242` This can be used to onboard new validators into the network by depositing 32 tGRAM into the contract

## Become Provider 
We extend a warm welcome to all communities, institutions, and solo stakers seeking reliable and efficient RPC (Remote Procedure Call) services, as well as those looking to host Beacon, Full node, or Archive nodes. As a trusted provider of RPC and node hosting solutions, we cater to a diverse range of users, ensuring seamless connectivity and robust infrastructure support.