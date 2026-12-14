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


## Projects

All projects target .NET 10. `MonoDreams.Runtime` is independent of MonoGame;
the sample nodes, desktop game, and tests reference MonoGame.

- `MonoDreams.Runtime` - core runtime library.
- `MonoDreams.Sample.Nodes` - MonoGame-aware sample node library.
- `MonoDreams.Sample.Game` - cross-platform MonoGame desktop sample.
- `MonoDreams.Tests` - NUnit tests for the runtime and sample nodes.

Build the solution with `dotnet build MonoDreams.sln` and run tests with
`dotnet test MonoDreams.sln`.
