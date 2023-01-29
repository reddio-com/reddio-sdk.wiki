## Overview

**Please ensure you have followed the former tutorials to initialize the project and get the test assets.**

As a demo, I would deposit this NFT to Layer 2 and withdraw it back to ETH.

![2023-01-18-14-44-44](https://user-images.githubusercontent.com/20221408/213105310-fa52c389-a281-4975-a7b5-399d9731cd4d.png)

> If you do not have any NFT, you can get test assets following [this tutorial](https://github.com/reddio-com/reddio-sdk/wiki/Prepare-a-test-account-and-test-assets)

## Deposit NFT to Layer 2

### Step 1. Create a new `Deposit` class

```java
package com.example.app;

public class Deposit {
    public static void main(String[] args) {
        // put your codes here
    }
}

```

### Step 2. Deposit NFT by `EthereumInteraction`

To deposit NFT to layer 2, it's required the private key to integrate with the Ethereum network. To export the private key from a wallet like Metamask, please refer to [this guide](https://metamask.zendesk.com/hc/en-us/articles/360015289632-How-to-export-an-account-s-private-key).

```java
    public static final String REDDIO_TEST_ASSET_ERC721_CONTRACT_ADDRESS = "0x941661bd1134dc7cc3d107bf006b8631f6e65ad5";

    public static void main(String[] args) throws ExecutionException, InterruptedException {
        EthereumInteraction ethInteraction = DefaultEthereumInteraction.build(DefaultReddioRestClient.testnet(),
            DefaultEthereumInteraction.GOERIL_ID,
            // you could also use your own ETH node, or other service like Infura, etc.
            "https://eth-goerli.g.alchemy.com/v2/<your-alchemy-api-key>",
            "your-eth-private-key"
        );
        String starkKey = "0x" + CryptoService.getPublicKey(ethInteraction.getStarkPrivateKey()).toString(16);
        CompletableFuture<LogDepositWithToken> future = ethInteraction.depositERC721(
            REDDIO_TEST_ASSET_ERC721_CONTRACT_ADDRESS,
            // replace with your token id
            "token-id-to-deposit",
            starkKey,
            GasOption.Market
        );
        LogDepositWithToken event = future.get();
        System.out.println(String.format("deposit NFT(token id: 2708) from %s to %s", event.depositorEthKey, event.starkKey));
    }
```

### Step 3. Execute the App

Execute the application, wait for a while, you will see the output like this:

<img width="1053" alt="2023-01-18-14-49-40" src="https://user-images.githubusercontent.com/20221408/213106014-bea36432-761c-4115-bd89-2638ff913546.png">


It means the deposit transaction has been completed.

Then we back to the [Reddio Marketplace Demo](https://demos.reddio.com/account), click into the `Account` page, then take a look in assets under `L2` tab, you will see the NFT has been deposited to Layer 2.

![2023-01-18-14-53-43](https://user-images.githubusercontent.com/20221408/213106082-11ce8854-3ffd-4c12-92e6-af18d4fb9789.png)

