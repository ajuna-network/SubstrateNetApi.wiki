# Project

## Substrate version

The current API is based on [Substrate v3.0/0.9 – Apollo 14](https://github.com/paritytech/substrate/releases/tag/v3.0.0) release.

### Upgrading Substrate Version
Upgrading to a next substrate version can be a challenging task, if basic changes happened in the signature process like in December '20, the upgrade needs some major work. We expect not such big changes in the future of the substrate development.

1. **First Metadata changes**, if there have been significant metadata changes, they need to be updated in the [MetaDataParser](https://github.com/JetonNetwork/SubstrateNetApi/blob/origin/SubstrateNetApi/MetaDataParser.cs), this is important as metadata is hold to create generic storage calls and extrinsics.
1. **RPC calls changes**, if there have been rpc calls changed, they need to be updated.
1. **Address Version** needs to be verified to be accurate for supporting all address types, as they are crucial for the extrinsics, more infos [here](https://github.com/JetonNetwork/SubstrateNetApi/blob/origin/SubstrateNetApi/Constants.cs).
1. **Type changes**, if there have been basic type changes, they need to be updated too, ex. account related types.
1. **Create an Issue**, for major changes in substrate create an issue, so our team can work on or inform about the current state.