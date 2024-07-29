# Hypercube
Hypercube is a game engine/framework inspired by RobustToolbox, for creating cross-platform desktop games, with a predominant approach in ECS. 

## Running as framework

In order to run Hypercube in framework mode, you will need to call the `Enter` method of `EntryPoint` from `Hypercube.Client`, this will create a simple window.

An example of the above in code form:

```cs
using Hypercube.Client;

namespace Program;

public static class EntryPoint
{
    public static void Main(string[] args)
    {
        EntryPoint.Enter(args);
    }
}
```