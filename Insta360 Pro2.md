## 硬體:

### Insta360 攝影機 
直接連線 IP:192.168.1.188 (攝影機透過網路線直連電腦)
DHCP 

### 規格

|                            | Insta360 Pro2                                                                                                                                                                                           |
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
| Other features:            | Intervalometer<br>Time lapse mode<br>Live histogram<br>Live curve adjustment<br>Live preview (30fps)<br>VR preview (2D 360)                      




### 電腦連接
在檔案總管輸入 \192.168.1.188\pro2\ 可以存取記憶卡

## 軟體:

### Insta360Pro
這套是攝影機的控制軟體(手機上的 app 我沒測試但功能都一樣)，
基本上只是控制攝影機的模式，例如撥放跟錄影之類的，
實際上所有的處理，例如 sticth 和 RTSP 串流 Server 等等，
都是 Insta360 攝影機本身在做的。

### Insta360 8K Live
這套軟體可以將攝影機畫面串流到電腦上進行 stich，
需要好的顯卡才推得動(目前3090貌似不支援)
最高可以輸出 8K RTMP 串流或是輸出到擷取卡，
可直接在 url 欄位輸入 `rtmp://localhost/live/live` 或是 `DeckLink 8K Pro(1)` 


