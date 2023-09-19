# Online Service Provider Verifications

Exonym OSP verifications support the following types of authentications:

| Authentication Type| Description |
|----|----|
| Pseudonymous, single-sign-on (endonym) | A unique endonym for that end-point | 
| Sybil | User has a Sybil credential |
| Rulebook | User requires a specific Rulebook credential |

A server can support multiple authentications for each user.

The front-end is handled via the `exonym.js` script and the back-end via the Java SDK.

## Authentication Process

1. Compute Challenge
2. Activate Authentication
3. Accept Proof Token

Note the initial `GET` may result in the discovery of an `endonym` for that user, if they are already authenticated within that context.

The result is an authenticated `endonym` for the user for the requested context.

Once a user has been authenticated there is no need for further authentications (email or password etc.)

> An `http` enabled microservice will be available for testing of the first deployment and will be based on the SDK. 

# Front-End

> `exonym.js` does not require any external libraries like `jquery`.

```javascript
function authCallBack(){
    console.log("Called Auth Callback");

}

exonym.ready(()=>{
    exonym.init(authCallBack);

});
```

The `init()` method prepares the page to authenticate a user for their session, or discovers an endonym for the context.

The `ready()` method executes the specified callback function once the webpage is fully loaded, with compatibility for older browsers.

Place the following scaffolding on the HTML page. 

```html 
<div id="exonymAuthWrapper" endPoint="exonym">
    <div id="exonymInvite">
        <div>Access with Exonym</div>
        <div id="exonymSignInButton">Sign in</div>
    </div>
    <div id="exonymProbeWrapper" class="exonymHide">
        <div id="exonymQrWrapper" class="exonymQrCode">
            <img id="exonymQrDisplay" class="exonymQrCode" src="#" alt="working">
        </div>
        <div id="exonymLinkWrapper" class="exonymPad">
            <a id="exonymLink" href="#">On Device Link</a>
        </div>
    </div>
</div>
```
> N.B All styles in `exonym.css` and HTML `id`s are namespaced with `exonym`.

Once a user is authenticated, `authCallBack()` will execute, which can make resource requests to other end-points.

The `endPoint="exonym"` attribute on the `exonymAuthWrapper` `div` defines what resource the user is required to authenticate for.

# Example Use Cases
> For SSO configurations, see below.

Consider a public forum that allows comments with anonymous up and down votes.

When a user interacts with a thread, they `POST` to a `/transact` endpoint;

```html
<div id="exonymAuthWrapper" endPoint="transact">
```
The endpoint decides the necessary authentication.

___

__Scenario:__ Alice doesn't have an account for the platform; but uses Exonym for another service.

___

## Public Read, Domain-Wide Authenticated Post
The platform offers a comment feature with service-wide public profile.

Alice comments on a public thread.

__POST__
```javascript
{"threadId" : "24ac0a92-f383-44fe-ad1d-bb39b9e7d6f2", "comment" : "Yes. We should do it!"}
```
__SSO CONFIGURATION__
```javascript
{"domain" : "https://example.com/global"}
```
As Alice isn't authenticated the platform maps the comment to the `sessionId`, keeps it in memory, and responds with an authentication challenge.

Alice is on a desktop and so scans the resulting QR code with her smartphone camera, which sends an authentication token to `https://example.com/exonym`

Once the token is received and verified, the `probe` is notified and the callback receives a unique endonym for the context `https://example.com/global`

As Alice doesn't have an account, the service assigns her a default profile with a random screen name and her comment is displayed.

The next time Alice authenticates; she will produce the same endonym and so she can manage her service profile.

## Public Read, Local Authenticated Post
SSO Configurations can be created at runtime, which allows for authentications at granular levels: so by forum, thread, or comment.

__SSO CONFIGURATIONS__
```javascript
{"domain" : "https://example.com/forum-uuid"}
{"domain" : "https://example.com/thread-uuid"}
{"domain" : "https://example.com/uuid"}
```
N.B. `https://example.com/` MUST be used as a prefix. This prevents cross platform coercion to reveal permanent identifiers.  If you want cross-platform identifiers, then they MUST have an expiry date within 1Y.

Offering these types of transactions carry service risk. There is nothing stopping an army of bots, for instance.

## Public Read, Public Vote
To allow comments and voting within a specific context, switch-on Sybil for clone account resistance.

__SSO CONFIGURATION__

```javascript
{"domain" : "https://example.com/comment-uuid", "sybil" : true }
```

> The configuration `"revealSybilClass" : true` parameter is slated for a future release.
>
> The classes are `person`, `entity`, `robot`, `product`, `representative`.

## Accountability
Finally, if you want a rulebook to impose accountability; add its URN.

__SSO CONFIGURATION__: To accept all Leads and Moderators under the identified rulebook.
```javascript
{
  "domain" : "https://example.com/transact",
  "honestUnder" : {
    "urn:rulebook:29a655983776d9cd7b4be696ed4cd773e63e6d640241e05c3a40b5d81f5d1f1c" : {
      "rulebookUID" : "urn:rulebook:29a655983776d9cd7b4be696ed4cd773e63e6d640241e05c3a40b5d81f5d1f1c",
      "leadBlacklist" : [],
      "moderatorBlacklist" : []
    }
  }
}
```

