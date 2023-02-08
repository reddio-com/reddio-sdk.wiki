## Overview

We can withdraw our asset from Layer 2 to ETH.

The process of withdrawal requires 4 - 8 hours on testnet(8 - 16 hours on mainnet), because of the mechanism of ZK-Rollups.

In this tutorial, we are going to withdraw this NFT from Layer 2 to ETH.

![215664691-fed4491b-7bee-483b-995e-7a8223cc020d](https://user-images.githubusercontent.com/20221408/216237620-f9836a77-1deb-44b0-85f0-e91049e4e1c5.png)

## Step 1. Withdrawal from Layer 2 with `ReddioClient`

We could call reddio API to withdraw assets with `ReddioClient`:

```java
        ReddioClient reddioClient = DefaultReddioClient.testnet();
        StarkKeys starkKeys = DefaultEthereumInteraction.getStarkKeys("<your-eth-private-key>", DefaultEthereumInteraction.GOERIL_ID);
        reddioClient.withStarkExSigner(starkKeys.getStarkPrivateKey()).withdrawal(
            starkKeys.getStarkKey(),
            "1",
            REDDIO_TEST_ASSET_ERC721_CONTRACT_ADDRESS,
            "2728",
            "ERC721",
            "<your-eth-address>",
            4194303L
        ).get();
```

After executing the above code, you could find a certain NFT has gone from your balance. And you could find a related `Withdraw` record:

![image](https://user-images.githubusercontent.com/20221408/216239435-3974fd49-e563-48aa-a4ed-67690129b344.png)

That means reddio has handled the process of withdrawal.

## Step 2. Waiting for the asset to become available on ETH

The asset would be available on ETH in **4 - 8 hours** on testnet(**8 - 16 hours** on mainnet).

Once the asset is available on ETH, we could find it on the "Withdrawal Area":

![image](https://user-images.githubusercontent.com/20221408/216239785-588ddd47-8d2e-4021-a6b4-d0b4f4ea56b8.png)

We could also list the available NFT with `ReddioClient`:

```java
public class WithdrawalStatus {
    public static void main(String[] args) throws ExecutionException, InterruptedException {
        ReddioClient client = DefaultReddioClient.testnet();
        ResponseWrapper<WithdrawalStatusResponse> response = client.withdrawalStatus(WithdrawalStatusMessage.STAGE_WITHDRAWAREA, "0xB1A92fa2783daED8DF9ff6395a1D16e1F6fbd07C").get();
        for (WithdrawalStatusResponse.WithdrawalStatusRecord item : response.getData()) {
            System.out.println("Asset is available for withdrawal: " + item.symbol + " " + item.tokenId);
        }
    }
}
``` 

## Step 3. Withdrawal to your ETH address with `EthereumInteraction`

At last, we need to interact with the smart contract on Ethereum to complete the process of withdrawal. We could do that with `EthereumInteraction`:

```java
public class WithdrawalLayer1 {
    public static final String REDDIO_TEST_ASSET_ERC721_CONTRACT_ADDRESS = "0x941661bd1134dc7cc3d107bf006b8631f6e65ad5";

    public static void main(String[] args) throws ExecutionException, InterruptedException {
        DefaultReddioRestClient restClient = DefaultReddioRestClient.testnet();
        ResponseWrapper<GetContractInfoResponse> contractInfo = restClient.getContractInfo(GetContractInfoMessage.of("ERC721", REDDIO_TEST_ASSET_ERC721_CONTRACT_ADDRESS)).get();
        String assetType = contractInfo.getData().getAssetType();

        EthereumInteraction ethInteraction = DefaultEthereumInteraction.build(restClient,
            DefaultEthereumInteraction.GOERIL_ID,
            // you could also use your own ETH node, or other service like Infura, etc.
            "https://eth-goerli.g.alchemy.com/v2/<your-alchemy-api-key>",
            "<your-eth-private-key>"
        );
        TransactionReceipt txn = ethInteraction.withdrawalERC721("<your-eth-address>", assetType, "2728", GasOption.Market).get();
        String hash = txn.getTransactionHash();
        System.out.println("withdrawal NFT(token id: 2728)txn hash: " + hash);
    }
}
```

After executing the application, you could see the output like this:

<img width="827" alt="image" src="https://user-images.githubusercontent.com/20221408/216243636-196cc5f2-a6f8-4627-885d-493cd05bd83f.png">

It means the certain NFT has been withdrawn to your eth address. The related transaction in this tutorial could be found on [etherscan](https://goerli.etherscan.io/tx/0x6399a79719e18253ff7cbf0c5860e371ca252c6b5d2fc0d59118980a95ee680c).