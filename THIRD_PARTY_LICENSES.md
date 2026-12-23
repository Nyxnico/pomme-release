# Third-Party Licenses

## Inspirateur/binary-greedy-meshing

This project includes portions of code taken and modified from binary-greedy-meshing.

Source: <https://github.com/Inspirateur/binary-greedy-meshing>

License: MIT

Copyright (c) 2024 Teo Orthlieb

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## ash-rs/ash

This project includes portions of code taken from the Ash project.

Source: <https://github.com/ash-rs/ash>

License: MIT 

Copyright (c) 2016 ASH

Permission is hereby granted, free of charge, to any
person obtaining a copy of this software and associated
documentation files (the "Software"), to deal in the
Software without restriction, including without
limitation the rights to use, copy, modify, merge,
publish, distribute, sublicense, and/or sell copies of
the Software, and to permit persons to whom the Software
is furnished to do so, subject to the following
conditions:

The above copyright notice and this permission notice
shall be included in all copies or substantial portions
of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF
ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED
TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A
PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT
SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR
IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.

## Traverse-Research/gpu-allocator

This project includes `pomme-gpu-allocator`, a modified port of gpu-allocator
adapted for use with the pyronyx Vulkan bindings.

Source: <https://github.com/Traverse-Research/gpu-allocator>

License: MIT 

Copyright (c) 2021 Traverse Research B.V.
Copyright (c) 2026 Arsenii Nepeyvoda (arse09)

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Steel-Foundation/SteelMC

`pomme-singleplayer` links SteelMC, vendored as the `third_party/SteelMC`
submodule, to run singleplayer worlds inside the client. Because SteelMC is
AGPL-3.0-or-later, `pomme-singleplayer` is too; GPLv3 section 13 permits the
combination with the GPL-3.0-or-later client. Builds with
`--no-default-features` do not include it.

Source: <https://github.com/Steel-Foundation/SteelMC>

License: AGPL-3.0-or-later. Full text at
[SteelMC/LICENSE](https://github.com/Steel-Foundation/SteelMC/blob/88e6e2599f939060577eea248aece80ae82b10d4/LICENSE)
(the submodule's pinned commit).

## kcat/openal-soft

Release binaries embed, and the `just client-dev` / `client-build` /
`client-release` recipes stage next to dev binaries, the unmodified OpenAL Soft
native library shipped with Minecraft 26.2's LWJGL natives. A release unpacks
it with its licence and notice into Pomme's data folder (`natives/`) to load
it, and loads a build placed next to its executable instead. The LWJGL release,
jar member and checksum are recorded in
`pomme-client/third-party/openal-natives.txt`.

Source: <https://github.com/kcat/openal-soft>

License: GNU Library General Public License version 2. Full text at
[pomme-client/third-party/OpenAL-Soft-LICENSE.txt](./pomme-client/third-party/OpenAL-Soft-LICENSE.txt),
with the bundling notice in
[pomme-client/third-party/OpenAL-Soft-NOTICE.txt](./pomme-client/third-party/OpenAL-Soft-NOTICE.txt).

## DCNick3/unsafe-libopus

`pomme-voice` links libopus transpiled to Rust, vendored in
`third_party/unsafe-libopus` without its tests. In `src/silk/PLC.rs` and
`src/silk/CNG.rs`, where it makes up lost packets, the least 16-bit sample is
`-0x8000` instead of `0x8000`, which turned all of them into the loudest one.

Source: <https://github.com/DCNick3/unsafe-libopus>

License: BSD-3-Clause. Full text at
[third_party/unsafe-libopus/LICENSE](./third_party/unsafe-libopus/LICENSE).

## KhronosGroup/MoltenVK and KhronosGroup/Vulkan-Loader

macOS releases bundle the unmodified MoltenVK library (`libMoltenVK.dylib`, its
`MoltenVK_icd.json`) and Vulkan loader (`libvulkan.1.dylib`) from the Vulkan
SDK, since macOS has no system Vulkan.

Source: <https://github.com/KhronosGroup/MoltenVK>,
<https://github.com/KhronosGroup/Vulkan-Loader>

License: Apache-2.0 (the loader's few other files are under more permissive
licenses, as its `LICENSE.txt` notes).

## AppImage/type2-runtime

Linux AppImages start through the unmodified AppImage type 2 runtime, which
statically links its FUSE and SquashFS dependencies under their own licenses.

Source: <https://github.com/AppImage/type2-runtime>

License: MIT.

## azalea-rs/azalea

`pomme-block`'s `BlockState`, a block state id, began as azalea-block's type of
the same name. The crate is distributed under Pomme's own licence, with
azalea's notice kept below for the code that came from it. No azalea crate is a
dependency.

Source: <https://github.com/azalea-rs/azalea>

License: MIT

Copyright (c) 2022 mat

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## The mods panel's fonts

`pomme-client/src/renderer/fonts/mods` holds the fonts the mods panel is set
in, each cut down to the glyphs it uses:

- `Roboto-Light.ttf`, `Roboto-Regular.ttf` and `Roboto-Bold.ttf`, from Roboto.
  Copyright 2011 Google Inc. All Rights Reserved. License: Apache-2.0, full
  text at <https://www.apache.org/licenses/LICENSE-2.0>.
- `logo-light.ttf` and `logo-bold.ttf`, renamed "Pomme Logo Light" and "Pomme
  Logo Bold", from Raleway. Copyright (c) 2010 - 2013, Matt McInerney
  (matt@pixelspread.com), Pablo Impallari (impallari@gmail.com), Rodrigo
  Fuenzalida (hello@rfuenzalida.com) with Reserved Font Name "Raleway".
  License: OFL-1.1, below.
- `icons.ttf`, renamed "Pomme Mods Icons", from Font Awesome 6 Free
  (<https://fontawesome.com>). Copyright (c) Font Awesome, with Reserved Font
  Name "Font Awesome". License: OFL-1.1, below.

```text
-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font
creation efforts of academic and linguistic communities, and to
provide a free and open framework in which fonts may be shared and
improved in partnership with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded,
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply to
any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software
components as distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to,
deleting, or substituting -- in part or in whole -- any of the
components of the Original Version, by changing formats or by porting
the Font Software to a new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed,
modify, redistribute, and sell modified and unmodified copies of the
Font Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components, in
Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the
corresponding Copyright Holder. This restriction only applies to the
primary font name as presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created using
the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```
