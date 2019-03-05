### Vue Client

Install using unpkg _signalr.eventaggregatorproxy.vue_ as decribed [here](https://github.com/AndersMalmgren/SignalR.EventAggregatorProxy/wiki/Client-side-listeners)

Requires the vanilla client library too, so do not forget to install it. Also do not forget to register the event proxy.

```html
<script src="/eventAggregation/events" asp-append-version="true"></script>
```

### Install plugin
Install the Vue plugin by doing 
```javascript
Vue.use(signalR);
```

### Use the plugin
The plugin can be used from any component

```javascript
new Vue({
    el: '#app',
    data: {
        events: []
    },
    created: function() {
        this.subscribe(MyApp.MyEvent, this.onEvent);        
    },
    methods: {
        onEvent: function(e) {
            this.events.push(e);
        }
    }
});
```

You can use all of the vanilla client overloads, though the context (_this_) is marshaled by Vue. This means you do not need to unsubscribe to messages even in a SPA scenario. The Vue-plugin will call unsubscribe on the **destroyed** event for you.

### Publish client side events
Just like the vanilla client you can publish events.
```javascript
this.publish(new MyClientSideEvent());
```