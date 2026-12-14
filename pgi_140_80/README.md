# pgi_140_80 — URDF

| file | what |
|---|---|
| `pgi_140_80.urdf` | DH-Robotics PGI-140-80 parallel gripper as boxes: 4 links, 3 joints, 1 mimic |

The model is written for collision checking and is not DH's URDF. Each box is the bounding box of a part of DH's own meshes, so the model is never smaller than the gripper.

`base`'s origin is the centre of the mounting face, z towards the fingers.

`finger1_joint` is how far each finger is from closed, in metres: 0 closed, 0.04 open (80 mm between the fingers). `finger2_joint` mimics it: `finger2_joint` = 1 × `finger1_joint` + 0.

Fixed tool-centre link: `tcp`, between the fingertips' pads at mid height, 0.137 m from the mounting face.

DH's URDF gives no masses, so the masses and inertias here are estimates from DH's 1 kg total, not measurements.
