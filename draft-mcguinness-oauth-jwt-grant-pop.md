---
title: "OAuth 2.0 Key-Bound JWT Authorization Grants"
abbrev: "JWT Grant PoP"
category: std
ipr: trust200902

docname: draft-mcguinness-oauth-jwt-grant-pop-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "Web Authorization Protocol"
keyword:
 - proof-of-possession
 - sender-constrained
 - DPoP
 - mutual TLS
 - token exchange
 - JWT authorization grant
venue:
  group: "Web Authorization Protocol"
  type: "Working Group"
  mail: "oauth@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/oauth/"
  github: "mcguinness/draft-mcguinness-oauth-jwt-grant-pop"
  latest: "https://mcguinness.github.io/draft-mcguinness-oauth-jwt-grant-pop/draft-mcguinness-oauth-jwt-grant-pop.html"

author:
 -
    fullname: "Karl McGuinness"
    initials: "K."
    surname: "McGuinness"
    organization: "Independent"
    email: "public@karlmcguinness.com"

normative:
  RFC6749:
  RFC7519:
  RFC7521:
  RFC7515:
  RFC7523:
  RFC7591:
  RFC7638:
  RFC7800:
  RFC8414:
  RFC8693:
  RFC8705:
  RFC9201:
  RFC9068:
  RFC9449:
  RFC8725:
  RFC9700:
  RFC10070:

informative:
  IANA.oauth-parameters:
  RFC6755:
  RFC7516:
  ID-CHAINING: I-D.ietf-oauth-identity-chaining
  ID-JAG: I-D.ietf-oauth-identity-assertion-authz-grant
  JWT-DPOP-GRANT: I-D.parecki-oauth-jwt-dpop-grant
  TE-CNF: I-D.mcguinness-oauth-token-exchange-cnf
  WAG: I-D.carleton-workload-authz-grant

--- abstract

This specification defines proof-of-possession bindings for OAuth 2.0 JSON Web Token (JWT) authorization grants using Demonstrating Proof of Possession (DPoP) and mutual TLS. It specifies how authorization servers represent and verify grant bindings, how those bindings constrain issued tokens, and how authorization servers advertise support for binding enforcement.

It also profiles OAuth 2.0 Token Exchange for obtaining key-bound JWT authorization grants.

--- middle

# Introduction

A party that obtains a bearer JWT authorization grant can redeem it at the token endpoint if it meets the authorization server's other requirements ({{Section 2.1 of RFC7523}}). Binding the grant to a key or certificate lets the server require evidence that the presenter holds the corresponding private key.

The *issuing authorization server* identifies the key or certificate in the grant. The *resource authorization server* is the authorization server at which the client redeems the grant. It verifies the binding however the client obtained the grant. For example, in {{ID-JAG}} and {{ID-CHAINING}} the client obtains a grant in one trust domain and redeems it in another. In {{WAG}}, a workload identity provider can issue the grant directly.

In the following example, the client uses OAuth 2.0 Token Exchange {{RFC8693}} to obtain a grant bound to its DPoP key K.

~~~ ascii-art
+--------+                                 +---------------+
|        |--(1) Token Exchange request --->|    Issuing    |
|        |     and DPoP proof for key K    | Authorization |
|        |                                 |    Server     |
|        |<-(2) grant with cnf for K ------|               |
|        |     and cnf response parameter  +---------------+
| Client |
|        |                                 +---------------+
|        |--(3) jwt-pop request ---------->|   Resource    |
|        |     with grant and DPoP proof   | Authorization |
|        |     for key K                   |    Server     |
|        |<-(4) access token --------------|               |
|        |     (normally bound to K)       |               |
+--------+                                 +---------------+
~~~
{: title="Issuing and Redeeming a DPoP-Bound Authorization Grant"}

The client signs a fresh DPoP proof for each endpoint with K. The issuer identifies K in the response so the client can check the binding even when the grant is encrypted. At redemption, the resource authorization server checks the proof against the signed grant.

