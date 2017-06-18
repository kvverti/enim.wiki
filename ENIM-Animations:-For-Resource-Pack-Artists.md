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
Defines are declared with the keyword `define`. A define name must be unique within the animation and must be a valid identifier. Valid identifiers are made up of only letters, numbers, and underscores, and start with a letter. AbieScript identifiers are case-sensitive. This means that `element`, `ELEMENT`, and `Element` are all different. Define declarations must appear at the top before the frame definitions. Defines are used as aliases for model elements and are matched with model elements in model files.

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
A frame is composed of zero or more anemes enclosed in braces. If there is only one aneme in the frame, the braces may be elided. Multiple anemes not enclosed in braces are considered separate frames. A frame may optionally be preceded by a modifier, which changes the behavior of the whole frame.

### Commands
This is the complete list of commands in AbieScript. They are divided into three sections:
* [Anemes](#anemes): Define transformations for defines.
* [Modifiers](#modifiers): Control the behavior of frames.
* [Non-Frame](#non-frame): Commands not related to frames.

#### Anemes
```
<name> [<style> <period> <offset>] <define> <x> <y> <z>
```
Anemes are made up of three parts: the command name, style, and transformation values.  
**Command names:**
* `rotate`: Rotates the define.
* `shift`: Translates the define.

**Styles:**
* `linear`: Values are treated as simple rotations and translations by the given amount.
* `sine`: Values are treated as the amplitude of a sine wave.
* `cosine`: Values are treated as the distance between the peak and trough of a cosine wave.

The period for each style stretches or compresses the range of values covered by the sine and cosine functions. For example, a period of `2` allows the sinusoids to cover two periods (0 to 4pi). The offset shifts the domain over which the define is transformed, also known as a _phase shift_. Mathematically, the complete transformation for an aneme is given by:
`T(t) = <x/y/z> * <style>(<period> * t + <offset>)`.

#### Pause
`pause <frames>`  
Although not technically an aneme, the `pause` command is a syntax shortcut for a frame with no transformations. The number specified is the number of ticks to pause.

#### Modifiers
```
repeat <times>
over <frames>
init
```
Modifiers are placed before a frame. They change the application of the frame depending on the modifier.
* `repeat`: Repeats the frame transformations the given number of times.
* `over`: Interpolates the frame transformations over the given number of frames.
* `init`: This modifier, if present, must be used on the first frame of the animation. In this case, the first frame is treated as the initial transformation of each define before the animation begins.

#### Non-Frame
Non-frame statements are not directly related to frame definitions. The non-frame commands are as follows:
* `define`: Declares a define. These commands may appear anywhere within the file, but they typically appear at the top.
* `freq`: Sets the length of a frame, in ticks. For example, a `freq` of `3` makes each frame three ticks long. This value defaults to `1` if not specified. At most one `freq` command may appear after define declarations and before frames, and its value applies to all frames.

### Comments
Comments may appear anywhere in the file. They begin with the hash character (`#`) and continue until the end of the line. There are no multiline comments. Some comment examples:
```
#this is a comment
#this is another comment
freq 7 #yet another comment
```

### Keyword List
Below is a list of the AbieScript keywords. These identifiers may not be used as a define name.
* cosine
* define
* freq
* init
* linear
* over
* pause
* repeat
* rotate
* shift
* sine