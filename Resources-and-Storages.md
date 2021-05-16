
## Resources and Storages

QuickHub already offers the possibility to synchronize lists and objects without additional plugins. Resources that start with public/.. or private/.. are provided by the framework. public/ resources are identical for all users, i.e. every user can connect to the resource and see and edit the data together. private/ resources are only valid for the currently logged in user.

The addresses can be freely assigned. A resource that does not yet exist is created the first time it is used. The persistence of these standard resources is encapsulated behind specially developed interfaces. For the list there is ```IListResourceStorage``` and for objects ```IObjectResourceStorage```. The default implementation of these abstract interfaces is implemented in the ```ListResourceFileSystemStorage``` and ```ObjectResourceFileSystemStorage``` derivations. By default, all QuickHub's own default resources are persisted to JSON files on the server's filesystem.

If you want to change this behavior and instead persist the default resources elsewhere (for example in a database), you can also provide your own implementations of these storage interfaces via custom factory classes per plugin.

### Steps to provide your own RessourceStorage

- Derive from IListResourceStorage or IObjectResourceStorage, depending on the resource, and implement the interface.
- Derive from IListResourceStorageFactory or IObjectResourceStorageFactory and implement the appropriate factory class.
- In the init function of the plugin, put an instance of the factory into the object pool.

```c++
bool MyFancyPlugin::init(QVariantMap parameters)
{
    Q_UNUSED(parameters)
    MyListStorageFactory* listStorageFactory = new MyListStorageFactory(this);
    PluginManager::getInstance()->addObject(listStorageFactory);
}
```

## Implenting a custom resource

If you want to display data in your application that needs to be loaded from certain domain-specific data structures or databases, or that needs to be pre-processed context-sensitively, the private/public resources provided by QuickHub Core won't get you anywhere. In this case there is the possibility to extend QuickHub with own resources via plugin.

To implement your own resources the following steps are necessary:

- Derive from the corresponding resource and implement the interfaces.
- Implement a factory class for this resource
- Register an instance of this factory in the Init function of the plugin with the Resource Manager.

### The Factory

For each resource, a factory class must first be implemented. Factories derive from IResourceFactory and implement the corresponding interface. They are there to manage the lifecycle of a resource. When a client requests a resource, the ResourceManager searches internally for a suitable factory that is able to provide the corresponding resource.

```c++
resourcePtr createResource(QString descriptor, QString token ="", QObject* parent = nullptr)
```

This function is called every time a client requests a resource. Use the token to check if the user is authorized to access the corresponding resource. If it is not possible to create the requested resource due to permissions or other reasons, you can also return a nullptr.

QuickHub is optimized to be very memory efficient. The developer of a resource can decide whether the instance of a resource is kept or released after use. Resources are managed internally with SmartPointers. Accordingly, the release takes place automatically as soon as the last client has detached from the resource. Alternatively, the factory can keep its own SmartPointer and always return this instead of creating a new instance each time.

```c++
QString getDescriptorPrefix()
```

A factory returns the name root for which it should be registered via the descriptor prefix. If a factory registers for the prefix "myPlugin/users", all resource requests that begin with "myPlugin/users" will end up in this factory. After the root, the data can be specified more precisely with another field. For example, with ```myPlugin/users/4711``` the factory could create a resource that provides all master data for the user with ID 4711.

```c++
QString getResourceID(QString descriptor, QString token = "") const
```

Using the resource ID, a factory can ensure that data that differ due to context information, even though they have the same descriptor, can also be distinguished by the ResourceManager. This is the case, for example, if a resource loads different data depending on the requesting nuter. In this case, the getResourceID function must be overridden to ensure that different IDs are generated for different data if they would otherwise be indistinguishable based on the descriptor alone.

```
virtual QString getResourceType() const 
```

Returns the resource type. Currently supported are "synclist" for lists, "object" for objects or key/value stores and "imcgcoll" for image collections. The latter is still in experimental alpha stage and is not officially supported yet.

## Functionality of the base class

The base classes already provide the full functionality of the respective resource. All modifiers (functions that allow the list to be changed) are created twice. Once in the form of a virtual public function and once as a protected version. The virtual public functions are always called from the framework side. In the basic implementation, the content of the public functions consists mainly of the call to the corresponding protected function.

If you now derive from the resource, you can overwrite the public functions and change the behavior of the individual modifiers. However, the functionality of the protected API is still available and can still be used. The protected modifiers are also used to process the list independently of user input.

For data that is loaded on demand from databases or in connection with larger related data structures, persistence in the file system does not make sense. For lists there is in the context the class ListResourceTemporaryStorage Here the list is kept in the RAM and can be filled over the modifiers with data.

## Shared and non-shared resources

Depending on the structure and functionality, resources may or may not be shared among multiple clients. Shared resources are in principle first available to each client and are reused. You can think of it like a chat room where different users are in the same room. This always makes sense if the data presented is generally and context-independently equally valid for all participants.

Based on the ResourceID generated by the Factory, for each request it is first checked whether there is already an instance of this class (= a chat room on this topic) or not. A new instance is only commissioned by the factory if there is no corresponding resource in the pool. If something changes in the data (because for example a participant makes a change), these changes are automatically communicated to all connected clients.

If the resource is dependent on an individual context - such as separate filter parameters that change at runtime - broadcasting changes to other clients would not make sense. After all, the data has been generated exclusively according to the requirements of this one participant. Accordingly, it must be ensured that these resources are re-instantiated exclusively for each individual client. Even if the ResourceID generated by the factory matches.

By default, resources are shared. This means that only the uniqueness of the ResourceID generated by the factory determines the reuse of the resource. In order to make a resource exclusive the function

```c++
setDynamicContent(true)
```
can be called. This ensures that the ResourceManager does not even include the resource in the pool. A check whether the resource already exists always fails which leads to the fact that for each client an own instance of a resource is requested.
