## ENIM Json Model Format
Entity JSON model files contain model element definitions and animation declarations. The structure for these files mirrors the 1.8 block model system, using both model definition files in the `models/entity` directory and "entitystate" files in the `entitystates` directory.
#### Model Definition Files
Below is an example of a model definition file.
```JSON
{
    "imports": {
        "enim:entityImport": ["an_element", "another_element"],
        "enim:otherFile": ["*", "animations:moving"]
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
  "states": {
    "wall_south": { "model": "wall_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667 },
    "wall_north": { "model": "wall_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": 180 },
    "wall_west" : { "model": "wall_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": -90 },
    "wall_east" : { "model": "wall_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": 90 },
    "floor_00": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667 },
    "floor_01": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": 2.5 },
    "floor_02": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": 45 },
    "floor_03": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": 67.5 },
    "floor_04": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": 90 },
    "floor_05": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": 112.5 },
    "floor_06": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": 135 },
    "floor_07": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": 157.5 },
    "floor_08": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": 180 },
    "floor_09": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": -157.5 },
    "floor_10": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": -135 },
    "floor_11": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": -112.5 },
    "floor_12": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": -90 },
    "floor_13": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": -67.5 },
    "floor_14": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": -45 },
    "floor_15": { "model": "floor_sign", "texture": "entity/sign", "size": [64,32], "scale": 0.667, "y": -22.5 }
  }
}
```
The `states` tag contains hard-coded values corresponding to the different states a particular entity can have. Currently, random entity models are not supported for technical reasons. Within each state can be the following defined.
* `model`: The model file relative to `models/entity`.
* `texture`: The texture relative to `textures`.
* `size`: The texture size, specified in block-pixels. A block-pixel is equivalent to 1/16 the length of a block. For a normal definition resource pack, these are generally the dimensions of the image file.
* `scale`: The model scale. Models are scaled relative to the center of the bottom face of the block on which the entity stands (8, 0, 8).
* `y`: Works exactly like `y` in vanilla block models.