__SSO CONFIGURATION__: To blacklist an entire Trust Network
```javascript
{
  "domain" : "https://example.com/transact",
  "honestUnder" : {
    "urn:rulebook:29a655983776d9cd7b4be696ed4cd773e63e6d640241e05c3a40b5d81f5d1f1c" : {
      "rulebookUID" : "urn:rulebook:29a655983776d9cd7b4be696ed4cd773e63e6d640241e05c3a40b5d81f5d1f1c",
      "leadBlacklist" : [ "urn:rulebook:lead-name:29a655983776d9cd7b4be696ed4cd773e63e6d640241e05c3a40b5d81f5d1f1c" ],
      "moderatorBlacklist" : [  ]
    }
  }
}
```
__SSO CONFIGURATION__: To blacklist a Moderator.
```javascript
{
  "domain" : "https://example.com/transact",
  "honestUnder" : {
    "urn:rulebook:29a655983776d9cd7b4be696ed4cd773e63e6d640241e05c3a40b5d81f5d1f1c" : {
      "rulebookUID" : "urn:rulebook:29a655983776d9cd7b4be696ed4cd773e63e6d640241e05c3a40b5d81f5d1f1c",
      "leadBlacklist" : [  ],
      "moderatorBlacklist" : [ "urn:rulebook:lead-name:moderator-name:29a655983776d9cd7b4be696ed4cd773e63e6d640241e05c3a40b5d81f5d1f1c" ]
    }
  }
}
```
Recall that users can join multiple Moderators under a single Rulebook, so by blacklisting Leads and Moderators; the platform limits their governance possibilities __for this service only__ and does __not__ limit their ability to access it.

# Back-End
Requests for privileged access for authenticated users are verified with:

```Java
ExonymAuthenticate auth = ExonymAuthenticate.getInstance();
boolean alreadyAuth = auth.isAuthenticatedQuiet(sessionId, "context0");
```
The `...Quiet()` method results in a boolean and does not throw an exception if unauthenticated. 

The `context0` string in this example sets the authentication context and so it's 
easy to provide logic that says, if they're authenticated for `context1`, then they're 
authenticated for `context0`.

> `ExonymAuthenticate` will be enhanced with these configuration features before go-live.

## Set-up
To configure various types of authentication contexts, you would utilize the `SsoConfigWrapper`. 
Here, we guide you through setting up three different authentication mechanisms for each context.
Each example involves the creation of an `SsoConfigWrapper` instance, which is then customized 
according to the requirements of each authentication type.

### Basic Authentication

First, we establish basic authentication by creating an `SsoConfigWrapper` instance and setting the URL to the entry point on your domain:

```java
SsoConfigWrapper basic = new SsoConfigWrapper(myDomain + "/entry");
this.basic = basic.getConfig();
```

In this case, authentication requests will be directed to the provided domain. It's worth noting that the user identity (also referred to as the endonym) will be unique within the context of the designated URL string and cannot be linked to any other identifier provided by that user. 

### Sybil Authentication

Next, we set up Sybil authentication, which requires users to have before completed Exonym's Sybil onboarding process:

```java
SsoConfigWrapper sybil = new SsoConfigWrapper(myDomain + "/no-clones");
sybil.requireSybil(true);
this.sybil = sybil.getConfig();
```

Here, we are ensuring that users undergo a mandatory onboarding process before accessing the service, resisting unauthorized clone accounts.

### Rulebook Authentication

Lastly, we create a more complex authentication setup using rulebooks, which also requires users to have completed the Sybil onboarding:

```java
SsoConfigWrapper rulebooks = new SsoConfigWrapper(myDomain + "/accountability-required");
rulebooks.requireRulebook("urn:rulebook:29a655983776d9cd7b4be696ed4cd773e63e6d640241e05c3a40b5d81f5d1f1c");
rulebooks.addAdvocateToBlacklist("urn:rulebook:source:advocate:29a655983776d9cd7b4be696ed4cd773e63e6d640241e05c3a40b5d81f5d1f1c");
this.rulebook = rulebook.getConfig();
```

In this scenario, we are setting up a rulebook authentication process that mandates users adhere to specific rulebooks identified by their unique URNs. Furthermore, we have the ability to blacklist certain advocates to ensure a safer and more secure user environment.

Through these examples, you can establish different layers of security and verification processes as per your requirements. You can incorporate as many rulebooks as necessary to safeguard your platform and provide a secure user experience.


## Authentication
To authenticate using a given configuration, the following process is executed.

1. Register challenge to Session ID
2. Register Probe for Challenge (on click)
3. Accept Proof Token

To protect the user against shared endonyms between domains, the token is always posted to:

```
https://example.com/exonym
```

So the above `myDomain` variable would need to be set to `https://example.com`. 

Each service can have an infinite number of pseudonyms, but they must be under the same domain.  This is similar to CORS request limitations, but to protect users rather than resources. 

### Challenge
A challenge contains `json` data:
|Attribute|Description|
|---|---|
| `challenge` | The raw challenge string |
| `qrPngB64` | A QR code that can be displayed to the user |
| `link` | A universal link version of the challenge for authenticating on device |

:warning: ___This data must be displayed to the user after they select a 'Sign In' button.___

> This is handled by `exonym.js` and is only important if you are implementing your own front end script.

### Probe
On click of the 'Sign In' button, the browser sends a `{"probe":...` command.

> Recall, that they may be on device, or on a desktop authenticating from a new connection.  The job here is to successfully link the two together.

### Proof Token
The Proof Token is submitted via the user's wallet, which is a basic Smart Phone app.

The `Challenge` has all the data needed for the the user to produce a proof token and the proof token will be associated with the session where the challenge was sent.

As stated above: requests for privileged access for authenticated users are verified with:

```Java
ExonymAuthenticate auth = ExonymAuthenticate.getInstance();
boolean alreadyAuth = auth.isAuthenticatedQuiet(sessionId, "entry");
```


### Additional Information

`ExonymAuthenticate` should be extended into a local package with the `protected` methods overridden.

The class should be implemented as singleton, using your preferred approach.