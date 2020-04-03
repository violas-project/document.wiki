This document will guide you through executing your first transaction on the Violas Blockchain. Before you follow the steps to execute your first transaction, we recommend that you read the following documents to familiarize yourself with the key aspects of the Violas ecosystem and the Violas protocol:

* [Violas Website](violas.io)
* [Violas White Paper](https://violas.io/documents/Violas-WhitePaper-EN.pdf)


You can interact with the blockchain, either through an SDK or through a command-line interface (CLI).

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
git clone https://github.com/palliums/ViolasSDKDemo.git && cd ViolasSDKDemo
```
_TODO: Provide a valid git_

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
Now we mint 100 and 50 vcoin (Violas coins) and assign them to _Account 0_ and _Account 1_ respectively. 
```java
        client.mint(0, 100);
        client.mint(1, 50);
```

#### Transfer Coins 
It's time to send some coins. _Account 0_ sends 42 vcoin to _Account 1_
```java
        client.transfer(0, account1.getValue(), 42 * Client.MICRO_LIBRA_COIN); 
```
To be sure, we can check the accounts' balances.
```java
        balance0 = client.getBalance(0);
        balance1 = client.getBalance(account1.getValue());
```

#### Deploy a Move Contract 
_TODO: Wait for Hunter's answers to complete this section._
```java
        client.compile(
                0,
                scriptsPath + "token.mvir",
                true,
                "");

        client.publishModule(0, scriptsPath + "token.mv");

        client.compile(
                0,
                scriptsPath + "publish.mvir",
                false,
                "");

        client.executeScript(0, scriptsPath+"publish.mv", new String[0]);
        client.executeScript(1, scriptsPath+"publish.mv", new String[0]);

        long sequence = client.getSequenceNumber(1);
        Pair<String, String> txn_event = client.getCommittedTxnsByAccSeq(1, sequence - 1);
        System.out.println("Account 0 balance = " + txn_event.getKey() + txn_event.getValue());

        Pair<String, String>[] txnEvents = client.getCommitedTxnByRange(100, 10, true);
        for ( Pair<String, String> x : txnEvents ){
            System.out.println("Account 0 balance = " + x.getKey() + x.getValue());
        }
```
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
This script export the correct Library Path and runs the _Demo.java_ file in the directory.
If everything goes well, you will see the following result:

<img src="https://i.ibb.co/9ZWTrWb/Screen-Shot-2020-04-01-at-17-37-46.png" width="800">

_TODO: show the updated outprint result_


Congratulations, you made your first transaction! 🎉


