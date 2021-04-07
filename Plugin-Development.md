This document is incomplete. See the [test plugin in the repository](https://github.com/apeira/Torch/tree/master/src/TestPlugin) for code examples.

In Torch, plugins are packages of code and assets that extend its functionality. Plugins can register and consume services using the [standard .NET dependency injection system](https://docs.microsoft.com/en-us/dotnet/core/extensions/dependency-injection).

## Plugin package format
Plugin packages should match the following file structure:
```
bin/
content/
plugin.yaml
```

### bin/
The location for compiled code to be loaded by Torch.

### content/
Read-only non-code assets. This would include content like default configuration files or other serialized data.

### plugin.yaml
A [plugin specification file](#plugin-specification-file).

## Plugin specification file
Example:
```yaml
id: my-plugin
version: 1.2.3-beta
name: My Plugin
author: Jimmacle
desc: A plugin that does some stuff.
website: https://github.com/apeira/Torch
entryPoint: MyPlugin.dll
requires:
  - some-other-plugin
  - another-plugin >=1.0.0
conflicts:
  - a-conflicting-plugin
load-after:
  - a-soft-dependency
```

### id
The ID of the plugin. This must be an alphanumeric and hyphenated string (allowed characters a-z, A-Z, 0-9, -)

### version
The version of the plugin. This must follow the [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) specification.

### name (optional)
A friendly name for the plugin. Should approximate the plugin ID. If omitted, defaults to the plugin ID.

### author
The author of the plugin.

### desc
A short description of what the plugin does.

### website (optional)
A website with additional information about the plugin. This could be source code, a forum post, etc.

### entryPoint
The name of a .NET DLL file in the plugin's `bin/` folder containing a `Plugin` subclass for Torch to activate.

### requires (optional)
A list of plugins that this plugin depends on to function. Values may be a plugin ID alone or a plugin ID with an allowed version range in the format `plugin-id plugin-version` where `plugin-version` is a version range conforming to the [node-semver range specification](https://github.com/npm/node-semver#ranges).

### conflicts (optional)
A list of plugins that are incompatible with this plugin. Format is identical to the `requires` section.

### load-after (optional)
A list of plugin IDs that should be loaded before this plugin. This enables "soft" dependencies that aren't required to be installed but need to be loaded first if they are present.