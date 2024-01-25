# Using UserService class

## Overview

The `UserService` class in the Clerk Java SDK provides comprehensive functionalities to manage users. It allows you to create, read, update, and delete user information, along with several other user-related operations.

Below are detailed instructions on how to use the `UserService` class.

## Table of Contents

1. [Creating a New User](#creating-a-new-user)
2. [Listing All Users](#listing-all-users)
3. [Counting Users](#counting-users)
4. [Reading User Information](#reading-user-information)
5. [Updating User Information](#updating-user-information)
6. [Deleting a User](#deleting-a-user)
7. [Advanced Features](#advanced-features)

## Creating a New User

To create a new user, you will need to instantiate the `UserService` and call the `createUser` method with a `CreateUserRequest` object:

```java
UserService userService = client.getUserService();
CreateUserRequest request = new CreateUserRequest();
// Set required request parameters
User newUser = userService.createUser(request);
```

## Listing All Users

You can list all users using the `listAll` method:

```java
List<User> users = userService.listAll(new ListAllUsersRequest());
```

## Counting Users

To get the total count of users, use the `count` method:

```java
TotalCount userCount = userService.count(new ListAllUsersRequest());
```

## Reading User Information

To read a specific user's information by their ID, use the `read` method:

```java
User user = userService.read("userId");
```

## Updating User Information

To update user information, use the `update` method:

```java
UpdateUserRequest updateRequest = new UpdateUserRequest();
// Set required update parameters
User updatedUser = userService.update("userId", updateRequest);
```

## Deleting a User

To delete a user, use the `delete` method:

```java
DeletedObject deletedUser = userService.delete("userId");
```

## Advanced Features

The `UserService` class also provides advanced features like managing OAuth access tokens, enabling/disabling multi-factor authentication (MFA), banning/unbanning users, and managing organization memberships. Refer to the individual method documentation for more details.