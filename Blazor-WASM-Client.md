The setup for Blazor WASM is identical to [.NET desktop](https://github.com/AndersMalmgren/SignalR.EventAggregatorProxy/wiki/.NET-Client)

For the hub url you can do `.WithHubUrl($"{builder.HostEnvironment.BaseAddress}EventAggregatorProxyHub")`

Check out [this blog](https://andersmalmgren.com/2021/02/19/signalr-event-aggregation-with-blazor-wasm/) for details 

Keep in mind that Blazor WASM is a SPA solution. So if you switch view you need to unsubscribe to events since event aggregator connection is alive for the entire SPA session. It can be done like 

```csharp
public void Dispose()
{
    eventAggregator.Unsubscribe(this);
}
```

Make sure to register the model as a Scoped service otherwise dispose will not be called.