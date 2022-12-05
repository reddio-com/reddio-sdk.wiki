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

# Available Features

- StarEx Cryptographic Library
- Low-Level and High-Level [Reddio API](https://docs.reddio.com/guide/api-reference/api-reference.html) client.
- Interact with Ethereum, deposit, withdrawal tokens.