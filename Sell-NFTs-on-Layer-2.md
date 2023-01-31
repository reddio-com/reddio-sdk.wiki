## Overview

In this tutorial, we will use the marketplace to sell some NTFs.

### Step 1. List NFTs from Layer 2 balances

You could see your NFTs on Layer 2  from [Reddio Marketplace Demo account page](https://demos.reddio.com/account):

![image](https://user-images.githubusercontent.com/20221408/215674373-9830ad23-2166-4513-bca2-9b39e7fed5d1.png)


And you could also list NFTs by reddio java sdk:

```java
public class ListNftBalances {

    public static final String REDDIO_TEST_ASSET_ERC721_CONTRACT_ADDRESS = "0x941661bd1134dc7cc3d107bf006b8631f6e65ad5";

    public static void main(String[] args) throws ExecutionException, InterruptedException {
        StarkKeys starkKeys = DefaultEthereumInteraction.getStarkKeys("271fa765a53d2913df586db7efd05955e45753a35942ded78ba24090269ff36f", DefaultEthereumInteraction.GOERIL_ID);
        DefaultReddioRestClient testnet = DefaultReddioRestClient.testnet();
        ResponseWrapper<GetBalancesResponse> response = testnet.getBalances(GetBalancesMessage.of(
            starkKeys.getStarkKey(),
            REDDIO_TEST_ASSET_ERC721_CONTRACT_ADDRESS,
            100L,
            1L
        )).get();
        for (GetBalancesResponse.BalanceRecord item : response.getData().getList()) {
            if (DefaultReddioClient.TOKEN_TYPE_ERC721.equals(item.getType())) {
                System.out.println(String.format("NFT balance, token id: %s, contract: %s", item.getTokenId(), item.getContractAddress()));
            }
        }
    }
}
```

Execute the application, and the output will be like this:

<img width="637" alt="image" src="https://user-images.githubusercontent.com/20221408/215674398-a3e55875-9530-4df7-9bd9-2f142a49972f.png">


### Step 2. Sell NFT with `ReddioClient`

Now I am going to sell the NFT with token id `2708` as `0.003` ETH.

```java
    public static final String REDDIO_TEST_ASSET_ERC721_CONTRACT_ADDRESS = "0x941661bd1134dc7cc3d107bf006b8631f6e65ad5";

    public static void main(String[] args) {
        ReddioClient reddioClient = DefaultReddioClient.testnet();
        StarkKeys starkKeys = DefaultEthereumInteraction.getStarkKeys("<your-eth-private-key>", DefaultEthereumInteraction.GOERIL_ID);

        ResponseWrapper<OrderResponse> orderResponse = reddioClient.withStarkExSigner(starkKeys.getStarkPrivateKey()).orderWithEth(
            starkKeys.getStarkKey(),
            "ERC721",
            REDDIO_TEST_ASSET_ERC721_CONTRACT_ADDRESS,
            "2708",
            "0.003",
            "1",
            OrderBehavior.SELL
        ).get();
        System.out.println("order sequence id: " + orderResponse.data.getSequenceId());
    }
```

### Step 3. Execute the App

Execute the application, and the output will be like this:

<img width="394" alt="image" src="https://user-images.githubusercontent.com/20221408/215674825-91e0bac5-e141-498f-9893-bd9ccc9c7a5a.png">


And you could also see the NFT with token id `2708` on the marketplace:


![image](https://user-images.githubusercontent.com/20221408/215674734-7ee27b31-5464-4e9c-a823-366da56aeaa7.png)
