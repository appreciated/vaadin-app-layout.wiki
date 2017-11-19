The AppLayout is meant to be built via the `com.github.appreciated.app.layout.builder.AppLayoutBuilder` while the AppLayout itself is only meant to contain the resulting Components. 

### Basic Usage
#### Receiving a Builder
[Behaviors define how you want the Menu to behave](https://github.com/appreciated/vaadin-app-layout/wiki/Behaviors).

```
AppLayoutBuilder.get(Behaviour behaviour)
```