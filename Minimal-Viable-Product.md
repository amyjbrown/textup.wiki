# Minimal Viable Product
This page describes the minimal viable product for Textup's first alpha release. 

## Overview
The Minimal Viable Product (MVP) should contain several necessary elements for quick textbox rendering, and for that reason will ignore most of the declaration tags I mentioned in other documents like "Concerns" (currently an earlier vision of the product but not necessarily outdated).

This means that the command tags of `<color>, <i>, <b>, <size>` and their pop-tags will all that will be included in this earliest take on the project. I will lay over the way properties work, the tags in general, and a MVP standard grammar using ABNF.

_Note that Textup Is Not XML! Closing tags are not necessary, and this should be stated early on to understand The nature of the grammar._

## Files
A Textup file is any String-type construction -- in terms of the API, it can either be a string literal, constructed at runtime, or loaded from another file. 

## Properties
While rendering a Textup file, the rendering state has several different _properties_ that describe either the rendering of the text, or the overall construction of the textbox. These can either be Boolean values (in the case of `<b>, `<i>`) or more complex properties that have a _stack_.

### Fallback properties.
If no property is set in the file, how should the text be rendered? 
Should no property be set, then a _Fallback_ Property is set for each property. For most booleans, this should simply be off. For most complex properties, this will either be set by the developer using some sort of fallback property object, or it will use a set of bare-bones pre-defined fallbacks provided by the Textup library. 

If a property stack is cleared and it encounters a pop-tag, it should raise a warning or error to the user, but in terms of rendering it should continue using the defined fallbacks.

The library-provided fallbacks should be as follows
* Color: Black
* Size: 12
* Bold: Off
* Italics: Off


These will not be user settable properties in the MVP, but I will mention them here for future reference:
* Background Color: White
* Font: System Font or PyGame Font
* Background-Border: None
* Background-Image: None
* Background-Transparency: 256 (Full)

### Boolean Properties
A Boolean property is one that only hast wo possible states - one or off. In the MVP, these will be `<b>` and `<i>.

When these are encountered, then the appropriate state flag is set, and the rest of the text rendered will be done using this property. 
If a pop-tag is encountered, it sets to be off, even if there wasn't an initial tag to set it on. 
Likewise, any opening tag that doesn't encounter it's pop-tag will simply have this property set for the entire duration of the render.

_example_
The following file should be rendered as 
```text
Hello!
<i> I'm from the <b>Old Place! </i> And I'd love to learn about you!
```
> Hello!
> _I'm from the **Old Place**_ **And I've love to learn about you!**
### Stack Properties/Complex Properties
Properties that aren't 1 bit of state (like color rendering) instead keep an internal _stack_ of properties. Any pop-tag will pop the property off the appropriate stack. 
In the MVP, the only stack properties are going to be `<color>`, which sets the font color, and `<size>` which sets the font size.

It's not actually easy to render color in Github Markdown, so for an example I will have to describe the state of the renderer.
```text
<color=red><size=16>
<color=blue>
Hello World!
</color>
<color=gold> <color=purple>
</color>
<size=12>
```
Here, "Hello World!" will be rendered in size-16 font and with blue text. 
`<color=gold><color=purple>` push two colors onto the color-property stack, and then the following `</color>` will pop one off. 

Just before the file ends up rendering, the stack will look like this:
```text
Color:
  [{Fallback: Color('black')}, Color('red'), Color('Gold')] <-stacktop
Size:
  [{Fallback: Size(12)}, Size(16), Size(12)] <- stacktop
```

## Grammar
What follows is the syntactic and reference grammar for Textup, using EBNF.
### Syntactic Grammar
```enbf
File = {Element};
Element = Literal | Tag;
Literal = WORD | '\<' | '\>' | LINEBREAK;

Tag = '<', Tag-Content, '>';
Tag-Content = 
		  Bold-Tag
		| Italics-Tag
		| Color-Tag	
		| Size-Tag;

Bold-Tag = "b" | "\b";
Italics-Tag = "i" | "\i";

Color-Tag = "color", '=', (Color-Name | RGB-Tuple) | "\color";
Color-Name = WORD;
RGB-Tuple = NUMBER, ',', NUMBER, ',', NUMBER;

Size-Tag = "size", '=', NUMBER | "\size";
```
### Lexical Grammar
The following uses ABNF, because of some predefined rules. 
```abnf
WORD = *VHCAR
NUMBER = *DIGIT ['.' *DIGIT]
LINEBREAK = [CR] LF
```

## Tags
Following is a reference of Tags to be included in the MVP.

Every complex/stack-property will have a following (Complex) in the title, every Boolean will have (Bool)

#### Pop-Tags
Pop-tags have the form `</property>`, with no other parameters. I list them all below for convenience.


### Color (Complex)
* `<color=color-name>` where `color-name` is a string
* `<color=red,green, blue>` where `red, green, blue` are all integers in the range [0,255]
* `</color>`

This tag will set the font color to be rendered next.

The color names used for `color-name`are To Be Determined, I may use a subset of the HTML builtin-colors.

_Default Fallback_: Black.

### Size (Complex)
* `<size=number>` where `number` is a positive integer
* </size>`

Sets the size of the font to be rendered.

_Default Fallback_: Black.

### Bold (Bool)
* `<b>`
* `</b>`

Sets the boldness of the font.

How this interacts with Italics depends on the font being used.

_Default Fallback_: Off.

### Italics (Bool)
* `<i>`
* `</i>`

How this interacts with Bold depends on the font in question.

_Default Fallback_: Off.

