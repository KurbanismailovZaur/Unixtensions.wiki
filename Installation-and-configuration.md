# Installation

Go to `Project Settings → Package Manager` and add a new registry area as in the table below.

| Name | package.openupm.com |
| --- | --- |
| URL | https://package.openupm.com |
| Scope(s) | com.codomaster |

<img width="809" alt="%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA_%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0_2024-01-20_%D0%B2_13 09 00" src="https://github.com/KurbanismailovZaur/Extensions/assets/5365111/3312006d-8030-4a45-9e31-98cc7a84b58a">

After that, click `Apply`, go to `Window → Package Manager` and select the `My Registries` section.

<img width="816" alt="%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA_%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0_2024-01-20_%D0%B2_13 12 59" src="https://github.com/KurbanismailovZaur/Extensions/assets/5365111/ec86dc03-b2c5-41e8-be18-61d9d90892f6">

As a result, a list of all packages from the developer `com.codomaster` will be displayed, among them select `Unity API Extensions` and install it.

<img width="812" alt="%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA_%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0_2024-01-20_%D0%B2_13 14 23" src="https://github.com/KurbanismailovZaur/Extensions/assets/5365111/45975f83-79bc-4c8a-a1db-01696815e05d">

After this, the `Unity API Extensions` folder should appear in the Packages folder.

<img width="548" alt="%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA_%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0_2024-01-20_%D0%B2_13 15 43" src="https://github.com/KurbanismailovZaur/Extensions/assets/5365111/31bf7556-dff1-4d6c-9c4e-bc930e59ff2a">

Now you can use this package in your development. If a new version of this package is released, you will see it right in the Package Manager inside Unity.

# Connect the namespace

To work with extensions, simply include the following namespace.

```csharp
using Codomaster.Extensions;
```

<aside>
💡 Many of the extension methods in this library have overloads that won't always be covered in this documentation, but you should have no problem using them.
</aside>