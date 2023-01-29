It requires 2 account to demo the transfer feature. The first account is just so-called `Reddio Tutorial`, so we are going to create a new account as the second account.

We are going to transfer this NFT from account `Reddio Tutorial` to account `Reddio Tutorial Receiver`.

## 1. Create the Second Account

Create a new account, naming it as `Reddio Tutorial Receiver`.

## 2. Transfer Assets between Accounts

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
    }
```
