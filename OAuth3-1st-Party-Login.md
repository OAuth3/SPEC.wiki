```
# Credential Meta Data (Exists, MFA, etc)
GET https://:provider_url/api/org.oauth3.provider/credentials/meta/:type/:node

GET https://example.com/api/org.oauth3.provider/credentials/meta/email/john.doe@email.com


# Create a credential with a secret and 2FA
POST https://:provider_url/api/org.oauth3.provider/credentials

POST https://example.com/api/org.oauth3.provider/credentials
{ "node": "..."
, "type": "..."
, "secret": "..."
, "kdf": { "kdf": "pbkdf2", "salt": "...", "algo": "sha256", "iter": 1000, bits: 128 }
, "mfa": { ... }
, "tenants": [ "example.com" ]
}


# Request OTP
POST https://:provider_url/api/org.oauth3.provider/access_token

POST https://example.com/api/org.oauth3.provider/access_token
{ "username": "..."
, "request_otp": true
, "tenants": [ "example.com" ]
}


# Create a session token
POST https://:provider_url/api/org.oauth3.provider/access_token

POST https://example.com/api/org.oauth3.provider/access_token

{ // client_id is necessary when a full registration has happened
  "client_id": "..."

  // client_uri is sufficient is most cases
, "client_uri": "https://example.com"
  // this will likely be replaced by a reference in ./well_known/oauth3.json
, "client_agree_tos": "https://tos.org/2016-01-01/daplie.txt"

, "grant_type": "password"
, "response_type": "token"
, "username": "john.doe@email.com"

// misnomer, this could be used for proof of secret as well
, "password": "..."

// i.e. Authy
, "totp": "000-000"

// i.e. Login Code via Email
, "otp": "0000-0000-0000"
, "otp_uuid": "..."

// for tenanted apps
, "tenants": [ "example.com" ]
}
```