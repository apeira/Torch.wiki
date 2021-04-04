This page documents the default permissions implementation.

# permissions.yaml
Permissions are defined in `[userData]/config/permissions.yaml`. Here is an example of the file contents:
```yaml
sectionOne:
  myGroup:
    permissions:
    - permission.node
    - -denyPermission.node
    - wildcard.*
    inherits:
    - sectionTwo.myOtherGroup
sectionTwo:
  myOtherGroup:
    permissions:
    - middle.*.wildcard
    inherits: []
```

### Sections
The root level of this structure defines permission sections. These are used to separate collections of permissions based on their role. For example, a common structure for games is to have `players` with individual permissions and `groups` that players can be members of.

### Collections
The next level down defines the permission collections themselves. These are identified by a key and contain the actual permission expressions as well as a list of other collections that they inherit permissions from. For example, a collection in a `players` group would likely be identified by an additional key derived from the player's username or ID. Collections can inherit permissions from other groups by including them in the `inherits` list in the format `section.key`.

### Permissions
Permissions themselves are expressions that control access to permission nodes. Examples showing the format of expressions and nodes as well as the access that certain expressions give to certain nodes can be found in the unit tests project: https://github.com/apeira/Torch/blob/master/src/Torch.Core.Tests/Permissions/PermissionExpressionTests.cs

Treat the blocks of `InlineData` as a table where the first column is a permission expression, the second column is a permission node, and the third column is the access that the expression grants or denies to that node.