This specification replaces {{JWT-DPOP-GRANT}} and {{TE-CNF}}. Its `jwt-pop` grant type ({{token-request}}) takes the place of the `jwt-dpop` grant type of {{JWT-DPOP-GRANT}} and supports both DPoP and mutual TLS; this specification does not define `jwt-dpop`. {{cnf-param}} incorporates the Token Exchange use of the `cnf` response parameter from {{TE-CNF}} for JWT authorization grants. A grant profile can require binding, restrict the confirmation methods, require sender-constrained access tokens, or specify additional grant validation and client authentication requirements. The profile can also define the relationship of the key holder to a client, subject, actor, or workload.

Processing of sender-constrained Token Exchange inputs beyond the proof of possession in {{issuer-processing}}, key substitution, and confirmation method transitions are outside the scope of this specification. Client identification and authentication use existing mechanisms. Refresh token lifecycles after redemption, workload key provisioning and attestation, and extensions to the set of confirmation methods are also outside its scope.

{::boilerplate bcp14-tagged}

# Key-Bound JWT Authorization Grants {#format}

An issuing authorization server binds a JWT authorization grant by including a confirmation claim (`cnf`, {{Section 3.1 of RFC7800}}) in the grant. The claim MUST be a JSON object containing exactly one member, either `jkt` or `x5t#S256`. A grant without a `cnf` claim is unbound. A grant with a malformed, multiple-member, or unsupported confirmation claim is rejected at redemption ({{processing}}).

An implementation MUST support at least one of these two confirmation methods in each authorization server role it implements. A client and both authorization servers need a common method for successful issuance and redemption.

## DPoP Key Binding {#dpop-binding}

The `jkt` member contains the base64url-encoded JWK SHA-256 thumbprint of the DPoP public key ({{Section 6.1 of RFC9449}}, {{RFC7638}}). To verify the binding, the recipient validates the DPoP proof for the HTTP request ({{Section 4.3 of RFC9449}}), computes the thumbprint of the proof's public key, and compares it with the string in `jkt`. The strings MUST match exactly.

The following example binds a grant for `https://as.example/` to the client's DPoP key.

