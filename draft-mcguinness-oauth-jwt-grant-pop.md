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
  RFC7515:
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

This specification defines the `jwt-pop` grant type for requests that require a key-bound grant. It describes how the binding applies to issued tokens and how servers advertise the confirmation methods they enforce. It also profiles OAuth 2.0 Token Exchange for obtaining key-bound grants.

--- middle

# Introduction

The JWT authorization grant defined in {{Section 2.1 of RFC7523}} is a bearer credential. Anyone who obtains it can redeem it at the token endpoint if they meet the authorization server's other requirements.

{{RFC7800}} defines the `cnf` claim for identifying a proof-of-possession key in a JWT. Neither {{RFC7523}} nor {{RFC7800}} specifies how the token endpoint verifies possession of the corresponding private key when a client redeems a JWT authorization grant.

Grant profiles can differ in how grants are issued, which claims they require, and how clients authenticate. This specification gives them common rules for binding and redeeming JWT authorization grants. It uses DPoP {{RFC9449}} and mutual TLS {{RFC8705}}, two methods already used to sender-constrain access tokens.

The grant issuer identifies the DPoP key or mutual-TLS client certificate in the grant's `cnf` claim ({{grant-format-and-confirmation-methods}}). The resource authorization server verifies the binding at redemption ({{authorization-grant-redemption}}).

If the resource authorization server binds an access token or refresh token to a key or certificate at redemption, it uses the grant's key or certificate ({{access-token-response}}). The server can advertise the confirmation methods it enforces ({{authorization-server-metadata}}).

A client can obtain a grant in one trust domain and redeem it in another, as in {{ID-JAG}} and {{ID-CHAINING}}. It can also obtain a grant from a workload identity provider, as in {{WAG}}.

