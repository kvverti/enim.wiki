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
over 7
{
shift sine 3 base -0 +8 -0   #sinusoid with amplitude 8 and period 3 per frame
shift cosine base -0 -0 -12  #sinusoid with amplitude 12
}

```
* **Frame Definitions:** These are `rotate` and `shift` statements enclosed in braces, representing one frame. Frames are ordered sequentially, but the order of statements within a frame does not matter. If there is only one statement, the braces are optional. Each frame may optionally contain a modifier directly before the opening brace (or before the statement in the case of omitted braces).
  * **Modifiers**
    * `over <frames>`: This modifier causes the frame to be interpolated *over* the specified number of frames. Statements are executed so that the end result as specified is finished after the specified number of frames.
    * `repeat <times>`: This causes the frame to be repeated the given number of times. Both `rotate` and `shift` statements are applied repeatedly.
  * **Statements:** Statements are commands which specify rotation and translation for a particular part. Each statement may specify a style; this can be one of `linear`, `sine`, or `cosine`. The default style is `linear`. As well, a statement may specify a period with a style. The period is an unsigned integer representing the period of the sinusoid (in the case of `sine` and `cosine`). The period repeats the statement the specified number of times within the frame, and is used to control the period of sinusoidal animations. The default period is `1`. Different statements within the same frame can refer to the same part provided that they act on different attributes. That is, `shift`, `rotate`, `shift sine`, `rotate cosine`, etc. can refer to the same part in the same frame.
    * `rotate [<style> [period]] <part> <x> <y> <z>`: Rotates the angles of the specified part by the specified degrees. The decimal or sign is required for whole values; however, it is preferred to use the sign. Either `+0` or `-0` can be used to mean "no rotation."
    * `shift [<style> [period]] <part> <x> <y> <z>`: Translates the specified part by the specified distance in block-pixels. The part's rotation origin is kept in the same location relative to the part.
    * `pause <frames>`: Does nothing for the specified number of frames. This statement cannot be used with modifiers or with other statements.
* **Non-Frame Statements**: These statements do not make up frames, but they provide additional data for the animation.
  * `define <part>`: Defines a part for reference from other statements. The part must be alphanumeric (optionally with underscores) and begin with a letter. `define` statements can appear anywhere in the animation file, but conventionally are listed at the beginning of the file.
  * `freq <factor>`: This is analogous to `frametime` in texture animations. The `freq` statement slows down the entire animation by the specified factor, which must be a natural number. It is an error for more than one `freq` statement to appear in the same file.
* **Comments:** Comments are completely optional and may appear anywhere within the file. Comments begin with the `#` symbol and continue until the end of the line. There are no multiline comments.