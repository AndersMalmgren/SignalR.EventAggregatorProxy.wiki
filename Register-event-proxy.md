### SignalR 2.x Pipeline

In your SignalR 2.0 Configure method add
```csharp
public static void Configuration(IAppBuilder app)
{
    app.MapSignalR();
    app.MapEventProxy<EventBase>();
}
```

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