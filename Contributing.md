# Code Style

## Syntax:
I have a pretty weird style in my book, but I ask that all contributors follow it to have their PR merged.
<br/>Follow this syntax:

### Instance variables
Should be accessed with `this`. `this.isCool();` rather than `isCool();`

### Methods
Should always specify `private` or `public`. `public void method()` rather than `void method()`
Should never contain `_`, to follow Java syntax. `openYourEyes()` rather than `look_up_to_the_sky()` 
Should not have a space. `this.isCool(); this.getProperty("awesomeness");`

### for, while, if, and switch
Should have a space before the parenthesis. `if (bool) something();`
Should be oneliners where possible. `if (andSee()) noEscapeFromReality();` rather than `if (imJustAPoorBoy()) { iNeedNoSympathy(); }`

### Interfaces
Should not start with `I` (Not in this repo!) `UltimateLogger` rather than `IUltimateLogger`

### Tabs
Should only be a tab character, not spaces. `\t` instead of `    `

### File and Line endings
CR LF only. UTF-8.

### Variables
Should keep similar names consistent across all declarations. `method(ServerUtil util, ServerUtil util2);` `method2(ServerUtil util);`

### Floats and Doubles
Use floats where possible, only cast/convert to double as needed. (Like in the Nukkit api)

### Class Names
Should be UpperCase every word. `SweetPotato` rather than `sweetPotato`

### Variables
Should always specify `private` or `public`. `public boolean b;` rather than `boolean b;`
Should never contain `_`, to follow Java syntax. `isRealLife` rather than `or_is_it_just_fantasy`

### Public and Private
All variables should be `private`, make a getter and setter where needed.
If a method shouldn't be accessed publicly make it private.

### Abstraction
Probably not a good idea, all instantiable classes should never have abstract methods.

### Reflection
Frequently used classes should never be stored outside of methods. `method(neat) { Class c; }` rather than `private static Class c; method(neat) {}`

### switch statements
`case` statements should be tabbed:
```java
switch (int) {
    case 1: caughtInALandslide();
}
```
