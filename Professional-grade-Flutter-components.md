# Exploration

This is a working document for me to remind myself of the journey between my first attempt at a Flutter widget, and my road to understanding the challenges and learnings required to build the mythical _professional-grade_ widget. I believe this difference exists because I have looked at the open source code behind Flutter's own Material Design widgets. 

In fact, after developing my [initial version of a simple toggle widget](https://github.com/BlueCowGroup/thememode_selector/tree/v0.1.0), I have taken a peek at the code found in widgets like Slider, Checkbox, and Switch and I am left scratching my head. There is so much code there which I did not account for. Even the rendering of the widgets is done in an entirely different way than I did. Switch is over 1,000 lines of code while my component is less than four hundred. I wonder what use cases I don't account for or what critical functionality do I not support.

While I was developing, there were known areas I was short-cutting. I knew I shouldn't pass color parameters into my component; I should have used theming constructs. Adding new colors to the established ThemeData objects is a big topic, so I punted on that. Likewise, I am vaguely aware of the debug diagnostics method and I skirted that implementation as well. I also neglected support for semantic events, and I feel very strongly that every component I develop will have a high level of accessibility. More important however is identifying what functionality I don't know I should be supporting, and learning how I can begin to elevate my skills to the true pro level.

So, I see this as an opportunity to dissect some of the "official" packages and perform some deep dives to learn what I am missing. And this post is my means of documenting this to help myself in the future and other interested parties.

# Survey of what is missing

I have performed a line-by-line reading of several Material components that ship with Flutter, and here is the list of functionality I did not include.

* **State management** - My component manages its own toggle state internally, while the prosumer components require the user to control the state of the value of the toggle. I found this difficult to understand as a user of Flutter widgets as well. Why can't a checkbox maintain its own true/false values. So, I am interested in learning why that's a best practice followed by the standard widgets.
* **Event callbacks** - the standard components emit more events. I was concerned with emitting an `onChanged()` event, while the built-in widgets emit.
* **Theme support** - This is a known area I need to beef up. Turns out there isn't an issue passing colors into my component, but in the absence of these optional parameters, I need to consult the ThemeData information to extract the appropriate color for my purposes. This is a bit of a problem in my case which I'll discuss in more detail in the section on theming.
* **States** - I didn't have any support for enabled/disabled or hovered state.
* **Keyboard/Focus** - Yup, I totally ignored support for the keyboard and indicating focus concerns for web and iPadOS platforms.
* **Semantic events** - I mentioned this earlier. I have some experience on the web with accessibility but very little on mobile and none on Flutter.
* **Null-safety** - My prior language experience didn't have support for null-safety. I think I understand it well enough to implement, but just when I think I understand it, I can get thrown. Still a bit shaky on the `late` keyword and what the exclamation is for in `widget.onChanged!(true)`. Looking forward to implementing this in my code so I can understand it better overall.
* **RenderObject** - It is very confusing for me to see these other components using a RenderObjectWidget in their implementations. I don't know if this will impact my implementation yet, but it will be interesting to learn why they just don't build out the widgets in (what I would consider being) the typical `build(BuildContext context)` manner. It seemed to work fine in my original component, but perhaps I am missing something.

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

Instead, we are expected to provide our own `MyTheme` widget and `MyThemeData` class, and the developer is responsible for wrapping their widget tree with our class. This also results in an unruly nesting of theme data classes for each collection of widgets, or for each indivudal new widget you choose. The impact on some of the builtin niceties of Flutter are even more impacted. For example, the `AnimatedTheme` class knows about all of the standard theme data objects and can trigger a transition between the beginning and ending versions of these classes. The animation between colors and sizes is why changing a theme or modifying the theme mode from light to dark looks so beautiful on Flutter. However, the animation knows nothing about our custom theming properties, and there isn't a way to tie the animations of our custom `ThemeData` into the same mechanism. @todo: is this true? can extensions enable our custom theme data to be lerped alongside the standard attributes, or is the animationController exposed so we can use it?


```dart


```

As it turns out, even the most simplistic support for `ThemeData`, there is a ton of complexity introduced in our code. Most of this is due to the permutations between several component states and the dozen or more styles that may be impacted by these state changes. We can also see that each of our `ThemeData` properties are lerped (animated) when any of these component states are triggered. We will cover component states in another section of this deep dive, but for now, let's pick apart some of the example.







