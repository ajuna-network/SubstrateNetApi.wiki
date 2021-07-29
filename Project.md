# Project

## General information
Upgrading to a next substrate version can be a challenging task, if basic changes happened in the signature process like in December '20, the upgrade needs some major work. We expect not such big changes in the future of the substrate development.

This project has been started by darkfriend77 as a proove of concept in october'20, the goal was to proove Unity3D compatibility towards substrate. [Substrate](https://substrate.dev/) is a modular framework that enables you to create purpose-built blockchains by composing custom or pre-built components. After succeding every aspect crucial for developing mobile games on unity against substrate, the project decided to work further with the API and apply for a first [open-grant](https://github.com/w3f/Grants-Program/blob/master/applications/dotmog.md) from the Web3 Foundation.

The project behind the SubstrateNetApi, is Polkadot Play and the flagship game [DOTMog](dotmog.com), backed by the swiss company BloGa Tech AG.

## Substrate version

The current API is based on [Substrate v3.0/0.9 – Apollo 14](https://github.com/paritytech/substrate/releases/tag/v3.0.0) release.

### Upgrading Substrate Version

1. **First Metadata changes**, if there have been significant metadata changes, they need to be updated in the [MetaDataParser](https://github.com/JetonNetwork/SubstrateNetApi/blob/origin/SubstrateNetApi/MetaDataParser.cs), this is important as metadata is hold to create generic storage calls and extrinsics.
1. **RPC calls changes**, if there have been rpc calls changed, they need to be updated.
1. **Type changes**, if there have been basic type changes, they need to be updated too, ex. account related type is used for extrinsics.
1. **Create an Issue**, for major changes in substrate create an issue, so our team can work on or inform about the current state.