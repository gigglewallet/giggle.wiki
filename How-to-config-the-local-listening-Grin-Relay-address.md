In the API demo example [here](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L32-L40), we use the default configuration for GrinRelayConfig.

The wallet App can open the configuration for user to change this Grin Relay listening address (i.e. the receiving address).
```Javascript
    let walletState = {
      account: 'default',
      chain_type: 'floonet',
      data_dir: RNFetchBlob.fs.dirs.DocumentDir + '/wallet_1',
      node_api_addr: 'https://nodes.grin.icu:13413',
      node_api_secret: 'api-secret-code',
      password: 'your-password',
      minimum_confirmations: 10,
      grinrelay_config: {
          enable_grinrelay: true,
          grinrelay_domain: 'relay.grin.icu',
          grinrelay_port: 3418,
          grinrelay_protocol_unsecure: true,
          grinrelay_receiving_address_index: 0,
          grinrelay_sending_address_random: true,
      }
    }
```

Here the `grinrelay_config` part is for GrinRelayConfig.
```Javascript
      grinrelay_config: {
          enable_grinrelay: true,
          grinrelay_domain: 'relay.grin.icu',
          grinrelay_port: 3418,
          grinrelay_protocol_unsecure: true,
          grinrelay_receiving_address_index: 0,
          grinrelay_sending_address_random: true,
      }
```

The **`grinrelay_receiving_address_index`** can be open on user settings GUI, the proposed usage is to linearly increasing this index value each time when user want to change the receiving address.

Please **note** the config value must be within [0, 2^31 - 2].

### The Key Derivation Procedure for Generating a Grin Relay Address

(To Be Updated)



