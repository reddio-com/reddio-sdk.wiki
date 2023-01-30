## Overview

In this tutorial, we will use the marketplace to buy and sell some NTFs.


### Step 1. Pick the NFT you want to buy

You could see all the buyable NFTs in the [Reddio Marketplace Demo](https://demos.reddio.com/), the default page lists all the NFTs for sale, with the price.

![image](https://user-images.githubusercontent.com/20221408/215467913-a1a5ee91-0e36-4a7a-9344-8ac201fe86c2.png)


We could also list NFTs for sale with reddio java sdk:

```java
public class ListNftsForSale {
    public static final String REDDIO_TEST_ASSET_ERC721_CONTRACT_ADDRESS = "0x941661bd1134dc7cc3d107bf006b8631f6e65ad5";

    public static void main(String[] args) throws ExecutionException, InterruptedException {
        ReddioRestClient reddioRestClient = DefaultReddioRestClient.testnet();
        ResponseWrapper<OrderListResponse> orderList = reddioRestClient.orderList(OrderListMessage.of("", REDDIO_TEST_ASSET_ERC721_CONTRACT_ADDRESS, 100L, 1L, 0, null)).get();
        for (OrderListResponse.Order item : orderList.data.list) {
            System.out.println(String.format("NFT for sale, token id: %s, price %s", item.getTokenId(), item.getDisplayPrice()));
        }
    }
}
```

Execute this application, the output would be like:

<img width="406" alt="image" src="https://user-images.githubusercontent.com/20221408/215468120-d7668c81-95cb-4a25-b4ba-07b3c29153e0.png">


In this tutorial, we will buy the NFT with token id `2728`, the price is `0.001 ETH`.

### Step 2. Create a new `BuyNft` Class

```java
package com.example.app;

public class BuyNft {

    public static void main(String[] args) {

    }
}
```

### Step 3. Buy NFT with `ReddioClient`

```java
    public static final String REDDIO_TEST_ASSET_ERC721_CONTRACT_ADDRESS = "0x941661bd1134dc7cc3d107bf006b8631f6e65ad5";

    public static void main(String[] args) {
        ReddioClient reddioClient = DefaultReddioClient.testnet();
        EthereumInteraction ethInteraction = DefaultEthereumInteraction.build(
            DefaultReddioRestClient.testnet(),
            DefaultEthereumInteraction.GOERIL_ID,
            "",
            "<your-eth-private-key>"
        );
        String starkPrivateKey = ethInteraction.getStarkPrivateKey().toString(16);
        String starkKey = CryptoService.getPublicKey(ethInteraction.getStarkPrivateKey()).toString(16);
        ResponseWrapper<OrderResponse> orderResponse = reddioClient.withStarkExSigner(starkPrivateKey).orderWithEth(
            starkKey,
            "ERC721",
            REDDIO_TEST_ASSET_ERC721_CONTRACT_ADDRESS,
            "2728",
            "0.001",
            "1",
            OrderBehavior.BUY
        ).get();

        System.out.println("order sequence id: " + orderResponse.data.getSequenceId());
    }
```

### Step 4. Execute the App

Execute the application, and the output will be like:



