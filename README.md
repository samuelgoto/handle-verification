# Handle Verification Protocol

This is the working area for the individual Internet-Drafts that let web applications verify that a user controls a handle, without the user typing it and without revealing the application to the user's provider. HVP applies the Email Verification Protocol (EVP) to handles: the user explicitly authorizes an issuer, and the browser obtains a signed Handle Verification Token (HVT) from it and presents it to a verifier. The other drafts define handle types that plug into HVP.

## Handle Verification Protocol (HVP)

* [Editor's Copy](https://samuelgoto.github.io/handle-verification/draft-goto-handle-verification.html)
* [Datatracker Page](https://datatracker.ietf.org/doc/draft-goto-handle-verification)

Defines the protocol, which is the same for every handle type except for the token type: the issuers, the HVT request, the HVT, key binding, and verification. It also defines one handle type, domain handles, such as `@alice.example` (used by the AT Protocol and proposed for ActivityPub), which are resolved to a DID through ecosystem-neutral `_handle` and `/.well-known/handle` records that remain compatible with the AT Protocol; the DID document names the authorized issuer. Their token type is `hvt+jwt`, which is also the format that browser APIs request.

Issuers are identified by their origin, and publish their metadata (`vc_issuance_endpoint`, `jwks_uri`, `formats`, ...) in the origin's `/.well-known/web-identity` file, the same file that FedCM and the [Delegation API](https://github.com/w3c-fedid/delegation) use. The HVT is a token type of [User Info Verifiable Credentials](https://w3c-fedid.github.io/delegation/draft-goto-userinfo-vc.html), and the HVT request is its issuance request: a JSON body `{"format": "hvt+jwt", "account_id": "1234"}`, whose `account_id` is the account's `id` at the issuer (as FedCM's accounts endpoint or Login Status API exposes it), as for every token type, signed as in EVP, with `Sec-Fetch-Dest: webidentity`. The issuer, which knows the account, fills in the HVT's `handle` and `sub`.

## URL Handles

* [Editor's Copy](https://samuelgoto.github.io/handle-verification/draft-goto-url-handle-verification.html)
* [Datatracker Page](https://datatracker.ietf.org/doc/draft-goto-url-handle-verification)

A handle type of HVP for URL handles: users identified by an `https` URL, such as a Solid WebID, an ActivityPub actor, or an IndieAuth website. The URL is fetched as a [controlled identifier document](https://www.w3.org/TR/cid-1.0/), read as plain JSON, which names the authorized issuer with the same `HandleVerification` service that domain handles use (or, for HTML pages, a `handle-verification` link), without anything specific to an ecosystem. Issuance and verification are those of HVP, with the token type (and format) `uvt+jwt`.

## Username Handles

* [Editor's Copy](https://samuelgoto.github.io/handle-verification/draft-goto-username-handle-verification.html)
* [Datatracker Page](https://datatracker.ietf.org/doc/draft-goto-username-handle-verification)

A handle type of HVP, built on URL handles, for username handles, such as `@alice@social.example` (used by ActivityPub implementations), which are mapped through WebFinger to the URL of their account, which is then resolved as a URL handle. It also lets a domain handle name a username handle or a URL handle, with a `me=` record. Issuance and verification are those of HVP, with the token type (and format) `usvt+jwt`. Browser support for username handles, and for the `me=` record, is deferred for now.

## Related Work

* [Email Verification Protocol](https://github.com/dickhardt/email-verification) — the drafts reuse EVP's token request, key binding, and token formats. Email addresses are verified with EVP.
* [Delegation API (W3C FedID CG)](https://github.com/w3c-fedid/delegation) — a FedCM extension through which a browser gets a token from an issuer without revealing the website. It is the browser side of HVP: it supports the `hvt+jwt` format, whose accounts carry a `handle`, and uses HVP's resolution to check the issuer's authority after issuance, and to discover the issuer of a handle that the user types. The issuance request that HVP uses is defined by [User Info Verifiable Credentials](https://w3c-fedid.github.io/delegation/draft-goto-userinfo-vc.html), an Internet-Draft in the same repo.
* [IdP Registration API (W3C FedID CG)](https://github.com/w3c-fedid/idp-registration) — a browser API that lets users register their identity providers (by origin), and lets websites request a verified identifier, such as a handle, from any of them that belongs to a federation they accept. When the user types a handle, it uses the Delegation API's discovery, that is, HVP's resolution, to find the issuer to register.
* [Handles Task Force proposal (W3C SWICG)](https://lists.w3.org/Archives/Public/public-swicg/2026Aug/0015.html) — a proposal to add domain handles to ActivityPub, which the drafts aim to reconcile with.

## Discussion

Discussion of these drafts takes place in the [issue tracker](https://github.com/samuelgoto/handle-verification/issues).

## Command Line Usage

Formatted text and HTML versions of the drafts can be built using `make`.

```sh
$ make
```

Command line usage requires that you have the necessary software installed. See [the instructions](https://github.com/martinthomson/i-d-template/blob/main/doc/SETUP.md).

## Authors

- Sam Goto (Google)
