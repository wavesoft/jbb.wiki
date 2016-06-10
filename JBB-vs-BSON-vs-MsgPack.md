In the javascript world there quite few binary encoding projects. The most widespread ones are the Binary-JSON (BSON) and MessagePack file formats. Even though they are not directly targeting Javascript applications, they are available as `npm` modules for both node.js and the browser.

For this performance tests we tested these technologies for a variety of data sets. It was surprising to see that JBB outperformed the other two both in file size and loading speed.

The encoding time of JBB is slower because of the way the bundles are created: Each one of [it's four data streams](https://github.com/wavesoft/jbb/wiki/JBB-file-format) are written into 4 individual files and then merged into the final bundle. In addition, JBB is not a streaming format, requiring some additional time to compile it's internal lookup tables.

## Set-Up

For this performance tests we compared the following various binary encoders available on `npm` for javascript applications:

* Native JSON
* [jbb](https://www.npmjs.com/package/jbb) v1.3.7
* [msgpack](https://www.npmjs.com/package/msgpack) v1.0.2
* [bson](https://www.npmjs.com/package/bson) v0.4.23

For the following data:

1. [Low-resolution Country Polygons (GeoJSON)](https://github.com/johan/world.geo.json/blob/master/countries.geo.json) (251K)
2. [High-resolution Country Polygons (GeoJSON)](http://data.okfn.org/data/datasets/geo-boundaries-world-110m) (673K)
3. [Randomly generated JSON, mostly with strings](http://www.json-generator.com/) (961K)
4. 50,000 times repeated instance of `{ 'abcdef' : 1, 'qqq' : 13, '19' : [1, 2, 3, 4] }` (1.8M)
5. 50,000 times repeated instance of `{ 'abcdef' : Math.random(), 'qqq' : 13, '19' : [Math.random(), Math.random(), Math.random(), Math.random()] }` (5.9M)

## Results

We compared the output file size and and loading time. The results are the following:

### A. Encoding/Decoding Time

<table>
  <tr>
    <th rowspan="2">Data</th>
    <th colspan="2">JSON</th>
    <th colspan="2">BSON</th>
    <th colspan="2">MsgPack</th>
    <th colspan="2">JBB</th>
  </tr>
  <tr>
    <th>Encode</th>
    <th>Decode</th>
    <th>Encode</th>
    <th>Decode</th>
    <th>Encode</th>
    <th>Decode</th>
    <th>Encode</th>
    <th>Decode</th>
  </tr>
  <tr>
    <th>1</th>

    <td>5.784ms</td>
    <td>4.428ms</td>

    <td>33.713ms</td>
    <td>32.986ms</td>

    <td><u>6.021ms</u></td>
    <td>8.770ms</td>

    <td>127.750ms</td>
    <td><u>7.962ms</u></td>

  </tr>
  <tr>
    <th>2</th>

    <td>8.444ms</td>
    <td>13.871ms</td>

    <td>41.690ms</td>
    <td>48.039ms</td>

    <td><u>14.350ms</u></td>
    <td>18.508ms</td>

    <td>215.315ms</td>
    <td><u>18.269ms</u></td>

  </tr>
  <tr>
    <th>3</th>

    <td>5.110ms</td>
    <td>13.339ms</td>

    <td>33.584ms</td>
    <td>30.697ms</td>

    <td><u>18.537ms</u></td>
    <td><u>16.346ms</u></td>

    <td>186.009ms</td>
    <td>18.545ms</td>

  </tr>
  <tr>
    <th>4</th>

    <td>59.316ms</td>
    <td>84.020ms</td>

    <td>237.391ms</td>
    <td>404.492ms</td>

    <td><u>151.971ms</u></td>
    <td>153.366ms</td>

    <td>294.919ms</td>
    <td><u>5.308ms</u></td>

  </tr>
  <tr>
    <th>5</th>

    <td>117.916ms</td>
    <td>111.693ms</td>

    <td>304.340ms</td>
    <td>368.778ms</td>

    <td><u>168.251ms</u></td>
    <td>186.816ms</td>

    <td>539.299ms</td>
    <td><u>79.913ms</u></td>

  </tr>
</table>

### B. Encoded File Size

We also tested how well the file gets compressed, since GZip compression can be transparently applied on HTTP data. Each file was compressed at maximum GZip compression (`-9`).

<table>
  <tr>
    <th rowspan="2">Data</th>
    <th colspan="2">JSON</th>
    <th colspan="2">BSON</th>
    <th colspan="2">MsgPack</th>
    <th colspan="2">JBB</th>
  </tr>
  <tr>
    <th>Raw</th>
    <th>GZip</th>
    <th>Raw</th>
    <th>GZip</th>
    <th>Raw</th>
    <th>GZip</th>
    <th>Raw</th>
    <th>GZip</th>
  </tr>
  <tr>
    <th>1</th>

    <td>251K</td>
    <td>101K</td>

    <td>349K</td>
    <td>172K</td>

    <td>214K</td>
    <td>146K</td>

    <td><u>110K</u></td>
    <td><u>70K</u></td>

  </tr>
  <tr>
    <th>2</th>

    <td>588K</td>
    <td>204K</td>

    <td>534K</td>
    <td>207K</td>

    <td>361K</td>
    <td>184K</td>

    <td><u>157K</u></td>
    <td><u>78K</u></td>

  </tr>
  <tr>
    <th>3</th>

    <td>752K</td>
    <td>210K</td>

    <td>801K</td>
    <td>238K</td>

    <td>667K</td>
    <td>220K</td>

    <td><u>523K</u></td>
    <td><u>166K</u></td>

  </tr>
  <tr>
    <th>4</th>

    <td>1,806K</td>
    <td>5.4K</td>

    <td>3,407K</td>
    <td>129K</td>

    <td>977K</td>
    <td>2.5K</td>

    <td><u>104B</u></td>
    <td><u>118B</u></td>

  </tr>
  <tr>
    <th>5</th>

    <td>6,023K</td>
    <td>2,290K</td>

    <td>4,384K</td>
    <td>1,575K</td>

    <td>2,930K</td>
    <td>1,360K</td>

    <td><u>1,074K</u></td>
    <td><u>877K</u></td>

  </tr>
</table>

### C. Summary

* JBB is about __70% faster__ than Binary-JSON (BSON) and about __30% faster__ than MsgPack on decoding speed, even with one negative test-case (#3).
* JBB creates files that (even their compressed versions) are about __61% smaller__ than Binary-JSON (BSON) and about __55% smaller__ than MsgPack.

## Reference Scripts

The following code snippets were used to measure the numbers above:

### Loaders & Generators

For loading the sample JSON files:

```js
var fs = require('fs');
var _data = JSON.parse(fs.readFileSync('data.json', 'utf8'));
```

For generating dataset 4:

```js
var _data = [];
for (var i=0; i<50000; i++) {
  _data.push(
    { 'abcdef' : 1, 'qqq' : 13, '19' : [1, 2, 3, 4] }
  );
}
```

For generating dataset 5:

```js
var _data = [];
for (var i=0; i<50000; i++) {
  _data.push(
    { 'abcdef' : Math.random(), 'qqq' : 13, '19' : [Math.random(),Math.random(),Math.random(),Math.random()] }
  );
}
```

### Encoder & Decoder

For JSON:

```js
// Write down JSON
console.time('Write JSON');
fs.writeFileSync('test-data.json', JSON.stringify(_data))
console.timeEnd('Write JSON');

// Read json
console.time('Read JSON');
_saved = JSON.parse(fs.readFileSync('test-data.json'));
console.timeEnd('Read JSON');
```

For BSON:

```js
var bson = require("bson");
var BSON = new bson.BSONPure.BSON();

// Write down BSON 
console.time('Write BSON');
fs.writeFileSync('test-data.bson', BSON.serialize(_data, false, true, false) );
console.timeEnd('Write BSON');

// Read BSON
console.time('Read BSON');
_saved = BSON.deserialize(fs.readFileSync('test-data.bson'));
console.timeEnd('Read BSON');
```

For MsgPack:

```js
var msgpack = require('msgpack');

// Write down MSGPACK 
console.time('Write MsgPack');
fs.writeFileSync('test-data.msgpack', msgpack.pack(_data) );
console.timeEnd('Write MsgPack');

// Read MSGPACK
console.time('Read MsgPack');
_saved = msgpack.unpack(fs.readFileSync('test-data.msgpack'));
console.timeEnd('Read MsgPack');
```

For JBB:

```js
var JBBEncoder = require('jbb/encoder');
var JBBDecoder = require('jbb/decoder');

// Write down JBB
console.time('Write JBB');
var bundle = new JBBEncoder("test-data.jbb");
bundle.encode( _data, 'countries' );
bundle.close();
console.timeEnd('Write JBB');

// Read JBB
console.time('Read JBB');
var bundle = new JBBDecoder("./");
bundle.add('test-data.jbb');
bundle.load(function(err, db) {
  console.timeEnd('Read JBB');
});
```