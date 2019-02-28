### Dot Net Core
As said earlier, make sure that you have registered the event proxy script

```csharp
app.UseEventProxy()
```

Also include it client side
```html
<script src="/eventAggregation/events" asp-append-version="true"></script>
```

The client side library is installed using nupgk, right click web project and select _Add client side library_. Select nupkg from the dropdown and in the searchbox write signalr.eventaggregatorproxy@2 and you should see all versions. Select the latest one. Chose files and choose the client libraries files. Select location and press install

![unpkg](https://i.imgur.com/IrZko09.png)

Do not  forget to install SignalR nupkg packages and include both on the page.



### Subscribe
From your code register a javascript class as a listener like
```javascript
ViewModel = function() {
   signalR.eventAggregator.subscribe(MyApp.Events.TestEvent, this.onTestEvent, this, { id: 20 });
};
```

* The first argument is the event type, the event proxy registers all events with their namespaces so that they cant conflict.
* Second argument is a function that should handle the event
* Third argument is the context that you want for the function, typically _this_.
* Fourth argument is optional, its value will be sent server side and be used to constraint which events the client should receive. Note that for this to work you need to implement 
```csharp
SignalR.EventAggregatorProxy.EventAggregation.IEventConstraintHandler<MyApp.Events.TestEvent>
```

### Unsubscribe
When a SignalR connection dies all subscriptions for that listener will be terminated, but if your app is a SPA (Single Page Application) then you need to unsubscribe to messages when changing ViewModel. 
```javascript
signalR.eventAggregator.unsubscribe(this);
```
The reference sent into _unsubscribe_ must be the same as the context sent into _subscribe_.

### Publish client side events
You can also use the client side event aggregator to publish and subscribe to local client side events. This is a powerful and decoupled way of communicating between models and services.

* First declare a event
```javascript
MyApp.ClientEvent = function(data) {
   this.data = data;
};
```
* Subscribe to it
```javascript
signalR.eventAggregator.subscribe(MyApp.ClientEvent, this.onClientEvent, this);
```
* Publish
```javascript
signalR.eventAggregator.publish(new MyApp.ClientEvent("data"));
```

### SignalR 2.x (Deprecated)

As said earlier, make sure that you have registered the event proxy script

```csharp
@Scripts.Render("~/eventAggregation/events")
```

Also register the client side library
```csharp
@Scripts.Render("~/scripts/jquery.signalR.eventAggregator-{version}.js")
```

**IMPORTANT** _/signalr/hubs_ needs to be included before the client side library


### Subscribe
From your code register a javascript class as a listener like
```javascript
ViewModel = function() {
   signalR.eventAggregator.subscribe(MyApp.Events.TestEvent, this.onTestEvent, this, { id: 20 });
};
```

* The first argument is the event type, the event proxy registers all events with their namespaces so that they cant conflict.
* Second argument is a function that should handle the event
* Third argument is the context that you want for the function, typically _this_.
* Fourth argument is optional, its value will be sent server side and be used to constraint which events the client should receive. Note that for this to work you need to implement 
```csharp
SignalR.EventAggregatorProxy.EventAggregation.IEventConstraintHandler<MyApp.Events.TestEvent>
```

### Unsubscribe
When a SignalR connection dies all subscriptions for that listener will be terminated, but if your app is a SPA (Single Page Application) then you need to unsubscribe to messages when changing ViewModel. 
```javascript
signalR.eventAggregator.unsubscribe(this);
```
The reference sent into _unsubscribe_ must be the same as the context sent into _subscribe_.

### Publish client side events
You can also use the client side event aggregator to publish and subscribe to local client side events. This is a powerful and decoupled way of communicating between models and services.

* First declare a event
```javascript
MyApp.ClientEvent = function(data) {
   this.data = data;
};
```
* Subscribe to it
```javascript
signalR.eventAggregator.subscribe(MyApp.ClientEvent, this.onClientEvent, this);
```
* Publish
```javascript
signalR.eventAggregator.publish(new MyApp.ClientEvent("data"));
```