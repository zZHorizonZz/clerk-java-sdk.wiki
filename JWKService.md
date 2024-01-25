# Using JWKService class

## Overview

The `JWKService` class in the Clerk Java SDK is designed to manage JSON Web Keys (JWKs), including fetching and caching them for efficient use. This service is vital for operations like JWT validation, where JWKs are used to verify the signatures of JWT tokens.

## Table of Contents

1. [Fetching All JWKs](#fetching-all-jwks)
2. [Retrieving a Specific JWK](#retrieving-a-specific-jwk)
3. [Caching Mechanism](#caching-mechanism)

## Fetching All JWKs

The `listAll` method of `JWKService` allows you to fetch all available JSON Web Keys from the server. This can be useful for operations where you need to access multiple keys or inspect available keys.

### Usage Example

```java
JWKService jwkService = new JWKService(clerkClient);
JsonWebKeySet jwks = jwkService.listAll();
// Use the JsonWebKeySet as needed
```

## Retrieving a Specific JWK

For most use cases, you'll want to retrieve a specific JWK by its Key ID (`kid`). The `getJWK` method handles this, automatically refreshing the cache if it's outdated or empty.

### Usage Example

```java
String kid = "your_key_id";
JsonWebKey jwk = jwkService.getJWK(kid);
// Use the JsonWebKey as needed
```

## Caching Mechanism

`JWKService` includes an efficient caching mechanism to store fetched JWKs, minimizing the need for repeated requests. The cache is automatically refreshed when it's invalid, ensuring up-to-date keys are always used.

### Cache Validation

The cache is considered invalid if:

- It's empty.
- The cached keys are expired.
- The keys haven't been fetched yet.

In any of these cases, `JWKService` will automatically refresh the cache the next time `getJWK` is called.