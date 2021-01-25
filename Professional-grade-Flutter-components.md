# Exploration

This is a working document for me to remind myself of the journey between my first attempt at a Flutter widget, and my road to understanding the challenges and learnings required to build the mythical _professional-grade_ widget. I believe this difference exists because I have looked at the open source code behind Flutter's own Material Design widgets. 

In fact, after developing my [initial version of a simple toggle widget](https://github.com/BlueCowGroup/thememode_selector/tree/v0.1.0), I have taken a peek at the code found in widgets like Slider, Checkbox, and Switch and I am left scratching my head. There is so much code there which I did not account for. Even the rendering of the widgets is done in an entirely different way than I did. Switch is over 1,000 lines of code while my component is less than four hundred. I wonder what use cases I don't account for or what critical functionality do I not support.

While I was developing, there were known areas I was short-cutting. I knew I shouldn't pass color parameters into my component; I should have used theming constructs. Adding new colors to the established ThemeData objects is a big topic, so I punted on that. Likewise, I am vaguely aware of the debug diagnostics method and I skirted that implementation as well. I also neglected support for semantic events, and I feel very strongly that every component I develop will have a high level of accessibility. More important however is identifying what functionality I don't know I should be supporting, and learning how I can begin to elevate my skills to the true pro level.

So, I see this as an opportunity to dissect some of the "official" packages and perform some deep dives to learn what I am missing. And this post is my means of documenting this to help myself in the future and other interested parties.

# Survey of what is missing

I have performed a line-by-line reading of several Material components that ship with Flutter, and here is the list of functionality I did not include.

* **State management** - My component manages its own toggle state internally, while the prosumer components require the user to control the state of the value of the toggle. I found this difficult to understand as a user of Flutter widgets as well. Why can't a checkbox maintain its own true/false values. So, I am interested in learning why that's a best practice followed by the standard widgets.
* **Event callbacks** - the standard components emit more events. I was concerned with emitting an `onChanged()` event, while the built-in widgets emit.
* **[Theme support](#theme_support)** - This is a known area I need to beef up. Turns out there isn't an issue passing colors into my component, but in the absence of these optional parameters, I need to consult the ThemeData information to extract the appropriate color for my purposes. This is a bit of a problem in my case which I'll discuss in more detail in the section on themes.
* **States** - Material Design and Flutter's implementation has a whole subsystem for managing theme properties and how they respond to several states (e.g. disabled, focused, hovered, selected, and others). I don't have support for any of that.
* **Keyboard/Focus** - Yup, I totally ignored support for the keyboard and indicating focus concerns for web and iPadOS platforms.
* **Semantic events** - I mentioned this earlier. I have some experience on the web with accessibility but very little on mobile and none on Flutter.
* **Null-safety** - My prior language experience didn't have support for null-safety. I think I understand it well enough to implement, but just when I think I understand it, I can get thrown. Still a bit shaky on the `late` keyword and what the exclamation is for in `widget.onChanged!(true)`. Looking forward to implementing this in my code so I can understand it better overall.
* **RenderObject** - It is very confusing for me to see these other components using a RenderObjectWidget in their implementations. I don't know if this will impact my implementation yet, but it will be interesting to learn why they just don't build out the widgets in (what I would consider being) the typical `build(BuildContext context)` manner. It seemed to work fine in my original component, but perhaps I am missing something.
* **Testing** - It goes without saying we need (close to) complete code coverage before a component can be considered ready for production

## What I got right

What I did well in my first attempt ... is not much. Other than creating a somewhat usable component, it is a hobbyist's effort. Any real enterprise using my component would run into limitations in accessibility, platform support (on the web especially), and integration into their theming mechanism. 

So the journey begins to learn more about the official and correct way to develop prosumer-grade widgets.

<a name="theme_support"></a>
# Theme Support

At the beginning of 2020, the Flutter team began rethinking the way they managed theme data throughout the system. Their initial approach was showing its limitations and the ad hoc use of color and style was getting hard to maintain and use properly. A [new approach](https://docs.google.com/document/d/1kzIOQN4QYfVsc5lMZgy_A-FWGXBAJBMySGqZqsJytcE/edit?usp=sharing) was documented and efforts began to port the existing components. I'm not sure if all of the Material components are now using this approach, however, the ones I reviewed for this document are compliant.

Based on this document, we have some new best practices

* Widgets are responsible for defining their own Theme and ThemeData classes
* These new classes are typically contained in a separate file than their components
* The Theme is an Inherited widget that allows for discoverability by the widgets who will need their settings
* The settings maintained in the ThemeData will contain the colors, sizing, and mouse cursor
* Also included in the ThemeData are debug output, hashcode/equality checks and a lerp function

Well, this is great for the standard set of widgets as these new ThemeData objects are stored alongside all of the other ThemeData objects representing each of the built-in widgets. But how does a third-party component expose its own theming support in a manner that is built into Flutter's established theming mechanism?

## How do we utilize Theme and ThemeData

Generally, developers creating an app in Flutter will use the `Theme` class which houses methods to modify most of the style attributes in the form of a `ThemeData` class. When a developer creates their `MaterialApp` instance, they will (usually) start with the light or dark version of the standard Material theme, and they will override specific properties to make global changes to a component throughout the application.

`ThemeData` is the data structure which holds the various color schemes, text styles and size properties. `Theme` is a widget which acts as a holder of `ThemeData` for all descendants in the widget tree. These descendants can query the `Theme` class using the hierarchy lookup functionality to get a particular set of `ThemeData` properties.

When using a `MaterialApp`, the developer will specify a `theme` which is an instance of `ThemeData`. They can also choose to provide a `darkTheme` representing the dark mode theme data. Behind the scenes, the `MaterialApp` will create an `AnimatedTheme` class and choose which set of theme data should be associated with the application based on the `ThemeMode` set on the application and the optional presence of a `darkTheme`.

So, getting back to the purpose of this section. If I create my own set of `ThemeData` for my new custom component, how can the developer using my component use the `Theme` to style it? Unfortunately, the Theming API doesn't allow ad hoc components to be added to it. This is a key side effect of the declarative nature of FLutter, resulting in all style attributes available for use in the `ThemeData` class only contains those widgets that are part of the standard Material widgets that ship with Flutter. There is no way for us to introduce our custom `ThemeData` into the Material `Theme` class.

Instead, we are expected to provide our own `MyTheme` widget and `MyThemeData` class, and the developer is responsible for wrapping their widget tree with our class. This also results in an unruly nesting of theme data classes for each collection of widgets, or for each individual new widget you choose. The impact on some of the built-in niceties of Flutter are even more impacted. For example, the `AnimatedTheme` class knows about all of the standard theme data objects and can trigger a transition between the beginning and ending versions of these classes. The animation between colors and sizes is why changing a theme or modifying the theme mode from light to dark looks so beautiful on Flutter. However, the animation knows nothing about our custom theming properties, and there isn't a way to tie the animations of our custom `ThemeData` into the same mechanism. 
@todo: is this true? can extensions enable our custom theme data to be lerped alongside the standard attributes, or is the animationController exposed so we can use it?

Let's begin with a simplistic widget and the custom theme class we might expose to style it.

```dart
class MyCircleTheme extends InheritedWidget {
  final MyCircleThemeData data;

  MyCircleTheme({Key key, this.data, Widget child})
      : super(key: key, child: child);

  static MyCircleThemeData of(BuildContext context) {
    MyCircleTheme myCircleTheme =
        context.dependOnInheritedWidgetOfExactType<MyCircleTheme>();
    return myCircleTheme?.data ?? MyCircleThemeData();
  }

  @override
  bool updateShouldNotify(MyCircleTheme oldWidget) {
    return data != oldWidget.data;
  }
}

class MyCircleThemeData {
  final Color foregroundColor;
  MyCircleThemeData({this.foregroundColor});
}

class MyCircle extends StatelessWidget {
  final Color foregroundColor;

  const MyCircle({Key key, this.foregroundColor}) : super(key: key);

  Color _foregroundColor(context) {
    ThemeData theme = Theme.of(context);
    final bool isDark = theme.brightness == Brightness.dark;
    // You may need the isDark property to determine values

    var myCircleThemeData = MyCircleTheme.of(context);

    return myCircleThemeData?.foregroundColor // the global theme color
        ??
        foregroundColor // the color passed in as a parameter
        ?? // default color in case none are specified
        (isDark ? Colors.green[100] : Colors.green[900]);
  }

  @override
  Widget build(BuildContext context) {
    final Color foreground = _foregroundColor(context);

    return Container(
      width: 100,
      height: 100,
      decoration: BoxDecoration(color: foreground, shape: BoxShape.circle),
    );
  }
}
```

> **NOTE**
> This is a very overly simplified example of using a theme for a single color property and it does not take component
> states into consideration. Things will get a lot more complicated before we are through with our theming. We 
> will cover component states in another section of this deep dive, but for now, let's pick apart the example.

Given this component and approach to theming, there are three ways to style the foreground color of the circle.

1. Use the color passed to the `MyCircle` instance as a constructor parameter
2. Use a color specified in the `MyCircleTheme` which can be set at any level in the widget hierarchy
3. Rely on a color setting hardcoded as the default value in the `MyCircle` widget

These are the different ways to style the component, and the order shown is the order of precedence on how the final color is chosen.

Let's take a look at how this looks in a usage example.

```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData.light().copyWith(),
      home: MyCircleTheme(
        data: MyCircleThemeData(
          foregroundColor: Colors.orange,
        ),
        child: Scaffold(
          body: Center(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                MyCircle(),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
```

This usage example shows how the `MyCircleTheme` widget is added to the widget tree and an orange color is set for the `MyCircle` widget. Overall, this is pretty straightforward, but also a bit unwieldy. You can imagine what this might look like if you are leveraging the custom components of several different widgets each with its own theming approach. That's a lot of nesting of widgets, and this is a common "problem" with Flutter's declarative approach to UX. In practice, you would probably create an app-specific theme widget where you nest all of these theme sets into a single component. 

But no matter how you choose to make the code less messy, we will have to do a lot more work to make our `ThemeData` more resilient. A ThemeData class should have the following characteristics.

1. `ThemeData` implementations are immutable by practice. This requires us to provide a method (e.g. `copyWith(…)`) that allows a developer to replace one or more of our style attributes without having to provide _all_ of the attributes
2. Our class is a `const` and we have to provide an equality check and hashcode method.
3. It is also responsible for us to implement proper Diagnostics for debug logging

> **NOTE** 
> I'm a bit surprised the default values for our custom `ThemeData` classes are not encapsulated in the `ThemeData` class itself. I suspect 
> this would be the reasonable place to put default values, however much of the time the colors we choose to be default colors for our 
> components will be based on the color scheme of the root `Theme` for the application. Getting access to this root `Theme` object is
> accomplished using the `InheritedWidget` approach which means we need a `BuildContext` to perform the lookup, and a `context` is not
> available in our custom `ThemeData` class.










