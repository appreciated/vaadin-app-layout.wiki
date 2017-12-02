
### Initialization of the Menu
```
@SpringUI
@Viewport("initial-scale=1, maximum-scale=1")
@Theme("mytheme")
public class MyUI extends UI {

    @Autowired
    SpringNavigator navigator;

    @Override
    protected void init(VaadinRequest vaadinRequest) {
        setContent(AppLayoutBuilder.get(Behaviour.LEFT_RESPONSIVE_HYBRID)
                .withTitle("Appbar Demo")
                .withDesign(AppBarDesign.MATERIAL)
                .withCDI(true)
                .withAppBarIconComponent(new RoundImage(new ThemeResource("logo.png")))
                .withNavigationElementInfoProvider(new DefaultSpringNavigationElementInfoProvider())
                .add(new MenuHeader("App-Layout", "0.9.14", new ThemeResource("logo.png")), HEADER)
                .add(FirstView.class)
                .add(SecondView.class)
                .add(SubmenuBuilder.get("Submenu", VaadinIcons.FILE_TREE)
                        .add(ThirdView.class)
                        .add(SubmenuBuilder.get("SubSubMenu", VaadinIcons.FILE_TREE)
                                .add(FourthView.class)
                                .build())
                        .add(FifthView.class)
                        .build())
                .addClickable("Click Me", VaadinIcons.QUESTION, clickEvent -> {/*Click Event*/})
                .add(SixthView.class, FOOTER)
                .withNavigatorProducer(components -> {
                    navigator.init(this, components);
                    navigator.setErrorView(ErrorView.class);
                    return navigator;
                })
                .build()
        );
    }
}
```

### Default View
```
@SpringView(name = "") 
@MenuCaption("Home")
@MenuIcon(VaadinIcons.HOME)
public class FirstView extends VerticalLayout implements View {
```
