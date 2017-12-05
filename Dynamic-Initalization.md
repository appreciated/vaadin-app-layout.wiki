#### When already having a tree like structure for the menu but you don't know how to translate it into the menu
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