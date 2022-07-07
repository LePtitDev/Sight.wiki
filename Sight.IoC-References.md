## ITypeResolver

> Describe a container that can resolve services

*Implemented by [`TypeResolver`](#typeresolver) and inherited by [`ITypeContainer`](#itypecontainer)*

### Properties

* **IEnumerable<[Registration](#registration)>** `Registrations`
  > Collection of registered services

* **object** `SyncRoot` (*nullable*)
  > Object that can be used to synchronize registration access

* **RegistrationPredicate** `Predicate` (*nullable*)
  > Registration predicate for service search

* **ResolveFallback** `Fallback` (*nullable*)
  > Resolution fallback when no registration found

### Methods

* **bool** `IsRegistered`(**RegistrationId** identifier)
  > Indicates if a service is registered

* **bool** `TryResolveActivator`(**RegistrationId** identifier, **[ResolveOptions](#resolveoptions)** resolveOptions, out **Func&lt;object&gt;** activator)
  > Try to resolve a delegate that can initialize a new instance of the registration

* **bool** `TryResolveInvoker`(**MethodInfo** method, **object** instance, **[ResolveOptions](#resolveoptions)** resolveOptions, out **Func&lt;object&gt;** invoker)
  > Try to resolve a delegate that can invoke a method with dependency injection

---

## ITypeRegistrar

> Describe a container that can register services

*Inherited by [`ITypeContainer`](#itypecontainer)*

### Methods

* **void** `Register`(**[Registration](#registration)** registration)
  > Register a service

---

## ITypeContainer

> Describe container that implement [`ITypeResolver`](#ityperesolver) and [`ITypeRegistrar`](#ityperegistrar)

*Implemented by [`TypeContainer`](#typecontainer)*

---

## TypeResolver

> Implementation of [`ITypeResolver`](#ityperesolver)

*Inherited by [`TypeContainer`](#typecontainer)*

### Constructors

* `TypeResolver`(**IEnumerable&lt;[Registration](#registration)&gt;** registrations)
  > Initialize a new instance of [`TypeResolver`](#typeresolver) class from a registrations collection

* `TypeResolver`(**Func&lt;IEnumerable&lt;[Registration](#registration)&gt;&gt;** registrationsFunc)
  > Initialize a new instance of [`TypeResolver`](#typeresolver) class from a registrations provider

* `TypeResolver`(**[CreateOptions](#typeresolvercreateoptions)** createOptions)
  > Initialize a new instance of [`TypeResolver`](#typeresolver) class

### Protected methods

* **void** `EnsureSync`(**Action** func)
  > Ensure to lock collection if needed when calling action

* **T** `EnsureSync<T>`(**Func&lt;T&gt;** func)
  > Ensure to lock collection if needed when calling action

### TypeResolver.CreateOptions

Initialized from **IEnumerable&lt;[Registration](#registration)&gt;** or **Func&lt;IEnumerable&lt;[Registration](#registration)&gt;&gt;** and with settable properties:
* `SyncRoot`
* `Predicate`
* `Fallback`

*See [`ITypeResolver`](#ityperesolver) properties*

---

## TypeContainer

> Implementation of [`ITypeContainer`](#itypecontainer)

*Inherit of [`TypeResolver`](#typeresolver)*

### Contructors

* `TypeContainer`()
  > Initialize a new instance of [`TypeContainer`](#typecontainer) class

* `TypeContainer`(**ICollection&lt;[Registration](#registrations)&gt;** registrations)
  > Initialize a new instance of [`TypeContainer`](#typecontainer) class from existing collection

* `TypeContainer`(**[CreateOptions](#typecontainercreateoptions)** createOptions)
  > Initialize a new instance of [`TypeContainer`](#typecontainer) class

### TypeContainer.CreateOptions

Initialized from auto-filled parameters or **ICollection&lt;[Registration](#registration)&gt;** and with settable properties:
* `SyncRoot`
* `Predicate`
* `Fallback`

*See [`ITypeResolver`](#ityperesolver) properties*

---

## Registration

> Describe a service registration

### Constructors

* `Registration`(**Type** type, **ResolveDelegate** resolver, **string** name = *null*, **ResolvePredicate** predicate = *null*)
  > Initialize a new instance of [`Registration`](#registration) class

* `Registration`(**Type[]** types, **ResolveDelegate** resolver, **string** name = *null*, **ResolvePredicate** predicate = *null*)
  > Initialize a new instance of [`Registration`](#registration) class

### Methods

* **Type[]** `Types`
  > Service types

* **string** `Name` (*nullable*)
  > Service name (optional)

* **ResolveDelegate** `Resolver`
  > Resolution method

* **ResolvePredicate** `Predicate` (*nullable*)
  > Resolution predicate (optional)

---

## ResolveOptions

> Describe resolution options

### Constructors

* `ResolveOptions`()
  > Initialize a new instance of [`ResolveOptions`](#resolveoptions) class

* `ResolveOptions`(**[ResolveOptions](#resolveoptions)** other)
  > Initialize a new instance of [`ResolveOptions`](#resolveoptions) class

### Static properties

* **[ResolveOptions](#resolveoptions)** `Default`
  > Default resolution options

### Properties

* **List&lt;object&gt;** `AdditionalParameters`
  > Parameters that can be used to resolve a service but are not registered in resolver

* **Dictionary&lt;string, object&gt;** `NamedParameters`
  > Named parameters that can be used to resolve a service but are not registered in resolver

* **Dictionary&lt;Type, object&gt;** `TypedParameters`
  > Typed parameters that can be used to resolve a service but are not registered in resolver

* **bool** `AutoResolve`
  > Allow to resolve concrete services that are not registered in resolver

* **bool** `AutoWiring`
  > Allow to resolve concrete dependencies that are not registered in resolver

* **bool** `IsOptional`
  > Do not throw if service is not resolved and return null

* **bool** `IsAsync`
  > Allow to resolve services in async context

* **bool** `NewInstance`
  > Bypass registered already registered service and initialize a new instance of the class. This option is not applied for dependencies

## Extension methods

*See sources [here](https://github.com/LePtitDev/Sight/blob/main/src/Sight.IoC/IoCExtensions.cs).*