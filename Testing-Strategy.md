For the release, we should check that 
the test-all.sh script runs


Do testing build for the target architectures:
- "qemuarm"
- "qemumips"
- "qemuppc"
- "qemux86"
- "qemux86-64"

## Testing the Runtime behaviour

> DESCRIPTION = "A small image to test all examples"
>
> IMAGE_INSTALL = "packagegroup-core-boot ${ROOTFS_PKGMANAGE_BOOTSTRAP} ${CORE_IMAGE_EXTRA_INSTALL}"
>
> IMAGE_LINGUAS = " "
>
> LICENSE = "MIT"
>
> inherit core-image
>
> IMAGE_ROOTFS_SIZE = "8192"
>
> \# remove not needed ipkg informations
>
> ROOTFS_POSTPROCESS_COMMAND += "remove_packaging_data_files"
>
> IMAGE_INSTALL += "roslaunch rostopic roscpp-tutorials rospy-tutorials \
>
> nodelet-tutorial-math pluginlib-tutorials chatter-sender chatter-receiver"
>

### nodelet-tutorial-math:

> runqemu qemuarm core-image-ros-nodelet-tutorial-math
>
> ... default setup in image...
>
> (start in image) roslaunch nodelet_tutorial_math plus.launch


### rospy-tutorials:

> runqemu qemuarm core-image-ros-rospy-tutorials
>
> ... default setup in image...
>
> (start in image) roslaunch rospy_tutorials talker_listener.launch
