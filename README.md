# MeshMarvel MoCap <br>

MeshMarvel MoCap is a Blender add-on for markerless motion capture using Google’s [Mediapipe](https://google.github.io/mediapipe/), derived from [BlendArMocap](https://cgtinker.github.io/BlendArMocap/). The main goal of the add-on is to efficiently transfer the generated detection results to rigs.<br>

For more information, please refer to the [BlendArMocap documentation](https://cgtinker.github.io/BlendArMocap/), on which this project is based.
### Features
- Detection of [Mediapipe](https://google.github.io/mediapipe/) detection results in stream or video
    - Calculation of rotations for mediapipe data
- Import of [Freemocap](https://freemocap.org) mediapipe session data
- Transfer tracking data to rigs and generate new transfer configurations
  - currently, officially supports the transfer to generated [rifigy rigs](https://docs.blender.org/manual/en/latest/addons/rigging/rigify/index.html)


### Mediapipe Detection

Run Mediapipe within Blender to detect pose, hand, face or holistic features.
MeshMarvel MoCap calculates rotation data based on the detection results at runtime to drive rigs.<br>

**Caution:** Requires external dependencies which can be installed via the add-on preferences with elevated privileges.


### Planned 3D Human Reconstruction pipelines

Following the accompanying research paper, MeshMarvel MoCap is planned to combine motion capture with 3D human reconstruction:
- **Body mesh (PIFuHD):** reconstructs a full body mesh from a single image. Intended to run with Blender 3.4 and Python 3.11.
- **Face mesh (3DDFA v2):** reconstructs a face mesh using ONNX models.

These pipelines are not implemented in this repository yet. The external models must be installed separately.


### Changes in MeshMarvel MoCap

We forked BlendArMocap to build MeshMarvel MoCap on top of its Mediapipe detection and rig transfer work. Our changes so far:
- **Renamed the add-on** to MeshMarvel MoCap in the Blender add-on info, the internal add-on name and the documentation project title.
- **Aligned detection defaults with our research paper:** the pose detector's default minimum detection confidence is now 0.5 (previously 0.7), and the add-on preferences default was updated to match.
- **Clarified UI labels:** the confidence property is labelled "Detection Confidence" (it was "Min Tracking Confidence"), and the key step property description now gives recommended values per detection type.
- **Fixed a JSON loading bug:** unsupported JSON root types previously hit `assert TypeError`, which never raised. They now raise a `TypeError` that names the file and type.
- **Attribution:** the original author, Denys Hsu (cgtinker), is credited throughout this project, and BlendArMocap remains the basis for the detection and transfer code.


### Freemocap import

[Freemocap](https://freemocap.org) session data can be saved in a `session folder` which then can be imported using MeshMarvel MoCap.
To import session data to blender, set the path to the session directory and press the import button.


### Transfer

Currently there's a preset configuration to transfer detection results to generated humanoid [rifigy rigs](https://docs.blender.org/manual/en/latest/addons/rigging/rigify/index.html).
To transfer, just select the generated humaniod rig as transfer target and press the `Transfer` Button.
The transfer is based on mapping objects which you can modify. The modifications you can save as own configurations.<br>

You'll find the mapping objects in the collections generated while tracking such as `cgt_HANDS`.
Mapping instructions are stored as object properties and can be modified in the `object data properties` panel (where the constraints live).
Here the concept of mapping objects:

````
mapping_object: object with instructions and constraints
driver_object: generated driver based on instructions
target_object: copies values from driver_object via constraints
````

If you happen to create a configuration to support another rig, feel free to send it to the original author, Denys Hsu (cgtinker), via hello@cgtinker.com for sharing.<br>


# License
    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.

    You should have received a copy of the GNU General Public License
    along with this program.  If not, see <http://www.gnu.org/licenses/>.

Copyright (C) Denys Hsu - cgtinker, cgtinker.com, hello@cgtinker.com
Modifications Copyright (C) 2026 AnshumanGiramkar


<br><br>
For tutorials regarding the original BlendArMocap tools, the original author, Denys Hsu (cgtinker), has a [YouTube-Channel](https://www.youtube.com/user/MrSerAdos).
To support the original author, you can become a [Patreon](https://www.patreon.com/cgtinker).

