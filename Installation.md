## Installation

Important: If you add dependencies manual, make sure to use corresponding versions.

### NuGet

NuGet is the package manager for .NET. The NuGet client tools provide the ability to produce and consume packages. The NuGet Gallery is the central package repository used by all package authors and consumers. SubstrateNetApi & SubstrateNetWallet are released on NuGet.

- [SubstrateNetApi](https://www.nuget.org/packages/SubstrateNetApi/), please check for most actual release. 
- [SubstrateNetWalletApi](https://www.nuget.org/packages/SubstrateNetWallet/), please check for most actual release. 

### Unity3D

#### Method A:
Added the dependency needed, there is an example project (https://github.com/darkfriend77/Unity3DExample), which already imported the necessary dependencies. 

![NuGet Dependencies](https://github.com/darkfriend77/SubstrateNetApi/raw/origin/images/dependencies.png)

#### Method B:
*Currently there is an issue where NuGetForUnity, will pull to many dependencies and break the project.*
- Download *NuGetForUnity.x.y.z.unitypackage* Link https://github.com/GlitchEnzo/NuGetForUnity/releases
- Open our unity project
- *Asset > Import package > Custom package*
- Choose downloaded NuGetForUnity.x.y.z.unitypackage
- Installation for **NuGetForUnity** https://github.com/GlitchEnzo/NuGetForUnity
- *NuGet > ManageNuGet Packages*
- *Search* **SubstrateNetApi** install