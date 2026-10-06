> **This page applies to Connection Guard 0.5.x and replaces the earlier version of this page.** The maintained documentation lives in the repository: [docs/PROVIDERS.md](https://github.com/gerolndnr/connection-guard/blob/master/docs/PROVIDERS.md). The earlier VPN-API.xyz example has been removed: the service no longer answers.

# Custom providers

Any detection service with a JSON HTTP API can be added without code. Every section under `provider.vpn` whose name is not a built-in provider (`proxycheck`, `ip-api`, `iphub`, `vpnapi`, `ipqualityscore`, and from 0.5.2 `ipquery`) or `local` is read as a custom provider. The shipped file contains a disabled example called `custom`. Use one section per service, with any name you like.

```yaml
provider:
  vpn:
    myprovider:                      # any name that is not a built-in provider
      enabled: true
      request-type: 'GET'            # GET or POST
      # %IP% is replaced by the player's address. http and https URLs are accepted; use https.
      request-url: 'https://api.example.com/v1/check/%IP%'
      # Prefer a header for keys: the URL can end up in proxy or provider logs.
      request-header:
        - "Authorization: Bearer YOUR_API_KEY"
      # Only used when request-type is POST. %IP% works here too.
      request-body-type: 'application/json'
      request-body: '{ "ip": "%IP%" }'
      response-type: 'application/json'   # the only supported type
      response-format:
        is-vpn-field:
          # Nested fields are joined with '#': { "security": { "vpn": true } } -> security#vpn
          field-name: "security#vpn"
          field-type: 'BOOLEAN'            # BOOLEAN or STRING
          string-options:
            is-vpn-string: "yes"           # STRING only: this value (case-insensitive) means VPN
        vpn-provider-field:
          field-name: ""                   # optional, for example "security#operator"
        # Optional (0.5.1+): more facts shown in /cg explain and the dashboard and usable in rules.
        details:
          proxy: "security#proxy"
          tor: "security#tor"
          hosting: "security#hosting"
          asn: "network#asn"
          isp: "network#org"
          country: "location#country_code"
          risk: "risk"
      # Optional: locally counted limits, 0 = unlimited. Set them to your plan's limits.
      daily-budget: 0
      minute-budget: 0
```

How the answer is read:

- `is-vpn-field` is required. With `BOOLEAN` the field must be a JSON `true`/`false`. With `STRING` it is compared with `is-vpn-string`, ignoring case.
- A missing field or a field of the wrong type does not count as "no VPN". The lookup counts as failed, and your `failure-policy.vpn` decides what happens to that login. A missing optional `details` field simply stays unknown.
- `%IP%` also works in header values and field paths, for APIs that key their answer by address (for example `"%IP%#proxy"`).
- Custom providers vote like built-in ones and count towards `required-positive-flags`. From 0.5.2, the failover chain also uses them, with the section name as their ID in `provider.vpn-failover.order`.

The plugin checks the section when it loads the configuration. An invalid method, URL, header (it must contain `:`) or response type, or an empty `is-vpn-field`, is reported as a configuration error; on `/cg reload` the previous settings stay active. Check the provider's terms, limits and data protection information before sending player addresses to it.
