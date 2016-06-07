## Requirements

None. Just the files you want to encode.

## Guidelines

A source bundle is just a folder that contains your files and the entry point file `bundle.json`. 

<img src="img/bundle-folder.png" width="320" />

This file defines which resources should be embedded in the bundle, which loader to use in order to read them and under which name they are exposed.

The typical `bundle.json` file is the following:

```json
{
  "name": "bundle_name",
  "exports": {

  }
}
```

On the `exports` section you define which resources this bundle exports. Since more than one resource of the same type might exist in the bundle, they are grouped under the same `loader class`:

```js
   "exports": {

      "Loader.Class": {
         "name1": "specs",
         "name2": "specs",
         ...
      }

   }
```

You can find all the currently available loader classes in the [[bundle.json Loader Classes]] document. Usually, the `"specs"` is just the URL to the resource, relative to the bundle directory. For example:

```json
   "exports": {

      "THREE.VRMLLoader": {
         "objects/sphere": "sphere.vrml",
         "objects/cone": "cone.vrml",
         "backgrounds/earth": "models/backgrounds/earth.vrml"
      }

   }
```

But it's also possible that a loader requires a bit more complicated specifications:

```json
   "exports": {
      "THREE.MD2CharacterLoader": {
         "ratamahatta": {
            "baseUrl": "${BUNDLE}/ratamahatta/",
            "body": "ratamahatta.md2",
            "skins": [ "ratamahatta.png", "ctf_b.png", "ctf_r.png", "dead.png", "gearwhore.png" ],
            "weapons":  [  [ "weapon.md2", "weapon.png" ]
            ]
         }
      }
```

You can always use the `${BUNDLE}` macro, that expands to the full path of the source bundle folder.

You can read the [[bundle.json Reference]] document if you want more information.