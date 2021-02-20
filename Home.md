### Welcome to the SignalR.EventAggregatorProxy wiki!

SignalR.EventAggregatorProxy is a Event Aggregation (Service bus) proxy for SignalR, it enables automatic forwarding of server side events to the client. It also provides a way of determine if events should be forwarded to specific clients.

* Install using nuget
```
Install-Package SignalR.EventAggregatorProxyCore 
```
For Net Core hosted projects also install
```
Install-Package SignalR.EventAggregatorProxy.AspNetCore
```

* Start with hooking up the [event proxy](https://github.com/AndersMalmgren/SignalR.EventAggregatorProxy/wiki/Register-event-proxy).
* Or add the event proxy as a [build time CLI target](https://github.com/AndersMalmgren/SignalR.EventAggregatorProxy/wiki/Donet-CLI).
* [Create a proxy for your service bus](https://github.com/AndersMalmgren/SignalR.EventAggregatorProxy/wiki/Handle-events-server-side).
* [Hook up client side listeners](https://github.com/AndersMalmgren/SignalR.EventAggregatorProxy/wiki/Client-side-listeners).
* [Generic events](https://github.com/AndersMalmgren/SignalR.EventAggregatorProxy/wiki/Generic-events).
* [Hook up constraint handlers](https://github.com/AndersMalmgren/SignalR.EventAggregatorProxy/wiki/Implement-constraint-handlers).
* [.NET Client](https://github.com/AndersMalmgren/SignalR.EventAggregatorProxy/wiki/.NET-Client).
* [Blazor WASM Client](https://github.com/AndersMalmgren/SignalR.EventAggregatorProxy/wiki/Blazor-WASM-Client).
* [Vue Client](https://github.com/AndersMalmgren/SignalR.EventAggregatorProxy/wiki/Vue-Client).
* [React Client](https://github.com/AndersMalmgren/SignalR.EventAggregatorProxy/wiki/React-Client).
* [Angular Client](https://github.com/AndersMalmgren/SignalR.EventAggregatorProxy/wiki/Angular-Client).
* [Declarative authorization](http://andersmalmgren.com/2014/06/12/client-server-event-aggregation-with-role-authorization/)

### Dot Net Core Demo Project
https://github.com/AndersMalmgren/SignalR.EventAggregatorProxy/tree/master/SignalR.EventAggregatorProxy.Demo.AspNetCore

### .NET Client Demo Project
https://github.com/AndersMalmgren/SignalR.EventAggregatorProxy/tree/master/SignalR.EventAggregatorProxy.Demo.DotNet

### Live demo Dot Net Core
http://malmgrens.org/signalrcore/

### Live Demo (Old Deprecated 2.x)
http://malmgrens.org/signalR/