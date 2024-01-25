# Using JWTService class

## Overview

The `JWTService` in the Clerk Java SDK is designed for handling JSON Web Tokens (JWT) related operations. This service allows for decoding JWTs, verifying token integrity, and extracting session claims.

## Table of Contents

1. [Decoding JWT Tokens](#decoding-jwt-tokens)
2. [Verifying JWT Tokens](#verifying-jwt-tokens)
3. [Parsing JWT Token Claims](#parsing-jwt-token-claims)
4. [Token Validation](#token-validation)
5. [Advanced Usage](#advanced-usage)

## Decoding JWT Tokens

The `decodeToken` method decodes a JWT token and extracts its claims. It's useful for scenarios where you need to access the claims within a JWT without verifying its signature.

### Usage Example

```java
String token = "your.jwt.token";
TokenClaims claims = jwtService.decodeToken(token);
// Access claims from the TokenClaims object
```

## Verifying JWT Tokens

The `verifyToken` method verifies a JWT token's integrity and authenticity. It checks the token's signature, expiration, and optionally, its issuer and audience.

### Usage Example

```java
String token = "your.jwt.token";
VerifyTokenOptions options = new VerifyTokenOptions();
// Configure options as needed
SessionClaims sessionClaims = jwtService.verifyToken(token, options);
// Use the verified SessionClaims
```

## Parsing JWT Token Claims

To verify a JWT token and parse its claims directly, use the `verifyTokenParseClaims` method. This is useful for custom JWT processing flows.

### Usage Example

```java
String jwtToken = "your.jwt.token";
JsonWebKey key = // retrieve your JsonWebKey
VerifyTokenOptions options = new VerifyTokenOptions();
// Configure options
SessionClaims claims = JWTService.verifyTokenParseClaims(jwtToken, key, options);
// Process the SessionClaims
```

## Token Validation

### Expiration Validation

The service automatically checks the token's expiration (`exp` claim) to ensure it's still valid.

### Issuer Validation

The issuer (`iss` claim) of the token can also be validated to ensure the token was issued by a trusted source.