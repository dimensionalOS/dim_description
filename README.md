# DimOS robot descriptions

Robot model assets consumed by DimOS through `RobotDescriptionSource`. Consumers pin a Git commit for reproducible loading.

## OpenYAM single arm

`openyam_single/` contains the supplied URDF, MuJoCo MJCF, visual and collision meshes, materials, and preview. The files are preserved from the supplied `openyam_single` export. See its README for model limitations, including estimated inertials.

`openyam_single/openyam_single_gravity.urdf` is not from the export. It holds link masses measured on two arms, for gravity compensation; its source and revisions are in the same README.

## DH PGI-140-80 gripper

`pgi_140_80/` contains a box model of DH-Robotics' PGI-140-80 parallel gripper, for collision checking. It is written from the bounding boxes of DH's meshes, not supplied by DH. See its README for the frames, the finger joint and the estimated masses.

`SHA256SUMS` records the SHA-256 digest of every supplied file. Verify with `sha256sum --check SHA256SUMS`.