{{authorization-grant-issuance}} profiles OAuth 2.0 Token Exchange {{RFC8693}} for obtaining grants. A profile can use the grant format ({{grant-format-and-confirmation-methods}}) and redemption rules ({{authorization-grant-redemption}}) without Token Exchange. {{other-issuance-mechanisms}} covers other issuance mechanisms.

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
{: #issuing-and-redeeming-a-dpop-bound-authorization-grant title="Issuing and Redeeming a DPoP-Bound Authorization Grant"}

The client uses K to sign a fresh DPoP proof for each endpoint. The issuer identifies K in the response so the client can check the binding even if the grant is encrypted. At redemption, the resource authorization server checks the proof against the signed grant.

Certificate binding follows the same steps when enabled by the grant profile or issuer configuration. At each endpoint, the client presents its certificate over mutual TLS in place of a DPoP proof.

The `jwt-pop` grant type requires a key-bound grant. A client can also present a key-bound grant using `jwt-bearer` when the resource authorization server, the grant profile, and any applicable client registration permit it. In either case, the resource authorization server verifies the binding.

This specification defines only the two confirmation methods in {{grant-format-and-confirmation-methods}} and no mechanism for key substitution or changes of confirmation method. Workload key provisioning and attestation are outside its scope.

Other specifications and grant profiles define the authorization and proof-of-possession rules for sender-constrained Token Exchange inputs ({{input-token-validation}}). Existing OAuth specifications govern refresh tokens except as described in {{access-token-response}}.

This specification replaces {{JWT-DPOP-GRANT}}. The `jwt-pop` grant type ({{access-token-request}}) supersedes the `jwt-dpop` grant type of {{JWT-DPOP-GRANT}} and supports both DPoP and mutual TLS. For JWT authorization grants, {{token-exchange-response}} replaces {{TE-CNF}}.

## Conventions and Terminology

{::boilerplate bcp14-tagged}

This specification uses the terminology of {{RFC6749}} and defines the following additional terms.

Grant issuer (issuer):
: The entity that issues a JWT authorization grant. For a key-bound grant, the issuer identifies the key or certificate in the grant's `cnf` claim. In Token Exchange, the grant issuer is the issuing authorization server.

Resource authorization server:
: The authorization server at which the client redeems a JWT authorization grant.

Key-bound grant (bound grant):
: A JWT authorization grant with a `cnf` claim as defined in {{grant-format-and-confirmation-methods}}. The grant is DPoP-bound if the claim has a `jkt` member and certificate-bound if the claim has an `x5t#S256` member. A grant without a `cnf` claim is unbound.

Grant profile:
: A specification or deployment agreement that defines a kind of JWT authorization grant. A profile can require grant binding, restrict confirmation methods, or require sender-constrained access tokens. It can also specify additional grant validation and client authentication requirements or define how a key relates to a client, subject, workload, or actor.

# Grant Format and Confirmation Methods {#grant-format-and-confirmation-methods}

The issuer binds a JWT authorization grant by including a `cnf` claim ({{Section 3.1 of RFC7800}}). A grant without this claim is unbound.

If present, the `cnf` claim MUST be a JSON object with exactly one member, either `jkt` or `x5t#S256`, with the corresponding thumbprint value defined below. A recipient MUST compare thumbprints as exact strings.

An implementation MUST support at least one of these two methods in each role it performs as a grant issuer or resource authorization server. The client, grant issuer, and resource authorization server need a common method to issue and redeem a bound grant.

## DPoP Key Binding {#dpop-key-binding}

The `jkt` member contains the base64url-encoded JSON Web Key (JWK) thumbprint of the DPoP public key ({{Section 6.1 of RFC9449}}, {{RFC7638}}). The recipient computes the thumbprint using SHA-256 and the public key from the validated DPoP proof.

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
{: #claims-of-a-dpop-bound-authorization-grant title="Claims of a DPoP-Bound Authorization Grant"}

## Mutual-TLS Certificate Binding {#mutual-tls-certificate-binding}

The `x5t#S256` member contains the base64url-encoded SHA-256 thumbprint of the DER-encoded X.509 client certificate ({{Section 3.1 of RFC8705}}). A renewed certificate can have a different thumbprint even if the key is unchanged.

The client proves possession of the private key during the mutual-TLS handshake. The recipient uses the certificate from the connection carrying the request.

The following example shows the `cnf` claim of a certificate-bound grant.

~~~ json
{
  "cnf": {
    "x5t#S256": "bwcK0esc3ACC3DB2Y5_lESsXE8o9ltc05O89jdN-dg0"
  }
}
~~~
{: #confirmation-claim-of-a-certificate-bound-grant title="Confirmation Claim of a Certificate-Bound Grant"}

# Authorization Grant Redemption {#authorization-grant-redemption}

## Access Token Request {#access-token-request}

The client sends the JWT authorization grant in the `assertion` parameter of the token request. It uses a grant type that the resource authorization server supports and that the grant profile and applicable client registration permit.

This specification defines the grant type `urn:ietf:params:oauth:grant-type:jwt-pop` (`jwt-pop`). It uses the request parameters and processing rules of `urn:ietf:params:oauth:grant-type:jwt-bearer` (`jwt-bearer`, {{Section 2.1 of RFC7523}}).

By selecting `jwt-pop`, the client requires a key-bound grant. The server rejects an unbound grant in that request even if it accepts unbound grants under `jwt-bearer`.

* For a DPoP-bound grant, the client MUST sign a DPoP proof with the key identified by the grant and include the proof in the DPoP HTTP header field.
* For a certificate-bound grant, the client MUST present the identified certificate over mutual TLS, using the mutual-TLS token endpoint alias if the server publishes one ({{Section 5 of RFC8705}}). The client MUST omit the DPoP header.

The client ensures that the grant's audience is appropriate for the resource authorization server ({{Section 4 of RFC10070}}). For an encrypted grant, the client can use trusted audience information from the profile or configuration ({{non-enforcing-recipients-and-grant-type-substitution}}).

In {{access-token-request-with-a-dpop-bound-authorization-grant}}, the client redeems the grant shown in {{claims-of-a-dpop-bound-authorization-grant}}. The grant's audience is the server's issuer identifier, `https://as.example/`. The DPoP proof targets the server's token endpoint, `https://as.example/token`.

The HTTP examples show form parameters before URL encoding. Tokens are truncated and line breaks are added for readability.

~~~ http-message
POST /token HTTP/1.1
Host: as.example
Content-Type: application/x-www-form-urlencoded
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2IiwiandrIjp7Imt0eSI6...

grant_type=urn:ietf:params:oauth:grant-type:jwt-pop
&assertion=eyJhbGciOiJFUzI1NiIsImtpZCI6IjE2In0...
~~~
{: #access-token-request-with-a-dpop-bound-authorization-grant title="Access Token Request with a DPoP-Bound Authorization Grant"}

## Authorization Grant Processing {#authorization-grant-processing}

The checks in this section apply regardless of how the grant was issued or which grant type the client uses, including `jwt-bearer`. Token endpoint error responses follow {{Section 5.2 of RFC6749}}.

Before issuing tokens, the resource authorization server MUST verify that the following conditions hold.

1. The grant satisfies {{Section 3 of RFC7523}}, as updated by {{Section 4 of RFC10070}}, and the applicable grant profile.
2. The JWT satisfies the validation rules for the expected kind of JWT, including applicable typing requirements. JWT access tokens, including those typed as `at+jwt` or `application/at+jwt` ({{Section 2.1 of RFC9068}}), fail this check.
3. The grant contains a `cnf` claim whenever the grant type, grant profile, or server policy requires binding. The `jwt-pop` grant type always requires binding.
4. Any `cnf` claim conforms to {{grant-format-and-confirmation-methods}} and identifies a confirmation method the server supports and permits.
5. For a key-bound grant, the client proves possession of the private key associated with the grant's `cnf` claim as described below.

The server MUST return `invalid_grant` for a JWT access token, a missing required `cnf` claim, a malformed `cnf` claim, or an unsupported or disallowed confirmation method. The errors for proof validation are specified below.

The `cnf` checks override the default in {{Section 3.1 of RFC7800}}, under which recipients ignore confirmation members they do not understand.

The server MUST apply mutually exclusive validation rules to different kinds of JWTs ({{Sections 3.11 and 3.12 of RFC8725}}). It compares `typ` values as specified in {{Section 4.1.9 of RFC7515}}. For a Nested JWT, it uses the `typ` value of the inner JWT ({{Section 3.11 of RFC8725}}).

The server MUST enforce the client authentication and authorization requirements of OAuth, the grant profile, and server policy independently of the grant binding.

A profile can permit redemption without separate client authentication ({{Section 3.1 of RFC7523}}). A client can also authenticate with mutual TLS while redeeming a DPoP-bound grant.

A server that supports DPoP MUST validate any DPoP proof it receives, even for an unbound grant ({{Sections 4.3 and 5 of RFC9449}}). Return `invalid_dpop_proof` for an invalid proof. If a nonce challenge is required, return `use_dpop_nonce` with a DPoP-Nonce header ({{Section 8 of RFC9449}}).

For a DPoP-bound grant, return `invalid_grant` if the proof is missing or if the public key thumbprint of a valid proof does not match `jkt`.

For a certificate-bound grant, return `invalid_grant` if the certificate is missing or its thumbprint does not match `x5t#S256`. Verifying the binding does not require the server to authenticate the client with the certificate or to trust the certificate's issuer ({{Section 4 of RFC8705}}).

A server that supports DPoP MUST reject a request that includes both a certificate-bound grant and a DPoP header. If the certificate matches and the proof is valid, return `invalid_request`.

If the server requires a client to send a DPoP proof on every token request, that client cannot redeem a certificate-bound grant at that server. This applies, for example, to a client registered with `dpop_bound_access_tokens` set to `true` ({{Section 5.2 of RFC9449}}).

The server MUST NOT consume or otherwise invalidate a grant solely because it rejects the request. After a nonce challenge, the client can retry with the same single-use grant and a fresh proof containing the nonce ({{exhaustion-of-single-use-grants}}).

## Access Token Response {#access-token-response}

When a client redeems a key-bound grant, the resource authorization server SHOULD sender-constrain the access token. For a key-bound grant, if the server binds an access token or refresh token to a key or certificate in the redemption response, it MUST use the same DPoP key or certificate as the grant.

For example, if the client redeems a DPoP-bound grant and authenticates with mutual TLS, the server still uses the DPoP key for any token binding.

For a key-bound grant, the server MUST reject the request with `invalid_grant` if the grant's key or certificate cannot satisfy a token binding requirement imposed by the grant profile, client registration, or server policy.

For a DPoP-bound access token, the server returns `token_type=DPoP`. A client that requires a DPoP-bound access token checks the returned token type ({{Section 5 of RFC9449}}). Certificate-bound access tokens follow {{Section 3 of RFC8705}}.

The server verifies the grant binding even when it issues a bearer access token. The requirement to use the grant's key or certificate applies only to tokens in the redemption response. Subsequent refresh requests follow the applicable OAuth specifications.

For an unbound grant, a profile can specify how to request a binding for the access token. For example, {{Appendix B.3 of ID-CHAINING}} gives the `requested_cnf` claim as one way to do this. The claim does not bind the grant itself.

### Refresh Token Binding {#refresh-token-binding}

A server can issue a refresh token alongside a JWT grant in a Token Exchange response ({{Section 2.2.1 of RFC8693}}) or alongside an access token at redemption.

At either endpoint, refresh token protection depends on the client and the proof presented in that request. For this purpose, the server treats a client that does not authenticate as a public client.

* If a public client presents a valid DPoP proof, a server that supports DPoP MUST bind the refresh token to the proof's public key ({{Section 5 of RFC9449}}). This applies even if the grant or access token in the same response is unbound.
* For public clients using certificate-bound tokens, {{Section 4 of RFC8705}} recommends binding the refresh token to the client's certificate.
* If a public client's refresh token is not sender-constrained, the server rotates it as required by {{Section 4.14.2 of RFC9700}}. Rotation cannot replace the DPoP binding required above.
* For an authenticated confidential client, {{Section 5 of RFC9449}} relies on binding the refresh token to the client and authenticating the client at refresh. A party that can replay the client's credentials may still be able to use the refresh token ({{dpop-proof-replay}}).

# Authorization Grant Issuance {#authorization-grant-issuance}

## Token Exchange Request {#token-exchange-request}

A client can use Token Exchange to obtain a JWT authorization grant. The requirements in {{token-exchange-request}} through {{token-exchange-response}} apply to these exchanges.

The issuer determines the intended use of the credential from the requested token type and the exchange context. A grant profile can define its own `requested_token_type` ({{Section 2.1 of RFC8693}}).

To request DPoP binding, the client sends a proof in the DPoP header. It signs the proof for the issuer's token endpoint with the key it will use at redemption. Both authorization servers need to accept the signing algorithm.

The requested token type in {{token-exchange-request-with-a-dpop-proof}} identifies the JWT format. In this example, the client and issuer have agreed that a JWT requested for the audience `https://as.example/` is an authorization grant.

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
{: #token-exchange-request-with-a-dpop-proof title="Token Exchange Request with a DPoP Proof"}

To request certificate binding, the client presents the certificate it will use at redemption. It uses the issuer's mutual-TLS token endpoint alias if the issuer publishes one ({{Section 5 of RFC8705}}).

Certificate binding applies only if the grant profile or issuer configuration enables it for the grant. A client might use different certificates to authenticate to the two authorization servers, or might not support this specification. The profile or configuration that enables certificate binding therefore needs to establish that the client can present the same certificate at redemption.

Using a certificate for client authentication does not by itself enable certificate binding. Where certificate binding is enabled, the selection in {{grant-binding-selection}} does not depend on whether the client also uses the certificate for client authentication. The `tls_client_certificate_bound_access_tokens` client metadata parameter ({{Section 3.4 of RFC8705}}) applies to access tokens and does not by itself enable grant binding. This specification defines no additional request parameter or client metadata.

A DPoP proof affects grant binding selection even if the client sends it to satisfy an input token constraint or a client registration requirement ({{proof-validation-and-grant-binding-selection}}). A client required to send a DPoP proof cannot obtain a certificate-bound grant through this procedure.

For example, suppose binding is optional and DPoP binding is not permitted for the grant. If the client presents a valid DPoP proof, a successful exchange returns an unbound grant. A client that requires binding discards the grant, but the exchange might already have consumed a single-use input ({{grant-issuance-and-error-responses}}, {{token-exchange-response}}).

## Token Exchange Request Processing {#token-exchange-request-processing}

If the issuer rejects the exchange at any stage, it MUST NOT consume a single-use subject or actor token, including by rotating a refresh token.

### Input Token Validation {#input-token-validation}

The issuing authorization server MUST validate the exchange under {{RFC8693}}, including the subject token and any actor token. It MUST NOT disregard a sender constraint on either token. The constraint can appear in the token, in the result of token validation, or in the server's records.

For each sender-constrained input, the issuer MUST identify the authorization and proof-of-possession rules that a separate specification or the grant profile defines for that input. If no such rules apply, the issuer MUST reject the exchange with `invalid_request`.

The issuer MUST verify that the request satisfies the applicable rules. If verification fails, the issuer MUST reject the exchange with the error specified by those rules or the proof mechanism, such as `use_dpop_nonce` ({{Section 8 of RFC9449}}). If neither specifies an error, return `invalid_request`.

A request for a particular grant binding does not by itself satisfy an input token's sender constraint. The same applies if the requesting client is in the token's audience.

### Proof Validation and Grant Binding Selection {#proof-validation-and-grant-binding-selection}

The grant profile and the issuer's capabilities and policy determine which bindings the issuer permits or requires.

An issuer that does not support DPoP MUST reject a request containing a DPoP header with `invalid_request`.

An issuer that supports DPoP MUST validate any DPoP proof it receives under {{Section 4.3 of RFC9449}}, even when DPoP binding is not permitted for the grant. It MUST return `invalid_dpop_proof` for an invalid proof or, when a nonce challenge is required, `use_dpop_nonce` with a DPoP-Nonce header ({{Section 8 of RFC9449}}).

For an exchange that passes validation, including any DPoP proof, the issuer MUST select the grant binding according to {{grant-binding-selection}}. The issuer MUST NOT select a certificate when a DPoP header is present.

| DPoP header | Condition | Selected binding |
|---|---|---|
| Present | DPoP binding permitted | Proof's public key |
| Present | DPoP binding not permitted | None |
| Absent | Certificate binding enabled and possession established | Client certificate |
| Absent | All other cases | None |
{: #grant-binding-selection title="Grant Binding Selection"}

In {{grant-binding-selection}}, "possession established" means that the client presented a TLS client certificate and proved possession of the corresponding private key on the mutual-TLS connection carrying this request ({{mutual-tls-certificate-binding}}).

### Grant Issuance and Error Responses {#grant-issuance-and-error-responses}

If the selection does not satisfy a required binding, the issuer MUST reject the exchange. The issuer returns the first applicable error in the following order.

`invalid_dpop_proof`:
: The request lacks a DPoP header, and a DPoP proof would satisfy the binding requirement.

`invalid_request`:
: The request lacks a DPoP header, the client did not present a certificate, and only certificate binding would satisfy the requirement.

`invalid_target`:
: The selection fails to satisfy the binding requirement for any other reason ({{Section 2.2.2 of RFC8693}}).

If binding is optional and the issuer selects no binding, it can issue an unbound grant under {{RFC8693}}.

The issued grant MUST reflect the selection.

* If the issuer selected a key or certificate, include a `cnf` claim with the corresponding member and thumbprint ({{dpop-key-binding}}, {{mutual-tls-certificate-binding}}).
* If the issuer selected no binding, omit the `cnf` claim.

The issuer MUST NOT bind the grant to a key or certificate unless the client proved possession of the corresponding private key in this request.

A successful exchange can consume a single-use subject or actor token even if the client later discards the grant. If the issuer also issues a refresh token, {{refresh-token-binding}} applies independently of the selected grant binding.

## Token Exchange Response {#token-exchange-response}

The issuer returns the JWT authorization grant in the `access_token` field and MUST set `token_type` to `N_A` ({{Section 2.2.1 of RFC8693}}). This specification uses the `cnf` response parameter defined in {{Section 3.2 of RFC9201}}.

`cnf`:
: REQUIRED for a key-bound grant. The value is the same JSON object as the grant's `cnf` claim ({{grant-format-and-confirmation-methods}}). The issuer MUST omit this parameter for an unbound grant.

The `cnf` parameter describes only the grant. Its presence or absence conveys no information about the protection of an accompanying refresh token ({{refresh-token-binding}}).

{{token-exchange-response-for-a-dpop-bound-grant}} shows the response to the request in {{token-exchange-request-with-a-dpop-proof}}. The `access_token` field carries the grant shown in {{claims-of-a-dpop-bound-authorization-grant}}. The client can read the thumbprint from the `cnf` response parameter.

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
{: #token-exchange-response-for-a-dpop-bound-grant title="Token Exchange Response for a DPoP-Bound Grant"}

Before using the grant, the client MUST verify the following conditions and discard the grant if any condition does not hold.

1. `issued_token_type` identifies an expected representation of the grant under the profile or exchange context.
2. `token_type` is `N_A`, ignoring case ({{Section 2.2.1 of RFC8693}}).
3. The `cnf` response parameter is present whenever the client requires binding.
4. Any `cnf` response parameter conforms to {{grant-format-and-confirmation-methods}} and matches the expected binding.
   * For a request with a DPoP proof, the client expects `jkt` for the proof's public key.
   * For a request without a DPoP proof, the client expects `x5t#S256` for the presented certificate only if the grant profile or the client's own configuration enables certificate binding.
5. When the client processes the grant as a JWT, the `cnf` claim and response parameter are both present or both absent. If both are present, the claim conforms to {{grant-format-and-confirmation-methods}} and has the same member name and thumbprint as the parameter.

Only condition 5 requires access to the JWT claims. The other conditions apply even if the client treats the grant as opaque or the issuer encrypts it for the resource authorization server ({{RFC7516}}).

When binding is optional, the absence of `cnf` in the response indicates an unbound grant. The client cannot redeem an unbound grant using `jwt-pop` ({{access-token-request}}).

The `cnf` response parameter reports the issuer's decision. The resource authorization server enforces the binding in the validated grant ({{authorization-grant-processing}}).

## Other Issuance Mechanisms {#other-issuance-mechanisms}

A key-bound grant issued through Token Exchange requires proof of possession in that exchange request ({{token-exchange-request-processing}}).

Other mechanisms for issuing key-bound grants MUST establish possession of the private key associated with the grant's `cnf` claim. They can define when previously established possession suffices.

The client needs to know which key or certificate to use at redemption. It can learn this through the issuance interface or prior provisioning. The requirements in {{authorization-grant-redemption}} apply regardless of how the grant was issued.

# Authorization Server Metadata {#authorization-server-metadata}

A resource authorization server can use the following metadata parameter to advertise the confirmation methods it enforces for JWT authorization grants {{RFC8414}}.

`jwt_grant_cnf_methods_supported`:
: A nonempty JSON array of strings listing the confirmation methods the server enforces. Each string is a Confirmation Method Value from the "JWT Confirmation Methods" registry established by {{Section 6.2 of RFC7800}}. This specification uses the values `jkt` and `x5t#S256`.

The parameter is RECOMMENDED for resource authorization servers that implement this specification. It is REQUIRED if the server advertises `jwt-pop` in `grant_types_supported`.

Whenever the server accepts a JWT authorization grant that uses a listed method, it MUST verify the binding, regardless of the grant type or profile.

A resource authorization server that supports `jwt-pop` SHOULD include the full grant type URI in `grant_types_supported`. Clients register the grant type using the `grant_types` metadata parameter ({{Section 2 of RFC7591}}). The `jwt-pop` grant type has no corresponding `response_types` value.

A server can require key binding for a registered client's JWT authorization grants by registering the client for `jwt-pop` and not `jwt-bearer` in its `grant_types`. The server then rejects that client's `jwt-bearer` requests with `unauthorized_client` ({{Section 5.2 of RFC6749}}).

The following example shows a server that advertises both confirmation methods.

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
{: #authorization-server-metadata-excerpt title="Authorization Server Metadata Excerpt"}

Clients and grant issuers can use metadata validated under {{Section 3 of RFC8414}} as evidence that the server enforces the listed methods. Advertising a method does not imply that the server accepts it for every grant profile, grant type, or client.

An absent `jwt_grant_cnf_methods_supported` parameter supplies no evidence of enforcement. Support for DPoP signing algorithms, certificate-bound access tokens, or mutual-TLS client authentication alone does not indicate that the server enforces grant bindings.

When an audience is a token endpoint URL, the client or grant issuer needs a trusted association between that URL and the resource authorization server's issuer identifier. A matching `token_endpoint` value in the metadata alone does not establish that association ({{Section 1 of RFC10070}}).

# Security Considerations {#security-considerations}

The security considerations of {{Section 8 of RFC7521}}, {{Section 6 of RFC7523}}, {{Section 5 of RFC8693}}, {{Section 11 of RFC9449}}, and {{Section 7 of RFC8705}} apply.

## Non-Enforcing Recipients and Grant Type Substitution {#non-enforcing-recipients-and-grant-type-substitution}

A deployment that relies on sender constraint needs to establish that every authorized recipient enforces the grant's confirmation method. For a grant with two audiences, a recipient that ignores the binding can accept the grant without proof of possession. Omitting the binding for that reason also removes protection at the other recipient.

Validated metadata ({{authorization-server-metadata}}), trusted configuration, or a profile requirement can establish enforcement. For an encrypted grant, the client can identify the intended recipients from trusted information in the profile or configuration.

The profile or deployment determines whether to narrow the audience and whether the issuer needs evidence of enforcement before issuing the grant.

Before retrieving metadata for a requested audience, the grant issuer checks that its policy permits both the audience and the metadata location. This prevents a client from directing the issuer to arbitrary URLs ({{Sections 2.9 and 3.10 of RFC8725}}).

The signed JWT does not cover the `grant_type` request parameter. A holder can present the same assertion with `jwt-bearer` even if the legitimate client would use `jwt-pop`. The checks in {{authorization-grant-processing}} therefore apply under either grant type.

A server that supports only the bearer grant procedure in {{RFC7523}} can ignore an unfamiliar claim ({{Section 4 of RFC7519}}). Advertising or selecting `jwt-pop` cannot establish enforcement by another recipient.

## Cross-JWT Confusion {#cross-jwt-confusion}

An issuer can sign both an access token and a grant for the same proof-of-possession key. A trusted signature and matching proof alone cannot distinguish them. The mutually exclusive validation rules in {{authorization-grant-processing}} prevent one kind of JWT from being accepted as another ({{Section 3.12 of RFC8725}}).

## DPoP Proof Replay {#dpop-proof-replay}

A DPoP proof at the token endpoint covers the HTTP method and target URI. It does not cover the grant, the Token Exchange inputs, or the TLS connection.

An attacker who captures a complete request can replay it at the same endpoint within the proof acceptance window if the attacker can also satisfy the server's client authentication requirements.

The consequences of replay depend on all the credentials in the response. An attacker might obtain an unbound grant at issuance or a bearer access token at redemption.

At either endpoint, the attacker might also obtain a refresh token without a key or certificate binding, even if the grant or access token is DPoP-bound. The attacker can use the refresh token by satisfying any client authentication requirements at refresh, for example by replaying a client secret.

If the server selected a certificate presented with a replayed DPoP proof, it could issue a credential bound to a certificate the attacker controls. The rules in {{proof-validation-and-grant-binding-selection}} and {{access-token-response}} prevent this substitution.

If the server issues any of the following credentials, it SHOULD reject a DPoP proof whose `jti` it has already accepted at that endpoint within the proof acceptance window ({{Section 11.1 of RFC9449}}).

* An unbound grant
* An unbound access token
* A refresh token without a key or certificate binding

Short proof lifetimes and server-provided nonces limit exposure. A reusable nonce alone does not detect proof reuse.

## Exhaustion of Single-Use Grants {#exhaustion-of-single-use-grants}

Binding a grant does not make it single-use. Short lifetimes limit the period of reuse. A server can track successful redemptions, for example by grant issuer and `jti` ({{Section 4.1.7 of RFC7519}}).

Counting a failed request as a redemption lets a party without the key exhaust a stolen grant. It also prevents the legitimate client from retrying after a nonce challenge. A server that enforces single use needs to prevent concurrent successful redemptions of the same grant.

## Key Possession and Client Identity

A valid proof demonstrates control of a private key. The grant profile can define how that key relates to a client, subject, workload, or actor.

The resource authorization server relies on the issuer to establish possession of the private key when issuing a key-bound grant. Proof of possession at redemption cannot establish whether the issuer associated the key with the correct client, subject, workload, or actor.

At issuance, a DPoP proof is not cryptographically bound to the accompanying client authentication ({{Section 11.11 of RFC9449}}). At redemption, a server that needs an authenticated client identity relies on the client authentication requirements of the grant profile and server policy ({{authorization-grant-processing}}).

## Theft of Token Exchange Inputs

A party that steals a bearer subject or actor token and meets the issuer's other requirements can exchange the token for a grant bound to its own key. Binding the grant therefore does not protect against theft of an input token.

For a sender-constrained input, the issuer needs rules for authorizing the exchange and enforcing the input's sender constraint ({{input-token-validation}}). This also applies when a resource server receives an access token intended for it and later presents that token for exchange.

# Privacy Considerations {#privacy-considerations}

A confirmation thumbprint is a stable identifier. Resource authorization servers can use it to correlate grants bound to the same key or certificate even when the subject identifiers differ. Where the grant profile permits, a client can limit correlation by using a different key or certificate for each recipient. The privacy considerations in {{Section 8 of RFC8705}} also apply.

For a bound grant, the `cnf` claim and the `cnf` response parameter carry only a thumbprint. The Token Exchange response reveals that thumbprint to the client even when the grant is encrypted. The thumbprint identifies a key or certificate the client used in the exchange.

# IANA Considerations {#iana-considerations}

## OAuth Parameters Registry

{{RFC9201}} registered `cnf` in the "OAuth Parameters" registry {{IANA.oauth-parameters}} for use in token responses. IANA is requested to add {{token-exchange-response}} of this document as a reference to the existing entry for its use with JWT authorization grants issued through Token Exchange.

## OAuth URI Registration

This specification requests registration of the following value in the "OAuth URI" registry {{IANA.oauth-parameters}} established by {{RFC6755}}.

URN:
: `urn:ietf:params:oauth:grant-type:jwt-pop`

Common Name:
: Proof-of-Possession JWT Authorization Grant

Change Controller:
: IETF

Specification Document(s):
: {{access-token-request}} of this document

## OAuth Authorization Server Metadata Registration

This specification requests registration of the following value in the "OAuth Authorization Server Metadata" registry {{IANA.oauth-parameters}} established by {{RFC8414}}.

Metadata Name:
: `jwt_grant_cnf_methods_supported`

Metadata Description:
: JSON array of the Confirmation Method Values whose binding the authorization server verifies in JWT authorization grants

Change Controller:
: IETF

Specification Document(s):
: {{authorization-server-metadata}} of this document

--- back

# Open Issues {#open-issues}

Feedback is especially welcome on the grant type, binding requests, mandatory confirmation methods, binding of issued tokens, and sender-constrained Token Exchange inputs.

1. Grant type and capability signaling. Is a distinct grant type needed to require binding? Would existing JWT grant processing rules, metadata, and profile requirements suffice? [Issue #27](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/27)
2. Alignment with other specifications. What additional requirements are needed to integrate this specification with {{ID-JAG}}, {{ID-CHAINING}}, and {{WAG}}? [Issue #28](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/28)
3. Requesting and requiring binding. If the client requests binding, should the issuer be required to bind the grant or reject the exchange? Should the client be able to request a binding independently of the proof required for an input token? Is additional signaling needed to request binding or discover which methods a recipient enforces? [Issue #29](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/29)
4. Confirmation methods. Should all implementations support a common confirmation method? Are additional methods or representations needed for interoperability? [Issue #30](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/30)
5. Key holder and client identity. Should this specification or individual grant profiles define how the key relates to the client, subject, workload, or actor? When, if ever, can proof of possession take the place of client authentication? [Issue #31](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/31)
6. Binding of issued tokens. Should servers be required to sender-constrain access tokens? Should they be allowed to change keys or confirmation methods? Are additional rules needed for refresh token binding at issuance or redemption? [Issue #48](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/48)
7. Sender-constrained Token Exchange inputs. Should authorization and proof-of-possession requirements for sender-constrained inputs be defined here or in a separate specification? When may an intended recipient exchange a token without holding its confirmation key? [Issue #69](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/69)
8. Establishing possession at issuance. When can an issuer rely on earlier proof of possession? When is a fresh proof needed in the issuance request? [Issue #71](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/71)
9. Confirmation response parameter. Should Token Exchange responses use `cnf` for issued token types other than JWT authorization grants? [Issue #72](https://github.com/mcguinness/draft-mcguinness-oauth-jwt-grant-pop/issues/72)

# Acknowledgments
{:numbered="false"}

The author thanks the authors and reviewers of {{JWT-DPOP-GRANT}} and {{ID-JAG}}, and the reviewers of {{TE-CNF}}, for their work on grant binding and confirmation signaling.

# Document History
{:numbered="false"}

-00

* Initial version, building on {{JWT-DPOP-GRANT}} and {{TE-CNF}}.
