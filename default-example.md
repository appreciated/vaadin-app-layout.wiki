```
AppLayout layout = AppLayoutBuilder.get(Behaviour.LEFT_RESPONSIVE_OVERLAY_NO_APP_BAR)
  .withTitle("Appbar Demo")
  .withDefaultNavigationView(View1.class)
  .withDesign(AppBarDesign.DEFAULT)
  .add(new MenuHeader("App-Layout", "0.9.15", new ThemeResource("logo.png")), HEADER)
  .add("Home", VaadinIcons.HOME, holder, View1.class)
  .add("Charts", VaadinIcons.SPLINE_CHART, View2.class)
  .add(SubmenuBuilder.get("Submenu", VaadinIcons.FILE_TREE)
    .add("We are", VaadinIcons.CONNECT, View3.class)
    .add("Submenu", VaadinIcons.PLUS, View4.class)
    .add("Elements", VaadinIcons.MENU, View5.class)
    .build())
  .addClickable("Click Me", VaadinIcons.QUESTION, clickEvent -> {/*Click Event*/})
  .add("Preferences", VaadinIcons.COG, View6.class, FOOTER)
  .build();
setContent(layout);
```