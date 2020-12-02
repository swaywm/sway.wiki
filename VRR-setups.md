This page collects test results for VRR setups seen in the wild.

To add an entry:

- Make sure VRR is enabled with `swaymsg -t get_outputs` (look for "Adaptive sync")
- To get the VRR range, you can use: `cat /sys/class/drm/card0-DP-1/edid | edid-decode` (look for "Display Range Limits")

| Screen | GPU | VRR range | Notes
| ------ | --- | --------- | -----
| BenQ EL2870U | AMD RX680 | 40-60 Hz | No flickering