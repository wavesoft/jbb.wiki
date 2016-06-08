:warning: __This format is Architecture-Dependant: This means if you are compiling a binary bundle in little-endian machine it will *only* work on little-endian machines!__

***

The JBB bundles are organised in 4 different streams, depending on the bit-length of the encoded data:

* __`8-bit` Stream__ [S8]: For Op-Codes, UINT8, INT8
* __`16-bit` Stream__ [S16]: For UINT16 and INT16
* __`32-bit` Stream__ [S32]: For UINT32, INT32 and FLOAT32
* __`64-bit` Stream__ [S64]: For FLOAT64

The master stream is the `S8` on which the op-codes that define the structure of the encoded objects is stored. When an op-code argument has a type different than UINT8 or INT8, the appropriate stream will be used:

[[img/streams.png]]

There are 3 additional higher-level structures in a JBB bundle:

* __Header__ [HT]: A 32-byte long structure with the meta-data.
* __String Table__ [ST]: A list of null-terminated strings used for compressing object keys.
* __Signature Table__ [GT]: A list of string IDs that compose the keys for each plain-object encountered in the structure.
* __Profile IDs__ [PT]: A list of profile signatures that were used to compile the bundle.

## Compact (.jbb) and Sparse (.jbbp) Bundles

Since the streams are cleanly separated it's possible to speed-up the loading time by loading all 4 streams in parallel. In a _compact bundle_ all 4 streams are merged in a single file, while in a _sparse bundle_ each stream is written to a different file.

<table>
    <tr>
        <th>.jbb (Compact)</th>
        <th>.jbbp (Sparse)</th>
    </tr>
    <tr>
        <td>
            <table>
                <tr>
                    <td> <code>HT</code> Header</td>
                </tr>
                <tr>
                    <td> <code>S64</code> 64-Bit Stream</td>
                </tr>
                <tr>
                    <td> <code>S32</code> 32-Bit Stream</td>
                </tr>
                <tr>
                    <td> <code>PT</code> Profile IDs</td>
                </tr>
                <tr>
                    <td> <code>S16</code> 16-Bit Stream</td>
                </tr>
                <tr>
                    <td> <code>GT</code> Signature Table</td>
                </tr>
                <tr>
                    <td> <code>S8</code> 8-Bit Stream</td>
                </tr>
                <tr>
                    <td> <code>ST</code> String Table</td>
                </tr>
            </table>
        </td>
        <td>
            <table>
                <tr>
                    <th>*.jbbp</th>
                    <th>*_b16.jbbp</th>
                    <th>*_b32.jbbp</th>
                    <th>*_b64.jbbp</th>
                </tr>
                <tr>
                    <td> <code>HT</code> Header</td>
                    <td> <code>PT</code> Profile IDs</td>
                    <td rowspan="3"> <code>S32</code> 32-Bit Stream</td>
                    <td rowspan="3"> <code>S64</code> 64-Bit Stream</td>
                </tr>
                <tr>
                    <td> <code>S8</code> 8-Bit Stream</td>
                    <td> <code>S16</code> 16-Bit Stream</td>
                </tr>
                <tr>
                    <td> <code>ST</code> String Table</td>
                    <td> <code>GT</code> Signature Table</td>
                </tr>
            </table>
        </td>
    </tr>
</table>

## Header Structure

<table>
    <tr>
        <th>Offset</th>
        <th>+1</th>
        <th>+2</th>
        <th>+3</th>
        <th>+4</th>
    </tr>
    <tr>
        <th>0</th>
        <td colspan="2"> <code>magic</code> </td>
        <td colspan="2"> <code>profile_id</code> </td>
    </tr>
    <tr>
        <th>4</th>
        <td colspan="2"> <code>version</code> </td>
        <td colspan="2"> <code>profile_count</code> </td>
    </tr>
    <tr>
        <th>8</th>
        <td colspan="4"> <code>s64_length</code> </td>
    </tr>
    <tr>
        <th>12</th>
        <td colspan="4"> <code>s32_length</code> </td>
    </tr>
    <tr>
        <th>16</th>
        <td colspan="4"> <code>s16_length</code> </td>
    </tr>
    <tr>
        <th>20</th>
        <td colspan="4"> <code>s8_length</code> </td>
    </tr>
    <tr>
        <th>24</th>
        <td colspan="4"> <code>st_length</code> </td>
    </tr>
    <tr>
        <th>28</th>
        <td colspan="4"> <code>gt_length</code> </td>
    </tr>
</table>

The following fields are in the table:

* __magic__ : `magic` number is a 16-bit unsigned integer with value `0x4231`, so it's represented as `<31h,42h>` in machines with little-endian architecture or `<42h,31h>` in big-endian. It's therefore possible to detect incompatible endianess before loading the bundle. 
* __profile_id__: If only 1 profile is used in the bundle, this field contains the signature ID of the profile. If more than 1 profile are used, this field should be `0x00`.
* __version__: The version of the jbb encoder that created this bundle. 
* __profile_count__: The number of profiles in the bundle.
* __s64_length__: The length (in bytes) of the 64-bit stream.
* __s32_length__: The length (in bytes) of the 32-bit stream.
* __s16_length__: The length (in bytes) of the 16-bit stream.
* __s8_length__: The length (in bytes) of the 8-bit stream.
* __st_length__: The length (in bytes) of the string table.
* __gt_length__: The length (in bytes) of the signature table.


