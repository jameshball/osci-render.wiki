# Feature outline

- Blender add-on that sends object data (i.e. edges) to osci-render
- Functionally replaces importing .obj files (no reason to deprecate this though)
- Allows for rendering of multiple objects easily
- Allows for objects to be animated

# Communication with osci-render

Since neither osci-render or the osci-render add-on are a sub-process of one another, IPC using pipes doesn't make sense. Named pipes are potentially an option but look more [painful to implement](https://stackoverflow.com/questions/634564/how-to-open-a-windows-named-pipe-from-java)

Therefore regular sockets seem a more sensible option for IPC between Python and Java. Although I expect performance to be slightly worse than with pipes, I don't expect the data bandwidth will need to be massive. TODO: Approximate the required bandwidth for sending all edges every frame (this will depend on how often we need to do frame updates with Blender).

[Protocol buffers](https://developers.google.com/protocol-buffers) look sensible to use for serialisation/deserialisation.

- IPC using sockets
- Java side acts as a server
- Python side is the client
- Use [Protobuf](https://developers.google.com/protocol-buffers)

OTHER SECTIONS TODO