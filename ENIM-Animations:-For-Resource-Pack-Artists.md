# Note: this page, like ENIM itself, is a work in progress and may be updated some time after feature are added to ENIM.
Entity animation files, known as AbieScript files, contain animation definitions. AbieScript files are located in the `models/entity/animations/` directory with the extension `.abie`. Animations are written in a custom script. Tokens must be separated by whitespace, and files must end with a whitespace character (typically the newline). Below is the AbieScript file for the quadruped walking animation:
```
define front_left
define front_right
define rear_left
define rear_right

over 20
{
rotate sine front_left  +30 -0 -0
rotate sine rear_left   -30 -0 -0
rotate sine front_right -30 -0 -0
rotate sine rear_right  +30 -0 -0
}

```
### Why AbieScript?
Customizable animations are essential to ENIM and they must work with arbitrary model parts. To this end, an animation format must be easy to write and understand as well as be flexible. The JSON model format is simply too verbose toward this end. AbieScript is a command-based language that specifies a sequence of transformations (rotations and translations) of symbolic model elements called [defines](#defines). When resources are reloaded, these scripts are translated into the animations for a model.

### Defines
Defines are declared with the keyword `define`. A define name must be unique within the animation and must be a valid identifier. Valid identifiers are made up of only letters, numbers, and underscores, and start with a letter. AbieScript identifiers are case-sensitive. This means that `element`, `ELEMENT`, and `Element` are all different. Define declarations may be located anywhere within the file, but they typically appear at the top, before the frame definitions. Defines are used as aliases for model elements and are matched with model elements in model files.

### Frames
Frames compose the main body of an AbieScript file. They contain commands called [anemes](#anemes), which specify transformations on the defines. Frames and anemes are listed in time order. Below are some examples of frames:
```
rotate element -0 -0 -0

shift sine element -0 -4 -0

over 12
rotate cosine element -0 +12 -0

over 6
{
shift element -0 +6 +2
rotate element +30 -0 -0
}

{
rotate element -0 +20 -0
rotate sine element +30 -0 -0
}
```
A frame is composed of at least one aneme. If there are multiple anemes in a frame, there are enclosed in braces. Multiple anemes not enclosed in braces are considered separate frames. A frame may optionally be preceded by a modifier, which changes the behavior of the whole frames.

### Commands
This is the complete list of commands in AbieScript. They are divided into three sections:
* [Anemes](#anemes): Define transformations for defines.
* [Modifiers](#modifiers): Control the behavior of frames.
* [Non-Frame](#non-frame): Commands not related to frames.

#### Anemes
```
rotate|shift <define> <x> <y> <z>
rotate|shift <style> <define> <x> <y> <z>
rotate|shift <style> <period> <define> <x> <y> <z>
```
Anemes are made up of three parts: the command name, style, and transformation values.  
**Command names:**
* `rotate`: Rotates the define.
* `shift`: Translates the define.

**Styles:**
* `linear`: Values are treated as simple rotations and translations by the given amount.
* `sine`: Values are treated as the amplitude of a sine wave.
* `cosine`: Values are treated as the distance between the peak and trough of a cosine wave.
The period for each style stretches or compresses the range of values covered by the sine and cosine functions. 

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

### Keyword List
Below is a list of the AbieScript keywords. These identifiers may not be used as a define name.
* cosine
* define
* freq
* linear
* over
* pause
* repeat
* rotate
* shift
* sine