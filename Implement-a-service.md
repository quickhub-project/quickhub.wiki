Services are functions, i.e. RPCs with arguments and return values, which are called by clients. Services generally represent actions and can be used in many ways, depending on the plugin implementation. To provide a service, the plugin must derive from the IService class. In addition to the functions getServiceName and getServiceCalls, especially the function

```c++
virtual bool call (QString call, QString token, QString cbID, QVariant argument=QVariant()) = 0
```
can be overwritten. Since all service call invocations are processed completely asynchronously, cbID is a generated UUID that is used to reassign the return value of an invocation to the original call.

```
bool MyAwesomeService::call(QString call, QString token, QString cbID, QVariant argument)
{
    iUserPtr user = AuthenticationService::instance()->validateToken(token); 
    if(!user)
	return false; // dont answer to unauthorized users
 
 
    if (call == “makeItDouble”)
    {
	int input = argument[“input”].toInt();
 	QVariantMap answer;
	answer[“result”] = input * 2;
   	Q_EMIT response(cbID, answer);
        return true;
    }
 
    return false;
}
```

After implementing a service, the service must be registered with the service manager in the Init function of the plugin.

```
ServiceManager::instance()->registerService(service);
```