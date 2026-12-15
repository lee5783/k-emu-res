# k-emu-res

Cover images for the K-EMU emulator app, one JPG per game, in two sizes. The K-EMU cover API
links to these files through `raw.githubusercontent.com` URLs pinned to a commit of this
repository.

## Layout

```
covers/
└── nes/
    ├── originals/<name>.jpg      full size, JPEG quality 85
    └── thumbnails/<name>.jpg     longest side at most 320 px, JPEG quality 80
```

- Every file is a JPG in sRGB with three channels and no metadata.
- Transparent areas of the source images are flattened onto white.
- Originals keep the pixel size of the source image. Thumbnails keep the aspect ratio and are
  never enlarged.
- There is no manifest. The file name is the game name, and readers take width, height and format
  from the files themselves.

## Naming

The name is the file name used by `libretro-thumbnails` with `.png` replaced by `.jpg`. The
original and the thumbnail of a game have the same name, for example:

```
covers/nes/originals/10 Yard Fight (1985-08-30)(Irem)(JP).jpg
covers/nes/thumbnails/10 Yard Fight (1985-08-30)(Irem)(JP).jpg
```

## Regenerating

The images are produced by a script in the private K-EMU server repository. It reads the
libretro-thumbnails PNG folder and its `boxarts.json`, writes only the images whose source changed,
never deletes files, and has a `--verify` mode that checks every file against its source.

## Credit and notice

The NES box art comes from
[libretro-thumbnails](https://github.com/libretro-thumbnails/Nintendo_-_Nintendo_Entertainment_System)
(`Named_Boxarts`, commit `a1f028d118bf78a748e386400ab205711361bfd3`), converted to JPG here; the
thumbnails are also resized.

libretro-thumbnails publishes no licence for these images, so this repository grants none either.
The box art belongs to its publishers and is included only to identify the games. If you own a
cover and want it removed, open an issue in this repository and it will be taken out.
