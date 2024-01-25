# Welcome to the Clerk Java SDK (Unofficial) Wiki

## Overview

The Clerk Java SDK (Unofficial) is a library designed to integrate Clerk services into Java applications. This SDK is not official and is not affiliated with Clerk.com, but aims to provide a user-friendly interface for working with Clerk APIs.

## Getting Started

Before diving into the details, make sure you've [installed the SDK](#installation) in your project. This guide assumes a basic understanding of Java and dependency management using Maven.

### [Installation](#installation)

### Prerequisites

For ease of using this library with frameworks like Quarkus, the Clerk Java SDK doesn't include any HTTP client
implementation. Instead, you need to provide your own RequestAdapter.

#### Using Quarkus

When using quarkus you can use this quarkus extension:

```xml

<dependency>
    <TODO></TODO>
</dependency>

```

#### Using Basic Java

If you are using basic java, you need to add one of those three dependencies:

OKHTTP:

```xml

<dependency>
    <groupId>com.microsoft.kiota</groupId>
    <artifactId>microsoft-kiota-http-okHttp</artifactId>
    <version>VERSION</version>
</dependency>

```

If you want to use Vert.x:

```xml

<dependency>
    <groupId>io.kiota</groupId>
    <artifactId>kiota-http-vertx</artifactId>
    <version>VERSION</version>
</dependency>

```

For basic java:

```xml

<dependency>
    <groupId>io.kiota</groupId>
    <artifactId>kiota-http-jdk</artifactId>
    <version>VERSION</version>
</dependency>

```

### Setting Up

For simplicity we will use the OkHttp implementation in this example. You can use any other implementation you want. If
you want to know more you can check
the [Kiota documentation](https://learn.microsoft.com/en-us/openapi/kiota/quickstarts/java).

```java
final ApiKeyAuthenticationProvider authProvider = new ApiKeyAuthenticationProvider("token", "authorization", ApiKeyLocation.HEADER, "https://api.clerk.com/v1");
final OkHttpRequestAdapter adapter = new OkHttpRequestAdapter(authProvider);
final ClerkClient client = new ClerkClient(adapter);
```

## SDK Components

The SDK is composed of several services, each tailored to a specific aspect of Clerk's functionality:

- [**UserService**](UserService): Manage user accounts, including creation, updates, and deletion.
- [**JWTService**](JWTService): Handle JWT operations such as decoding, verifying, and extracting claims.
- [**JWKService**](JWKService): Manage JSON Web Keys (JWKs) for token verification and other cryptographic operations.

## Features

- User Authentication and Management
- JWT Validation and Handling
- Efficient JWK Caching and Management
- [More Features...](#features)

## How-To Guides

Find practical guides on common tasks and workflows:

- [Creating a New User](UserService#creating-a-new-user)
- [Verifying JWT Tokens](JWTService#verifying-jwt-tokens)
- [Fetching JSON Web Keys](JWKService#fetching-all-jwks)
- [More Guides...](#how-to-guides)

## Advanced Topics

Dive deeper into advanced topics for more complex scenarios:

- [Custom JWT Claim Handling](JWTService#advanced-usage)
- [Handling Large User Bases](UserService#advanced-features)
- [Caching Strategies for JWKs](JWKService#caching-mechanism)
- [More Advanced Topics...](#advanced-topics)

## Contribution

Interested in contributing? We welcome contributions from the community. Please check out our [contribution guidelines](#contribution) for more information.

## Support and Contact

Have questions or need support? Feel free to open an issue in our [GitHub repository](https://github.com/zZHorizonZz/clerk-java-sdk).

## License

This SDK is released under the [Apache License, Version 2.0](LICENSE).