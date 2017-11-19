The AppLayout is meant to be built via the `com.github.appreciated.app.layout.builder.AppLayoutBuilder` while the AppLayout itself is only meant to contain the resulting Components. 

### Basic Usage
#### Receiving a Builder
To receive a Builder you need to specify one of the [Available Behaviors](https://github.com/appreciated/vaadin-app-layout/wiki/Behaviors).
```
AppLayoutBuilder.get(Behaviour behaviour)
```

#### Choose the Design
To specify set one of the [Available Designs](https://github.com/appreciated/vaadin-app-layout/wiki/Designs).
```
AppLayoutBuilder::withDesign(AppBarDesign design)
```

### Advanced Usage
#### Receiving a Builder
Also you can pass the builder your own AppLayout implementation
```
AppLayoutBuilder.get(AppLayout appLayout)
```