# openyam_single — URDF

| file | what |
|---|---|
| `openyam_single.urdf` | the robot: 10 links, 9 joints, 1 mimics |
| `meshes/*.obj` | the visual meshes, one file per link and colour, metres, in the link's frame; `*_collision.stl` is the link's convex hull |
| `openyam_single_gravity.urdf` | link masses and centres of mass for gravity compensation, measured on two arms; see [Gravity model](#gravity-model) |
| `openyam_single.mjcf.xml` | the same robot as MuJoCo MJCF, mimics as joint equalities |
| `openyam_single_mujoco.png` | the robot as MuJoCo loads the MJCF, at the rest pose |
| `materials.json` | each mesh's colour, metalness and roughness |

![openyam_single in MuJoCo](openyam_single_mujoco.png)

Each link's frame is at its joint's pivot, so joint value 0 is the robot's own zero. Each link's mesh is its outer envelope, simplified for display; the inertials are estimates for a robot of 1.77 kg.

MuJoCo does not read a URDF's `<mimic>`; load the `.mjcf.xml`, where each mimic is an equality constraint, or add them yourself: `hand_finger_joint2` = 1 × `hand_finger_joint1` + 0.

Fixed tool-centre links at each chain's tip: `arm_tcp`.

## Gravity model

`openyam_single_gravity.urdf` holds only what gravity compensation needs: each link's mass and centre of mass, and the joint frames. It has no meshes and is not part of the supplied export.

- `joint1` to `joint6` are the same six joints as `arm_joint_1` to `arm_joint_6` in `openyam_single.urdf`, with the same zero and direction. Its base frame is at the mount plane, 66.4 mm below that file's, which does not change gravity torques.
- Links 2 to 6 are measured. Each is the mean of gravity fits on two OpenYAM v2 arms, made with the dimOS arm calibration (`docs/capabilities/manipulation/arm_calibration.md` in dimos), 12 poses and 60 measurements per arm. Masses are averaged, and centres of mass are averaged weighted by mass, so the file's gravity torque at any pose is the mean of the two arms' fitted torques.
- Each fitted link is lumped with what it carries. `link6` holds the gripper, its fingers and a wrist camera, so `hand` and the finger links have no mass of their own.
- `base_link` and `link1` are not measured: on a fixed upright base gravity puts no torque on a joint through them. They keep the values of the gravity model dimOS used before.
- The inertia tensors are not fitted and do not match the masses. Use this file for gravity only.

Mass of each fitted link, kg:

| link | right arm, 2026-11-26 | left arm, 2026-11-28 | in the file |
|---|---|---|---|
| `link2` | 1.2443 | 1.2443 | 1.2443 |
| `link3` | 0.8967 | 0.9004 | 0.8986 |
| `link4` | 0.5242 | 0.5299 | 0.5270 |
| `link5` | 0.4089 | 0.4146 | 0.4117 |
| `link6` | 1.2489 | 1.2547 | 1.2518 |

Gravity torque error against each arm's measurements, RMS N m over joints 2 to 6:

| model | right arm | left arm |
|---|---|---|
| the gravity model dimOS used before | 0.644 | 0.701 |
| that arm's own fit, held-out measurements | 0.235 | 0.166 |
| this file, estimated from the fits | 0.240 | 0.173 |

To revise the file, add the new arm's fit to the table, average again, and commit. dimOS pins the commit it uses, so earlier revisions stay available.
