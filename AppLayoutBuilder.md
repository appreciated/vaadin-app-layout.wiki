The AppLayout is meant to be built via the `com.github.appreciated.app.layout.builder.AppLayoutBuilder` while the AppLayout itself is only meant to contain the resulting Components. 

### Basic Usage
#### Receiving a Builder
To recieve a Builder you need to pass the get method a specific Behaviour [Available Behaviours](https://github.com/appreciated/vaadin-app-layout/wiki/Behaviors).

```
AppLayoutBuilder.get(Behaviour behaviour)
```