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


============================
mkmedia
============================

------------------------------------------------------------------
Make media
------------------------------------------------------------------
:Version: mkmedia |version|
:Manual section: 1


Synopsis
========

mkmedia *[options]* *out-video* *in-audio* *in-video*


Description
===========

Combines an audio and video file


Options
=======

-m                   Audio mode ('replace', 'overlap').
-e                   Whether to encode the resulting video
                     or use encoder from input media.
-h                   This message.
-v                   Enable verbose output

Bugs
====

https://github.com/themartiancompany/media-tools/-/issues


Copyright
=========

Copyright Pellegrino Prevete. AGPL-3.0.


See also
========

* audiopic2vid
* mkslideshow

.. include:: variables.rst
