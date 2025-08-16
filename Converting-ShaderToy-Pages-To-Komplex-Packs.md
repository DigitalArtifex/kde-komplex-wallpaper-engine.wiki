## ShaderToy Overview
<img alt="Screenshot_20250812_212205" src="https://github.com/user-attachments/assets/484f48b3-1f46-4d57-a5aa-2b51a81b5d0d" />

[ShaderToy](http://www.shadertoy.com) is a wonderful site that gives people a sandbox to create, share and view all types of shaders from the simple to the complex. This Wiki Page teaches you how to convert one of these entries into a wallpaper package for the Komplex Engine. We will be using [deadly_halftones](https://www.shadertoy.com/view/MddcRr) as an example.

Start by creating a new folder with the name of the shader pack and create an empty `pack.json` file we will be filling out later.
```console
mkdir ~/deadly_halftones
cd ~/deadly_halftones
touch pack.json
```

### Buffers
<img alt="Screenshot_20250812_212513" src="https://github.com/user-attachments/assets/7771b47a-5603-43de-8d35-c18da651528d" />

Buffers are additional shader source files that are to be compiled. These are located at the top of the ShaderToy editor and are labelled `Buffer A`, `Buffer B`, `Buffer C`, `Buffer D`, `Common` and `Image`. Each of these tabs will need to be saved to `pack_root/shaders` as their respective name on ShaderToy, with a `.frag` extension. This name is case sensitive. The `Common` file will automatically be appended to each buffer, and will not be in the output directory.

For the deadly_halftones example, the directory structure should be
```bash
deadly_halftones
├── pack.json
└── shaders
    ├── Buffer A.frag
    ├── Buffer B.frag
    ├── Common.frag
    └── Image.frag
```

### Channels
<img alt="Screenshot_20250812_212409" src="https://github.com/user-attachments/assets/bd5f10cc-6b91-47e6-bf72-2884ca01dae4" />

Each buffer can have up to 4 buffer channels. These are located at the bottom of the editor, and are labelled `iChannel0`, `iChannel1`, `iChannel2` and `iChannel3`. Make note of which channel is what as you will need to describe it in the `pack.json` file. For detailed information on how to create a `pack.json` file, please visit [Creating Komplex Wallpaper Packs](https://github.com/DigitalArtifex/kde-komplex-wallpaper-engine/wiki/Creating-Komplex-Wallpaper-Packs)

The example for `deadly_halftones` looks like this. The audio channel has been omitted
```json
{
    "author": "Julien Vergnaud @duvengar-2018",
    "name": "deadly_halftones",
    "version": "1.0.0",
    "description": "",
    "license": "CC BY-NC-SA 3.0",
    "engine": "shadertoys",
    "id": "MddcRr",

    "source": "./shaders/Image.frag.qsb",
    "speed": 0.14,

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
> [!IMPORTANT]
> Some shader buffers may list themselves as a dependency. This is called a recursive dependency or a recursive frame buffer. In order to accomplish this, you would set the channel property `frame_buffer_channel` to the respective channel number (0-3) that the recursion takes place. For example, a shader's `Buffer A` may list `Buffer A` as the `iChannel1` source. In this case, you would set `frameBufferChannel` to `1`

## Compiling

Once you have converted the ShaderToy entry into a source package, it will need to be compiled for use with Qt6. A tool has been provided to make this easier and should be downloaded. You will also need the `qsb` program supplied by Qt. QSB can be obtained from either the `Qt Maintenance Tool` or through your distribution's repo package that supplies the Qt Shader Tools. The script assumes it is located at `/usr/lib/qt6/bin/qsb` but can be changed with the `-q` flag of `ShaderToyProcessor.py`

```console
cd ~/
python /path/to/ShaderToyProcessor.py -i deadly_halftones -o build/
```

## Using

Now that the package has been compiled, it is ready to be used! Simply go into your wallpaper settings, select `Komplex Wallpaper Engine`, set the engine mode to `Komplex` and import the `pack.json`!
<img alt="Screenshot_20250812_222440" src="https://github.com/user-attachments/assets/05ed285f-6578-4657-a746-2c4a1ef883a2" />
