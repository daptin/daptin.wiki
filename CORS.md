# Cross-Origin Resource Sharing (CORS)

Daptin denies cross-origin browser access by default. Same-origin requests and non-browser clients continue to work normally.

CORS is configured through the administrator-only `_config` API using one versioned JSON policy. Using one value makes policy updates atomic and ensures every standalone or clustered server member parses the same shared configuration.

## Configure an allowlist

```json
{
  "version": "1",
  "allowed_origins": [
    "https://app.example.com",
    "http://localhost:3000"
  ],
  "allowed_methods": ["GET", "POST", "PUT", "PATCH", "DELETE"],
  "allowed_headers": ["Authorization", "Content-Type"],
  "exposed_headers": ["X-Request-Id"],
  "allow_credentials": true,
  "max_age": 600
}
```

Store the policy:

```bash
curl -X PUT http://localhost:6336/_config/backend/cors.config \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data '{"version":"1","allowed_origins":["https://app.example.com"],"allowed_methods":["GET","POST"],"allowed_headers":["Authorization","Content-Type"],"exposed_headers":[],"allow_credentials":true,"max_age":600}'
```

The configuration handler stores the request body as the setting value, so the body must be the policy object itself rather than a JSON-encoded string.

## Fields

| Field | Meaning |
|---|---|
| `version` | Required policy format version. Currently `1`. |
| `allowed_origins` | Exact HTTP(S) origins without a trailing slash. |
| `allowed_methods` | Allowed preflight methods: `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, or `DELETE`. |
| `allowed_headers` | Headers a browser may request in a preflight. Header matching is case-insensitive. |
| `exposed_headers` | Response headers browser JavaScript may read. |
| `allow_credentials` | Emit `Access-Control-Allow-Credentials: true`. Requires at least one origin. |
| `max_age` | Browser preflight cache lifetime from 0 through 86400 seconds. |

Origins are exact. Daptin does not accept `*`, wildcard subdomains, regular expressions, opaque `null` origins, URL paths, queries, fragments, or embedded credentials. For example, allowing `https://app.example.com` does not allow `https://app.example.com.attacker.test`.

Unknown fields and invalid values reject the complete policy. Daptin logs the error, preserves the stored value for correction, and starts with cross-origin access disabled.

## Request behavior

- Requests without `Origin` receive no CORS access headers.
- Allowed origins receive their exact origin and `Vary: Origin`.
- Disallowed ordinary requests receive no CORS access headers, so browsers cannot read the response.
- Preflights from a disallowed origin, for a disallowed method, or containing any disallowed header return HTTP 403.
- Valid preflights return HTTP 204 with the configured methods, headers, credentials flag, and maximum age.
- Arbitrary preflight headers are never reflected.

Responses vary correctly on `Origin`, `Access-Control-Request-Method`, and `Access-Control-Request-Headers`, making the policy safe behind shared HTTP caches and load balancers.

## Standalone and cluster rollout

The policy is parsed once when each HTTP router is initialized and converted into immutable in-memory lookup maps. Request processing performs no database or Olric calls.

After updating `cors.config`:

1. Re-init or restart every serving member.
2. Confirm each member has loaded the shared `_config` value before returning it to load-balancer rotation.
3. Test an allowed and denied preflight through the load balancer.

Members which have not restarted continue enforcing their previous policy. Roll out the policy and server version together when changing from older Daptin releases that reflected every origin.

## Security boundary

CORS controls which browser origins may read cross-origin responses. It is not authentication, row authorization, or general CSRF protection. Continue using Daptin permissions and authenticated bearer tokens, and apply application-level CSRF protection to cookie-authenticated state changes where needed.
