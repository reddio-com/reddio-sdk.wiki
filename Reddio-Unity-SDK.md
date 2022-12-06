# Introduction

Reddio Unity SDK provides unity CSharp scripts for using [Reddio API](https://docs.reddio.com/guide/api-reference/api-reference.html), in async/await pattern or Unity Coroutine pattern.

# Getting Started

### 1. Import Reddio Unity SDK and dependencies.

- Reddio Unity SDK requires [UniTask](https://github.com/Cysharp/UniTask) for providing APIs in Unity Coroutine style, you can download UniTask from [here](https://github.com/Cysharp/UniTask/releases)
- Download the latest version of Reddio Unity SDK [here](https://github.com/reddio-com/reddio-unity-sdk/releases).
- Optional: If you want to interact with the wallet application (eg. MetaMask), you should install WalletConnect by following [these instructions](https://github.com/WalletConnect/WalletConnectUnity#installation) 

After setup these packages for your Unity project, you can write scripts for your application with Reddio API.

### 2. Example: Write a script to query the user's balances with `stark_key`

With async/await:

```csharp
public async void GetBalance()
{
    var reddioRestClient = ReddioRestClient.Testnet();
    var balance = await reddioRestClient.GetBalance(
        new GetBalanceMessage("0x1c2847406b96310a32c379536374ec034b732633e8675860f20f4141e701ff4", ""));
    Debug.Log("balance: " + balance);
}
```

Or with Unity Coroutine:

```csharp
public void OnClick()
{
    StartCoroutine(GetBalance());
}

public IEnumerator GetBalance()
{
    var reddioRestClient = ReddioRestClient.Testnet();
    var unityClient = new ReddioUnityRestClient(reddioRestClient);

    yield return unityClient.GetBalance(
        new GetBalanceMessage("0x1c2847406b96310a32c379536374ec034b732633e8675860f20f4141e701ff4", ""),
        (balance) =>
        {
            Debug.Log("balance: " + balance);
            // your codes here
        },
        (error) => { // resolve the exception });
}
```

# Well-known Classes and Methods

## Low-Level API: `ReddioRestClient` and `DefaultReddioRestClient`
`com.reddio.api.v1.rest.ReddioRestClient` is the `interface` of Low-Level API for using [Reddio API](https://docs.reddio.com/guide/api-reference/api-reference.html), you could find the corresponding methods for each rest API.

`com.reddio.api.v1.rest.DefaultReddioRestClient` is the implementation of Low-Level Rest API, and there are two factory methods for instantiating: `DefaultReddioRestClient.mainnet()` and `DefaultReddioRestClient.testnet()`.

## High-Level API: `ReddioClient` and `DefaultReddioClient`

`com.reddio.api.v1.ReddioClient` is the `interface` for High-Level API. It encapsulates the complex and boring codes for signing the request with StarEx Cryptographic Library for easy-to-use purposes. 

`com.reddio.api.v1.ReddioClient.WithStarkExSigner` is the `interface` for Ethereum interactions like deposit and withdrawal on Layer1. `WithStarkExSigner` could be spawned from `ReddioClient` with a private key.

The default implementations are `com.reddio.api.v1.DefaultReddioClient` and `com.reddio.api.v1.DefaultReddioClient.DefaultWithStarkExSigner`

We recommend using High-Level API for a better experience.

## StarEx Cryptographic Library: `CryptoService`

`com.reddio.crypto.CryptoService` provides interaction with StarEx Cryptographic, like Signing and Public-key cryptography related methods.

# Available Features

- StarEx Cryptographic Library
- Low-Level and High-Level [Reddio API](https://docs.reddio.com/guide/api-reference/api-reference.html) client.
