# Work In Progress: All information is subject to change while in alpha stage.

Resource packs are a useful way to add textures and entities en masse, and share them. They have been a feature of the application since version `0.8.2-alpha`.

You can use them to create custom editor categories.
Let's see how they work.

***

Here is the file structure for a standard resource pack:
```
resource_pack.zip/
    pack_manifest.json
    textures/
        ...
    entities/
        ...
```
A resource pack is a ZIP file, with a `pack_manifest.json` file at the root. **Important: the ZIP file must be created without compression. See the bottom of this page for details.**
If you are having problems getting your pack to work, make sure you are not zipping a folder. Here is why:
```
resource_pack.zip/resource_pack/... (❌)
resource_pack.zip/... (✅)
```
Key takeaway: The resource pack data **MUST** be at the root of the resource pack zip.

***

Let's see how to make the manifest. Here is an example:

```json
{
  "category": {
    "id": "category_id",
    "name": "category_name"
  },
  "textures": [
    {
      "id": "texture_id",
      "name": "texture_name",
      "path": "path/to/file.png",
      "portal2_path": {
        "builtin": null,
        "vtf": "path/to/file.vtf",
        "vmt": "path/to/file.vmt"
      }
    }
  ],
  "entities": [
    {
      "id": "entity_id",
      "name": "entity_name",
      "path": "path/to/file.scn",
      "portal2_equivalent": "portal2_entity_name"
    }
  ]
}
```

Let's walk though it step by step.

***

- _Category (Mandatory)_: Accepts a dictionary. This section defines the custom category the resource pack will be placed in.
  - _ID (Mandatory)_: Accepts a string, which cannot be `builtin` or `usercustom`, and must be lowercase without spaces.
    This is what your category's internal ID is.
  - _Name (Mandatory)_: Accepts a string. This is what the user sees in the UI.

- _Textures (Mandatory)_: Accepts a list of dictionaries. This section defines the textures present in the resource pack. If you are making a pack with no textures, assign it an empty list.
  - Each dictionary represents one texture. Each texture can have the following properties:
    - _ID (Mandatory)_: Accepts a string, which must be lowercase without spaces. This is what your texture's internal ID is.
    - _Name (Mandatory)_: Accepts a string. This is what the user sees in the UI.
    - _Path (Mandatory)_: Accepts a string. The path to the texture.
      It is automatically prefixed with `category_id/textures/` when loading the manifest file.
    - _Portal 2 Path (Optional)_: Accepts a dictionary. Defines the texture to use when exporting to Portal 2.
      If not present or null, all subfields are optional. Additionally, the texture will not export along maps to Portal 2.
      This field may be deprecated in future, if I figure out how to create VTF/VMTs programatically.
      - _Built-in (Mandatory | Optional)_: Accepts a string. If VTF and VMT fields are not present or null, it is Mandatory, otherwise it is Optional.
        It should be the path to the texture (such as "TOOLS/TOOLSNODRAW"). The texture will NOT be rescaled on export,
        in contrast to the VTF and VMT fields.
      - _VTF and VMT (Optional | Mandatory)_: Accepts a string. If Built-in is not present or null, they are Mandatory, otherwise they are Optional.
        They take priority over Built-in if defined and nonnull. VTF is the path to the VTF file, and VMT is the path to the VMT file.

- _Entities (Mandatory)_: Accepts a list of dictionaries. This section defines the entities present in the resource pack.
  If you are making a pack with no entities, assign it an empty list.
  - Each dictionary represents one entity. Each entity can have the following properties:
    - _ID (Mandatory)_: Accepts a string, which must be lowercase without spaces. This is what your entity's internal ID is.
    - _Name (Mandatory)_: Accepts a string. This is what the user sees in the UI.
    - _Path (Mandatory)_: Accepts a string. The path to the entity. It is automatically prefixed with `category_id/entities/` when loading the manifest file.
    - _Portal 2 Equivalent (Optional)_: Accepts a string. This is the entity to be replaced with when exporting to Portal 2.
     Currently defined entities are `info_player_start` and `light`.
     If you wish to add more entities, please fork the [VMFLib](https://github.com/craftablescience/vmflib-godot) addon this project depends on and make a pull request. I will update the GodotPuzzlemaker repo accordingly.
     Leaving this entry blank means it will not export to Portal 2.

***

### Problem: When I import my resource pack, it says "Malformed JSON".
Solution: Ensure your JSON is formatted properly. You can use a "linter" for this.

### Problem: When I import my resource pack, it loads forever!
Solution: You need to create the ZIP file without compression.

On Windows, you can use a program called 7-Zip. Select all the files and folders to put into the archive in File Explorer, and right-click on them.
Hover over `7-Zip` and click `Add to Archive...`. In the menu that appears, next to `Archive Format` select `zip`, and next to `Compression Level` select `No Compression`. Then, create the archive.

### Problem: My VTF/VMT files are not recognized by Portal 2. When I export to Portal 2, the compile log says I am "missing materials".
Solution: The material name and VTF/VMT names must match. Specifically, the VTF/VMT names must look like this:
```
resourcepackidhere_textureidhere.vtf
resourcepackidhere_textureidhere.vmt
```
Inside the VMT, the material name must look like this: `gpz/resourcepackidhere_textureidhere`.

The VTF/VMT files may be in a subfolder of `resource_pack.zip/textures/`, but they must be in the `textures/` directory. Inside the pack manifest, there can be no leading slash `/` before the name of the VTF/VMT file.

***

Remember, you can look at how the editor's built-in resource pack is formatted if you are confused on any of these points.