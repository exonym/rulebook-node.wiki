# Rulebook Node API 
The Node API will be extended based on use cases.

> Please get in touch. hello@exonym.io

# General

API Key Setup Documentation:

To set up an API key for your application, follow these steps:

1. Log into the Exonym Control Panel using your primary admin account.
2. Select Access
3. Click Generate Api Key button
4. Once the key has been generated, copy it to the clipboard.
5. Ensure that you securely store the KID and Key Value as they are essential for accessing the API.

By following these steps, you will successfully set up an API key for your application. Remember to keep the API key information confidential to maintain the security of your system.

## End Points
If you're an Advocate Service that issues Rulebook credentials and operates with restricted onboarding permissions, you may need to make decisions regarding the following actions:

1. Issuing: Decide whether to grant a Rulebook credential to a user or entity. This action allows them to access the specified permissions and functionalities.

2. Facilitating Penalty: In certain cases, when a violation or breach occurs, you may need to initiate a penalty process. This could involve imposing penalties, restrictions, or other appropriate measures based on your rules and policies.

3. Revoking: Consider revoking a Rulebook credential previously issued to a user or entity. Revoking the credential will remove their access to the associated permissions and functionalities.


## Request Basis
Whenever you make a request you need to ensure that the `kid` and `key` passed as attributes:

```json
{
  "kid": "your_kid_value",
  "key": "your_key_value", 
  "...":"..."
}
```

# Issuance
```
POST

/issue
```

## Init

**Request**
|Attribute| Description|
|----|----|
|context|Provide a unique context string, so that the sigma protocol can be tracked |

**Response**
|Attribute| Description|
|----|----|
|imab|`IssuanceMessageAndBoolean` base64 |


## Solidify

**Request**
|Attribute| Description|
|----|----|
|context|Provide an initialized context string. |
|token| The base64 encoded token from the identity container.|

**Response**
|Attribute| Description|
|----|----|
|imab|`IssuanceMessageAndBoolean` base64 |


# Penalty
Currently penalties are dealt with off-line.

For the test net our focus is on automated onboarding.

> Check the product map for progress.

# Revoke
Currently revocation is executed manually via the control panel.

> Check the product map for progress.
