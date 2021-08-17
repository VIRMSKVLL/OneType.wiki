This section in the Wiki will go over a few methods used in the base effects, and the variables and such at your disposal.

Quick note that this might be lengthy as it lists out all the default variables for sprites and bitmaps, along side their extra ModShot functions, if you are already familiar with these just read the [Message System Variables](https://github.com/CryroFox/OneType/wiki/Creating-Effects/#message-system-variables) and the [Methods/Tricks](https://github.com/CryroFox/OneType/wiki/Creating-Effects/#Methods/Tricks) section  

# Overview
At the top of the charAnimate sits a bunch of quick-call variables that may or may not be useful
> **NOTE:** None of these are meant to be used as actual varaibles to modify as they are a constant that quickly references the actual values you would actually change and are better used for conditional statements

### spr
`spr` is the sprite object of the currently passed character (being `@letters[i][:Char]`)
### effect
`effect` is the current effect ID which is used in the case statement to tell which effect should be applied
### initX and initY
`initX` initX is the initial X position of the letter from when it was FIRST drawn, which can be applied well for effects with motion

`initY` is the same as `initX` except for the fact that it's the initial Y position rather than the X
### color
`color` (stupidly written as the american spelling) is the colour in which the current character is rendering as, by default this should be `Color.new(255,255,255,255)`
### c
`c` is just the character to be drawn, aka the letter, the whatever it is. `A B C D E F G ! @ # $ % ^`
that's all this is

# Variables
## Message System Variables
### @characters
`@characters` is an array with every sprite being rendered in the message, these sprites being all the letters/other symbols 
### @letters
`@letters` is a hash with the keys being the number corrisponding to each index of `@characters` and the value being another nested hash of attributes for that index of `@characters`. 

This Hash contains the following Values:
* Char: `(string object containing the Letter/Symbol being rendered)`
* InitX: `(Int contianing the initial X position of the letter when it was first drawn)`
* InitY: `(Int contianing the initial Y position of the letter when it was first drawn)`
* InitOpacity: `(Int contianing the initial opacity of the letter when it was first drawn)`
* Color: `(The Colour that the letter was assigned by \c[#])`
* Effect: `(The ID of the Effect to render)`
* Extra: `(Empty hash that can be used to store extra information on the current Letter for advanced effects, read more in Methods/Tricks)`

## Sprite Variables
> **NOTE:** this is just pulled from the built in RMXP manual and is meant to apply to the object `spr` (check the RGSS manual online or in RMXP with f1 for extra details on this segment)

### bitmap 
Refers to the bitmap (Bitmap) used for the sprite's starting point.

### src_rect 
The box (Rect) taken from a bitmap.

### visible 
The sprite's visibility. If TRUE, the sprite is visible.

### x 
The sprite's X-coordinate.

### y 
The sprite's Y-coordinate.

### z 
The viewport's Z-coordinate. The larger this value, the closer to the player the viewport will be displayed. If multiple objects share the same Z-coordinate, the more recently created object will be displayed closest to the player.

### ox 
The X-coordinate of the sprite's starting point.

### oy 
The Y-coordinate of the sprite's starting point.

### zoom_x 
The sprite's X-axis zoom level. 1.0 denotes actual pixel size.

### zoom_y 
The sprite's Y-axis zoom level. 1.0 denotes actual pixel size.

### angle 
The sprite's angle of rotation. Specifies up to 360 degrees of counterclockwise rotation. However, drawing a rotated sprite is time-consuming, so avoid overuse.

### mirror 
Flag denoting the sprite has been flipped horizontally. If TRUE, the sprite will be drawn flipped.

### vmirror 
> **NOTE:** VMIRROR IS MODSHOT EXCLUSIVE

Flag denoting the sprite has been flipped vertically. If TRUE, the sprite will be drawn flipped.
### bush_depth 
The Bush depth for that sprite. This is a pixel value denoting how much of the sprite's lower portion will be displayed as semitransparent. A simple way to convey a sense of a character's feet being obscured by foliage and the like.

### opacity 
The sprite's opacity (0-255). Values out of range are automatically corrected.

### blend_type 
The sprite's blending mode (0: normal, 1: addition, 2: subtraction).

### color 
The color (Color) to be blended with the sprite. Alpha values are used in the blending ratio.

Handled separately from the color blended into a flash effect. However, the color with the higher alpha value when displayed will have the higher priority when blended.

### tone 
The sprite's color tone.

### wave_amp
> **NOTE:** WAVE_AMP IS MODSHOT EXCLUSIVE

The amplitude of the wave effect on a sprite
### wave_length
> **NOTE:** WAVE_LENGTH IS MODSHOT EXCLUSIVE

How long each segment is vertically
### wave_speed
> **NOTE:** WAVE_SPEED IS MODSHOT EXCLUSIVE

How fast/intense the movement is between each phase
### wave_phase
> **NOTE:** WAVE_PHASE IS MODSHOT EXCLUSIVE

The Phase of the Wave `(add 1 to this every frame to animate the wave effect)`

## Bitmap Variables
> **NOTE:** this is just pulled from the built in RMXP manual and is meant to apply to the object `spr.bitmap` (check the RGSS manual online or in RMXP with f1 for extra details on this segment)

### width 
Gets the bitmap width.

### height 
Gets the bitmap height.

### rect 
Gets the bitmap rectangle (Rect).

### blt(x, y, src_bitmap, src_rect[, opacity]) 
Performs a block transfer from the src_bitmap box src_rect (Rect) to the specified bitmap coordinates (x, y).

opacity can be set from 0 to 255.

### stretch_blt(dest_rect, src_bitmap, src_rect[, opacity]) 
Performs a block transfer from the src_bitmap box src_rect (Rect) to the specified bitmap box dest_rect (Rect).

opacity can be set from 0 to 255.

### fill_rect(x, y, width, height, color)  `or`  fill_rect(rect, color) 
Fills the bitmap box (x, y, width, height) or rect (Rect) with color (Color).

### clear 
Clears the entire bitmap.

### get_pixel(x, y) 
Gets the color (Color) at the specified pixel (x, y).

### set_pixel(x, y, color) 
Sets the specified pixel (x, y) to color (Color).

### hue_change(hue) 
Changes the bitmap's hue within 360 degrees of displacement.

This process is time-consuming. Furthermore, due to conversion errors, repeated hue changes may result in color loss.

### draw_text(x, y, width, height, str[, align]) 
draw_text(rect, str[, align]) 
Draws a string str in the bitmap box (x, y, width, height) or rect (Rect).

If the text length exceeds the box's width, the text width will automatically be reduced by up to 60 percent.

Horizontal text is left-aligned by default; set align to 1 to center the text and to 2 to right-align it. Vertical text is always centered.

As this process is time-consuming, redrawing the text with every frame is not recommended.

### text_size(str) 
Gets the box (Rect) used when drawing a string str with the draw_text method. Does not include the angled portions of italicized text.

# Methods/Tricks

### When creating extra variables to be stored for a character in an effect what I typically do is this line at the top of the effect

    @letters[i][:Extra] = {`whatever the fuck youre storing in this hash`} if @letters[i][:Extra] == {}
### When you need to force the text to be redrawn for an effect (colour changing redraws it automatically) you can paste this snippet
    spr.bitmap.draw_text(0, 0, spr.bitmap.width, spr.bitmap.height, c)

### In the Glitch effect, I store little sub-effects for that effect and only dispatch it to random characters in that message with the following little snippets
`@temp` and `@temp_remem` is reset back to nil if `@temp_remem` is not the same as characters, which works effectively well when `@characters` is full of objects which of course would be given random internal ids 

    @temp = @temp_remem = nil if @temp_remem != @characters
    @temp_remem = @characters

`@temp` is set to true when the last character is iterated over as to not give every single character a sub-effect over time, we only need to give a small batch an effect ONCE

Effects are applied to random characters based off of a random number draw that check if it matches the current character's index or is close to it with a margin of 2
> ***NOTE:*** I do not remember what the fuck YE is for lmfao

    @temp = true if @characters[i] == @characters.last
        unless @temp == true
        r = rand(1..@characters.length)
        if r.between?(@characters.length / 2,@characters.length) || @letters[i][:Extra][:Ye] == true
            @letters[i][:Extra] = {Var: rand(0..5), Ye: true} if @letters[i][:Extra] == {} || @temp == false
            end
        end

Then Create a case Statement with the sub-effects 
    
    case @letters[i][:Extra][:Var]
    # All your sub effects here :P
    end
In the end we learn this glitch effect is hacky as FUCK

# Final notes

 * Changing colours for every character will redraw all of them and can cause lag on long lengths of message with colour changing effects
 * Don't be afraid to get hacky I suppose????
 * All of Bitmap and Sprite methods apply to a given character meaning there's a lot of room for possiblity 