# Note: This page is still under construction
Entity JSON model files contain model element definitions and animation declarations. The structure for these files mirrors the 1.8 block model system, using both model definition files in the `models/entity` directory and "entitystate" files in the `entitystates` directory.
## Model Definition Files
Below is an example of a model definition file.
```JSON
{
    "imports": {
        "enim:entityImport": ["an_element", "another_element"],
        "enim:otherFile": ["*", "animations:moving"]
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
Imports can be used to inherit elements and animations from other models. Properties cannot be imported. Imports are referenced by using the model file location (relative to `/models/entity`) as the key and an array of element or animations names as the value. Animation imports are prefixed by the string `animations:`; elements are not prefixed. All elements or all animations can be imported using the special name `*`. It follows that to import everything from a certain model, use `"file_to_import": ["*","animations:*"]`.

#### Example imports tag
```JSON
    "imports": {
        "creeper": ["body","head"],
        "bunkernine:splootch": ["animations:idle"]
    }
```
In this example, the elements `body` and `head` are imported from the file `minecraft:creeper` and the idle animation from `bunkernine:splootch`.

Here's the breakdown:
* **Imports:** These are properties imported from other files. Each key is a resource location pointing to a `.json` file relative to the `/models/entity` directory. The one in the example points to `assets/enim/models/entity/entityImport.json`. Each value in the array is the name of the property to import. If the value is prefixed by `animations:`, it is treated as an animation, otherwise it is treated as an element. A special value `"*"`can be used to import all the elements or animations in a particular file. You can only import properties defined within the import file; imports will not be recursively imported.
* **Elements:** This is similar to the elements used in block models, but with slightly different syntax.
  * `name`: The element name is mandatory and must be unique on a per-model basis.
  * `parent`: (optional) In the code, elements can be grouped on the same rendering grid using a parent-child relation. Child elements will rotate and scale relative to the parent element, although they can be rotated and scaled individually as well. The value of this tag is the name of the parent element, or `""`, `null`, or absent if there is no parent.
  * `uv`: The coordinates on the texture image. These are the upper-left corner of the rectangular region containing the texture. If the dimensions are `[x, y, z]`, the region will have a height of `z + y` and a width of `2z + 2x`.
  * `from` and `to`: The lowest and highest vertices of the element. Analogous to `from` and `to` in block models, but can reference coordinates outside the block space. While these numbers may be decimals, entity element dimensions will be truncated to the nearest whole number.
  * `origin`: (optional) This is the origin of rotation and scaling for the element, relative to the block region. This defaults to `(0, 0, 0)` and should always be overridden if the element is not static.
  * `rotation`: (optional) This is the initial rotation of the element, before any animations are applied.
  * `scale`: (optional) The scale of the element relative to its rotation origin.
  * `head`: (optional) Elements with this property as `true` will be rotated in the direction the entity is looking.
  * `translucent`: (optional) Elements with this property as `true` will support translucent textures.
* **Overrides:** These are alternative properties for certain import elements. Each key in the `overrides` data structure is the name of an imported element. The values are properties to override. Only `rotation` and `scale` may be overridden.
* **Animations:** This is the place to animate the model under certain conditions, as follows.
  * `idle`: (looped) When the entity is not controlled by AI.
  * `moving`: (looped) When the entity is moving.
  * `attack`: (once) When the entity is attacking.
  * `damaged`: (once) When the entity is damaged.
  * `swimming`: (looped) When the entity is swimming.
  * `airborne`: (looped) When the entity is off the ground.
  * `jump`: (once) When the entity jumps.
  * `interact`: (once per interaction) When a player interacts with the entity by right-clicking, such as chest opening and villager trading.
* Within each of these are these properties.
  * `script`: The animation script to use. This is a resource location pointing to a `.abie` file relative to `/models/entity`. See ENIM Animation files for more information.
  * `with`: This connects the animation-defined elements with actual elements of the entity. Keys are animation-defined elements, values are model-defined elements.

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