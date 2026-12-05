# Scrub
Scrub is an animation data editor which allows you to make and preview `.anm` files. It is designed to let you **position sprites**, adjust the **timing** between frames, fire off **events** on specific frames, and have **arbitrary data** that can change on each frame.

## Usage
### Viewport
The viewport previews the current animation by showing the sprite, the pivot point, and any additional vectors in the animation. You can move the view by holding right click on the viewport, and dragging the mouse. If the `pivot` property is present on the currently selected animation, you can move the sprite relative to the pivot point by holding left click on the viewport, and dragging the mouse. This will update the `pivot` property accordingly.

Just below the viewport to the right of the logo is a button to toggle whether vectors preview always, only when animation is paused, or not at all.

### Animation list
To the right of the viewport is the animation list. It contains each animation in the file. Click on an animation to select it for editing and previewing. Double click an animation to rename it.

Press the + button in the bottom right to add a new animation. Press the x button on the right of an animation to delete it.

### Timeline
The timeline on the bottom of the screen is a collection of all frames in the currently selected animation, going left to right in time. Each frame is displayed as a hollow circle. You can select a frame by pressing left click on it. If the animation is not currently playing, selecting a frame will also cause that frame to become the active one, highlighted by a filled in circle.

Holding left click and moving the mouse between frames will allow you to scrub through the animation quickly. After selecting one frame, you can hold shift and click on another frame to select each of the frames from the first to the last.

Above the selected frame are an x and a + button. Pressing the x button or the [delete] key will delete all selected frames. Pressing the + button or the [insert] key will add an additional frame after the current selected frame.

### Transport
The transport, which sits just above the timeline on the left, controls the active frame in the timeline.

The **playback button** in the center controls whether the animation should play. When on, the active frame will advance through the frames one by one, according to the durations specified in each frame, and the active frame no longer snaps to the selection. You can also use the [space] key to toggle playback.

The buttons on either side of the play button go to the **previous and next frames**. The [left] and [right] keys work for this as well.

On the far left and right are the **first and last frame** buttons which will bring you to those respective frames.

To the right of the transport is the **time delta**, which controls playback speed. Every frame, time will advance by the number in the time delta. By default this is set to 1, meaning time advances by 1 unit every frame. If you set it to 0.0166667 (1/60), time will advance at 1 unit per *second,* since it takes 60 frames for a full unit of time to elapse.

The `duration` property for each frame of the animation accepts any unit of time you wish to use, and the time delta can be used to compensate for the difference between how quickly Picotron's framerate runs and how quickly a unit of time is supposed to elapse. You can also use it to make the animation preview run faster or slower than intended by increasing or decreasing it respectively.

### Properties and events
Between the viewport and timeline are panels for editing properties and events. Each property is shared across all frames in an animation, with independent values for each frame. The `duration` property is the only one which is required, but properties labeled `sprite` and `pivot` will control a sprite in the viewport and its placement, respectively. `sprite` expects a sprite index, while `pivot` expects a two-entry userdata vector.

Each frame can have its own set of events. These events are fired in the API during the transition from the previous frame to that frame. These can be used for sound effects or interaction timing, among other things.

In both panels, you can add a new property/event by clicking on the + button in the bottom right of the panel. You can remove a property/event by clicking on the x button on its right.

You can swap the menu position of two adjacent properties by clicking the cycling arrows to the left of a pair of properties. This is purely aesthetic.

The left text field of each property/event is the key, and the right text field is the value. Values can be set to any of the following:
- numbers, such as `3.5`
- userdata vectors, such as `(3.5,8)`
- strings, such as `"foo"`
- booleans, written as `true` or `false`
- nil, written as `nil` (properties only)

## File format
The `.anm` file format consists of a table with string keys and values containing animations. Each animation contains string keys with arrays of data, each the same length. The only required key in an animation is `duration`, which is a series of numbers indicating the amount of time it takes for each frame to elapse. There is an optional `events` key, where the value is a dictionary of strings keys and arbitrary values, representing each event that occurs at the start of its respective frame.

Within the Scrub cart, the script src/animation.lua contains everything you need to play the animations in the `.anm` files in your own projects.
You can download it to your desktop directly with the following command: `cp bbs://scrub.p64/src/animation.lua /desktop/animation.lua`

## Hotkeys
- `Space` - Play
- `Left` - Select last frame
- `Right` - Select next frame
- `Insert` - Insert a new frame
- `Delete` - Delete selected frames
- `Shift+Click` - Frame multi-select

## Planned features
- Automatic sprite sequences
- Show multiple sprites on the same frame
- Specify which properties are the sprite/pivot
- Allow editing 2D vectors from the viewport

## Known bugs
None at the moment.

## Changelog
### v5
- Added a field for previewing certain delta time values per frame. This doubles as playback speed.
- Made panning a right mouse button only feature.
- Added clicking and dragging the sprite around the pivot with the left mouse button.
- Added demo animations for the BBS.
- Fixed `nil` values in properties showing up as `[nil]`.

### v4.2
- Fixed the graphics cache not being cleared on window focus.

### v4.1
- Fixed crash caused by renaming animations.

### v4.0
- Animation and property order are now consistent between launches.
- Properties can be reordered.
- Added an undo stack.
- Reticles now have an outline.
- The viewport is now constrained to the edge of the sprite instead of the pivot.
- Zooming centers on the mouse.
- Strings are now written with quotation marks to avoid conflicts with other value types.

### v3.0
- Major refactor of the cart structure.
- Added first frame, previous frame, next frame, and last frame buttons to the transport.
- Added previewing of vectors in the viewport.
- gfx files greater than 0 are now usable.
- Fixed a bug where adding a frame to end of the animation with a null property crashes the editor.

### v2.0
- Added frame events

### v1.1
- Fixed spaces being added when you click on properties
- Fixed program crashing when it can't find `ram/cart/gfx/gfx.0` (probably)
- Fixed left/right hotkeys causing the properties window to lag behind the selection
- Added support for boolean properties
- Added whitespace tolerance for all non-string property values
