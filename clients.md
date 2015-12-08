OAuth Client

The id is public so it might as well be the url

```javascript
{ "id": "exampleapp.com"
, "secret": "<128-bit cryptorandom hex>"      // for private (server-side) client-scoped encryption
, "apiKeys": [
    { "id": "<public key fingerprint>"
    , "pub": "<public key>"
    , "priv": "<private key>"
    , "secret": "<128-bit cryptorandom hex>"  // for shared secrets
    }
  ]
}
```