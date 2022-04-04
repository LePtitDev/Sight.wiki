Implement dependency injection (IoC) with named services, auto resolve, registration extensibility and more.

---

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

## ITypeContainer

> Describe container that implement [`ITypeResolver`](#ityperesolver) and [`ITypeRegistrar`](#ityperegistrar)

*Implemented by [`TypeContainer`](#typecontainer)*

## TypeResolver

> Implementation of [`ITypeResolver`](#ityperesolver)

*Inherited by [`TypeContainer`](#typecontainer)*

### Constructors

* `TypeResolver`(**IEnumerable&lt;[Registration](#registration)&gt;** registrations)
  > Initialize a new instance of [`TypeResolver`](#typeresolver) class from a registrations collection

* `TypeResolver`(**Func&lt;IEnumerable&lt;[Registration](#registration)&gt;&gt;** registrationsFunc)
  > Initialize a new instance of [`TypeResolver`](#typeresolver) class from a registrations provider

* `TypeResolver`(**[CreateOptions](#typeresolver-createoptions)** createOptions)
  > Initialize a new instance of [`TypeResolver`](#typeresolver) class

### Methods

* **void** `EnsureSync`(**Action** func): *protected*
  > Ensure to lock collection if needed when calling action

* **T** `EnsureSync<T>`(**Func&lt;T&gt;** func): *protected*
  > Ensure to lock collection if needed when calling action

### TypeResolver.CreateOptions

Initialized from **IEnumerable&lt;[Registration](#registration)&gt;** or **Func&lt;IEnumerable&lt;[Registration](#registration)&gt;&gt;** and with settable properties:
* `SyncRoot`
* `Predicate`
* `Fallback`

*See [`ITypeResolver`](#ityperesolver) properties*

## TypeContainer

> Implementation of [`ITypeContainer`](#itypecontainer)

*Inherit of [`TypeResolver`](#typeresolver)*

### Contructors

* `TypeContainer`()
  > Initialize a new instance of [`TypeContainer`](#typecontainer) class

* `TypeContainer`(**ICollection&lt;[Registration](#registrations)&gt;** registrations)
  > Initialize a new instance of [`TypeContainer`](#typecontainer) class from existing collection

* `TypeContainer`(**[CreateOptions](#typecontainer-createoptions)** createOptions)
  > Initialize a new instance of [`TypeContainer`](#typecontainer) class

### TypeContainer.CreateOptions

Initialized from auto-filled parameters or **ICollection&lt;[Registration](#registration)&gt;** and with settable properties:
* `SyncRoot`
* `Predicate`
* `Fallback`

*See [`ITypeResolver`](#ityperesolver) properties*