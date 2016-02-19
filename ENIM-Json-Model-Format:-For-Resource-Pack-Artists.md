## ENIM Json Model Format
Entity JSON model files contain model element definitions and animation declarations. The structure for these files mirrors the 1.8 block model system, using both model definition files in the `models/entity` directory and "entitystate" files in the `entitystates` directory.
#### Model Definition Files
Below is an example of a model definition file.
```JSON
{
    "imports": {
        "enim:entityImport": ["an_element", "another_element"],
        "enim:otherFile": ["*"]
    },
    "elements": [
        {
          "name": "base",
          "from": [4,0,4],
          "to": [12,4,12],
          "uv": [0,8]
        },
        {
          "name": "node",
          "from": [6,2,6],
          "to": [10,6,10],
          "uv": [0,0],
          "origin": [0,0,0],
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
* **Imports:** These are elements imported from other files. Each key is a resource location pointing to a `.json` file relative to the `/models/entity` directory. The one in the example points to `assets/enim/models/entity/entityImport.json`. Each value in the array is the name of the element to import. A special value `"*"`can be used to import all the elements in a particular file. You can only import elements defined within the import file; imports will not be recursively imported.
* **Elements:** This is similar to the elements used in block models, but with slightly different syntax.
  * `name`: The element name is mandatory and must be unique on a per-model basis.
  * `parent`: (optional) In the code, elements can be grouped on the same rendering grid using a parent-child relation. Child elements will share the same rotations as the parent element, although they can be rotated individually relative to the parent (through animation). The value of this tag is the name of the parent element, or `""`, `null`, or absent if there is no parent.
  * `uv`: The coordinates on the texture image. These are the upper-left corner of the rectangular region containing the texture. If the dimensions are `[x, y, z]`, the region will have a height of `z + y` and a width of `2z + 2x`.
  * `from`: The lowest vertex of the element. Analogous to `from` in block models.
  * `to`: The highest vertex of the element. Analogous to `to` in block models.
  * `origin`: (optional) This is the origin of rotation for the element, relative to the block region.
  * `rotation`: (optional) This is the initial rotation of the element, before any animations are applied.
* **Animations:** This is the place to animate the model under certain conditions, as follows.
  * `idle`: (looped) When the entity is not controlled by AI.
  * `moving`: (looped) When the entity is moving. The speed of this animation is modulated by the speed of the entity.
  * `attack`: (once per attack) When the entity is attacking.
  * `defend` (?): (once per attack) When the entity is being attacked.
  * `damaged`: (once per damage) When the entity is damaged.
  * `swimming` (?): (looped) When the entity is swimming. Also modulated by the speed of the entity.
  * `flying` (?): (looped) When the entity is flying. Modulated by speed.
  * `interact`: (once per interaction) When a player interacts with the entity by right-clicking, such as chest opening and villager trading.
* Within each of these are these properties.
  * `script`: The animation script to use. This is a resource location pointing to a `.enim` file relative to `/models/entity`. See ENIM files for more information.
  * `with`: This connects the animation-defined elements with actual elements of the entity. The key is the animation-defined element, the value is the model-defined element.