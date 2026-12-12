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

============================
subadd
============================

------------------------------------------------------------------
Make subadd
------------------------------------------------------------------
:Version: subadd |version|
:Manual section: 1


Synopsis
========

subadd *[options]* *sub-file* *in-file* *out-file*


Description
===========

Adds subtitles to a video file.


Arguments
==========

* *sub-file*

  The input subtitle file. It can be an *.srt* file or
  any other format supported by :man:`ffmpeg`.

* *in-file*

  The input video file to which add subtitles.

* *out-file*

  The output file with the attached subtitles.

Options
=======

-m sub-mode, --sub-mode mode

   Subtitles mode. It can be *hard* or *soft*.
   Option *hard* it will impress the subtitles
   on the video track, *soft* will attach the
   subtitle file to the video container without
   altering the video track.


-h, --help

  Display command help.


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

  Cut media files.

* :man:`mkmedia`

  Combines an audio and video file.

* :man: `mktimepad`

  Adds a black time padding to a media file.

* :man: `txt2pic`

  Converts text to a picture.

* :man: `volumechange`

  Changes volume of a media file.

* :man: `ytclip`

  Cuts clips from video URL parsed by the yt-dlp program (downloader for popular video platforms like YouTube).

.. include:: variables.rst
