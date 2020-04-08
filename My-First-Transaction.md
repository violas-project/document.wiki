This document will guide you through executing your first transaction on the Violas Blockchain. Before you follow the steps to execute your first transaction, we recommend that you read the following documents to familiarize yourself with the key aspects of the Violas ecosystem and the Violas protocol:

* [Violas Website](violas.io)
* [Violas White Paper](https://violas.io/documents/Violas-WhitePaper-EN.pdf)


You can interact with the blockchain, either through an [SDK](#Violas-SDK) or through a [command-line interface](#Violas-CLI) (CLI).

# Violas SDK
This SDK allows any client to communicate with an authenticated Violas node in a straightforward way.
In this section, we will take a look at how to interact through the Linux and Android platforms.
 
<img src="https://i.ibb.co/WyswmzD/SDK-structure.png" width="338">

## Linux Client
We assume the following conditions:
* You are running on a Linux (e.g. Ubuntu 18.04) system.
* You have a stable connection to the internet.
* `git` and `apt` are installed on your system.

### Clone the Violas SDK Demo repository
```
git clone https://github.com/violas-project/violas-sdk-java-demo.git && cd violas-sdk-java-demo
```

### Install Dependencies
```
sudo apt install openjdk-11-jre openjfx
```
### Demo breakdown
Let's breakdown the demo execution to be run in `Demo.java`

#### Create a Client
The `Client` class allows interacting with the Violas Node.
```java
Client client = new Client(
                "18.220.66.235",    // Violas Node IP address
                (short)40001,       // Node port
                "mint_test.key",    // (optional) Auth Key to mint coins
                false,              // Sync on wallet
                "",                 // Faucet server
                "mnemonic"          // Mnemonic words filename
        );
```
#### Create Two Accounts
Let's create now a couple of accounts.
```java
        Pair<Long,byte[]> account0 = client.createNextAccount();
        Pair<Long,byte[]> account1 = client.createNextAccount();
```
#### Mint Some Violas Coins
We now mint 100 and 50 vcoin (Violas coins) and assign them to _Account 0_ and _Account 1_ respectively. 
```java
        client.mint(0, 100);
        client.mint(1, 50);
```

#### Transfer Coins 
It's time to send some coins. _Account 0_ sends 42 vcoin to _Account 1_.
```java
        client.transfer(0, account1.getValue(), 42 * Client.MICRO_LIBRA_COIN); 
```
_Warning: the transfer method uses a micro coin (millionth) as its unit value. Therefore, we need to modify the amount by a constant._

To be sure, we can check the accounts' balances.
```java
        balance0 = client.getBalance(0);
        balance1 = client.getBalance(account1.getValue());
```

#### Deploy a Move Contract 
It's time to go one step further and deploy your own Move contract. Inside `scripts/token.mvir` you will find a simple contract for a custom token. If you want to get familiar with the Move programming language, check the [official documentation](https://developers.libra.org/docs/move-overview).
First, we need to compile locally the contract into its binary form. Then we can deploy it on the blockchain: 
```java
        client.compile(
                0,
                scriptsPath + "token.mvir",
                true,
                "");

        client.publishModule(0, scriptsPath + "token.mv");
```

Second, we need to compile and run a script to bound these accounts to the newly deployed token:

```java
        client.compile(
                0,
                scriptsPath + "publish.mvir",
                false,
                "");

        client.executeScript(0, scriptsPath+"publish.mv", new String[0]);
        client.executeScript(1, scriptsPath+"publish.mv", new String[0]);
```

And finally, we can test the new token with some simple commands:
```java
        long sequence = client.getSequenceNumber(1);
        Pair<String, String> txn_event = client.getCommittedTxnsByAccSeq(1, sequence - 1);
        System.out.println("Account 0 balance = " + txn_event.getKey() + txn_event.getValue());

        Pair<String, String>[] txnEvents = client.getCommitedTxnByRange(100, 10, true);
        for ( Pair<String, String> x : txnEvents ){
            System.out.println("Account 0 balance = " + x.getKey() + x.getValue());
        }
```
_TODO: Wait for Hunter's answers to complete this section._

#### Test the Token Class
_TODO: Wait for Hunter's answers to complete this section._
```java
        Token token = new Token(client, account1.getValue(), "Token1", scriptsPath, "");

        token.deploy(1);
        token.publish(1);
        token.publish(0);

        token.mint(1, account0.getValue(), 1000);
        long tokenBalance = token.getBalance(0); 
```

### Run the Demo
Let's run the demo, to test the results. Simply run:
```
./run_SDK_Demo.sh
```
This script exports the correct Library Path and runs the _Demo.java_ file in the directory.
If everything goes well, you will see the following result:

<img src="https://i.ibb.co/9ZWTrWb/Screen-Shot-2020-04-01-at-17-37-46.png" width="800">

_TODO: show the updated outprint result_


### Congratulations!
You made your first transaction 🎉.

# Violas CLI
Using the command-line interface is probably the easiest way to start interacting with an authenticated Violas node.
In this section, we will take a look at how to run some basic instructions. Keep in mind that this guide is closely following the Libra CLI tutorial '[My First Transaction](https://developers.libra.org/docs/my-first-transaction)' since it constitutes the Violas core foundation.

We assume the following conditions:
* You are running on a Linux (e.g. Ubuntu 18.04) system.
* You have a stable connection to the internet.
* `git` is installed on your system.

## Connect to the Violas Network
### Prepare the CLI
```
wget https://violas.io/client/violas-client-218.tar.gz
tar -zxvf violas-client-218.tar.gz && cd violas-client/Ubuntu
```

### Let's connect to the testnet
```
./start_cli.sh
```

After a successful connection, you should now see the following:

<img src="https://violas.io/img/code.png" width="700">

## Create two accounts
When creating an account, the CLI generates locally a key-pair. 
Create the first account:
```
violas% account create
```
Now **repeat** the above command to create a second one. List the account created to verify that you're ready to continue:
```
violas% account list
```

If everything went smoothly, you should now see a similar output:
```
User account index: 0, address: f4a5c5b3f5f0f2e33994d63a43208d14b0e7a9c3d51a9e7afddbfd5f7fff910b, sequence number: 0, status: Local
User account index: 1, address: 960b371211c92ccc0019a0952d7c68a3f63c435d88c165f0fefdbea62b136c39, sequence number: 0, status: Local
Faucet account address: 000000000000000000000000000000000000000000000000000000000a550c18, sequence_number: 1168, status: Persisted
```

## Mint some Violas Coins
We now mint 100 and 50 vcoin (Violas coins) and assign them to _Account 0_ and _Account 1_ respectively. 
```
violas% account mint 0 100
violas% account mint 1 50 
```
After the minting transactions have been posted, we can now query the current balances:
```
violas% query balance 0
```
At this point, _Account 0_ should have 100 coins:
```
Balance is: 100.000000
```
### Transfer Coins 
It's time to send some coins. _Account 0_ sends 42 vcoin to _Account 1_.
```
violas% transfer 0 1 42
```
You can now check again the _Account 1_'s balance to verify the transaction:
```
violas% query balance 1
Balance is: 92.000000
```
### Congratulations!
You made your first transaction 🎉.