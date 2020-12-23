# 硬體規格

|            Properties      | Insta360 Pro2                                                                                                                                                                                           |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lenses                     | six fisheye lenses (200-degrees FOV per lens)                                                                                                                                                           |
| Field of view              | fully spherical                                                                                                                                                                                         |
| Aperture                   | f/2.4                                                                                                                                                                                                   |
| Sensors                    | unspecified                                                                                                                                                                                             |
| Processors                 | unspecified                                                                                                                                                                                             |
| Photo resolution           | 7680 x 7680 (3D 360)<br>7680 x 3840 (2D 360)<br>HDR up to 9 exposures<br>in DNG Raw or JPG                                                                                                              |
| Video resolution (3D)      | 7680 x 7680 at 30fps<br>6400 x 6400 at 60fps<br>3840 x 3840 at 120fps                                                                                                                                   |
| Video resolution (2D)      | 7680 x 3840 at 60fps<br>7680 x 3840 at 30fps (HDR)<br>3840 x 1920 at 120fps                                                                                                                             |
| Live streaming resolution: | 3840 x 1920 at 30fps (2D, while recording 8K) or<br>3840 x 3840 at 30fps (3D while recording 6K 3D)<br>Compatible with YouTube, Facebook, Periscope / Twitter, Weibo                                    |
| Audio                      | 6 microphones<br>Spatial audio support<br>Mic input on top and bottom                                                                                                                                   |
| Shutter speed:             | TBA                                                                                                                                                                                                     |
| ISO:                       | 100 to 6400                                                                                                                                                                                             |
| Stabilization:             | 9-axis gyro-based image stabilization                                                                                                                                                                   |
| Connector:                 | 1/4-20 tripod connector below and above                                                                                                                                                                 |
| Storage:                   | Six Micro SD cards + 1 SD card;<br>External SSD not supported                                                                                                                                           |
| Waterproof:                | No                                                                                                                                                                                                      |
| GPS:                       | built-in                                                                                                                                                                                                |
| Connectivity:              | RJ45 Ethernet interface (for stable cable communication)<br>USB Type-C (for high speed file transfer)<br>WiFi (for AP hotspot connection)<br>HDMI 2.0 Type-D (for the monitoring and output of footage) |
| Compatibility:             | iOS<br>Android<br>Windows<br>Mac                                                                                                                                                                        |
| Dimensions:                | 143mm diameter                                                                                                                                                                                          |
| Weight:                    | 1.55kg                                                                                                                                                                                                  |
| Battery:                   | 5100 mAh; battery or AC adapter (can charge while recording)                                                                                                                                            |
| Other features:            | Intervalometer<br>Time lapse mode<br>Live histogram<br>Live curve adjustment<br>Live preview (30fps)<br>VR preview (2D 360)                     								   						   |

# Api
[官方 api ](https://github.com/Insta360Develop/ProCameraApi)

|Name	|URL Pattern  | 	Function      |
|-------|-------------|-------------------|
|command|http://{camera_ip}:20000/osc/commands/execute|	Execute commands|
|state	|http://{camera_ip}:20000/osc/state	|Poll state, also for notification from camera to client|
|file	|http://{camera_ip}:8000/{fileuri}	|Access Image/Video file from camera|
|preview|rtmp://{camera_ip}:1935/live/preview	|rtmp stream of preview|