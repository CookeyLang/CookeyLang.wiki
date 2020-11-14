# CookeyLang3 Module
The CookeyLang3 module is a V2-only module for support for older programs. It does not polyfill new syntax, and only replicates some standard library functions.

# Import
```cookeylang
include("cookeylang3");
```

All examples assume you have that `include` directive.

# Methods
All methods are inside the class `std`.

## String Features
These functions allow you to get the char code at a specific index, and split up the string. With these functions and the `+` operator, you can do just about anything with a string!
```cookeylang
var myStr = "Hello, Cookey3!";

%% string, index
printLine(std.getCharCode(myStr, 0)); %% 72
%% string, index
printLine(std.getCharAt(myStr, 0)); %% H
%% string, start (inclusive), end (exclusive)
printLine(std.sliceString(myStr, 0, 5)); %% Hello
%% string
printLine(std.reverseString(myStr)); %% !3yekooC ,olleH
```

## Unknown Type
This is inspired by rust's `Some`. Code will run only if the value is defined, similar to how rust handles the `match`.
```cookeylang
var myVar = std.Unknown();
myVar.get(printLine); %% this code won't run because myVar is NaV.
myVar.set(10);
myVar.get(printLine); %% 10
```

## Vector
This library barely scratches the surface of CookeyLang3's vector, but we didn't want it to be too large.
```cookeylang
var myVector = std.Vector();

myVector.push(0, 1); %% index, value
myVector.push(1, 2);
myVector.push(2, 3);

for (var i = 0; i < myVector.length; i ++) {
  printLine(myVector.get(i));
}
```
One thing you must know about the `.push()` method is that if the value already exists, it will overwrite it:
```cookeylang
var myVector = std.Vector();

myVector.push(0, 1);
myVector.push(0, 2);

printLine(myVector.get(0)); %% 2
```