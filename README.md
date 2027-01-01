[comment]: <> (SPDX-License-Identifier: AGPL-3.0)

[comment]: <> (------------------------------------------------------)
[comment]: <> (Copyright © 2024, 2025, 2026  Pellegrino Prevete)
[comment]: <> (All rights reserved)
[comment]: <> (------------------------------------------------------)

[comment]: <> (This program is free software: you can redistribute)
[comment]: <> (it and/or modify it under the terms of the GNU Affero)
[comment]: <> (General Public License as published by the Free)
[comment]: <> (Software Foundation, either version 3 of the License.)

[comment]: <> (This program is distributed in the hope that it will be)
[comment]: <> (useful, but WITHOUT ANY WARRANTY; without even the)
[comment]: <> (implied warranty of MERCHANTABILITY or FITNESS FOR)
[comment]: <> (A PARTICULAR PURPOSE. See the)
[comment]: <> (See the GNU Affero General Public License for)
[comment]: <> (more details.)

[comment]: <> (You should have received a copy of the GNU Affero)
[comment]: <> (General Public License along with this program.)
[comment]: <> (If not, see <https://www.gnu.org/licenses/>.)

# `mksitemap`

A program to create an XML sitemap which maps HTML files in
a directory tree to web pages addresses under a domain.

It uses the
[Crash Bash](
  https://github.com/themartiancompany/crash-bash)
library and the `find` command from `findutils`.

## Installation

The program in this source repository
can be installed from source using GNU Make.

```bash
make \
  install
```

The program has been officially published
on the the uncensorable
[Ur](
  https://ur.humaninstrumentalityproject.org)
user repository and application store as
`mksitemap`.
The source code is published on the
[Ethereum Virtual Machine File System](
  https://evmfs.humaninstrumentalityproject.org)
so it can't possibly be taken down.

To install it from there just type

```bash
ur \
  mksitemap
```

A censorable HTTP Github mirror of the recipe published there,
containing a full list of the software dependencies needed to run the
tools is hosted on
[mksitemap-ur](
  https://github.com/themartiancompany/mksitemap-ur).

Be aware the mirror could go offline any time as Github and more
in general all HTTP resources are inherently unstable and censorable.

An `npm`-compatible package wrapper has been published on the
[NPM Registry](
  https://npmjs.com) as
[`mksitemap.js`](
  https://npmjs.com/package/mksitemap.js).

## License

This program is released by Pellegrino Prevete under the terms of the
[GNU Affero General Public License version 3](
  COPYING).

- [Authors](
    AUTHORS.rst)
