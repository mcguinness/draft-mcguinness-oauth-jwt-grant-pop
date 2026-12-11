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

This specification defines how an OAuth 2.0 client proves possession of a private key when redeeming a JSON Web Token (JWT) authorization grant. It supports Demonstrating Proof of Possession (DPoP) and mutual TLS.

It defines the `jwt-pop` grant type for requests that require a key-bound grant, specifies how the grant's binding applies to issued tokens, and defines metadata for advertising the confirmation methods an authorization server enforces. It also profiles OAuth 2.0 Token Exchange for obtaining key-bound JWT authorization grants.

--- middle

# Introduction

The JWT authorization grant of {{Section 2.1 of RFC7523}} is a bearer credential. A party that obtains such a grant can redeem it at the token endpoint if the party meets the authorization server's other requirements. {{RFC7800}} defines the `cnf` claim for declaring a proof-of-possession key in a JWT, and DPoP {{RFC9449}} and mutual TLS {{RFC8705}} sender-constrain access tokens. Neither {{RFC7523}} nor {{RFC7800}} specifies how a token endpoint verifies possession of such a key for a JWT authorization grant.

JWT authorization grant profiles can differ in how grants are issued, which claims they require, and how clients authenticate. This specification defines common rules that profiles can use to identify a key or certificate and verify possession of the corresponding private key at redemption.

A grant issuer binds a grant to a DPoP key or a mutual-TLS client certificate by including a `cnf` claim ({{format}}). The resource authorization server verifies the binding at redemption regardless of how the client obtained the grant ({{redemption}}). If the resource authorization server binds an access token or refresh token to a key or certificate in the redemption response, it uses the grant's key or certificate ({{token-response}}). This specification also profiles OAuth 2.0 Token Exchange {{RFC8693}} for obtaining key-bound grants ({{issuance}}) and defines metadata for advertising the confirmation methods a server enforces ({{as-metadata}}).

The client can obtain a grant in one trust domain and redeem it in another, as in {{ID-JAG}} and {{ID-CHAINING}}, or obtain it from a workload identity provider, as in {{WAG}}. A grant profile can use the grant format ({{format}}) and the redemption requirements ({{redemption}}) without Token Exchange. {{other-issuance}} covers other issuance mechanisms.

In the following example, the client uses Token Exchange to obtain a grant bound to its DPoP key K.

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

The client signs a fresh DPoP proof for each endpoint with K. The issuer identifies K in the response so the client can check the binding even when the grant is encrypted. At redemption, the resource authorization server checks the proof against the signed grant. Certificate binding follows the same steps when the grant profile or issuer configuration enables it, with the client presenting its certificate over mutual TLS instead of sending DPoP proofs.

The `jwt-pop` grant type requires a key-bound grant. A client can also present a key-bound grant using `jwt-bearer` when the resource authorization server, the grant profile, and any applicable client registration permit it. In either case, the resource authorization server verifies the binding.

This specification does not define key substitution, changes of confirmation method, workload key provisioning or attestation, or confirmation methods beyond the two in {{format}}. Authorization and proof-of-possession rules for sender-constrained Token Exchange inputs are left to other specifications and grant profiles ({{validate-inputs}}). Beyond the binding rules in {{token-response}}, existing OAuth specifications govern refresh tokens.

This specification replaces {{JWT-DPOP-GRANT}}. The `jwt-pop` grant type ({{token-request}}) takes the place of the `jwt-dpop` grant type of {{JWT-DPOP-GRANT}} and supports both DPoP and mutual TLS. For JWT authorization grants, {{cnf-param}} takes the place of {{TE-CNF}}.

## Conventions and Terminology

{::boilerplate bcp14-tagged}

This specification uses the terms "access token", "refresh token", "authorization server", "token endpoint", "grant type", "client", "public client", and "confidential client" defined by {{RFC6749}}. It defines the following terms.

Grant issuer (issuer):
: The entity that issues a JWT authorization grant. For a key-bound grant, the issuer identifies the key or certificate in the grant's `cnf` claim. In Token Exchange, the grant issuer is the issuing authorization server.

Resource authorization server:
: The authorization server at which the client redeems a JWT authorization grant.

