# Note: This page is still under construction
Entity JSON model files contain model element definitions and animation declarations. The structure for these files mirrors the 1.8 block model system, using both model definition files in the `models/entity` directory and "entitystate" files in the `entitystates` directory.
## Model Definition Files
Below is an example of a model definition file.
```JSON
{
    "imports": {
        "enim:entity_import": ["an_element", "another_element"],
        "enim:other_file": ["*", "animations:moving"]
    },
    "overrides": {
        "another_element": { "scale": 0.5 }
    },
    "elements": [
        {
          "name": "base",
          "from": [4,0,4],
          "to": [12,4,12],
          "uv": [0,8],
          "scale": 1.4
        },
        {
          "name": "node",
          "from": [6,2,6],
          "to": [10,6,10],
          "uv": [0,0],
          "origin": [8,8,8],
          "rotation": [0,45,0],
          "parent": "base"
        }
    ],
    "animations": {
        "idle": {
            "script": "enim:entityScript",
            "with": {
                "node": "node"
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
Imports can be used to inherit elements and animations from other models. Properties cannot be imported. Imports are referenced by using the model file location (relative to `models/entity`) as the key and an array of element or animations names as the value. Animation imports are prefixed by the string `animations:`; elements are not prefixed. All elements or all animations can be imported using the special name `*`. It follows that to import everything from a certain model, use `"file_to_import": ["*","animations:*"]`.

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
* `uv`: The texture coordinates of the element. The uv corresponds to the top left vertex of the texture map of the faces, like the attribute of the same name in Windows 10 addition add-ons. The values for uv must be nonnegative and not greater than the dimensions of the texture image defined in the [entitystate file](). As well, the texture map image must be use the same dimensions defined in the `from` and `to` attributes.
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
* `jump`: Plays once when the entity jumps.
* `attack`: Plays when the entity attacks.
* `damage`: Plays when the entity is damaged.
* `greeting`: Plays upon the start of player interaction (right click).
* `parting`: Plays upon the end of player interaction (right click).
The animation types `idle`, `moving`, `swimming`, and `airborne` are looped; the others are played once when conditions are satisfied. Within each type tag are the following:
* `script`: The [AbieScript](../ENIM-Animations%3A-For-Resource-Pack-Artists) file, relative to `models/animations`, that contains the animations definition.
* `with`: A map that associates the script's [defines](../ENIM-Animations%3A-For-Resource-Pack-Artists#defines) with the model's elements.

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

#### Entitystate Files
Entitystate files are analogous to blockstate files in the 1.8 block model system. Entitystate files specify which model is applied to the entity under which conditions, as well as specify a texture and some default transformations. Below is the entitystate file for the sign.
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
The `states` tag contains hard-coded values corresponding to the different states a particular entity can have. Currently, random entity models are not supported for technical reasons. Within each state can be the following defined.
* `model`: The model file relative to `models/entity`.
* `texture`: The texture relative to `textures`.
* `size`: The texture size, specified in block-pixels. A block-pixel is equivalent to 1/16 the length of a block. For a normal definition resource pack, these are generally the dimensions of the image file.
* `scale`: The model scale. Models are scaled relative to the center of the bottom face of the block on which the entity stands (8, 0, 8).
* `y`: Works exactly like `y` in vanilla block models.

Entitystate files may contain an optional `defaults` tag, which supplies default values for most entitystate properties (except for `model`).