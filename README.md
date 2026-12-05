# MonoDreams
Monogame freedom with Dreams like creation

Everything that can be done with a gadget can be replaced with code.

Everything written in code can expose ports and signals back to the gadget graph.

Principle #1:
Visual and Code are peers.

Principle #2:
Creation and Play are input-device agnostic.

MonoGame gives developers complete control.

This platform gives creators multiple ways
to express that control.


Scene
 ├── Actor
 │     └── Graph
 │           ├── Node
 │           ├── Node
 │           └── Connection
 │
 ├── Actor
 │     └── Graph
 │
 └── Blackboard

Node
 ├── Input Ports
 └── Output Ports

Port
 └── SignalType

Connection
 ├── SourcePortId
 └── TargetPortId

AssetReference

GraphExecutor
RuntimeContext
