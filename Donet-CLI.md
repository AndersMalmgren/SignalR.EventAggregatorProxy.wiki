### Dot net CLI generation of events 

The standard way of injecting your events to your javascripts is to use the eventproxy by configuring it from your _Startup.cs_ and then include it on your page. The downside of this is that its runtime only. So you will not benefit from code completion etc. We have created a Dot net core CLI project you can use.

It requires you to point out the project that holds the _IEventTypeFinder_, if you have this located inside your MVC Core project its good to move it out to a separate project. If it remains inside the MVC Core project it will cripple your build times because we will need to reference all dependencies and build your mvc project again to generate the output.

### Edit csproj

Edit your csproj file. You need to add the cli tool. This is done by adding it as a dependency 

```xml
<DotNetCliToolReference Include="SignalR.EventAggregatorProxy.AspNetCore.DotnetCli" Version="2.0.211" />
```

Make sure it points to the latest version, at the time of writing 2.0.211

### Invoke the tool
You also need to add a target that generates the output

```xml
  <Target Name="BuildContracts" AfterTargets="Build">
    <Exec Command="dotnet signalreventproxy $(OutputPath)SignalR.EventAggregatorProxy.Demo.AspNetCore.EventFinder.dll $(MSBuildProjectDirectory)\wwwroot\js\events.js" />
  </Target>
```

First argument points out the _dll_ that holds the _IEventTypeFinder_ second argument points to were you want the output to be generated. There is a third optional argument that points out the type name of the _IEventTypeFinder_, if you have several.

Dont forget to include the output script

```html
<script src="/js/events.js" asp-append-version="true"></script>
```

