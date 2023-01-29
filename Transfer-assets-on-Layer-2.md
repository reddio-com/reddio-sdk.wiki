## Overview

Transfer assets on Layer 2 would be faster and more efficient than Ethereum, and have no gas fee.

We are going to transfer this NFT from account `Reddio Tutorial` to account `Reddio Tutorial Receiver`.


![2023-01-18-14-53-43](https://user-images.githubusercontent.com/20221408/213106082-11ce8854-3ffd-4c12-92e6-af18d4fb9789.png)


## 1. Create the Second Account

It requires two accounts to demo the transfer feature. The first account is just the so-called `Reddio Tutorial`, so we will create a new account as the second one.

Create a new account, naming it `Reddio Tutorial Receiver`.

### 2. Transfer Assets between Accounts

It requires stark private key to transfer assets, and Reddio Java SDK provides a method to get stark private key from Ethereum private key.

```java
    public static final String REDDIO_TEST_ASSET_ERC721_CONTRACT_ADDRESS = "0x941661bd1134dc7cc3d107bf006b8631f6e65ad5";

    public static void main(String[] args) {
        String senderEthPrivateKey = "sender-eth-private-key";
        String receiverEthPrivateKey = "receiver-eth-private-key";
        BigInteger senderStarkPrivateKey = DefaultEthereumInteraction.getStarkPrivateKey(senderEthPrivateKey, DefaultEthereumInteraction.GOERIL_ID);
        BigInteger receiverStarkPrivateKey = DefaultEthereumInteraction.getStarkPrivateKey(receiverEthPrivateKey, DefaultEthereumInteraction.GOERIL_ID);

        ReddioClient reddioClient = DefaultReddioClient.testnet();
        reddioClient.withStarkExSigner(senderStarkPrivateKey.toString(16)).transfer(
            "0x" + CryptoService.getPublicKey(senderStarkPrivateKey).toString(16),
            "1",
            REDDIO_TEST_ASSET_ERC721_CONTRACT_ADDRESS,
            // replace with your token id
            "token-id-to-deposit",
            DefaultReddioClient.TOKEN_TYPE_ERC721,
            "0x" + CryptoService.getPublicKey(receiverStarkPrivateKey).toString(16),
            4194303L
        );
        ResponseWrapper<TransferResponse> transferResponse = future.get();
        System.out.println(String.format("transfer NFT(token id: 2708): %s", transferResponse.getStatus()));
    }
```

### Step 3. Execute the App

Execute the application, and wait for a while, then you will see the output like this:

<img width="870" alt="image" src="https://user-images.githubusercontent.com/20221408/215314950-f39011f1-8836-482f-aa2c-40457a6f11c4.png">


It means the transfer has been completed.

Then we go back to the [Reddio Marketplace Demo](https://demos.reddio.com/account), click on the `Account` page, then take a look at assets under the `L2` tab, you will notice that the NFT has been transferred.

![image](https://user-images.githubusercontent.com/20221408/215314866-64f46373-9125-40e3-bc58-c184c89a1003.png)


Then we switch the connected wallet account to `Reddio Tutorial Receiver`, and take a look at assets under `L2` tab. You will notice that the NFT has been received.


![image](https://user-images.githubusercontent.com/20221408/215314919-8e53e4f3-66dd-4498-9031-7cb3ba0530be.png)
