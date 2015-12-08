Extending Existing Specifications
----------

There are specifications for **JSON WebToken (JWT)** and **OpenID Connect (OIDC)** which are very relevant to OAuth3.

* <https://tools.ietf.org/html/draft-ietf-oauth-json-web-token-32#section-4.1>
* <https://openid.net/specs/draft-jones-json-web-token-07.html> (prn became sub)

However, the framework that these specifications define needs a practical application.

Scenario (Practical Application)
--------

### 2nd Party
Let's say that the app is **ImageUpload.com** and the provider is **DaplieConnect.com**

 * **`iss`** - The issuer (iss) is **DaplieConnect.com**
 * **`pub`** - The fingerprint (pub) of an approved **DaplieConnect.com** pub/priv keypair
 * **`sub`** - The subject (sub) is either **DaplieConnect.com** or perhaps a 3rd party such as **Facebook.com**
 * **`aud`** - The audience (aud) is **ImageUpload.com**,**sub.ImageUpload.com** (or whomever else )
 * **`typ`** - The type (typ) is 'credentials' if the purpose is login, or it may be something else
 * **`data`** - application-specific data

```javascript
{ iss: "daplieconnect.com"
, pub: "<fingerprint of daplieconnect.com>"
, aud: "imageupload.com"
, typ: "credentials"
, sub: "daplieconnect.com"
, data: null
}
```

### 3rd Party

Let's say you want to login with **ImageUpload.com** through **DaplieConnect.com**.

You may login to **DaplieConnect.com** through **Facebook.com**

In this case:

```javascript
{ iss: "daplieconnect.com"
, pub: "<fingerprint of daplieconnect.com>"
, aud: "imageupload.com"
, typ: "credentials"
, sub: "facebook.com"
, data: { /* data from facebook.com */ }
}
```

### 1st Party

DaplieConnect uses its own OAuth Client to log into its own OAuth Provider

```javascript
{ iss: "daplieconnect.com"
, pub: "<fingerprint of daplieconnect.com>"
, aud: "daplieconnect.com"
, typ: "credentials"
, sub: "daplieconnect.com"
, data: null
}
```

How can a token be used?
-------

* \[iss, aud, pub\] A consumer may trust a token only if it trusts and verifies (iss, aud, pub)

   1. addressed to the audience
      (normally imgur.com and imgurpartner.com will trust tokens addressed to imgur.com)

   2. signed by the issuer
      (normally imgur.com and imgurpartner.com will trust tokens signed by facebook.com
      with a public key that matches the pub fingerprint)

* \[typ, sub\] A consumer may use a token only in accordance with it's attributes (typ, sub)

   1. a 'credentials' token type would be different from a 'purchase' or 'dns' or 'milkshake token'

   2. the subject is type specific