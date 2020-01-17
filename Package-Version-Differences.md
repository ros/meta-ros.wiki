# Package Version Differences

OpenEmbedded **thud** has later versions of the following platform packages depended on directly by ones from ROS
**melodic**, **crystal**, **dashing**, and **eloquent** than those provided by their target platform: Ubuntu **bionic-updates**:

| Package | Ubuntu **bionic-updates** | OpenEmbedded **thud** / webOS OSE |
| ------- | ------------------------- | --------------------------------- |
| asio | 1.10.8 | 1.12.1 |
| boost | 1.65.1 | 1.68.0 |
| cmake | 3.10.2 | 3.12.2 |
| cppcheck | 1.82 | 1.87 |
| curl | 7.58.0 | 7.61.0 |
| elfutils | 0.170 | 0.175 |
| freeglut | 2.8.1 | 3.0.0 |
| freetype | 2.8.1 | 2.9.1 |
| gcc/g++ | 7.4.0 | 8.2.0 |
| git | 2.17.1 | 2.18.1 |
| gnupg | 2.2.4 | 2.2.12 |
| gpgme | 1.10.0 | 1.11.1 |
| joystick | 1.6.0 | 1.6.1 |
| libeigen | 3.3.4 | 3.3.5 |
| libjpeg-turbo | 1.5.2 | 2.0.0 |
| libogg | 1.3.2 | 1.3.3 |
| libpcre | 8.39 | 8.42 |
| libtinyxml2 | 6.0.0 | 6.2.0 |
| libusb1 | 1.0.21 | 1.0.22 |
| libx11 | 1.6.4 | 1.6.6 |
| libxml2 | 2.9.4 | 2.9.8 |
| linux-yocto | 4.15.0 | 4.14.79 / 4.18.33 |
| lz4 | r131 | 1.8.2 |
| pkg-config | 0.29.1 | 0.29.2 |
| poco | 1.8.0 | 1.9.0 |
| python-future | 0.15.2 | 0.16.0 |
| python-lxml | 4.2.1 | 4.2.4 |
| python-numpy | 1.13.3 | 1.14.5 |
| python-sip | 4.19.7 | 4.19.13 |
| python3 | 3.6.7 | 3.7.2 (meta-ros) |
| python3-lxml | 4.2.1 | 4.2.4 |
| python3-numpy | 1.13.3 | 1.14.5 |
| python3-psutil | 5.4.2 | 5.4.6 |
| python3-pydot | 1.2.3 | 1.4.1 |
| python3-pygraphviz | 1.4~rc1 | 1.5 (meta-ros) |
| python3-pyqt5 | 5.10.1 | 5.11.3 |
| python3-pytest | 3.3.2 | 3.4.2 |
| python3-pyyaml | 3.12 | 3.13 |
| python3-setuptools | 39.0.1 | 40.0.0 |
| sqlite3 | 3.22.0 | 3.23.1 |
| systemd | 237 | 239 |
| udev | 237 | (eudev) 3.2.7 [if not using systemd] |
| yaml-cpp | 0.5.2 | 0.6.2 (meta-ros) [**melodic** only] |

OpenEmbedded **thud**, webOS OSE, and Ubuntu **bionic-updates** all have different versions of the following packages depended
on directly by ROS **melodic**, **crystal**, **dashing**, and **eloquent**:

| Package | Ubuntu **bionic-updates** | OpenEmbedded **thud** | webOS OSE |
| ------- | ------------------------- | --------------------- | --------- |
| ffmpeg | 3.4.6 | 4.0.2 | 2.3.6 |
| linux-raspberrypi | 4.15.0 | 4.14.98 | 4.4.50 |
| mesa | 19.0.8 | 18.1.9 | 17.1.7 |
| openssl | 1.1.1 | 1.1.1b | 1.0.2r |
| qtbase | 5.9.5 | 5.11.3 | 5.6.3 |


## Change Log


### Revision 1

- Initial publication.
- Extract the tables from the **Issues** section of revision 45 of
  [**Superflore** OE Recipe Generation Scheme](https://github.com/ros/meta-ros/wiki/Superflore-OE-Recipe-Generation-Scheme#issues).
- Add **eloquent** to the lists of ROS distros to which the tables apply.
