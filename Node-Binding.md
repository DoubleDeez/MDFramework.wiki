Node-type fields and properties on Node classes can be marked with the `[MDBindNode]` attribute.
The MD framework will automatically assign a child node with the same name to that member.
You can specify the path to look for or specify a different name to look for by passing it the attribute:
`[MDBindNode("/root/MyNode")]` or `[MDBindNode("MyChildNode")]`, this will pass the path to Godot's `Node.GetNodeOrNull()` method.

See the [Automatic Registration](https://github.com/DoubleDeez/MDFramework/wiki/Automatic-Framework-Feature-Registration) section for information on how these are populated and how you can configure that.