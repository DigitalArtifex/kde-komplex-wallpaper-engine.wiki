## Shader Pack Basics
Komplex Wallpaper Packs are intended to be self contained packages that contain the images, shaders, videos or other channel data they are supposed to use. They use a simple JSON file to describe how the channel data connects to each other and back to the main shader. Let's take a look at the example provided in `tools/packsrc/deadly_halftones`, which is a [ShaderToy entry](https://www.shadertoy.com/view/MddcRr) by Julien Vergnaud that has been converted for use with Komplex.

## Metadata
The metadata tells the engine (and the end-user*) who created the shader pack, what version it is and gives a short description. 

| Attribute | Description |
| :---- | :---- |
| `author` | Author's name |
| `engine` | Not currently used, but this should be either `komplex` or `shadertoy` if it came from [ShaderToy](http://www.shadertoy.com) |
| `description` | A short description of the shader pack |
| `id` | Randomly generated UUID or the ShaderToy ID |
| `license` | The short-form of the shader's license |
| `name` | The name of the shader pack |
| `source` | The source file of the main shader. See `Channel Construction` for more info |
| `speed` | The speed of the main shader, relative to the user's settings
| `version` | The version of the shader pack (for future use) |

#### Example
```json 
{
    "author": "Julien Vergnaud @duvengar-2018",
    "name": "deadly_halftones",
    "version": "1.0.0",
    "description": "Imported from ShaderToy",
    "license": "CC BY-NC-SA 3.0",
    "engine": "shadertoy",
    "id": "MddcRr",
    "source": "./shaders/Image.frag.qsb",
```

## Channel Construction
Shader channels are the data buffers that are sent to another shader or the main shader. The `channel object` describes the channel's source, type and optional attributes such as resolution and time scale. Each shader channel can have up to 4 shader channels, by setting the attributes `channel0-3`. This allows for infinitely complex shader arrangements, only limited by your imagination and hardware.

### Required Attributes
| Attribute | Description |
| :---- | :---- |
| `source` | The source file of the main shader. This should can be an absolute path, but should use one of the source wildcards.
| `type` | The shader source type value (See below)

### Source Wildcards
| Wildcard | Description |
| :---- | :---- |
| `./` | Denotes the path is relative to the location of the shader pack's root directory
| `$/` | Denotes the path is relative to Komplex's default data.

### Type Values
<table>
<th>
  Type
</th>
<th width=200>
  Value
</th>

<!-- IMAGE -->
<tr>
<td>

  `Image`

</td>
<td>

```_js 
0 
```

</td>
</tr>

<!-- VIDEO -->
<tr>
<td>

  `Video`

</td>
<td>

```_js 
1
```

</td>
</tr>

<!-- SHADER -->
<tr>
<td>

  `Shader`

</td>
<td>

```_js 
2
```

</td>
</tr>

<!-- CUBEMAPS -->
<tr>
<td>

  `Cubemap`

</td>
<td>

```_js 
3
```

</td>
</tr>

<!-- AUDIO -->
<tr>
<td>

  `Audio`

</td>
<td>

```_js 
4
```

</td>
</tr>
</table>

### Optional Attributes
<table>
<th>
  Attribute
</th>
<th>
  Description
</th>
<th width=200>
  Default
</th>

<!-- CHANNEL0 -->
<tr>
<td>

  `channel0`

</td>
<td>
JSON channel object describing the channel's first input type and source
</td>
<td>

```_js 
undefined 
```

</td>
</tr>

<!-- CHANNEL1 -->
<tr>
<td>

  `channel1`

</td>
<td>
JSON channel object describing the channel's second input type and source
</td>
<td>

```_js 
undefined 
```

</td>
</tr>

<!-- CHANNEL2 -->
<tr>
<td>

  `channel2`

</td>
<td>
JSON channel object describing the channel's third input type and source
</td>
<td>

```_js 
undefined 
```

</td>
</tr>

<!-- CHANNEL3 -->
<tr>
<td>

  `channel3`

</td>
<td>
JSON channel object describing the channel's fourth input type and source
</td>
<td>

```_js 
undefined 
```

</td>
</tr>

<!-- FRAMEBUFFER -->
<tr>
<td>

  `frame_buffer_channel`

</td>
<td>
Integer (0-3) of the channel to pass the recursive frame buffer to
</td>
<td>

```_js 
-1 
```

</td>
</tr>

<!-- TEXTUREMIRRORING -->
<tr>
<td>

  `format`

</td>
<td>
Format of the texture/sampler
</td>
<td>

```_js 
"RGB8A"
```

</td>
</tr>

<!-- INVERT -->
<tr>
<td>

  `invert`

</td>
<td>
Boolean for vertically inverting the channel buffer
</td>
<td>

```_js 
false
```

</td>
</tr>

<!-- INVERT -->
<tr>
<td>

  `mouse_scale`

</td>
<td>
The scale at which mouse movements are sent to the shader. A lower number means a slower reaction to mouse positioning.
</td>
<td>

```_js 
1.0
```

</td>
</tr>

<!-- RESOLUTIONX -->
<tr>
<td>

  `resolution_x`

</td>
<td>
The resolution (width) to render the channel at.
</td>
<td>

```_js 
Screen.width
```

</td>
</tr>

<!-- RESOLUTIONY -->
<tr>
<td>

  `resolution_y`

</td>
<td>
The resolution (width) to render the channel at.
</td>
<td>

```_js 
Screen.height
```

</td>
</tr>

<!-- RESOLUTIONSCALE -->
<tr>
<td>

  `resolution_scale`

</td>
<td>
The resolution (width) to render the channel at.
</td>
<td>

```_js 
1.0
```

</td>
</tr>

<!-- TIMESCALE -->
<tr>
<td>

  `time_scale`

</td>
<td>
The speed of the shader, relative to the main shader speed
</td>
<td>

```_js 
1.0
```

</td>
</tr>

<!-- TEXTUREMIRRORING -->
<tr>
<td>

  `texture_mirroring`

</td>
<td>
How the generated OpenGL texture should be mirrored.
</td>
<td>

```_js 
"MirrorVertically"
```

</td>
</tr>

<!-- WRAPMODE -->
<tr>
<td>

  `wrap_mode`

</td>
<td>
Texture wrapping mode
</td>
<td>

```_js 
"Repeat"
```

</td>
</tr>

</table>

### Format Values
<table>
<th>
  Format
</th>
<th width=200>
  Value
</th>

<!-- RGB8A -->
<tr>
<td>

  `RGB8A`

</td>
<td>

```_js 
"RGB8A"
```

</td>
</tr>

<!-- RGBA16F -->
<tr>
<td>

  `RGBA16F`

</td>
<td>

```_js 
"RGBA16F"
```

</td>
</tr>

<!-- RGBA32F -->
<tr>
<td>

  `RGBA32F`

</td>
<td>

```_js 
"RGBA32F"
```

</td>
</tr>
</table>

### Texture Mirroring Values
<table>
<th>
  Mirroring
</th>
<th width=200>
  Value
</th>

<!-- MirrorVertically -->
<tr>
<td>

  `Mirror Vertically`

</td>
<td>

```_js 
"MirrorVertically"
```

</td>
</tr>

<!-- MirrorHorizontally -->
<tr>
<td>

  `Mirror Horizontally`

</td>
<td>

```_js 
"MirrorHorizontally"
```

</td>
</tr>

<!-- NoMirroring -->
<tr>
<td>

  `No Mirroring`

</td>
<td>

```_js 
"NoMirroring"
```

</td>
</tr>
</table>

### Texture Repeat Values
<table>
<th>
  Repeat Method
</th>
<th width=200>
  Value
</th>

<!-- ClampToEdge -->
<tr>
<td>

  `Clamp Vertically & Horizontally`

</td>
<td>

```_js 
"ClampToEdge"
```

</td>
</tr>

<!-- RepeatVertically -->
<tr>
<td>

  `Repeat Vertically, Clamp Horizontally`

</td>
<td>

```_js 
"RepeatVertically"
```

</td>
</tr>

<!-- RepeatHorizontally -->
<tr>
<td>

  `Repeat Horizontally, Clamp Vertically`

</td>
<td>

```_js 
"RepeatHorizontally"
```

</td>
</tr>

<!-- Repeat -->
<tr>
<td>

  `Repeat vertically & horizontally`

</td>
<td>

```_js 
"Repeat"
```

</td>
</tr>
</table>

#### Example
```json 
    "channel0":
    {
        "type": 2,
        "source": "./shaders/Buffer B.frag.qsb",

        "resolution_x": 1920,
        "resolution_y": 1080,
        "resolution_scale": 1.0,
        "time_scale": 1.0,
        "mouse_scale": 1.0,

        "channel0":
        {
            "type": 2,
            "source": "./shaders/Buffer A.frag.qsb",

            "resolution_x": 1920,
            "resolution_y": 1080,
            "resolution_scale": 1.0,
            "time_scale": 1.0,
            "mouse_scale": 1.0
        }
    }
}
```

## Main Channel Buffers
Channel buffers work almost the same as channels except with 3 key differences:
1) They can only be applied to the main channel
2) They can be referenced as the channel input of other channels and buffers
3) The type is assumed to be a shader, so it is not required to list it unless you are using another channel type

Like root channels, the channel buffers are limited to 4 instances - `bufferA`, `bufferB`, `bufferC` and `bufferD`. If you would like to reference them as the input of another channel, you would set the appropriate channel input to a string of the buffer's name, surrounded by `{}`

#### Example
```json
{
    "author": "XorDev",
    "name": "Speak [470]",
    "version": "1.0.0",
    "description": "",
    "license": "CC BY-NC-SA 3.0",
    "engine": "shadertoy",
    "id": "4tByz3",
    "tags": [
        "reactive",
        "color",
        "space",
        "glow",
        "golf"
    ],

    "source": "./shaders/Image.frag.qsb",
    "speed": 1,

    "bufferA":
    {
        "source": "./shaders/Buffer A.frag.qsb",
        "frame_buffer_channel": 0,

        "channel1":
        {
            "type": 4,
            "invert": false
        }
    },

    "channel0": "{bufferA}"
}
```
