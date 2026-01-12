# Yral Auth V2

## Background

Yral Auth V2 follows standard OAuth 2.0 flows with minor extensions. Refer to [oauth.com](https://oauth.com) for comprehensive OAuth 2.0 documentation.

## Keywords

### `user_principal`

The principal of the user

### `<Yral Signature>`

JSON encoded signature from https://github.com/yral-dapp/yral-identity-ts/pkgs/npm/identity

### `DelegatedIdentityWire`

An ICP compatible DelegatedIdentity, serialized to be transport-friendly

```
{
  "from_key": [31, 32, 55, 33], // large list of bytes
  "to_secret": {/*Json Web Key, usually secp256k1*/},
  "delegation_chain": [{/*Signed Delegation*/}] // list of signed delegations
}
```

Typescript example of converting `DelegatedIdentityWire` to an IC-compatible Delegated Identity: 

https://github.com/yral-dapp/download-upload-service/blob/main/src/identity.ts#L51-L76

https://github.com/yral-dapp/download-upload-service/blob/main/src/identity.ts#L18-L29

## Endpoints

Base: `https://auth.yral.com/`

Token Endpoint: `/oauth/token`

Authorization Endpoint: `/oauth/auth`

JWKs Endpoint: `/.well-known/jwks.json`

[**RFC 8414** (Authorization Server Metadata)](https://datatracker.ietf.org/doc/html/rfc8414) is **not** supported

## Supported Flows

### Authorization Code Flow with SHA256 PKCE Challenge

Note: PKCE challenge with SHA256 is **mandatory**

Note: **Only** `response_type=code` is supported

Note: **Only** `response_mode=query` is supported

Supported Scopes: `openid`

### Token Grant with Authorization Code

Note: Client credentials are passed in request body

Note: Web Clients **MUST** pass `client_secret`

Note: Mobile/Native clients needn't pass `client_secret`

### Token Grant with Refresh Token

Note: Client credentials are passed in request body

Note: Web Clients **MUST** pass `client_secret`

Note: Mobile/Native clients needn't pass `client_secret`

### Token Grant with Client Credentials

This flow is used for generating **anonymous** identities. Each call will generate a **distinct** and **separate** identity

Note: Web Clients **MUST** pass `client_secret`

Note: Mobile/Native clients needn't pass `client_secret`

Note: Backend Services get a persistent identity. Meaning, they will get the same identity everytime


## Extensions

### Login Hint is used for connecting anonymous identities to logged in identities

`login_hint` parameter must be passed in the authorization code flow, if you want to connect an existing anonymous account(generated with client credentials flow) to a social account(e.g google).

`login_hint` must be the following JSON object, URL encoded:
```jsonc
{
  "user_principal":  "/*Principal*/",
  "signature": {/* Yral Signature*/}
}
```

The following message must be signed with `@yral-dapp/identity`

```ts
const msg = new Messsage()
  .withMethodName("yral_auth_v2_login_hint")
```

### Token Verification

A JWK endpoint is exposed, but the following **ES256** PKCS8 PEM key can also be used to verify the JWT tokens returned from Token Grant Flows:

```
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEoqN3/0RNfrnrnYGxKBgy/qHnmITr
+6ucjxStx7tjA30QJZlWzo0atxmY8y9dUR+eKQI0SnbQds4xLEU8+JGm8Q==
-----END PUBLIC KEY-----
```

### Access Token Claims

The following claims are provided in the JWT Access Token from token grant flow:

```jsonc
{
    "aud": "/*Client ID*/",
    "exp": 11414321413, // Expiry in Epoch seconds, usually 7 days after "iat"
    "iat": 11413332113, // Issued At time in Epoch Seconds
    "iss": "/*Issuer host*/", // usually "yral-auth-v2.fly.dev"
    "sub": "/* Principal Of the Identity*/",
    "nonce": "xyz131231", // Optionally set if client set a nonce during authorization code flow
    "ext_is_anonymous": false, // Whether this identity anonymous or not
}
```
### "id_token"

The token grant flow also returns an ID Token in the response in the "id_token" field  
See: https://auth0.com/blog/id-token-access-token-what-is-the-difference/  
It is a JWT with the following claims:

```jsonc
    {
    "aud": "/*Client ID*/",
    "exp": 11414321413, // Expiry in Epoch seconds, usually 7 days after "iat"
    "iat": 11413332113, // Issued At time in Epoch Seconds
    "iss": "/*Issuer host*/", // usually "yral-auth-v2.fly.dev"
    "sub": "/* Principal Of the Identity*/",
    "nonce": "xyz131231", // Optionally set if client set a nonce during authorization code flow
    "ext_is_anonymous": false, // Whether this identity anonymous or not
    "ext_delegated_identity": {/*DelegatedIdentityWire*/}
}
```

The returned delegated identity is valid for 7 days. The refresh token is valid for 30 days.

### The `provider` query parameter

Clients can pass a `provider` query parameter to completely bypass the landing page for yral-auth.

Currently supported providers are:

```
provider=google
provider=apple
provider=phone
```

## Phone Authentication

Phone authentication flow would provide id token and the rest of the flow remains similar to oauth process.


### Endpoints
```
POST /phone_auth_login

REQ Body JSON:

{
  "auth_client_query": {
    "response_type": "code",
    "client_id": "4ec00561-91bb-4e60-9743-8bed684145ba",
    "redirect_uri": "https://yral.com/auth/google_redirect",
    "state": "test-state-123",
    "code_challenge": "E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM",
    "code_challenge_method": "S256",
    "login_hint": LoginHint //optional
  },
  "phone_number": "91xxxxxxxxx"
}

Res:
 Cookies:
   - otp-token
   - auth-client-query
 Success:
  Null

 Error:

{
  "error": {
    "<error-kind>": "<error-descriotion>"
  },
  "error_description": "<error-description>"
}

```

```
POST /verify_phone_auth

Cookies:
   - otp-token
   - auth-client-query

Req Body:

{
  "verify_request": {
    "phone_number": "91xxxxxxxxx",
    "code": "xxxxxx",
    "client_state": "test-state-123"
  }
}


Res Body:

 Sucess:

 
  ["id-token-code", "<client-redirect-uri-along-with-id-token-code>"]


 Error:

{
  "error": {
    "<error-kind>": "<error-descriotion>"
  },
  "error_description": "<error-description>"
}

```