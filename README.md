# haven-cores-releases

Built emulator cores that the [Haven](https://github.com/iaregoosedev/haven) Android launcher
downloads the first time a game needs one. Layout: `<core>/<version>/<abi>.zip`, each zip holding
one `haven_<core>_libretro_android.so`.

| Core | What it is | Licence |
| --- | --- | --- |
| `gba` | Game Boy Advance, solo or two games joined by a link cable. Built from [mgba-splitscreen](https://github.com/Spuds0588/mgba-splitscreen) (commit a8cb708), on [mGBA](https://mgba.io), with Haven's changes. | MPL-2.0 |

## Source

These are built from Haven's haven-cores repo. Each core is its upstream project's source plus a
few small changes, described in that core's `HAVEN.md`. The upstream source is at the links above.
For the exact source of any build here, including Haven's changes, open an issue on this repo and
it will be provided under the core's licence.
