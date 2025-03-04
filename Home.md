This package contains a [Unity][unity] package for developing applications with [BCI2000][bci2000], requiring the installation of both.

Getting Started
=
- Add BCI2000 Unity to your Unity project [using the package manager][upm] using the git url: `https://github.com/BCI-Games/bci-2000-unity.git`
- Import the **Basic State Writing Example** sample through the package manager
- Launch BCI2000 with the launcher or any custom script
  - *(the sample will wipe and replace operator configuration)*
- Run the sample scene
  - use [space] to toggle the value of the *"test"* state
  - observe the state value changing in BCI2000
  - *(stopping and starting the scene will throw errors as resetting the BCI2000 operator with active watches will cause issues)*
- Open and read the `BasicStateWriter` script
- Look through the startup configuration parameters of the [Configurable Remote Proxy][configurable proxy wiki page]

[unity]: unity.com
[bci2000]: bci2000.org
[upm]: https://docs.unity3d.com/Manual/upm-ui-giturl
[configurable proxy wiki page]: https://github.com/BCI-Games/bci-2000-unity/wiki/Configurable-Proxy
