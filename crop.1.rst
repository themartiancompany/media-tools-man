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
crop
===============

-----------------------------------------
Crops videos
-----------------------------------------
:Version: crop |version|
:Manual section: 1


Synopsis
========

crop *[option]* *input-video* *output-video* ( *box-x* *box-y* *box-width* *box-height* )


Description
===========

Crop videos.

Arguments
==========

* *box-x*

  Box left upper vertex x position.
  Defaults to 0 (left upper corner).


* *box-y*

  Box left upper vertex y position.
  Defaults to 0 (left upper corner).

* *box-width*

  Box width in pixel.
  Defaults to half of the input video.

* *box-height*

  Box height in pixel.
  Defaults to half of the input video.


Options
========

-s, --out-stdout

  Outputs to stdout.


-c, --color,

  Display color output.


-h, --help,

  Display help message.


-v, --verbose
     
  Enable verbose output.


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

* :man:`hflip`

  Horizontally flips a media file.

* :man:`mediaclip`

  Cut media files.

* :man:`mediasplit`

  Splits media files.

* :man:`mkmedia`

  Combines an audio and video file.

* :man:`mktimepad`

  Adds a black time padding to a media file.

* :man:`subadd`

  Adds subtitles to a video file.

* :man: `txt2pic`

  Converts text to a picture.

* :man: `volumechange`

  Changes volume of a media file.

* :man: `ytclip`

  Cuts clips from video URL parsed by the yt-dlp program (downloader for popular video platforms like YouTube).

.. include:: variables.rst