Key-bound grant (bound grant):
: A JWT authorization grant with a `cnf` claim as defined in {{format}}. The grant is DPoP-bound if the claim has a `jkt` member and certificate-bound if the claim has an `x5t#S256` member. A grant without a `cnf` claim is unbound.

Grant profile:
: A specification or deployment agreement that defines a kind of JWT authorization grant. A grant profile can require binding, restrict the confirmation methods, require sender-constrained access tokens, or define additional grant validation and client authentication requirements. It can also define relationships between a key and a client, subject, actor, or workload.

# Grant Format and Confirmation Methods {#format}

The issuer binds a JWT authorization grant by including a `cnf` claim ({{Section 3.1 of RFC7800}}). An absent claim indicates an unbound grant. A present claim MUST be a JSON object containing exactly one member, either `jkt` or `x5t#S256`, with the thumbprint value defined below. A recipient MUST compare thumbprints as exact strings.

An implementation MUST support at least one of these two confirmation methods in each role it performs as a grant issuer or resource authorization server. The client, grant issuer, and resource authorization server need a common method to issue and redeem a key-bound grant.

## DPoP Key Binding {#dpop-binding}

The `jkt` value is the base64url-encoded JSON Web Key (JWK) SHA-256 thumbprint of the DPoP public key ({{Section 6.1 of RFC9449}}, {{RFC7638}}). The recipient computes the thumbprint from the public key of the validated DPoP proof.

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

The `x5t#S256` value is the base64url-encoded SHA-256 thumbprint of the DER-encoded X.509 client certificate ({{Section 3.1 of RFC8705}}). The client proves possession of the private key in the mutual-TLS handshake. The recipient uses the certificate from the connection carrying the request. A renewed certificate can have a different thumbprint even if the key is unchanged.

The following example identifies the certificate in a certificate-bound grant.

