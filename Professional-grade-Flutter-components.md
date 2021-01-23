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



