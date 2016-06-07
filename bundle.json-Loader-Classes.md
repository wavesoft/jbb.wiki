## Native Classes

The following classes are natively available (without the need to load any additional profile). 

<table>
  <tr>
    <th>Loader Class</th>
    <th>Description</th>
    <th>Specs</th>
  </tr>
  <tr>
    <th rowspan="2"><code>"blob"</code></th>
    <td rowspan="2">Embed the specified file as a binary blob, without any further encoding</td>
    <td><code>"path/to/file"</code></td>
  </tr>
  <tr>
    <td><code>[ "path/to/file", "mime/type" ]</code></td>
  </tr>
</table>

## [jbb-profile-three](https://github.com/wavesoft/jbb-profile-three)

The following loader classes are exposed by the `jbb-profile-three`.

<table>
  <tr>
    <th>Loader Class</th>
    <th>Description</th>
    <th>Specs</th>
  </tr>

  <tr>
    <th><code>THREE.AWDLoader</code></th>
    <td>Loads collada <code>.awd</code> models.</td>
    <td><code>"path/to/file.awd"</code></td>
  </tr>
  <tr>
    <th><code>THREE.ColladaLoader</code></th>
    <td>Loads collada <code>.cda</code> 3D models.</td>
    <td><code>"path/to/file.dae"</code></td>
  </tr>
  <tr>
    <th><code>THREE.BabylonLoader</code></th>
    <td>Loads <code>.babylon</code> resource files.</td>
    <td><code>"path/to/file.babylon"</code></td>
  </tr>
  <tr>
    <th><code>THREE.UTF8Loader</code></th>
    <td>Loads UTF8 encoded meshes.</td>
    <td><code>"path/to/file.utf8"</code></td>
  </tr>
  <tr>
    <th><code>THREE.VRMLLoader</code></th>
    <td>Loads <code>.vrml</code> models.</td>
    <td><code>"path/to/file.vrml"</code></td>
  </tr>
  <tr>
    <th><code>THREE.VTKLoader</code></th>
    <td>Loads binary and ASCII <code>.vtk</code> and <code>.vtp</code> models.</td>
    <td><code>"path/to/file.vtk"</code></td>
  </tr>
  <tr>
    <th><code>THREE.BinaryLoader</code></th>
    <td>Loads binary wavefont <code>.obj</code> models.</td>
    <td><code>"path/to/file.obj"</code></td>
  </tr>
  <tr>
    <th><code>THREE.OBJLoader</code></th>
    <td>Loads ASCII wavefont <code>.obj</code> models.</td>
    <td><code>"path/to/file.obj"</code></td>
  </tr>
  <tr>
    <th><code>THREE.MTLLoader</code></th>
    <td>Loads <code>.mtl</code> material libraries.</td>
    <td><code>"path/to/file.mtl"</code></td>
  </tr>
  <tr>
    <th><code>THREE.OBJMTLLoader</code></th>
    <td>Loads wavefont <code>.obj</code> models, including it's material library.</td>
    <td><code>"path/to/file.obj"</code></td>
  </tr>
  <tr>
    <th><code>THREE.PDBLoader</code></th>
    <td>Loads protein database <code>.pdb</code> modles.</td>
    <td><code>"path/to/file.pdb"</code></td>
  </tr>
  <tr>
    <th><code>THREE.PLYLoader</code></th>
    <td>Loads polygon <code>.ply</code> models.</td>
    <td><code>"path/to/file.ply"</code></td>
  </tr>

  <tr>
    <th><code>THREE.DDSLoader</code></th>
    <td>Loads <code>.dds</code> compressed textures.</td>
    <td><code>"path/to/file.dds"</code></td>
  </tr>
  <tr>
    <th><code>THREE.PVRLoader</code></th>
    <td>Loads <code>.pvr</code> PVR compressed texture.</td>
    <td><code>"path/to/file.pvr"</code></td>
  </tr>
  <tr>
    <th><code>THREE.RGBELoader</code></th>
    <td>Loads <code>.hdr</code> HDR textures.</td>
    <td><code>"path/to/file.hdr"</code></td>
  </tr>
  <tr>
    <th><code>THREE.TGALoader</code></th>
    <td>Loads TARGA <code>.tga</code> textures.</td>
    <td><code>"path/to/file.tga"</code></td>
  </tr>

  <tr>
    <th><code>THREE.STLLoader</code></th>
    <td>Loads stereolithography <code>.stl</code> files.</td>
    <td><code>"path/to/file.stl"</code></td>
  </tr>
  <tr>
    <th><code>THREE.SVGLoader</code></th>
    <td>Loads 2D <code>.svg</code> shapes.</td>
    <td><code>"path/to/file.svg"</code></td>
  </tr>

  <tr>
    <th><code>THREE.MD2Loader</code></th>
    <td>Loads Quake-2 Animated MDL models.</td>
    <td><pre>{
  "baseUrl": "${BUNDLE}/folder",
  "body": "file.md2",
  "skins": [ "skin.png", .. ],
  "weapons":  [  [ "weapon.md2", "weapon.png" ], [ .. ] ]
}</pre></td>
  </tr>

</table>