[[img/jbb-desc.png]]

A Javascript Binary Bundle (JBB) is an efficient, binary serialisation and bundling format for Javascript structures and resources. It is similar to [BJSON](http://bjson.org/) or [MessagePack](http://msgpack.org/index.html), but it can do much more:

1. __It's designed for javascript__ <br/>Instead of creating yet another binary serialisation format, JBB is designed to be as close to native javascript structures as possible. It optimally uses `TypedArrays`, with an appropriate file format for this purpose, making it the most efficient solution for the browser.

2. __It preserves object type information__ <br/>JBB is aware of object types and it can efficiently encode all or part of their properties according to your specifications. 

3. __It de-duplicates repeating data__ <br/>JBB can efficiently reduce the size of the final bundle by removing object duplicates from the encoded structure.

4. __It can efficiently encode `TypedArrays`__ <br/>JBB has a dedicated optimisation mechanism for numerical arrays. It can analyse the numerical values and chose between a variety of encoding types in order to achieve the smallest bundle size possible.

5. __It can bundle DOM elements and embed the referred files__ <br/>If you refer to HTML DOM elements, such as `<img>` or `<script>`, JBB will automatically embed the source file in the bundle.

6. __It supports cross-bundle references__ <br/>You can break your resources into separate bundles and the JBB runtime can seamlessly load them when needed.

7. __It comes with complete tooling__ <br/>JBB can be easy integrated to your existing project, either with it's `gulp` plugins, or through the command-line utilities.

## Why?

JBB helps you organise your resources in reusable packages, while in the same time can optimally compact them in binary bundles. These bundles are faster to load (about 30% faster) and easier to share and reuse.

A great example can be found in the world of 3D graphics. Instead of using a different loader for all the different file formats, you can load everything once on a `node.js` instance and then write them down in a JBB bundle.

## When to use JBB

JBB is quite slow on encoding, but very fast on decoding and quite efficient on it's size [compared to other binary protocols](https://github.com/wavesoft/jbb/wiki/JBB-vs-BSON-vs-MsgPack). This makes it an ideal archiving format, but a quite bad streaming encoder. So prefer JBB:

* __If you are loading many resources over AJAX requests__ <br />JBB can pack them in a single bundle and load all of them in a single request.

* __If you have too many loading formats and you don't want all of them in your run-time__ <br />You can use all your existing loaders at compile-time and then use only JBB at run-time.

* __If you want to create re-usable bundles of resources__ (ex. model or texture packages, datasets) <br />You can pack not only Javascript bundles, but images and other static files too. Therefore a single bundle can contain all the information you need for an entire 3D scene.

* __If your data contains lots of numbers or repeating data__ (ex. 3d meshes, time-series) <br />JBB is specially optimised for numerical arrays, while it's data de-duplication mechanism can reduce the size even further. 
