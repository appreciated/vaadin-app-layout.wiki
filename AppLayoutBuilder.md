The AppLayout is meant to be built via the `com.github.appreciated.app.layout.builder.AppLayoutBuilder` while the AppLayout itself is only meant to contain the resulting Components. 

### Basic Usage
#### Receiving a Builder
To recieve a Builder you need to specify a Behaviour [Available Behaviours](https://github.com/appreciated/vaadin-app-layout/wiki/Behaviors).
```
AppLayoutBuilder.get(Behaviour behaviour)
```
##### Advanced
Also you can pass your own AppLayout implementation
```
AppLayoutBuilder.get(AppLayout appLayout)
```