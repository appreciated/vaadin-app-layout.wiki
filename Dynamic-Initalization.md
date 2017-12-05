### Dynamic Submenus 
On the first glance it might look like the AppLayout cannot be configured with dynamic content.  
In fact it is actually very easy to do so. If you don't build the menu steight away but keep the instance of the Builder instead and build right before adding it to the UI / Layout. This allows you to call the `add` method dynamically from other places.  
_Note: By the way the same can be done with the SubmenuBuilder._
```
@Override
protected void init(VaadinRequest vaadinRequest) {
    // Build this tree any way (f.e. dynamically) you want
    List<MenuItem> myDynamicSubmenu1 = Arrays.asList(
            new MenuItem("View2", View2.class, VaadinIcons.ABACUS),
            new MenuItem("View3", View3.class, VaadinIcons.ABACUS)
    );
    List<MenuItem> myDynamicSubmenu2 = Arrays.asList(
            new MenuItem("View4", View4.class, VaadinIcons.ABACUS),
            new MenuItem("View5", View5.class, VaadinIcons.ABACUS)
    );

    AppLayoutBuilder builder = AppLayoutBuilder.get(Behaviour.LEFT_RESPONSIVE_HYBRID)
            .withTitle("My Title")
            .withDesign(AppBarDesign.MATERIAL)
            .withDefaultNavigationView(MyDefaultView.class)
            .add(new MenuHeader("My Title", new ThemeResource("icon.png")));

    builder.add("View1", VaadinIcons.ABACUS, View1.class);

    SubmenuBuilder submenu1 = SubmenuBuilder.get("Submenu1", VaadinIcons.FILE_TREE);
    myDynamicSubmenu1.forEach(item -> submenu1.add(item.name, item.icon, item.viewClass));
    builder.add(submenu1.build());

    SubmenuBuilder submenu2 = SubmenuBuilder.get("Submenu2", VaadinIcons.FILE_TREE);
    myDynamicSubmenu1.forEach(item -> submenu1.add(item.name, item.icon, item.viewClass));
    builder.add(submenu2.build());

    setContent(builder.build());
}

class MenuItem {
    String name;
    Resource icon;
    Class<View> viewClass;

    MenuItem(String name, Resource icon, Class<View> viewClass) {
        this.name = name;
        this.icon = icon;
        this.viewClass = viewClass;
    }

}
```

### Translating a tree like structure into menu elements
You might have the problem that you already have a menu structure but don't know how to translate it into this menu. Here is an example how to do it:

```
@Override
protected void init(VaadinRequest vaadinRequest) {
    // Build this tree any way (f.e. dynamically) you want
    List<MenuItem> items = Arrays.asList(
            new MenuItem("View1", View1.class, VaadinIcons.ABACUS),
            new MenuItem("Submenu", VaadinIcons.FILE_TREE, Arrays.asList(
                    new MenuItem("SubmenuItem 1", View2.class, VaadinIcons.ACADEMY_CAP),
                    new MenuItem("SubmenuItem 2", View3.class, VaadinIcons.ACADEMY_CAP),
                    new MenuItem("SubmenuItem 3", View4.class, VaadinIcons.ACADEMY_CAP)
            )),
            new MenuItem("View1", View5.class, VaadinIcons.ABACUS)
    );
    AppLayoutBuilder builder = AppLayoutBuilder.get(Behaviour.LEFT_RESPONSIVE_HYBRID)
            .withTitle("My Title")
            .withDesign(AppBarDesign.MATERIAL)
            .withDefaultNavigationView(MyDefaultView.class)
            .add(new MenuHeader("My Title", new ThemeResource("icon.png")));
    items.forEach(menuItem -> {
                if (menuItem.hasSubItems()) {
                    SubmenuBuilder submenuBuilder = SubmenuBuilder.get(menuItem.name, menuItem.icon);
                    menuItem.subItems.forEach(item -> addSubMenuItem(submenuBuilder, item));
                    builder.add(submenuBuilder.build());
                } else {
                    builder.add(menuItem.name, menuItem.icon, menuItem.viewClass);
                }
            }
    );
    setContent(builder.build());
}

private void addSubMenuItem(SubmenuBuilder builder, MenuItem item) {
    if (item.hasSubItems()) { // if the item still has children -> recursion
        SubmenuBuilder submenuBuilder = SubmenuBuilder.get(item.name, item.icon);
        item.subItems.forEach(subItem -> addSubMenuItem(submenuBuilder, subItem));
        builder.add(submenuBuilder.build());
    } else {
        builder.add(item.name, item.icon, item.viewClass);
    }
}

// incomplete `Composite pattern` which is used to represent your menu element tree
class MenuItem {
    String name;
    Resource icon;
    Class<View> viewClass;

    List<MenuItem> subItems = null;

    MenuItem(String name, Resource icon, Class<View> viewClass) {
        this(name, icon, (List<MenuItem>) null);
        this.viewClass = viewClass;
    }

    MenuItem(String name, Resource icon, List<MenuItem> subItems) {
        this.name = name;
        this.icon = icon;
        this.subItems = subItems;
    }

    boolean hasSubItems() {
        return subItems != null;
    }
}
```