### SignalR 2.x SystemWeb Pipeline

In your SignalR 2.0 Configure method add
```csharp
public static void Configuration(IAppBuilder app)
{
    app.MapSignalR();
    app.MapEventProxy<EventBase>();
}
```

**NOTE** SystemWeb hosted projects needs SignalR.EventAggregatorProxy.SystemWeb from version 1.5.155


### SignalR 2.x self hosted Pipeline
The library does not require a web server to run, you can host it from a Service or Console project. 
Calling ```app.MapEventProxy<EventBase>();``` is then redundant (And not part of Core from version 1.5.55) since part of its job is to register the event proxy script used by the JavaScript client. You need to call ```Bootstrapper.Init<EventBase>();``` instead that is normally called by _MapEventProxy_.

```csharp
public static void Configuration(IAppBuilder app)
{
    app.MapSignalR();
    Bootstrapper.Init<EventBase>();
}
```
**Note:** The library was designed with ASP.NET in mind and the javascript library is included into the core, your console/service project will end up with a Scripts folder containing the JavaScript client. This is not optimal and in the future we should create a nuget package .SystemWeb that includes the ASP.NET parts only and remove these from the core package.

### SignalR 1.x Pipeline (Deprecated)
You need to download version 1.1.85-SignalR-1x for 1.x support. From your applications Start method do
```csharp
    public class Global : System.Web.HttpApplication
    {
        public void Application_Start()
        {
            // Register the default hubs route: ~/signalr
            RouteTable.Routes.MapHubs();
            RouteTable.Routes.MapEventProxy<EventBase>();
        }
    }
```

The generic argument is the base class for all events that you want to forward to clients. Do not forget to MapHubs (1.x) / MapSignalR (2.x). The proxy uses its own Hub, _EventAggregatorProxyHub_. If you have overridden the default assembly locator make sure that MapHubs can find the above Hub.

### Register script proxy
MapEventProxy will inject a dynamic script with all event types declared, register this script like
```csharp
@Scripts.Render("~/eventAggregation/events")
```