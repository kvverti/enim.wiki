Entity animation files contain animation definitions. Animation files are located in the `models/entity/animations` directory with the extension `.abie`. Animations are written in a custom script. Tokens must be separated by whitespace, and files must end with a whitespace character (typically the newline). Below is an example of an animation file:
```
#created by kwerti

define node               #defines the define "node"
define base               #defines "base"
freq 8                    #all frames are 8x slower

{                         #begins a frame. Both "rotate" commands are part of the same frame.
rotate base -0 +360 -0
rotate node -0 +720 -0
}
pause 1                   #do nothing for one frame
shift base -0 +16 +16     #these two "shift" commands are separate frames
shift base -0 -16 -16

```
* **Frame Definitions:** These are `rotate` and `shift` statements enclosed in braces, representing one frame. Frames are ordered sequentially, but the order of statements within a frame does not matter. If there is only one statement, the braces are optional. Each frame may optionally contain a modifier directly before the opening brace (or before the statement in the case of omitted braces).
  * **Modifiers**
    * `over <frames>`: This modifier causes the frame to be interpolated *over* the specified number of frames. Statements are executed so that the end result as specified is finished after the specified number of frames.
    * `repeat <times>`: This causes the frame to be repeated the given number of times. Both `rotate` and `shift` statements are applied repeatedly.
  * **Statements**
    * **Removed** ~~`set <part> <x> <y> <z>`: Sets the angles of the specified part to the specified x, y, and z angles in degrees. The decimal or sign is required for all values. A value of `0.0` *will set the rotation to zero;* a special value, `-0` signifies to use the previous angle. For example, if the angles of the part `elem` are initially `(0.0, 30.0, 0.0)`, the part's angles will be `(30.0, 0.0, 0.0)` after `set elem 30.0 0.0 0.0`, but will be `(30.0, 30.0, 0.0)` after `set elem 30.0 -0 -0`. Note that the `set` command is not used in the vanilla assets and may be removed in the future.~~
    * `rotate <part> <x> <y> <z>`: Rotates the angles of the specified part by the specified degrees. The decimal or sign is required for whole values; however, it is preferred to use the sign. Either `+0` or `-0` can be used to mean "no rotation." Note that both `rotate` and `shift` commands can refer to the same part in the same frame.
    * `shift <part> <x> <y> <z>`: Translates the specified part by the specified distance in block-pixels. The part's rotation origin is kept in the same location relative to the part. Note that both `rotate` and `shift` commands can refer to the same part in the same frame.
    * `pause <frames>`: Does nothing for the specified number of frames. This statement cannot be used with modifiers or with other statements.
* **Non-Frame Statements**: These statements do not make up frames, but they provide additional data for the animation.
  * `define <part>`: Defines a part for reference from other statements. The part must be alphanumeric (optionally with underscores) and begin with a letter. `define` statements can appear anywhere in the animation file, but conventionally are listed at the beginning of the file.
  * `freq <factor>`: This is analogous to `frametime` in texture animations. The `freq` statement slows down the entire animation by the specified factor, which must be a natural number. It is an error for more than one `freq` statement to appear in the same file.
* **Comments:** Comments are completely optional and may appear anywhere within the file. Comments begin with the `#` symbol and continue until the end of the line. There are no multiline comments.