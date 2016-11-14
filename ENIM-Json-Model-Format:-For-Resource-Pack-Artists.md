# Note: This page, like ENIM itself, is a work in progress and may be updated some time after features are added to ENIM.
Entity JSON model files contain model element definitions and animation declarations. The structure for these files mirrors the 1.8 block model system, using both model definition files in the `models/entity/` directory and "entitystate" files in the `entitystates/` directory.
## Model Definition Files
Below is an example of a model definition file for the chicken.
```JSON
{
    "properties": {
        "nameplate": 16
    },
    "elements": [
        {
            "name": "body",
            "from": [5,5,-2],
            "to": [11,13,4],
            "uv": [0,9],
            "origin": [8,5,4],
            "rotation": [-90,0,0]
        },
        {
            "name": "right_wing",
            "from": [4,7,5],
            "to": [5,11,11],
            "uv": [24,13],
            "origin": [4,11,8]
        },
        {
            "name": "left_wing",
            "from": [11,7,5],
            "to": [12,11,11],
            "uv": [24,13],
            "origin": [12,11,8]
        },
        {
            "name": "right_leg_outside",
            "from": [5,0.005,7],
            "to": [8,5.005,10],
            "uv": [26,0],
            "origin": [6.5,5,7]
        },
        {
            "name": "left_leg_outside",
            "from": [8,0.005,7],
            "to": [11,5.005,10],
            "uv": [26,0],
            "origin": [9.5,5,7]
        },
        {
            "name": "head",
            "from": [6,9,11],
            "to": [10,15,14],
            "uv": [0,0],
            "origin": [8,11,11],
            "head": true
        },
        {
            "name": "wattle",
            "parent": "head",
            "from": [7,9,13],
            "to": [9,11,15],
            "uv": [14,4]
        },
        {
            "name": "beak",
            "parent": "head",
            "from": [6,11,14],
            "to": [10,13,16],
            "uv": [14,0]
        }
    ],
    "animations": {
        "moving": {
            "script": "biped_swing",
            "with": {
                "left": "left_leg_outside",
                "right": "right_leg_outside"
            }
        },
        "airborne": {
            "script": "chicken_wings",
            "with": {
                "left": "left_wing",
                "right": "right_wing"
            }
        }
    }
}
```
Model definition files contain five sections, of which at least one must be present. These are:
* [Properties](#properties): Properties control various aspects of the model, such as the nameplate height and held item positions.
* [Imports](#imports): Imports are references to elements or animations in other files.
* [Elements](#elements): Elements are the cuboid definitions that make up the model.
* [Element Overrides](#overrides): Overrides enable the default transformations for elements to be overridden.
* [Animations](#animations): Animations define how the model moves under certain conditions.

### Properties
Properties are model attributes that are not part of the other categories. They are defined in the `properties` tag. The complete list of properties are as follows:
* `nameplate`: The height at which an entity's custom name is rendered with this model.

#### Example properties tag
```JSON
"properties": {
    "nameplate": 16
}
```

### Imports
Imports can be used to inherit elements and animations from other models. Properties cannot be imported. Imports are referenced by using the model file location (relative to `models/entity/`) as the key and an array of element or animations names as the value. Animation imports are prefixed by the string `animations:`; elements are not prefixed. All elements or all animations can be imported using the special name `*`. It follows that to import everything from a certain model, use `"file_to_import": ["*","animations:*"]`.

#### Example imports tag
```JSON
"imports": {
    "creeper": ["body","head"],
    "bunkernine:splootch": ["animations:idle"]
}
```
In this example, the elements `body` and `head` are imported from the file `minecraft:creeper` and the idle animation from `bunkernine:splootch`.

### Elements
Elements define the actual model. Similar to vanilla block models, elements define a set of cuboids that make up the entity model. An example of one element that defines all possible attributes is shown below.
```JSON
{
    "name": "element",
    "parent": "p_element",
    "from": [0,0,0],
    "to": [16,16,16],
    "uv": [0,0],
    "origin": [8,8,8],
    "rotation": [0,45,0],
    "scale": 0.75,
    "translucent": false,
    "head": false
}
```
The attributes `name`, `from`, `to`, and `uv` are required, all others are optional and will contain default values if they are not present. Numerical values are in units of "block-pixels" at the default resolution (that is, every 1/16 of a block). Detail for the attributes is as follows:
* `name`: The element name. Element names must follow the rules for [valid identifiers](). As well, no two elements in a model (including imported elements) may have the same name.
* `parent`: The parent element. When an element has a parent element, it is called a child element. A child element inherits transformation from its parent, both from animations and from default transformations. This is useful to define a group of elements that should logically move together, such as the head and facial features, or legs and feet. Typically, entity models have one element for the main body and several children defining appendages. Child elements do *not* lose the ability to define transformations or be animated in addition to those defined by their parent element, including defining their own origin. However, the child's origin will not be used for transformations inherited from the parent.
* `from`: The lowermost vertex of the element. This attribute (with `to`) is analogous to the block model attribute of the same name, except that there are no restrictions on the position and size of the element.
* `to`: The uppermost vertex of the element. This attribute (with `from`) is analogous to the block model attribute of the same name, except that there are no restrictions on the position and size of the element. Both `from` and `to` are measured so that the values `[8,0,8]` is centered and on the ground. **Note:** While the position of the element need not be at whole numbers, the dimensions should be whole numbers to ensure that the element renders properly.
* `uv`: The texture coordinates of the element. The uv corresponds to the top left vertex of the texture map of the faces, like the attribute of the same name in Windows 10 addition add-ons. The values for uv must be nonnegative and not greater than the dimensions of the texture image defined in the [entitystate file](#entitystate-files). As well, the texture map image must be use the same dimensions defined in the `from` and `to` attributes.
* `origin`: The origin of transformation of the element, defaults to `[0,0,0]`. This is the origin used for rotations and scaling. There are no restrictions on the position of the origin.
* `rotation`: The default rotation of the element (and its children), applied before any animations. There are no restrictions on the angle of rotation nor the axes of rotation.
* `scale`: The scale of the element, defaults to `1`. This is used to enlarge or shrink an element (and its children) relative to its origin. Scaling an element does not change its dimensions with respect to texture mapping.
* `translucent`: Whether this element should use alpha when rendering, defaults to `false`.
* `head`: Whether this element should be considered a head, defaults to `false`. Head elements (and their children) are rotated when rendering to face the direction the entity is looking.

### Overrides
Element overrides are used to provide new values for default transformations of imported elements. The attributes that can be overridden are `rotation` and `scale`. For example, to enlarge the head of a baby animal, the model file would import all the elements from the adult model and override the scale of the head.
```JSON
"overrides": {
    "head": { "scale": 2 }
}
```
In the example above, the imported element named `head` is being overridden with a new scale of `2`.

### Animations
Animations control how the model moves. The different types of animations, in increasing order of precedence, are:
* `idle`: Always animates.
* `moving`: For when the entity is in motion.
* `swimming`: When the entity is in or under water.
* `airborne`: When the entity is in the air.
* `tracking`: When the entity (a hostile mob) is targeting the player or another entity.
* `jump`: Plays once when the entity jumps.
* `attack`: Plays when the entity attacks.
* `damage`: Plays when the entity is damaged.
* `greeting`: Plays upon the start of player interaction (right click).
* `parting`: Plays upon the end of player interaction (right click).

The animation types `idle`, `moving`, `swimming`, `airborne`, and `tracking` are looped; the others are played once when conditions are satisfied. Within each type tag are the following:
* `scaled`: (Optional) when `true`, the animation speed is related to the speed of the entity.
* `script`: The [AbieScript](ENIM-Animations%3A-For-Resource-Pack-Artists) file, relative to `models/animations`, that contains the animations definition.
* `with`: A map that associates the script's [defines](ENIM-Animations%3A-For-Resource-Pack-Artists#defines) with the model's elements.

#### Example animation tag:
```JSON
"animations": {
    "moving": {
        "script": "biped_swing",
        "with": {
            "left": "left_leg",
            "right": "right_leg"
        }
    },
    "jump": {
        "script": "mymod:flip_jump",
        "with": { "entity": "body" }
    }
}
```
This example defines two animations, moving and jump. The script for moving is `minecraft:biped_swing` and for jump `mymod:flip_jump`.

## Entitystate Files
Entitystate files are analogous to blockstate files in the 1.8 block model system and are found under `entitystates/`. Entitystate files specify which model is applied to the entity under which conditions, as well as specify a texture and some default transformations. Below is the entitystate file for the sign.
```JSON
{
    "defaults": {
        "texture": "entity/sign",
        "size": [64,32]
    },
    "states": {
        "rotation=south": { "model": "wall_sign" },
        "rotation=north": { "model": "wall_sign", "y": 180 },
        "rotation=west" : { "model": "wall_sign", "y": -90 },
        "rotation=east" : { "model": "wall_sign", "y": 90 },

        "rotation=n": { "model": "floor_sign" },
        "rotation=nne": { "model": "floor_sign", "y": 22.5 },
        "rotation=ne": { "model": "floor_sign", "y": 45 },
        "rotation=ene": { "model": "floor_sign", "y": 67.5 },
        "rotation=e": { "model": "floor_sign", "y": 90 },
        "rotation=ese": { "model": "floor_sign", "y": 112.5 },
        "rotation=se": { "model": "floor_sign", "y": 135 },
        "rotation=sse": { "model": "floor_sign", "y": 157.5 },
        "rotation=s": { "model": "floor_sign", "y": 180 },
        "rotation=ssw": { "model": "floor_sign", "y": -157.5 },
        "rotation=sw": { "model": "floor_sign", "y": -135 },
        "rotation=wsw": { "model": "floor_sign", "y": -112.5 },
        "rotation=w": { "model": "floor_sign", "y": -90 },
        "rotation=wnw": { "model": "floor_sign", "y": -67.5 },
        "rotation=nw": { "model": "floor_sign", "y": -45 },
        "rotation=nnw": { "model": "floor_sign", "y": -22.5 }
    }
}
```
Entitystate files contain two sections:
* [States](#states): A mapping of the different states for a certain entity to models and textures.
* [Defaults](#defaults): Default values for most state attributes.

### States
The set of states for an entity is hardcoded, but each state can be customized with completely different models and textures. The complete list of state attributes is as follows:
* `model`: The model file (relative to `models/entity/`) that contains the model for the state. This must be an entity model, not a block or item model.
* `texture`: The texture to use for the model (relative to `textures/`).
* `overlay`: The texture overlay. The overlay is used for "bright" textures such as spider and enderman eyes.
* `size`: The texture width and height. The texture size should be a whole factor of the size of the texture image, depending on the resolution of the image. Typical sizes are `[64,32]` and `[64,64]`.
* `y`: The rotation of the model about the vertical axis, in degrees. There are no restrictions on the value of the rotation.
* `scale`: The scale of the whole model relative to the point `[8,0,8]`. This point is the lower center of the model. The entire model coordinates, including those used in the `properties` tag, are scaled.
Only the `model` attribute is required. The others may be taken from the `defaults` tag or have default values.

### Defaults
If many states have the same attributes, such as texture or size, these can be put in the `defaults` tag to reduce repetition. The following attributes may be put in the `defaults` tag (everything except `model`):
* `texture`
* `overlay`
* `size`
* `y`
* `scale`