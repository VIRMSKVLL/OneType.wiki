The Config is the meat and bones of what most people will be editing, as unless there's a specific feature you wish to add or a bug you want to fix you don't need to touch the main script at all.

# Overview 
#### Window_Message
Window Message contains all the properties for the main Window_Message.rb, most of everything is here.
#### Ed_Message
Ed Message is the @ed text properties, really only being effects as there isn't anything else that currently exists to configure
> The config was only separated due to complications getting the Effect method to load from the Window_Message Class

# Window Message
## - Window Positions -
`@TopY` - the Y position for `Change Text Options` top position

`@MiddleY` - the Y position for `Change Text Options` middle position

`@BottomY` - the Y position for `Change Text Options` bottom position

## - Colours -
### @colours
`@colours` is a small array of all the colours used in \c[`#`]
this has not been changed from base-game at all, however you may absolutely change it and even infinitely expand it!
## - Blip Properties -

### @blips   
`@blips` is the hash containing the ID's for all the BlipSounds and is referenced in \b[`#`].

_Example of the Hash:_
ID | Sound File 
--------- |----------
 1 | 'text' 
 2 | 'text robot'

### @Blip_Prefixes
`@Blip_Prefixes` is another hash that contains the prefixes for each sound, the only example being robots using the robot sound if a message starts with `[`

_Example of the Hash:_
Prefix | Sound File 
--------- |----------
 `[` | 'text_robot' 
 `*` | 'text_ut'  ~~this is a joke example~~

### @Blip_Faces
`@Blip_Faces` is a hash that allows you to tie a text sound to a set of _Faces_. There is no base-game example of this, however this can prove to be rather useful in a modded setting.

 _Example of the Hash:_
Facesprite Name | Sound File 
--------- |----------
 `jinx` | 'text_jinx' 
 `niko` | 'cat_1'  ~~this is another joke example~~

the Facesprite refers to the base of the filename, example being `'niko'` covers everything starting with `niko`
`niko_speak`, `niko1`, `niko_83c` all would use the `cat_1` sound.

### @Blip_Ranges
`@Blip_Ranges` is a ***required*** hash, if the blip sound played is not listed in here the game ***will*** crash.

the hash itself is quite simple and handles the pitch randomization of any given sound.

 _Example of the Hash:_
Sound File | Range 
--------- |----------
'text' | 100..100,
'text_robot' | 100..100,
'jinx' | 100..125,

## - Misc Properties -

### @MessageCursor
When `@MessageCursor` is true a █ will be added to the end of the message blinking like a terminal cursor.

> ***PLEASE NOTE THIS FEATURE IS EXPIRIMENTAL AT THE MOMENT AND HAS A LOT OF VISUAL BUGS IN ITS CURRENT STATE***

### @BlipFolder
By default `@BlipFolder` is set to `'SE'` as that's where base-game stores all it's text sounds, however this value can be changed to any folder name you want, the folders always being a subfolder of `Audio`. 

`(I personally like making a folder called TS)`

## - Text Effects -
> ***Disclaimer:*** 
 this only covers how the method itself functions and does not go over every variable and method used to create new text effects, but rather describes how the method itself works and what to note about it at face value, along with it listing the default effects the script is shipped with, these default effects may change at any point and can even be personally removed yourself in your config or modified in any way

### charAnimate
`charAnimate` is the method called when rendering effects and handles all of the animating and processing of how an effect should look.
> I shouldn't have to explain to not be startled by all the variables and code stuff at the top like the case if you're going in to modify this, so if you're startled by all of it and don't know code that well, perhaps this isn't the place for you and maybe you should have someone help you modify this section

The main Case statement for this assigns each number an animation, the defaults being

0. None/Reset
1. Shaky
2. Wavy
3. Rainbow
4. Rainbow Wavy
5. Flickering

# ED Message

> ***NOTE:*** Where it stands currently, there is not any extra config for the Ed_Message besides it's own charAnimate method that functions identical to the one already mentioned, as such nothing will be written here besides the small list of the effects it ships with `(note that you can copy over effects from the other method here just fine)`

0. None/Reset
1. Shaky
2. Glitch `(this one is a rather large effect and needs to only be called once at the start of a message, seriously, give it a try)`
3.  Wavy
4.  Rainbow Wave