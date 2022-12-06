# Introduction

Reddio Java SDK provides Java libraries for using [Reddio API](https://docs.reddio.com/guide/api-reference/api-reference.html) with java async API.

# Getting Started

### 1. Import Reddio Java SDK with Maven / Gradle

Get the latest version on [Maven Central Repository](https://search.maven.org/artifact/com.reddio/reddio-api), and import it into your project.

Maven:

```xml
<dependency>
  <groupId>com.reddio</groupId>
  <artifactId>reddio-api</artifactId>
  <version>VERSION</version>
</dependency>
```

Gradle

```gradle
implementation 'com.reddio:reddio-api:VERSION'
```

### Example: Write a script to query the user's balances with stark_key

```java
public void getBalances() throws ExecutionException, InterruptedException {
    DefaultReddioRestClient restClient = DefaultReddioRestClient.testnet();
    CompletableFuture<ResponseWrapper<GetBalancesResponse>> balancesFuture = restClient.getBalances(GetBalancesMessage.of(
            "0x1c2847406b96310a32c379536374ec034b732633e8675860f20f4141e701ff4",
            "",
            100L,
            1L)
    );
    ResponseWrapper<GetBalancesResponse> result = balancesFuture.get();
    System.out.println(result.toString());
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
- Interact with Ethereum, deposit, withdrawal tokens.