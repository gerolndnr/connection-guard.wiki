Thanks to the 'custom provider' implementation, you can add any kind of vpn detection provider that use a similar kind of rest-api. These configs are created by me and work out of the box after you insert your api key.

### [VPN-API.xyz](https://vpn-api.xyz/)
Set your API key in the `request-url` field.
```yaml
provider:
  vpn:
    vpnapixyz:
      enabled: true
      request-type: 'GET'
      request-url: 'https://vpn-api.xyz/detector?key=INSERT_YOUR_API_KEY_HERE&host=%IP%'
      request-header:
        - "test:test"
      request-body-type: 'application/json'
      request-body: '{ "ip": "%IP%" }'
      response-type: 'application/json'
      response-format:
        is-vpn-field:
          field-name: "is_proxy"
          field-type: 'BOOLEAN'
          string-options:
            is-vpn-string: "yes"
        vpn-provider-field:
          field-name: ""
```