..
   SPDX-License-Identifier: AGPL-3.0-or-later

   -------------------------------------------------------
   Copyright © 2024, 2025, 2026
               Pellegrino Prevete

   All rights reserved
   -------------------------------------------------------

   This program is free software: you can redistribute it
   and/or modify it under the terms of the
   GNU Affero General Public License as published by
   the Free Software Foundation, either version 3 of the
   License, or (at your option) any later version.

   This program is distributed in the hope that it will
   be useful, but WITHOUT ANY WARRANTY; without even the
   implied warranty of MERCHANTABILITY or FITNESS FOR A
   PARTICULAR PURPOSE.
   See the GNU Affero General Public License
   for more details.

   You should have received a copy of the
   GNU Affero General Public License
   along with this program.
   If not, see <https://www.gnu.org/licenses/>.

.. role:: man(strong)

===============
txt2pic
===============

-----------------------------------------
txt2pic
-----------------------------------------
:Version: txt2pic |version|
:Manual section: 1


Synopsis
========

txt2pic *[option]* *out-pic* *[in-txt]*


Description
===========

Converts text to a picture.


Arguments
==========

* *in-file*

  The input file.

* *volume-scale*

  The desired volume scale as percentage from current volume.

* *out-file*

  The output file path. If not given will write the new
  file as same input file name plus '.*percentage*.volume'.

Options
========

-f encoding-format, --encoding-format format

  Encoding format. It can be 'base64' and defaults
  to 'base64'.

-c, --color

   Displays color output.

-h, --help

   Displays help.


-v, --verbose

   Enables verbose output.


Bugs
====

https://github.com/themartiancompany/media-tools/-/issues

Copyright
=========

Copyright Pellegrino Prevete. AGPL-3.0.

See also
========

* :man:`audiopic2vid`, :man:`mkslideshow`

  Creates slideshow with sound.

* :man:`audioverlap`

  Overlays audio media files.

* :man:`crop`

  Crop videos.

* :man:`hflip`

  Horizontally flips a media file.

* :man:`mediaclip`

  Cut media files.

* :man:`mediasplit`

  Splits media files.

* :man:`mkmedia`

  Combines an audio and video file.

* :man: `mktimepad`

  Adds a black time padding to a media file.

* :man: `volumechange`

  Changes volume of a media file.

* :man: `ytclip`

  Cuts clips from video URL parsed by the yt-dlp program (downloader for popular video platforms like YouTube).

.. include:: variables.rst