~~~ json
{
  "iss": "https://issuer.example/",
  "sub": "U019488227",
  "aud": "https://as.example/",
  "iat": 1730000000,
  "exp": 1730000300,
  "jti": "9e43f81b64a33f20116179",
  "cnf": {
    "jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I"
  }
}
~~~
{: #ex-grant title="Claims of a DPoP-Bound Authorization Grant"}

## Mutual-TLS Certificate Binding {#mtls-binding}

The `x5t#S256` member contains the base64url-encoded SHA-256 thumbprint of the DER-encoded X.509 client certificate ({{Section 3.1 of RFC8705}}). The client proves possession of the corresponding private key during the mutual-TLS handshake. The recipient computes the thumbprint of the client certificate from the connection carrying the request. The resulting string MUST match the value of `x5t#S256` exactly. Renewing a certificate can change its thumbprint even if the public key is unchanged.

The following example identifies the certificate in a certificate-bound grant.

~~~ json
{
  "cnf": {
    "x5t#S256": "bwcK0esc3ACC3DB2Y5_lESsXE8o9ltc05O89jdN-dg0"
  }
}
~~~
{: #cert-example title="Confirmation Claim of a Certificate-Bound Authorization Grant"}

# Redeeming a Key-Bound Authorization Grant {#redemption}

## Token Request {#token-request}

The client presents the grant in a token request as specified in {{Section 2.1 of RFC7523}}. It selects a grant type that the resource authorization server supports and that the applicable grant profile and client registration permit. This specification defines `urn:ietf:params:oauth:grant-type:jwt-pop` (`jwt-pop`). It uses the request parameters and processing of `urn:ietf:params:oauth:grant-type:jwt-bearer` (`jwt-bearer`) with the additional requirement that the assertion be a key-bound JWT authorization grant.

For a DPoP-bound grant, the client MUST include a DPoP proof in the DPoP HTTP header field, signed with the key identified by the grant. For a certificate-bound grant, the client MUST present the identified certificate over mutual TLS, using the mutual-TLS token endpoint alias when the server publishes one ({{Section 5 of RFC8705}}). The client MUST omit the DPoP header when redeeming a certificate-bound grant.

For example, the client redeems the grant in {{ex-grant}} at the resource authorization server. The HTTP examples show form parameters before URL encoding, add line breaks for readability, and truncate tokens.

~~~ http-message
POST /token HTTP/1.1
Host: as.example
Content-Type: application/x-www-form-urlencoded
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2IiwiandrIjp7Imt0eSI6...

grant_type=urn:ietf:params:oauth:grant-type:jwt-pop
&assertion=eyJhbGciOiJFUzI1NiIsImtpZCI6IjE2In0...
~~~
{: #ex-redeem title="Access Token Request with a DPoP-Bound Authorization Grant"}

## Resource Authorization Server Processing {#processing}

The resource authorization server MUST apply the following requirements before issuing tokens. The binding checks apply whenever it accepts a JWT authorization grant, including under `jwt-bearer`. A client that authenticates and a client that obtains its grant outside Token Exchange are subject to the same checks. A server supporting DPoP also applies {{Section 5 of RFC9449}} to a presented proof, including when the grant is unbound. Token endpoint error responses use {{Section 5.2 of RFC6749}}. When several checks fail, the server MUST return the first applicable error in this order: `invalid_client` for failed client authentication, `unauthorized_client`, `invalid_dpop_proof` or `use_dpop_nonce`, `invalid_grant`, and `invalid_request`.

1. Validate the grant under {{Section 3 of RFC7523}}, as updated by {{Section 4 of RFC10070}}, and the rules of the applicable grant profile. The server MUST distinguish grants from other kinds of JWTs it receives ({{Section 3.12 of RFC8725}}). It MUST reject a JWT access token, including a JWT typed as `at+jwt` or `application/at+jwt` ({{Section 2.1 of RFC9068}}), with `invalid_grant`. When a profile identifies its JWTs by a JOSE `typ` header value, the server SHOULD reject a missing or different type with `invalid_grant` and MUST do so when the profile relies on that type. Use the comparison rules in {{Section 4.1.9 of RFC7515}} and, for a nested JWT, the type of the inner JWT ({{Section 3.11 of RFC8725}}).
2. If the grant has no `cnf` claim, reject the request with `invalid_grant` whenever `jwt-pop`, the grant profile, or server policy requires binding. When an unbound grant is permitted, process it under the applicable grant type and profile.
3. If the claim is present, verify that it has the form in {{format}} and that its sole member uses a method the server supports and permits for the grant. Reject a non-object value, an empty object, multiple members (including repeated names), an unknown or disallowed member, or a malformed thumbprint with `invalid_grant`. This check applies even if binding is optional, and it replaces the default of {{Section 3.1 of RFC7800}}, under which confirmation members that are not understood are ignored.
4. For a grant with a `cnf` claim, verify possession for its confirmation method as described below.
5. Enforce the client authentication and authorization requirements of OAuth, the applicable profile, and server policy. For example, a client required to authenticate must still authenticate when it proves possession of the grant key. A profile can permit redemption without separate client authentication ({{Section 3.1 of RFC7523}}).

For a `jkt` grant, the server MUST reject a missing proof with `invalid_grant`. It MUST validate a presented proof under {{Section 4.3 of RFC9449}}. An invalid proof yields `invalid_dpop_proof`. When a nonce challenge is required, the server returns `use_dpop_nonce` with a DPoP-Nonce header as specified in {{Section 8 of RFC9449}}. If the proof is valid but its public key does not match the grant's `jkt` ({{dpop-binding}}), the server MUST reject the request with `invalid_grant`.

For an `x5t#S256` grant, the server MUST reject a missing or mismatched client certificate with `invalid_grant` ({{mtls-binding}}). Checking the certificate binding does not require authenticating the client with that certificate or trusting its issuer ({{Section 4 of RFC8705}}). A server that supports DPoP MUST reject a request that also carries a DPoP header. The proof validation and nonce errors in {{RFC9449}} apply. If the proof is valid and the certificate matches, the error for combining the two methods is `invalid_request`. This lets the client omit the DPoP header on a subsequent request. A client cannot redeem a certificate-bound grant under this specification at an endpoint that requires DPoP on every request, or if it is registered with `dpop_bound_access_tokens` set to true ({{Section 5.2 of RFC9449}}).

If the server rejects the request, it MUST NOT consume the grant or invalidate it for a subsequent request. A grant already redeemed remains subject to the server's reuse checks. For example, after a nonce challenge a client can retry with the same single-use grant and a fresh proof containing the nonce. On success, normal single-use enforcement applies ({{single-use}}).

## Issued Token Binding {#token-response}

When a resource authorization server issues an access token for a key-bound grant, it SHOULD sender-constrain the access token. If the server sender-constrains an access token or refresh token by proof of possession at redemption, it MUST apply the grant's binding. For a DPoP-bound grant, use the same DPoP key. For a certificate-bound grant, use the same certificate. A TLS certificate used for client authentication during redemption of a DPoP-bound grant does not change this rule. If the grant profile, the client's registration, or server policy requires a sender-constrained token that the server cannot bind in this way, the server MUST reject the request with `invalid_grant`.

For a DPoP-bound access token the server returns `token_type=DPoP` ({{Section 5 of RFC9449}}). Certificate-bound access tokens follow {{Section 3 of RFC8705}}. A client that requires a DPoP-bound access token checks the returned token type as specified in {{Section 5 of RFC9449}}. Proof of possession at redemption establishes the binding of the grant even when the profile permits issuance of a bearer access token.

For refresh tokens, the requirements depend on whether the client authenticates.

* For a public client, including a client redeeming without authentication, {{Section 5 of RFC9449}} requires a refresh token issued in response to a DPoP proof to be bound to its key, even if the access token is unbound. For a certificate-bound grant, {{Section 4 of RFC8705}} recommends binding a public client's refresh token to its certificate. A public client's refresh token that is not sender-constrained requires rotation under {{Section 4.14.2 of RFC9700}}.
* For a confidential client that authenticates, {{Section 5 of RFC9449}} relies on binding the refresh token to the client and authenticating the client at refresh. It does not bind that refresh token to the DPoP key. A refresh token usable with replayable client credentials has the exposure described in {{proof-replay}}.

The same-key or same-certificate requirement applies to tokens issued in the redemption response. Subsequent refresh requests and the tokens issued in response follow the applicable OAuth specifications.

# Issuing a Key-Bound Authorization Grant {#issuance}

## Token Exchange Request {#te-request}

The Token Exchange rules in this specification apply when the issuing authorization server issues a JWT authorization grant through Token Exchange. The server determines the intended use of the issued credential from the requested token type and the exchange context. A grant profile can define a specific `requested_token_type` for its grants ({{Section 2.1 of RFC8693}}).

To request a DPoP binding, the client includes a DPoP proof in the Token Exchange request, signed with the key it will use at redemption. Each proof identifies the HTTP method and target URI of the request carrying it. In {{ex-binding-request}} the proof is for the issuer's token endpoint. The proof in {{ex-redeem}} is for the resource authorization server's token endpoint. Both servers need to accept the chosen signing algorithm.

~~~ http-message
POST /token HTTP/1.1
Host: issuer.example
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
Content-Type: application/x-www-form-urlencoded
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2IiwiandrIjp7Imt0eSI6...

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&requested_token_type=urn:ietf:params:oauth:token-type:jwt
&audience=https://as.example/
&subject_token=eyJraWQiOiJzMTZ0cVNtODhwREo4VGZCXzdrSEtQ...
&subject_token_type=urn:ietf:params:oauth:token-type:id_token
~~~
{: #ex-binding-request title="Token Exchange Request with a DPoP Proof"}

For certificate binding, the client uses mutual TLS and presents the certificate it will use at redemption. The grant profile or issuer configuration must enable grant binding to that certificate. Presenting a certificate for client authentication alone does not request grant binding. Likewise, the client metadata for certificate-bound access tokens in {{Section 3.4 of RFC8705}} concerns access tokens. This specification defines no additional per-request parameter or client metadata.

## Issuing Authorization Server Processing {#issuer-processing}

The issuing authorization server MUST validate the exchange under {{RFC8693}}, including the subject token and any actor token. It MUST NOT disregard an input token's sender constraint, whether conveyed in the token or obtained through token validation or server records. To accept a sender-constrained input, the server MUST verify that the request proves possession of each key or certificate to which the input is bound: a DPoP key by a valid DPoP proof whose public key matches it as in {{dpop-binding}}, and a certificate by a matching client certificate on the mutual-TLS connection as in {{mtls-binding}}. If the request does not, the server MUST reject the exchange with `invalid_request`, unless another specification or the grant profile defines how such an exchange is authorized and possession is established. A request for a particular output binding, or the requesting client's presence in an input token's audience, does not by itself satisfy an input constraint.

The server determines which grant bindings are permitted by the grant profile, server capabilities, and policy, and whether binding is required. An issuing authorization server that supports DPoP MUST validate any DPoP proof presented in the exchange under {{Section 4.3 of RFC9449}}, even when it will not issue a DPoP-bound grant. It MUST reject an invalid proof with `invalid_dpop_proof`, or issue a `use_dpop_nonce` challenge with a DPoP-Nonce header when required by {{Section 8 of RFC9449}}. When several checks fail, the server MUST return the first applicable error in this order: `invalid_client` for failed client authentication, `unauthorized_client`, `invalid_dpop_proof` or `use_dpop_nonce`, `invalid_request`, and `invalid_target`.

For an otherwise acceptable exchange, the server MUST apply the following rules to select the grant binding.

1. If the request has a valid DPoP proof and a DPoP binding is permitted, bind the grant to the proof's public key ({{dpop-binding}}).
2. If the request has a valid DPoP proof but DPoP binding is not permitted for this grant, issue an unbound grant if binding is optional. If binding is required, reject the exchange with `invalid_target`. In neither case may the server select a TLS certificate in place of the DPoP key.
3. If there is no DPoP proof and certificate binding is enabled for this grant, bind the grant to the certificate presented in the mutual-TLS handshake, if present ({{mtls-binding}}).
4. If no binding applies and binding is optional, normal Token Exchange processing applies and any grant issued is unbound. If binding is required, reject the exchange. If a DPoP proof would satisfy the requirement, return `invalid_dpop_proof`. Otherwise, if presenting a missing client certificate would satisfy the requirement, return `invalid_request`. In all other cases return `invalid_target` ({{Section 2.2.2 of RFC8693}}).

For a grant with several audiences, the issuing authorization server MUST NOT issue an unbound grant solely because one audience does not verify the binding, if it would bind the grant for another of those audiences alone. It can instead issue a bound grant, narrow the grant's audience as authorized, or reject the exchange.

The issuer MUST NOT bind a grant to a key or certificate whose possession was not established in this Token Exchange request. If it rejects the request, it MUST NOT consume a single-use subject or actor token, including by rotating a refresh token. An exchange that succeeds with an optional binding can consume such an input even if the client later discards the grant. A deployment requiring binding at issuance can express that requirement through a profile or issuer configuration.

## Token Exchange Response {#cnf-param}

This specification uses the existing `cnf` token response parameter ({{Section 3.2 of RFC9201}}) when the credential issued in the `access_token` field is a JWT authorization grant. The issuing authorization server MUST set `token_type` to `N_A` for a JWT authorization grant ({{Section 2.2.1 of RFC8693}}). For a bound grant, it MUST include a `cnf` response parameter containing the same member name and thumbprint as the grant's `cnf` claim; for an unbound grant, it MUST omit the parameter. These requirements concern the issued grant alone, including when the same response carries a refresh token.

The response to {{ex-binding-request}} carries the grant in {{ex-grant}}. The client can read the thumbprint directly from the response.

~~~ http-message
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "access_token": "eyJhbGciOiJFUzI1NiIsImtpZCI6IjE2In0...",
  "issued_token_type": "urn:ietf:params:oauth:token-type:jwt",
  "token_type": "N_A",
  "expires_in": 300,
  "cnf": {
    "jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I"
  }
}
~~~
{: #ex-te-response title="Token Exchange Response with the cnf Response Parameter"}

The client checks the binding before using the grant. After a DPoP request the expected binding is `jkt` for the key of the proof. For a request without DPoP, the client can accept `x5t#S256` for the presented certificate if certificate binding is expected under its profile or configuration. The client MUST discard the grant if any of the following conditions applies.

* The response omits `cnf` and the client requires binding.
* The response includes `cnf` but the client expects no binding.
* The response includes `cnf` and any check on a bound grant fails. The token type MUST be `N_A`, the parameter MUST have the form in {{format}}, and its member name and thumbprint MUST match the expected binding.
* The client can read the grant and the parameter and claim differ in presence, member name, or thumbprint, or the claim is malformed.

Only the last check requires reading the grant. The client applies all the response checks even if it treats the grant as opaque or the issuer encrypted it for the resource authorization server {{RFC7516}}. With optional binding, absence of the parameter signals an unbound grant. The response parameter communicates the issuer's decision over the TLS-protected token endpoint. Only the resource authorization server can enforce it, and that server uses the validated grant as its source of the binding ({{processing}}).

## Other Issuance Interfaces {#other-issuance}

JWT authorization grant profiles can define other issuance interfaces, such as a workload identity provider's token service. Such an interface MUST establish possession of the private key corresponding to the confirmation member and convey the resulting binding to the client. The interface defines how it meets those requirements. The resource authorization server applies {{redemption}} independently of the issuance mechanism.

# Authorization Server Metadata {#as-metadata}

A resource authorization server can advertise which grant bindings it enforces in its metadata {{RFC8414}}.

`jwt_grant_cnf_methods_supported`:
: A nonempty JSON array listing each confirmation method the server enforces for JWT authorization grants. This specification uses the values `jkt` and `x5t#S256`. The parameter is RECOMMENDED for an implementing resource authorization server and REQUIRED if it advertises `jwt-pop` in `grant_types_supported`. For every listed method the server MUST verify the binding whenever it accepts a JWT authorization grant containing that method, regardless of the grant type or profile.

A resource authorization server supporting `jwt-pop` SHOULD include the full grant type URI in `grant_types_supported`. Client grant-type registration uses the existing `grant_types` metadata ({{Section 2 of RFC7591}}). The `jwt-pop` grant type has no corresponding `response_types` value.

The following server advertises enforcement of both grant binding methods.

~~~ json
{
  "issuer": "https://as.example/",
  "token_endpoint": "https://as.example/token",
  "grant_types_supported": [
    "urn:ietf:params:oauth:grant-type:jwt-bearer",
    "urn:ietf:params:oauth:grant-type:jwt-pop"
  ],
  "jwt_grant_cnf_methods_supported": ["jkt", "x5t#S256"],
  "dpop_signing_alg_values_supported": ["ES256"]
}
~~~
{: title="Authorization Server Metadata with the jwt-pop Grant Type"}

Clients and issuers can use metadata validated under {{Section 3 of RFC8414}} as evidence for the listed methods. An absent parameter supplies no such evidence. Support for DPoP signing algorithms, certificate-bound access tokens, or mutual-TLS client authentication alone does not indicate that the server enforces grant bindings.

# Security Considerations {#security}

The security considerations of {{Section 8 of RFC7521}}, {{Section 6 of RFC7523}}, {{Section 5 of RFC8693}}, {{Section 11 of RFC9449}}, and {{Section 7 of RFC8705}} apply.

## Non-Enforcing Recipients and Grant Type Substitution {#non-enforcing-consumers}

A deployment that relies on sender constraint needs to establish that every authorized recipient enforces the grant's confirmation method. For example, if a grant has two audiences and only one verifies the binding, a holder of the stolen grant can still redeem it at the other audience if it meets that server's remaining requirements. Validated authorization server metadata, trusted configuration, or an applicable profile that requires enforcement at those recipients can supply this assurance. For an encrypted grant the client can rely on trusted information about its audiences from the profile or configuration.

An issuer can include a binding even when it lacks evidence about every recipient. The binding protects the grant wherever it is verified, and {{issuer-processing}} limits when an issuer can omit it for a grant with several audiences. Deployments that require enforcement can limit the grant's audience to recipients known to enforce the method.

The grant type in the request is outside the signed JWT. A holder can present the same assertion with `jwt-bearer`, even if the legitimate client would use `jwt-pop`. This is why {{processing}} applies under either grant type. A server that supports only the bearer grant procedure in {{RFC7523}} can ignore an unfamiliar claim ({{Section 4 of RFC7519}}). Advertising or selecting `jwt-pop` cannot establish enforcement by another recipient.

## Cross-JWT Confusion {#cross-jwt}

An issuer can sign both an access token and a JWT authorization grant for the same key. Even a matching proof and a trusted signature cannot distinguish them. The resource authorization server checks the intended audience and uses mutually exclusive validation rules for each JWT kind. In particular, explicit access token typing and any typing on which the grant profile relies must survive nested JWT processing ({{processing}}, {{Section 3.11 of RFC8725}}, {{Section 3.12 of RFC8725}}).

## DPoP Proof Replay {#proof-replay}

A DPoP proof at the token endpoint covers the HTTP method and target URI. It does not cover the grant, the Token Exchange inputs, or the TLS connection. An attacker that captures a complete request can replay it to the same endpoint during the proof acceptance window if it can also satisfy the server's client authentication requirements. A reusable client secret, for example, can accompany the replay.

At redemption, binding the access token to the grant's DPoP key limits use of that access token to a party that holds the key. A bearer access token issued for the same request can be used immediately. An unbound refresh token can also be used with replayable client authentication, even when the access token returned with it is DPoP-bound. Binding a token to a certificate chosen on a new TLS connection would let the party replaying the proof select a certificate it controls. The binding rules in {{issuer-processing}} and {{token-response}} exclude that outcome.

A resource authorization server that issues unbound access or refresh tokens for DPoP-bound grants SHOULD reject a DPoP proof whose `jti` it has already accepted at its token endpoint within the acceptance window ({{Section 11.1 of RFC9449}}). The same recommendation applies to an issuer that accepts a DPoP proof in an exchange and issues an unbound grant. Short proof lifetimes and server-provided nonces limit exposure. A nonce that can be used more than once does not detect reuse of a proof on its own.

## Exhaustion of Single-Use Grants {#single-use}

Binding a grant does not make it single-use. Authorization servers can limit reuse through short lifetimes and by tracking successful redemption, for example by grant issuer and `jti` ({{Section 4.1.7 of RFC7519}}). Recording a failed request as a redemption lets a party without the key exhaust a stolen grant and prevents the legitimate holder from retrying a nonce challenge. When enforcing single use, the server needs to prevent concurrent successful redemptions of the same grant.

## Key Possession and Client Identity

Possession identifies the private key available to the presenter. Its relationship to any named client, subject, workload, or actor depends on how the grant profile establishes that relationship. At the issuer, a DPoP proof is not cryptographically bound to accompanying client authentication ({{Section 11.11 of RFC9449}}). At redemption, a server that needs an authenticated client identity must apply the authentication requirements of the applicable profile and policy.

## Theft of Token Exchange Inputs

A stolen bearer subject or actor token can be exchanged by a party that meets the issuer's other requirements. That party can request an output grant bound to its own key. Binding the output is therefore no remedy for theft of an input. For a sender-constrained input, the issuing authorization server requires proof of possession unless another specification or the grant profile defines how the exchange is authorized ({{issuer-processing}}). This applies also when a resource server is authorized to receive an access token and subsequently presents it for exchange.

# Privacy Considerations {#privacy}

A confirmation thumbprint is a stable identifier. Resource authorization servers receiving grants for the same key or certificate can correlate the grants even if their subject identifiers differ. A client can limit correlation across recipients by using separate keys or certificates when the grant profile permits it. The privacy considerations in {{Section 8 of RFC8705}} also apply.

The Token Exchange response exposes the thumbprint to the requesting client even when the grant is encrypted. It identifies a key or certificate that the client used in the exchange. In this specification, the `cnf` response parameter and claim carry only a thumbprint.

# IANA Considerations {#iana}

## OAuth Parameters Registry

{{RFC9201}} registered `cnf` in the "OAuth Parameters" registry {{IANA.oauth-parameters}} for use in token responses. IANA is requested to add {{cnf-param}} of this document as a reference to the existing entry for its use with JWT authorization grants issued through Token Exchange.

## OAuth URI Registration

This specification requests registration of the following value in the "OAuth URI" registry {{IANA.oauth-parameters}} established by {{RFC6755}}.

URN:
: `urn:ietf:params:oauth:grant-type:jwt-pop`

Common Name:
: Proof-of-Possession JWT Authorization Grant

Change Controller:
: IETF

Specification Document(s):
: {{token-request}} of this document

## OAuth Authorization Server Metadata Registration

This specification requests registration of the following value in the "OAuth Authorization Server Metadata" registry {{IANA.oauth-parameters}} established by {{RFC8414}}.

Metadata Name:
: `jwt_grant_cnf_methods_supported`

Metadata Description:
: JSON array of the Confirmation Method Values whose binding the authorization server verifies in JWT authorization grants

Change Controller:
: IETF

Specification Document(s):
: {{as-metadata}} of this document

--- back

# Open Issues {#open-issues}

1. Grant type and capability signaling. Should a distinct grant type require binding, or should the existing JWT authorization grant type be used with metadata or profile requirements? [Issue #27](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/27)
2. Alignment with other specifications. Which requirements should {{ID-JAG}}, {{ID-CHAINING}}, and {{WAG}} adopt from this specification, and which belong in those profiles? [Issue #28](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/28)
3. Binding requests and required enforcement. Is per-request signaling needed to request or require a particular binding, including certificate binding? Who should establish that every recipient enforces it? [Issue #29](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/29)
4. Confirmation methods. Should DPoP be mandatory to implement? Are additional methods, representations, or extensibility rules needed? [Issue #30](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/30)
5. Key holder and client identity. What relationship should the key have to the client, subject, or actor? Should the base specification define when possession can substitute for client authentication? [Issue #31](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/31)
6. Binding of tokens issued at redemption. Should access token binding be mandatory? When should another key or method be permitted? Are additional refresh token binding or continuity rules needed? [Issue #48](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/48)
7. Sender-constrained Token Exchange inputs. Do input-token processing rules belong here or in an independent specification? When may an intended recipient exchange a token without holding its confirmation key? [Issue #69](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/69)
8. Establishing possession at issuance. May an issuance mechanism rely on previously established possession, such as key provisioning or workload attestation? Should the base specification set conditions for this? [Issue #71](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/71)
9. Scope of the confirmation response parameter. Should the Token Exchange use of the confirmation response parameter described here extend to token types other than JWT authorization grants? [Issue #72](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/72)

# Acknowledgments
{:numbered="false"}

The author thanks the authors and reviewers of {{TE-CNF}}, {{JWT-DPOP-GRANT}}, and {{ID-JAG}} for their work on grant binding and confirmation signaling.

# Document History
{:numbered="false"}

-00

* Initial version, building on {{JWT-DPOP-GRANT}} and {{TE-CNF}}.
