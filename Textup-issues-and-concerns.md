# Textup issues and concerns, or the road-map
Here is my publicly working through the issues of Textup, what I want in it, and what I hope to accomplish

## The basic idea
The Textup language is a basic, declarative language used for describing text onscreen in a video-game. It should be simple, easy to parse and to understand by programmers, and easy to drop in and use
# What it looks like
An example Textup file will look like this

    <canvas = 200, 200> <colordef = black> <sizedef = 20>
    Welcome to my game! Press <color=green>Start</color> to <b>start a new game</b>, and <color=blue>High Scores</color> 
    to <b> see your score!</b>. Be sure to talk about this game with your friends!
    <i> By David Studios </i>

Elements in angle brackets like `<color>` are _tags_, which can either be _definitions_ or _commands_. Here, the user defines the size of the textblock this will be rendered on, the default color of the text, and texts default color. Then, in the main body of the text, basic text outside of tags is what is used to render to the screen, and is modified via the use of tags like `<color=green>` to change the color to green or `<i>` to italicize the text.
Definitions are tags that define a property of the whole file or string; they are interpreted first.
Commands are tags that impact the text that follows it, and are hence local. These are interpreted in the order of their appearance in a Textup file.

## What should Textup do?
One of the hardest elements of designing a declarative language is over-extending it. What follows is a list of the features of Textup, with discussions of it's inclusion, usability, and difficulty of implementation

### Control basic text style, color, and size
This is a given, and the original reason for the language's formation. Textup controls and handles easily shifting the style of text so you can given a rendering function a Textup string and simply have it render the file, with features as needed. 
Verdict: Required

### Wordwrapping and optional alignment of textup
If the `canvas` definition of the Textup file is non-infinite, then any text will be wrapped around horizontally. Because this does imply a certain type of alignment, left, right and centered alignment are all options that can be added, using the `<align>`command. A necessary component of the language for any serious use.
Verdict: Required.

### Defining the size, direction, and location of the text and where it is rendered
This feature allows the user to define in the Textup file where a bit of text should be rendered on screen.For instance
`<origin = 100, 100> <anchor=center>` will draw the Text and then render it at 100 pixels to the right and down from the top of the screen, which is where the center of the rendered textbox will be placed. 
_Issues_: This one is difficult because it's easy to see how a user may want to override or ignore the nature of these definitions, for instance if you make some sort of log that posts information in the right of the scene. The plan is for the API to allow these to be overloaded, e.g. `textup.render(file, screen, origin = (0, 0), anchor = "topleft")` to override this behavior and place the top-left corner of the rendered text box on the top left corner of the screen.
Verdict: Explore how this can be implemented; likely keep

### Super and subtext
Supertext and subtext can be added, for instance to make expressions of mathematical equations like square not require weird hacks.
_Syntax_: 
_Issues_: The user may have some intuition about where super of subtext should go. Should Super text be able to be rendered above subtext, so that the user can print out Isotope symbols. If so, what about a user who wants a string of supertext to be followed by a string of subtext?
_Verdict_: Need to work on it

### Add options for text interpretation
The user can add text interpretation to the Textup file, so that at runtime it can be dynamically replace with the appropriate values (or raise an error). The possible syntax for this could be `$var` or `${var.member_access}`; for instance `You found <color=gold>${player.money} coins!</color`>

_Issues_: The issues with adding text interpolation is manifold. Should we rely on the basic string interpolation provided in the implementation's language, and just let them handle it? 
Should there be a standard format for all forms of Textup, so that if someone migrates from on implementation of Textup all files should work the same? What sort of access can the Textup library be given to the general scope of the program? And what syntax should be used for it? 
How much power should it have be, for instance, if you have some state or text you wish to access that's a dynamic function, should you just evaluate the text? For instance, `There is ${time.apocalypse - world.get_time()} days left until the end of all things!` 

_Verdict_: Not decided at this time, but I feel this could be a powerful feature and add a lot to the longevity of this library. One of the solutions for general security is to pass a map or object to the function call that would contain the values the variable could call, but that offloads complexity to the function call and could lead to some gnarly code.

### Embedding images
The user can embed an image into the text. For instance, the user may embed a simple image to reference certain game mechanics, like putting a potion image before the name of a potion, or a glyph in text to show the user what to look for. 
_Syntax_: My possible syntax for this looks like `@magic_symbol` or `@{path\to\potion:size=10, color=green}`.
The user can define a simple image via `@` and it's name, or if it includes a longer path argument or arguments for handling it's image properties, those go inside curly brackets like `@{args}`
_Issues_: There are several issues here. Once image rendering enters the picture, it requires a bunch of more arguments to make things look right for the user. Since Textup has the goal of 'just working', this opens up the option of some pretty gnarly looking code.
* If you have an image, you may want to be able to load in an arbitrary image file, which requires adding dependencies for handling multiple image formats.
* Stuff like transparency, translucency, and changing the size of the image to make it look nice - these may be nontrivial, and makes the abstraction layer leaky. What if the image loading code requires that of some more specialized code, for instance handling a console's image loading assets

* Accessing OS elements: Since in theory the image may be located in many places, it's not unreasonable for a user to intuit writing the `path\to\thing\that\I\want.png`. This involves handling OS calls, which adds another abstraction layer for the language to brush up against.

_Verdict_: Powerful feature, but too much hassle for something meant to be a drag and drop in, sadly.