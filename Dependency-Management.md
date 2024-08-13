# Inversion of Control 
Inversion of Control (IoC) is a software design principle that facilitates the creation of more flexible and easily manageable systems. In traditional programming approaches, control over the flow of execution and object creation is handled directly in the code. In contrast, IoC assumes that control is passed to an external component or container that is responsible for creating and linking objects.

One popular way to implement IoC is to use Dependency Injection (DI). In this case, class dependencies are passed to them externally, which reduces the connectedness of components and simplifies their testing. The use of IoC improves code readability, its reusability and facilitates the process of making changes, which is especially important in the context of modern software development requirements.

## Implementation
The engine already has a built-in implementation in the form of a `DependenciesContainer`, as well as a `DependencyManager` to make things easier.

## DependencyManager
**DependencyManager** is the main way to enforce dependencies, it is a root container from which all inherit and which provides the basic dependencies.

Since `DependencyManager` provides a safe wrapper over the `DependenciesContainer`. Most of its methods are identical to those of the container itself.

> [!Warning]
> This class is safe for use in multithreaded code. **Each thread has its own `DependenciesContainer`**, and if you register a new dependency in a thread, it will be available only there and nowhere else. Also, when creating a thread, you must reinitialize the manager there through the `InitThread` method.

### Registration dependencies
In order to register a dependency, you will need the `Register` method and the various ways to do this will be described below.

The easiest way is to pass the type interface, as well as its implementations. But this requires that the implementation has no constructors accepting ANY parameters, or no constructor at all.
```cs
DependenciesContainer.Register<IService, Service>();
```

You can also dispense with a separate type and specify the implementation directly.
```cs
DependenciesContainer.Register<Service>();

// You can also write it that way, it's an equivalent expression.
// DependenciesContainer.Register<Service, Service>();
```

If you need to create your dependency in a special way, you can override the factory method that takes the collection itself as the first argument, for convenience.
```cs
DependenciesContainer.Register<IService>(collection => new Service());
```

You can also create a registerable type outside the manager, which is not recommended, and it is better to use the factory overload described above.
```cs
var instance = new Service();
DependenciesContainer.Register<IService>();
```

### Resolve dependencies
Resolve dependencies is done via the `Resolve` method and also requires its registration, **any getting of an unregistered dependency will throw an exception**.

```cs
var service = DependenciesContainer.Resolve<IService>();
```

### Lazy dependencies
Lazy dependencies are those that are created only when someone asks for them.

> [!Warning]
> All dependencies are lazy by default, and if you don't use them anywhere, they won't get created, which may break your logic. To solve this problem, use the `Instatiate` methods described below.

In order to force dependency creation, you need to call the `Instantiate<T>` method and pass the dependency type.
```cs
DependenciesContainer.Instantiate<IService>();
```

You may also need to create all dependencies in the container, to do this use `InstantiateAll`
```cs
DependenciesContainer.InstantiateAll();
```

> [!Note]
> It should be noted that if a dependency has already been created, these methods cannot create it again.
