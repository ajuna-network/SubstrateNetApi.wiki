## Wallet

SubstrateNetWallet is a Wallet buit on top of the SubstrateNetApi, it offers common functionalities. 
**This is an implementation in progress, feedback is welcome!**

- Key derivation, currently only for ED25519
- Private keystore with AES encryption (please verify code before using in a productive environment)
- Sign message & verify message
- Transfer balance
- realtime (subscription) updated newHeads and finalizedHeads
- realtime (subscription) updated extrinsicUpdate

### Create

To create the wallet the SubstrateNetWallet offers two kinds of creations, one is with Mnemonic and one is without. Both creation methods will encrypt their private key with a random salted AES encryption into a wallet file, the creation method without the mnemonic seed is depending on the wallet file and if that is lost the wallet isn't accessible anymore. creating with the mnemonic seed will allow recreating a lost wallet file.

Without the mnemonic seed the basic wallet will use the Ed25519 key type.
```csharp
        public async Task<bool> CreateAsync(string password, string walletName = DefaultWalletName)
```

With the mnemonic seed the basic wallet will use the Sr25519 key type.
```csharp
        public async Task<bool> CreateAsync(string password, string mnemonic, string walletName = DefaultWalletName)
```

The wallet file is held in the format of JSON, and has the following structure. PublicKey

```json
{
 "PublicKey": "n54B....Wk4=",
 "EncryptedSeed": "F+Oa....dRPqKQ=",
 "Salt": "NPBi....ulQ=="
}
```
### Unlock a wallet

### Recover a wallet

### Add subscriptions
