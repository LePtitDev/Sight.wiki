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