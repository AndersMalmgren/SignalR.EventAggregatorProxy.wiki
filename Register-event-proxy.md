From your applications Start method do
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
The generic argument is the base class for all events that you want to forward to clients. Do not forgot to MapHubs. The proxy uses its own Hub, _EventAggregatorProxyHub_. If you have overridden the default assembly locator make sure that MapHubs can find the above Hub.

RouteTable.Routes.MapEventProxy will inject a dynamic script with all event types declared, register this script like
```csharp
@Scripts.Render("~/eventAggregation/events")
```