~~~ json
{
  "cnf": {
    "x5t#S256": "bwcK0esc3ACC3DB2Y5_lESsXE8o9ltc05O89jdN-dg0"
  }
}
~~~
{: #cert-example title="Confirmation Claim of a Certificate-Bound Authorization Grant"}

# Authorization Grant Redemption {#redemption}

## Access Token Request {#token-request}

The client sends the JWT authorization grant in the `assertion` parameter of the token request. It uses a grant type that the resource authorization server supports and that the grant profile and applicable client registration permit.

This specification defines the grant type `urn:ietf:params:oauth:grant-type:jwt-pop` (`jwt-pop`). It uses the request parameters and processing of `urn:ietf:params:oauth:grant-type:jwt-bearer` (`jwt-bearer`, {{Section 2.1 of RFC7523}}) and requires a key-bound JWT authorization grant. By selecting `jwt-pop`, the client can require the server to reject an unbound grant even when the server accepts unbound grants under `jwt-bearer`.

For a DPoP-bound grant, the client MUST include a DPoP proof in the DPoP HTTP header field, signed with the key identified by the grant. For a certificate-bound grant, the client MUST present the identified certificate over mutual TLS, using the mutual-TLS token endpoint alias when the server publishes one ({{Section 5 of RFC8705}}). The client MUST omit the DPoP header when redeeming a certificate-bound grant.

The client ensures that the grant's audience is appropriate for the resource authorization server ({{Section 4 of RFC10070}}). For an encrypted grant, the client can use trusted audience information from the profile or configuration ({{non-enforcing-consumers}}).

In {{ex-redeem}}, the client redeems the grant in {{ex-grant}}. The grant's audience is the server's issuer identifier, `https://as.example/`. The client signs the DPoP proof for the server's token endpoint, `https://as.example/token`.

The HTTP examples show form parameters before URL encoding, add line breaks for readability, and truncate tokens.

~~~ http-message
POST /token HTTP/1.1
Host: as.example
Content-Type: application/x-www-form-urlencoded
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2IiwiandrIjp7Imt0eSI6...

grant_type=urn:ietf:params:oauth:grant-type:jwt-pop
&assertion=eyJhbGciOiJFUzI1NiIsImtpZCI6IjE2In0...
~~~
{: #ex-redeem title="Access Token Request with a DPoP-Bound Authorization Grant"}

## Authorization Grant Processing {#processing}

The resource authorization server MUST perform the following checks before issuing tokens, regardless of the issuance interface or grant type, including `jwt-bearer`. Token endpoint error responses follow {{Section 5.2 of RFC6749}}.

* Validate the grant under {{Section 3 of RFC7523}}, as updated by {{Section 4 of RFC10070}}, and the applicable grant profile. Apply mutually exclusive validation rules for different kinds of JWTs, including applicable typing requirements ({{Sections 3.11 and 3.12 of RFC8725}}). Reject a JWT access token, including one typed as `at+jwt` or `application/at+jwt` ({{Section 2.1 of RFC9068}}), with `invalid_grant`.
* Require a `cnf` claim when `jwt-pop`, the profile, or server policy requires binding. Whenever the claim is present, check its form ({{format}}), confirm that its method is supported and permitted, and verify possession as described below. Return `invalid_grant` for a missing required claim, a malformed claim, or an unsupported or disallowed method. These checks replace the default of {{Section 3.1 of RFC7800}}, under which confirmation members that are not understood are ignored.
* Enforce the client authentication and authorization requirements of OAuth, the profile, and server policy independently of the grant binding. A profile can permit redemption without separate client authentication ({{Section 3.1 of RFC7523}}). A client can authenticate with mutual TLS while redeeming a DPoP-bound grant.

A server supporting DPoP MUST validate a presented proof under {{Sections 4.3 and 5 of RFC9449}}, including for an unbound grant. Return `invalid_dpop_proof` for an invalid proof, or `use_dpop_nonce` with a DPoP-Nonce header when a nonce challenge is required ({{Section 8 of RFC9449}}). For a DPoP-bound grant, reject a missing proof or a valid proof whose public key thumbprint does not match `jkt` with `invalid_grant`.

For a certificate-bound grant, reject a missing or mismatched certificate with `invalid_grant`. Checking the certificate binding does not require authenticating the client with that certificate or trusting the certificate's issuer ({{Section 4 of RFC8705}}). A server supporting DPoP MUST reject a request combining a certificate-bound grant with a DPoP header. With a matching certificate and valid proof, return `invalid_request`.

A client that a server requires to send DPoP on every token request cannot redeem a certificate-bound grant at that server. This includes a client registered with `dpop_bound_access_tokens` set to `true` ({{Section 5.2 of RFC9449}}).

The server MUST NOT consume or otherwise invalidate a grant solely because it rejects the request. After a nonce challenge, the client can retry with the same single-use grant and a fresh proof containing the nonce ({{single-use}}).

## Access Token Response {#token-response}

When redeeming a key-bound grant, the resource authorization server SHOULD sender-constrain the access token. If it binds an access token or refresh token to a key or certificate in the redemption response, it MUST use the same DPoP key or the same certificate as the grant. A TLS certificate used for client authentication during redemption of a DPoP-bound grant does not change this rule.

For a key-bound grant, the server MUST reject the request with `invalid_grant` if it cannot use the grant's key or certificate to satisfy a token binding requirement of the grant profile, the client's registration, or server policy.

For a DPoP-bound access token, the server returns `token_type=DPoP` ({{Section 5 of RFC9449}}). Certificate-bound access tokens follow {{Section 3 of RFC8705}}. A client that requires a DPoP-bound access token checks the returned token type as specified in {{Section 5 of RFC9449}}. Proof of possession at redemption verifies the binding of the grant even when the profile permits issuance of a bearer access token.

The same-key or same-certificate requirement applies only to tokens issued in the redemption response. Subsequent refresh operations follow the applicable OAuth specifications.

### Refresh Token Binding {#refresh-tokens}

A Token Exchange response can include a refresh token alongside the JWT grant ({{Section 2.2.1 of RFC8693}}). A redemption response can likewise include a refresh token alongside the access token. At either endpoint, determine the refresh token's protection from the client and the proof presented in that request. For this purpose, a client that makes the request without client authentication is treated as a public client.

* For a public client presenting a valid DPoP proof, a server supporting DPoP MUST bind the refresh token to the proof's public key ({{Section 5 of RFC9449}}). This applies even when the JWT grant or access token returned in the same response is unbound.
* For public clients using certificate-bound tokens, {{Section 4 of RFC8705}} recommends binding the refresh token to the client's certificate.
* A public client's refresh token that is not sender-constrained requires rotation under {{Section 4.14.2 of RFC9700}}. Rotation is not an alternative for a public client that presents a valid DPoP proof to a server supporting DPoP.
* For an authenticated confidential client, {{Section 5 of RFC9449}} relies on the refresh token's binding to the client and client authentication at refresh. Such a refresh token can still be used with replayable client credentials ({{proof-replay}}).

# Authorization Grant Issuance {#issuance}

## Token Exchange Request {#te-request}

The requirements in {{te-request}} through {{cnf-param}} apply when a client uses Token Exchange to obtain a JWT authorization grant. The issuer determines the intended use of the credential from the requested token type and the exchange context. A grant profile can define a specific `requested_token_type` for its grants ({{Section 2.1 of RFC8693}}).

To request a DPoP binding, the client sends a proof in the DPoP header. It signs the proof for the issuer's token endpoint with the key it will use at redemption. Both authorization servers need to accept the signing algorithm.

The requested token type in {{ex-binding-request}} identifies the JWT format. In this example, the client and issuer have agreed that a JWT requested for the audience `https://as.example/` is an authorization grant.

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

For certificate binding, the client presents the certificate it will use at redemption, using the issuer's mutual-TLS token endpoint alias when published ({{Section 5 of RFC8705}}). The grant profile or issuer configuration must enable certificate binding for the grant. A certificate used for client authentication alone does not request binding. The `tls_client_certificate_bound_access_tokens` client metadata parameter ({{Section 3.4 of RFC8705}}) concerns access tokens and does not by itself request grant binding. This specification defines no additional request parameter or client metadata.

A DPoP proof affects grant binding selection even when the client sends it to satisfy an input token constraint or a client registration requirement ({{select-binding}}). A client required to send such a proof cannot obtain a certificate-bound grant through this procedure.

If binding is optional for the issuer and DPoP binding is prohibited for the grant, the issuer can return an unbound grant even when the client presents a valid DPoP proof. A client that requires binding discards the grant, but the successful exchange may already have consumed a single-use input ({{apply-binding}}, {{cnf-param}}).

## Token Exchange Request Processing {#issuer-processing}

If the issuer rejects the exchange at any stage, it MUST NOT consume a single-use subject or actor token, including by rotating a refresh token.

### Input Token Validation {#validate-inputs}

The issuing authorization server MUST validate the exchange under {{RFC8693}}, including the subject token and any actor token. It MUST NOT disregard a sender constraint on either token, whether the constraint comes from the token, token validation, or server records.

For each sender-constrained input, the issuer MUST identify the independently defined authorization and proof-of-possession rules that apply to that input. Another specification or the grant profile can define these rules. If no rules apply, the issuer MUST reject the exchange with `invalid_request`.

The issuer MUST verify that the request satisfies the applicable rules. If the request does not satisfy them, the issuer MUST reject the exchange with the error specified by those rules or their proof mechanism, such as `use_dpop_nonce` ({{Section 8 of RFC9449}}). If neither specifies an error, return `invalid_request`.

Neither a request for a particular grant binding nor the requesting client's presence in an input token's audience is sufficient by itself to satisfy that token's sender constraint.

### Proof Validation and Grant Binding Selection {#select-binding}

The issuer determines the permitted and required bindings from the grant profile, its capabilities, and policy. An issuer that does not support DPoP MUST reject a request carrying a DPoP header with `invalid_request`.

An issuer supporting DPoP MUST validate a presented proof under {{Section 4.3 of RFC9449}}, even when DPoP binding is prohibited for the grant. It MUST return `invalid_dpop_proof` for an invalid proof or challenge with `use_dpop_nonce` and a DPoP-Nonce header as required by {{Section 8 of RFC9449}}.

For an otherwise acceptable exchange, the issuer MUST select the grant binding as follows.

1. With a valid DPoP proof, select the proof's public key if DPoP binding is permitted for the grant. If DPoP binding is not permitted, select no binding. The issuer MUST NOT select a certificate when a DPoP header is present.
2. Without a DPoP header, select the presented TLS client certificate if certificate binding is enabled for the grant and the client proved possession in the handshake. Otherwise, select no binding.

### Grant Issuance and Error Responses {#apply-binding}

If the selection does not satisfy a required binding, the issuer MUST reject the exchange. In that case, return the first applicable error.

1. Return `invalid_dpop_proof` if the request lacks a DPoP header and a DPoP proof would satisfy the requirement.
2. Return `invalid_request` if the request lacks a DPoP header and only a missing client certificate would satisfy the requirement.
3. Otherwise, return `invalid_target` ({{Section 2.2.2 of RFC8693}}).

If binding is optional and the issuer selects no binding, it can issue an unbound grant under {{RFC8693}}.

The issued grant MUST reflect the selection. For a selected key or certificate, include a `cnf` claim with the corresponding member and thumbprint ({{dpop-binding}}, {{mtls-binding}}). If no binding was selected, omit the claim. The issuer MUST NOT bind a grant to a key or certificate whose possession was not established in this request.

A successful exchange can consume a single-use subject or actor token even if the client later discards the grant. If the issuer also issues a refresh token, {{refresh-tokens}} applies independently of the selected grant binding.

## Token Exchange Response {#cnf-param}

This specification uses the existing `cnf` token response parameter ({{Section 3.2 of RFC9201}}) when the credential issued in the `access_token` field is a JWT authorization grant. The issuing authorization server MUST set `token_type` to `N_A` for a JWT authorization grant ({{Section 2.2.1 of RFC8693}}).

For a bound grant, the issuer MUST include a `cnf` response parameter with the same JSON object as the grant's `cnf` claim ({{format}}). For an unbound grant, it MUST omit the parameter. The response parameter describes the JWT grant alone. Its presence or absence conveys no information about the protection of an accompanying refresh token ({{refresh-tokens}}).

{{ex-te-response}} shows the response to the request in {{ex-binding-request}}. The `access_token` field carries the grant shown in {{ex-grant}}. The client can read the thumbprint directly from the response.

~~~ http-message
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store
Pragma: no-cache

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

Before using the grant, the client MUST perform the following checks and discard the grant if any check fails.

* Verify that `issued_token_type` identifies a representation expected for the grant under the profile or exchange context. Verify that `token_type` is `N_A` using a case-insensitive comparison ({{Section 2.2.1 of RFC8693}}).
* Require `cnf` if the client requires binding. If present, the parameter must have the form in {{format}} and match an expected binding. For a DPoP request, the expected binding is `jkt` for the proof's public key. Otherwise, the client expects `x5t#S256` for the presented certificate only when the grant profile or the client's own configuration enables certificate binding.
* If the client processes the grant as a JWT, check that the `cnf` claim and the `cnf` response parameter are both present or both absent. If present, check that the claim has the required form and the same member name and thumbprint as the parameter.

The first two checks apply even when the client treats the grant as opaque or the issuer encrypts it for the resource authorization server {{RFC7516}}. When binding is optional, the absence of the `cnf` response parameter indicates an unbound grant. The client cannot redeem such a grant using `jwt-pop` ({{token-request}}).

The `cnf` response parameter reports the issuer's decision. The resource authorization server enforces the binding in the validated grant ({{processing}}).

## Other Issuance Mechanisms {#other-issuance}

To issue a key-bound grant through Token Exchange, the issuer must establish possession in that exchange request ({{issuer-processing}}).

Other specifications can define mechanisms for issuing key-bound JWT authorization grants. Such mechanisms MUST establish possession of the private key associated with the grant's confirmation claim. They can define when previously established possession suffices.

The client needs to know which key or certificate to use at redemption. It can learn this through the issuance interface or prior provisioning, for example. The redemption requirements in {{redemption}} apply however the grant was issued.

# Authorization Server Metadata {#as-metadata}

A resource authorization server can advertise which grant bindings it enforces in its metadata {{RFC8414}}.

`jwt_grant_cnf_methods_supported`:
: A nonempty JSON array listing each confirmation method the server enforces for JWT authorization grants. This specification uses the values `jkt` and `x5t#S256`. The parameter is RECOMMENDED for an implementing resource authorization server and REQUIRED if it advertises `jwt-pop` in `grant_types_supported`. For every listed method the server MUST verify the binding whenever it accepts a JWT authorization grant containing that method, regardless of the grant type or profile.

A resource authorization server supporting `jwt-pop` SHOULD include the full grant type URI in `grant_types_supported`. Client grant-type registration uses the existing `grant_types` metadata ({{Section 2 of RFC7591}}). The `jwt-pop` grant type has no corresponding `response_types` value.

The following metadata excerpt shows how a resource authorization server advertises enforcement of both grant binding methods.

~~~ json
{
  "issuer": "https://as.example/",
  "token_endpoint": "https://as.example/token",
  "token_endpoint_auth_methods_supported": [
    "client_secret_basic", "none"
  ],
  "grant_types_supported": [
    "urn:ietf:params:oauth:grant-type:jwt-bearer",
    "urn:ietf:params:oauth:grant-type:jwt-pop"
  ],
  "jwt_grant_cnf_methods_supported": ["jkt", "x5t#S256"],
  "dpop_signing_alg_values_supported": ["ES256"]
}
~~~
{: title="Authorization Server Metadata Excerpt with the jwt-pop Grant Type"}

Clients and grant issuers can use metadata validated under {{Section 3 of RFC8414}} as evidence that the server enforces the listed methods. Advertising a method does not imply that the server accepts it for every grant profile, grant type, or client.

An absent `jwt_grant_cnf_methods_supported` parameter supplies no evidence of enforcement. Support for DPoP signing algorithms, certificate-bound access tokens, or mutual-TLS client authentication alone does not indicate that the server enforces grant bindings.

When an audience is a token endpoint URL, the client or grant issuer needs a trusted association between that URL and the resource authorization server's issuer identifier. A matching `token_endpoint` value in the metadata alone does not establish that association ({{Section 1 of RFC10070}}).

# Security Considerations {#security}

The security considerations of {{Section 8 of RFC7521}}, {{Section 6 of RFC7523}}, {{Section 5 of RFC8693}}, {{Section 11 of RFC9449}}, and {{Section 7 of RFC8705}} apply.

## Non-Enforcing Recipients and Grant Type Substitution {#non-enforcing-consumers}

A deployment that relies on sender constraint needs to establish that every authorized recipient enforces the grant's confirmation method. A grant with two audiences can still be redeemed without the key at an audience that ignores the binding. Omitting the binding because one audience does not enforce it also removes the protection at audiences that do.

Validated metadata ({{as-metadata}}), trusted configuration, or a profile requirement can establish enforcement. For an encrypted grant, the client can identify the intended recipients from trusted information in the profile or configuration.

The profile or deployment determines whether to narrow the audience and whether the issuer needs evidence of enforcement before issuing the grant.

The grant type in the request is outside the signed JWT. A holder can present the same assertion with `jwt-bearer`, even if the legitimate client would use `jwt-pop`. This is why {{processing}} applies under either grant type. A server that supports only the bearer grant procedure in {{RFC7523}} can ignore an unfamiliar claim ({{Section 4 of RFC7519}}). Advertising or selecting `jwt-pop` cannot establish enforcement by another recipient.

## Cross-JWT Confusion {#cross-jwt}

An issuer can sign both an access token and a grant for the same proof-of-possession key. A trusted signature and matching proof alone cannot distinguish them. The mutually exclusive validation rules in {{processing}} prevent one kind of JWT from being accepted as another ({{Section 3.12 of RFC8725}}).

## DPoP Proof Replay {#proof-replay}

A DPoP proof at the token endpoint covers the HTTP method and target URI. It does not cover the grant, the Token Exchange inputs, or the TLS connection. An attacker that captures a complete request can replay it to the same endpoint during the proof acceptance window if it can also satisfy the server's client authentication requirements. A reusable client secret, for example, can accompany the replay.

The exposure depends on every credential in the response. Replaying an issuance request can yield a usable unbound grant, and replaying a redemption request can yield a usable bearer access token. At either endpoint, even if the grant or access token is bound to the DPoP key, an accompanying refresh token without a key or certificate binding can be used by a party that satisfies any client authentication required at refresh. A confidential client using a reusable secret is one example.

Selecting the certificate on a replayed DPoP request could also give the presenter a credential bound to a certificate it controls. This is why {{issuer-processing}} and {{token-response}} exclude that substitution.

If an authorization server issues an unbound grant, an unbound access token, or a refresh token without a key or certificate binding, it SHOULD reject a DPoP proof whose `jti` it has already accepted at that endpoint within the proof acceptance window ({{Section 11.1 of RFC9449}}). Short proof lifetimes and server-provided nonces limit exposure. A reusable nonce alone does not detect proof reuse.

## Exhaustion of Single-Use Grants {#single-use}

Binding a grant does not make it single-use. Authorization servers can limit reuse through short lifetimes and by tracking successful redemption, for example by grant issuer and `jti` ({{Section 4.1.7 of RFC7519}}). Recording a failed request as a redemption lets a party without the key exhaust a stolen grant and prevents the legitimate holder from retrying a nonce challenge. When enforcing single use, the server needs to prevent concurrent successful redemptions of the same grant.

## Key Possession and Client Identity

A valid proof shows control of a private key. The grant profile can define how that key is associated with a client, subject, workload, or actor. At the issuer, a DPoP proof is not cryptographically bound to accompanying client authentication ({{Section 11.11 of RFC9449}}). At redemption, a server that needs an authenticated client identity must apply the authentication requirements of the applicable profile and policy.

## Theft of Token Exchange Inputs

A stolen bearer subject or actor token can be exchanged by a party that meets the issuer's other requirements. That party can request an output grant bound to its own key. Binding the output is therefore no remedy for theft of an input. For a sender-constrained input, the issuing authorization server needs applicable rules for authorizing the exchange and enforcing the input constraint ({{issuer-processing}}). This applies also when a resource server is authorized to receive an access token and subsequently presents it for exchange.

# Privacy Considerations {#privacy}

A confirmation thumbprint is a stable identifier. Resource authorization servers receiving grants for the same key or certificate can correlate the grants even if their subject identifiers differ. A client can limit correlation across recipients by using separate keys or certificates when the grant profile permits it. The privacy considerations in {{Section 8 of RFC8705}} also apply.

For a bound grant, the Token Exchange response exposes the thumbprint to the requesting client even when the grant is encrypted. The thumbprint identifies a key or certificate that the client used in the exchange. In this specification, the `cnf` response parameter and claim carry only a thumbprint.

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
: IESG

Specification Document(s):
: {{as-metadata}} of this document

--- back

# Open Issues {#open-issues}

Feedback is especially welcome on the grant type, binding requests, mandatory confirmation methods, binding of issued tokens, and sender-constrained Token Exchange inputs.

1. Grant type and capability signaling. Is a distinct grant type needed to require binding, or are existing JWT authorization grant processing, metadata, and profile requirements sufficient? [Issue #27](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/27)
2. Alignment with other specifications. What additional requirements are needed to integrate this specification with {{ID-JAG}}, {{ID-CHAINING}}, and {{WAG}}? [Issue #28](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/28)
3. Requesting and requiring binding. Should a binding request require the issuer to bind the grant or reject the request? Should a client be able to request a grant binding independently of the proof required for an input token? Is additional request signaling or recipient enforcement discovery needed? [Issue #29](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/29)
4. Confirmation methods. Should a particular confirmation method be mandatory to implement? Are there interoperability requirements for additional confirmation methods or representations? [Issue #30](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/30)
5. Key holder and client identity. Should the base specification define relationships between the confirmation key and the client, subject, or actor, or leave these relationships to grant profiles? Under what conditions, if any, can proof of possession take the place of client authentication? [Issue #31](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/31)
6. Binding of issued tokens. Should sender constraint of access tokens be mandatory? Should transitions between keys or confirmation methods be permitted? Are additional refresh token binding requirements needed at issuance or redemption? [Issue #48](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/48)
7. Sender-constrained Token Exchange inputs. Should authorization and proof-of-possession requirements for sender-constrained inputs be defined here or in a separate specification? When may an intended recipient exchange a token without holding its confirmation key? [Issue #69](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/69)
8. Establishing possession at issuance. Under what conditions may an issuer rely on previously established key possession rather than proof in the issuance request? [Issue #71](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/71)
9. Confirmation response parameter. Should the Token Exchange use of the confirmation response parameter extend to issued token types other than JWT authorization grants? [Issue #72](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/72)

# Acknowledgments
{:numbered="false"}

The author thanks the authors and reviewers of {{TE-CNF}}, {{JWT-DPOP-GRANT}}, and {{ID-JAG}} for their work on grant binding and confirmation signaling.

# Document History
{:numbered="false"}

-00

* Initial version, building on {{JWT-DPOP-GRANT}} and {{TE-CNF}}.
