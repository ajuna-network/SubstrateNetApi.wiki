## Installation

### Substrate in .NET

For the most actual release of the SubstratenetApi refer to the NuGet page of [SubstrateNetApi](https://www.nuget.org/packages/SubstrateNetApi/)
For the most actual release of the SubstratenetWallet refer to the NuGet page of [SubstrateNetApi](https://www.nuget.org/packages/SubstrateNetWallet/)

### Substrate in Unity3D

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