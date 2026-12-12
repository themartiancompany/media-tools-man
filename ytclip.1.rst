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
ytclip
===============

-----------------------------------------
ytclip
-----------------------------------------
:Version: ytclip |version|
:Manual section: 1


Synopsis
========

ytclip *[option]* *input-url* ( *clip-start* *clip-length* *out-file* )


Description
===========

Cuts clips from video URL parsed by the yt-dlp program (downloader for popular video platforms like YouTube).


Arguments
==========

* *clip-start*

  Seconds from the start at which the clip cut operation should start.
  Defaults to '${clip_start}'.

* *clip-length*

  Seconds the clip should be long.
  Defaults to '${clip_length}'.

* *out-file*

  Output file path. Defaults to '${out_file}'.


Options
========

-h, --help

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

* :man:`crop`

  Crop videos.

* :man:`hflip`

  Horizontally flips a media file.

* :man:`mediaclip`

  Cuts media files.

* :man:`mediasplit`

  Splits media files.

* :man:`mkmedia`

  Combines an audio and video file.

* :man: `mktimepad`

  Adds a black time padding to a media file.

* :man:`subadd`

  Adds subtitles to a video file.

* :man: `txt2pic`

  Converts text to a picture.

* :man: `volumechange`

  Changes volume of a media file.

.. include:: variables.rst
