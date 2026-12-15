# GetControllerState

Set `include_robot_description` to request the URDF. Check `available` before
reading the inputs and `age_valid` before using `sample_age` (seconds).

`cartesian_command` and `joint_command` contain effective step inputs.
The effective wrench is in `cartesian_command.wrench_ff`. Unused fields
retain their defaults. Top-level `stiffness` and `damping` contain the full
row-major 6×6 matrices. `joint_state.name` gives the joint order.
`pose` is the measured control frame pose in `reference_frame`.
