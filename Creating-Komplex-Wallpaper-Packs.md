## Shader Pack Basics
Komplex Wallpaper Packs are intended to be self contained packages that contain the images, shaders, videos or other channel data they are supposed to use. They use a simple JSON file to describe how the channel data connects to each other and back to the main shader. Let's take a look at the example provided in `tools/src/deadly_halftones`, which is a [ShaderToy entry](https://www.shadertoy.com/view/MddcRr) by Julien Vergnaud that has been converted for use with Komplex.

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

#### Example from `tools/src/deadly_halftones/pack.json`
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
| Type | Value |
| :---- | :---- |
| Image | 0 |
| Video | 1 |
| Shader | 2 |
| CubeMap | 3 |
| Audio | 4 |

### Optional Attributes
| Attribute | Description |
| :---- | :---- |
| `channel0` | JSON channel object describing the channel's first buffer type and source |
| `channel1` | JSON channel object describing the channel's second buffer type and source |
| `channel2` | JSON channel object describing the channel's third buffer type and source |
| `channel3` | JSON channel object describing the channel's final buffer type and source |
| `frameBufferChannel` | Integer (0-3) of the channel to pass the recursive frame buffer to |
| `invert` | Boolean for vertically inverting the channel buffer
| `mouse_scale` | The scale at which mouse movements are sent to the shader. A lower number means a slower reaction to mouse positioning. |
| `resolution_x` | The resolution (width) to render the channel at. Leave blank to use screen width |
| `resolution_y` | The resolution (height) to render the channel at. Leave blank to use screen height |
| `resolution_scale` | The scale to use when calculating render resolution |
| `time_scale` | The speed of the shader, relative to the main shader speed |

#### Example from `tools/src/deadly_halftones/pack.json`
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
