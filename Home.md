# Welcome to the Service Essentials!
**Service Essentials** are an Objective-C library of components that help build complex, extensible applications based on services. Applications built with services have less unwanted coupling and are easier to cover with unit tests. Read more about [Service-Oriented Approach here](https://github.com/avaneyev/ServiceEssentials/wiki/Service-Oriented-Approach).
Components included in the Service Essentials are the basic building blocks most mobile and desktop applications can benefit from:
* [Service Locator](https://github.com/avaneyev/ServiceEssentials/wiki/Service-Locator) to register and find services in the application.
* [Data Request Service](https://github.com/avaneyev/ServiceEssentials/wiki/Data-Request-Service) to make network requests
* [Persistence Service](github.com/avaneyev/ServiceEssentials/wiki/Persistence-Service) to manage persistent data in Core Data storage. 

### Getting Started
Starting with Service Essentials:

* Include a precompiled framework OR add individual files to your project.
* Add frameworks that Service Essentials depend on: `CoreData`, `MobileCoreServices`, `SystemConfiguration`. Add `UIKit` for iOS applications as well.
* Add `-ObjC` linker flag.

### License
Service Essentials are released under the BSD license. See LICENSE for details.

See [credits section](https://github.com/avaneyev/ServiceEssentials/wiki/Credits) for references to other projects that inspired or helped develop Service Essentials.