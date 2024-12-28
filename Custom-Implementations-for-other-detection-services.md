Thanks to the 'custom provider' implementation, you can add any kind of vpn detection provider that use a similar kind of rest-api. These configs are created by me and work out of the box after you insert your api key.

### [VPN-API.xyz](https://vpn-api.xyz/)
Set your API key in the `request-url` field.
```yaml
provider:
  vpn:
    vpnapixyz:
      enabled: true

      # Request options
      # Available options: GET, POST
      request-type: 'GET'
      # Available placeholders: %IP%
      request-url: 'https://vpn-api.xyz/detector?key=INSERT_YOUR_API_KEY_HERE&host=%IP%'
      # Available placeholders: %IP%
      request-header:
        - "test:test"
      # Available options: 'application/json'
      # Only used when request-type is set to 'POST'!
      request-body-type: 'application/json'
      # Available placeholders: %IP%
      request-body: '{ "ip": "%IP%" }'

      # Response options
      # Available options: application/json
      response-type: 'application/json'
      response-format:
        is-vpn-field:
          # Nested data can be accessed with '#', e.g. { "data": { "isVpn": true }} with 'data#isVpn'
          field-name: "is_proxy"
          # Available options: BOOLEAN, STRING
          field-type: 'BOOLEAN'
          # Only necessary when field-type is set to STRING
          string-options:
            # If you set 'field-type' to STRING, the IP is treated as a vpn, when the field contains the following string.
            is-vpn-string: "yes"
        vpn-provider-field:
          # Nested data can be accessed with '#', e.g. { "data": { "vpnProvider": "NordVPN" }} with 'data#vpnProvider'
          # Leave empty if this detection provider does not give information about the vpn provider.
          field-name: ""
```