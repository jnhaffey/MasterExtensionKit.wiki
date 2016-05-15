# Master Extension Kit Wiki

The Master Extension Kit is an attempt to bring together a wide range of extensions that developers create and use.  Many times, developers will write an extension that another developer somewhere else has already created.  The hope of this collection is to normalize these extensions, test them by many developers, and make them available to the community so all of us can write less code.

In this Wiki, you will find a breakdown of all the extensions that are currently in the Master Extension Kit

Current Version: _2.0.0_

Currently, the Master Extension Kit has the following Namespaces:
* MasterExtensionKit.Core.Attributes
  * Total Extensions: **13**
* MasterExtensionKit.Core.Collections
  * Total Extensions: **2**
* MasterExtensionKit.Core.Datetimes
  * Total Extensions: **3**
* MasterExtensionKit.Core.Enums
  * Total Extensions: **3**
* MasterExtensionKit.Core.Helpers
  * Total General Helpers: **2**
* MasterExtensionKit.Core.Numbers
  * Total Extensions: **14**
* MasterExtensionKit.Core.Objects
  * Total Extensions: **2**
* MasterExtensionKit.Core.StringBuilders
  * Total Extensions: **2**
* MasterExtensionKit.Core.Strings
  * Total Extensions: **29**
  * Total String Helpers: **1**

Namespaces will be added as new extensions for different types/classes are added.

What is the difference between an Extension and a Helper?
Extensions can be called directly off a type (ie: `string.extension()`).
Helpers have to take a type in as a parameter, usually with an our referrence (ie: `helper.doSomething(out myStringValue, someOtherParameter)`)

Be sure to read the page [Submitting to the Collection](https://github.com/jnhaffey/MasterExtensionKit/wiki/Submitting-to-the-Collection) before actually submitting any code.

The Master Extension Kits are available as a NuGet Packages:
* [MasterExtenionKit.Core](https://www.nuget.org/packages/MasterExtensionKit.Core/2.0.0)