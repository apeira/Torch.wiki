This document is incomplete. See the [test plugin in the repository](https://github.com/apeira/Torch/tree/master/src/TestPlugin) for code examples.

In Torch, plugins are packages of code and assets that extend its functionality. Plugins can register and consume services using the [standard .NET dependency injection system](https://docs.microsoft.com/en-us/dotnet/core/extensions/dependency-injection).

## Plugin specification file
Example:
```yaml
id: my-plugin
version: 1.2.3-beta
requires:
  - some-other-plugin
  - another-plugin >=1.0.0
```

### id
The ID of the plugin. This must be an alphanumeric and hyphenated string (allowed characters a-z, A-Z, 0-9, -)

### version
The version of the plugin. This must follow the [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) specification. 

### requires
A list of plugins that this plugin depends on to function. Values may be a plugin ID alone or a plugin ID with an allowed version range in the format `plugin-id plugin-version` where `plugin-version` is a version range conforming to the [node-semver range specification](https://github.com/npm/node-semver#ranges).