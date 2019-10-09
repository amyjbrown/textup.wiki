# What is Textup
Textup is a domain specific language for describing and rendering text in videogames or other mutlimedia application. Textup was dreamed up because of frustration with how libraries for handling on-screen text are either very bare bones and close to the metal, or deep and complex and tied up with a UI system. Textup is a middle ground - powerful and quick enough for the applications where making minimal calls are frustrating and difficult, but where implementing or utilizing a fully in depth UI system is a spurious use of resources

## What are Textups goals?
* Textup is simple - parsing the language shouldn't be very difficult
* Textup is human readable - the specification should take maybe an afternoon or two to grasp, and any textup file can be read easily
* Textup libraries are modular - using textup won't require the central logic to live in some textup object or file; simply import and make the appropriate function calls in your currently existing application