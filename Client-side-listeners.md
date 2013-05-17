As said earlier, make sure that you have registered the event proxy script

```csharp
@Scripts.Render("~/eventAggregation/events")
```

Also register the client side library
```csharp
@Scripts.Render("~/scripts/jquery.signalR.eventAggregator-{version}.js")
```

From your code register a javascript class as a listener like
```javascript
ViewModel = function() {
   signalR.EventAggregator.subscribe(MyApp.Events.TestEvent, this.onTestEvent, this, { id: 20 });
};
```

* The first argument is the event type, the event proxy registers all events with their namespaces so that they cant conflict.
* Second argument is a function that should handle the event
* Third argument is the context that you want for the function, typically _this_.
* Fourth argument is optional, its value will be sent server side and be used to constraint which events the client should receive. Note that for this to work you need to implement 
```csharp
SignalR.EventAggregatorProxy.EventAggregation.IEventConstraintHandler<MyApp.Events.TestEvent>
```