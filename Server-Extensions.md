# Server Extensions (services)

Server extensions were originally intended to be fairly large components of code used to extend the base server.  

Some of the original examples included:

* Core storage
* Sovereign
* Client Communicator

They have the following major characteristics:

* Once installed, become part of the server and adhere to the server’s lifecycle
*          Do not understand server state.  They have no notion of ACTIVE or PASSIVE
*          Are bootstrapped at server start
* Classloader isolated - ability to load a different version of the same library
* Custom xml parsing in the tc-config - ability to custom configure in a central location
* Entity isolation - Multiple entities using the same service should not step on each other

## Lifecycle

When the server is booted, a singleton ServiceProvider is allocated for each <service> stanza in the tc-config.  This serves as the common entry point from which consuming entities request interaction.  

## Classloader isolation

Services are loaded in there own classloader except for classes which are either annotated with @CommonComponent or deployed to the plugins/api.  These classes are loaded by the common classloader so entities can interact with them.  This requirement draws a distinct line between interface and implementation but has the benefit of allowing multiple versions of the same implementation class exist in the same JVM.

## Custom xml parsing definitions

Allows xml parsing for the service to be defined outside the core platform

## Entity interaction isolation

When an entity requests use of a service via the ServiceRegistry, the ServiceProvider is responsible for providing the unique facade for the entity.  It can but doesn’t have to provide a unique facade for the consuming entity.  One way that this can be exploited is by namespacing each entities interaction with the implementation in ServiceProvider.

For example.  In the original core storage implementation, CoreStorageServiceProvider is passed a unique ID provided by the platform and a configuration provided by the requesting entity to a getService() implementation that returned a delegate map like interface.  Every time a put or a get was requested of the interface, the delegate would combine the unique ID and key from the consumer of the interface and make the delegating call to the underlying storage map.  

## Addendum

It looks like the trend has been to a more layered approach to server extensions.  There seems to be a desire to separate xml parsing and config (offheap-resource and data-roots) from implementations (ehcache state service, frs service, sovereign service??).  While there is nothing really wrong with this, it does have to be marshaled through the entity implementation due to the way classloader and entity isolation work above.  The config globals idea may be a possible way to completely separate xml parsing from service implementations but it would take some time to separate those steps in the server bootstrap and define the proper interaction there.