# Completed Milestones

Revision: 1  Published: 2022-05-06

## Milestone 16
Support webOS OSE v2.10.0, OpenEmbedded **honister**, ROS 1 **noetic**, ROS 2 **galactic**, and end of June 2021 releases of other ROS distros
- Update to webOS OSE v2.10.0, build 325.
- OpenEmbedded **hardknott** has been released. Finalize support for building all current ROS distros with it. `[master]` now
  targets the next OpenEmbedded release under active development: **honister**.
- Update [Package Version Differences](https://github.com/ros/meta-ros/wiki/Package-Version-Differences) for:
    - the changes introduced by webOS OSE v2.10.0,
    - newer packages from the upstream OpenEmbedded layers.
- Add support for ROS 1 **noetic** (see
  [ROS 1 Noetic Ninjemys](https://discourse.ros.org/t/ros-noetic-ninjemys-release/14262) with OpenEmbedded **dunfell**,
  **gatesgarth**, **hardknott**, and **honister**.
    - **noetic** 2020-10-09
    - **noetic** 2020-11-30
    - **noetic** 2020-12-14
    - **noetic** 2021-01-22
    - **noetic** 2021-02-08
    - **noetic** 2021-03-12
    - **noetic** 2021-05-04
    - **noetic** 2021-05-24
    - **noetic** 2021-05-28
- Add support for ROS 2 **galactic** (see
  [ROS 2 Galactic Geochelone](https://discourse.ros.org/t/ros-2-galactic-geochelone-released/20559) with OpenEmbedded **dunfell**,
  **gatesgarth**, **hardknott**, and **honister**.
- Generate recipes for the new releases of the other ROS distros since Milestone 15 and update their `.bbappend`-s so that they
  build with **dunfell**, **gatesgarth**, **hardknott**, and **honister**:
    - **melodic** 2020-11-11
    - **melodic** 2020-12-07
    - **melodic** 2020-12-21
    - **melodic** 2021-01-26
    - **melodic** 2021-02-04
    - **melodic** 2021-03-18
    - **melodic** 2021-04-47
    - **melodic** 2021-05-17
    - **melodic** 2021-06-09
  ----
    - **dashing** 2020-12-02
    - **dashing** 2021-01-14
    - **dashing** 2021-02-04
    - **dashing** 2021-03-04
    - **dashing** 2021-06-03 (final release)
  ----
    - **eloquent** 2020-12-14 (final release)
  ----
    - **foxy** 2020-12-11
    - **foxy** 2021-01-07
    - **foxy** 2021-02-18
    - **foxy** 2021-04-16
    - **foxy** 2021-04-26
    - **foxy** 2021-06-03
  ----
    - **rolling** 2020-12-19
    - **rolling** 2021-02-19
    - **rolling** 2021-03-17
    - **rolling** 2021-04-09
    - **rolling** 2021-06-08
- Keep the pins to the HEAD commits of the upstream OpenEmbedded layers current in `build/files/*.mcf`.
- Done when:
    - `ros-image-{core,world}` (`DISTRO = "ros1"` or `DISTRO = "ros2"`) build successfully for their supported `MACHINES`-s for
      **melodic**, **noetic**, **dashing**, **foxy**, **galactic**, and **rolling** with **dunfell**, **gatesgarth**,
      **hardknott**, and **honister**.
    - `webos-image-ros-{core,world}` (`DISTRO = "webos"`) build successfully for their supported `MACHINES`-s for **melodic**,
      **noetic**, **dashing**, **foxy**, **galactic**, and **rolling** with **dunfell**;
    - `ros-image-turtlebot3-all` (`DISTRO = "ros1"`) builds successfully for its supported `MACHINES`-s for **melodic** with
      **dunfell**, **gatesgarth**, **hardknott**, and **honister**;
    - `webos-image-ros-turtlebot3-all` (`DISTRO = "webos"`) builds successfully for its supported `MACHINES`-s for **melodic**
      with **dunfell**;
    - `bitbake world` builds successfully for the supported `MACHINES`-s for **melodic**, **noetic**, **dashing**, **foxy**,
      **galactic**, and **rolling** with **dunfell**, **gatesgarth**, **hardknott**, and **honister**, or if it doesn't, the
      packages that fail to build are judged likely to be shortly fixed upstream and unlikely to be used by the ROS community;
    - the images pass the sanity tests;
    - a "best effort" has been made to have `ros-image-{core,world}` (`DISTRO = "ros1"` or `DISTRO = "ros2"`) build successfully
      for their supported `MACHINES`-s for **eloquent** with **dunfell**, **gatesgarth**, **hardknott**, and **honister**.
    - a "best effort" has been made to have `webos-image-ros-{core,world}` (`DISTRO = "webos"`) build successfully for their
      supported `MACHINES`-s for **eloquent** with **dunfell**;
    - a "best effort" has been made to have `bitbake world` build successfully for the supported `MACHINES`-s for **eloquent**
      with **dunfell**, **gatesgarth**, **hardknott**, and **honister**,
    - a "best effort" has been made to have `ros-image-{core,world}` (`DISTRO = "ros1"` or `DISTRO = "ros2"`) build successfully
      for their supported `MACHINES`-s for **melodic**, **dashing**, and **foxy** with **zeus**;
    - a "best effort" has been made to have `ros-image-turtlebot3-all` (`DISTRO = "ros1"`) build successfully for its supported
      `MACHINES`-s for **melodic** with **zeus**.
- **COMPLETED 2021-06-24**

## Milestone 15
Support webOS OSE v2.8.0 and OpenEmbedded **hardknott**, drop/reduce support for OpenEmbedded **thud**, **warrior**, and **zeus**
- Update to webOS OSE v2.8.0, build 263, which is built with OpenEmbedded **dunfell** instead of **thud**.
- With OpenEmbedded **thud** no longer used by webOS OSE and **warrior**, and **zeus** no longer at the **Stable** Support Level,
  drop or reduce support for them as per [Policies](https://github.com/ros/meta-ros/wiki/Policies).
- OpenEmbedded **gatesgarth** has been released. Finalize support for building all current ROS distros with it. `[master]` now
  targets the next OpenEmbedded release under active development: **hardknott**.
- Update [Package Version Differences](https://github.com/ros/meta-ros/wiki/Package-Version-Differences) for the changes
  introduced by webOS OSE v2.8.0 and for newer packages from the upstream OpenEmbedded layers.
- Generate recipes for the new ROS distro releases since Milestone 14 and update their `.bbappend`-s so that they build with
  **dunfell**, **gatesgarth**, and **hardknott**:
    - **melodic** 2020-08-26
    - **melodic** 2020-09-15
    - **melodic** 2020-10-12
    - **dashing** 2020-10-27
    - **foxy** 2020-08-27
    - **foxy** 2020-09-10
    - **foxy** 2020-09-12
    - **foxy** 2020-10-09
    - **foxy** 2020-11-05
    - **rolling** 2020-10-12
- Use a new version (0.3.2-19-g4105ad8) of **superflore** to generate the recipes for last of the ROS distro releases. This
  version:
  - improves the accuracy of the `LICENSE` values generated from the values found in `package.xml`, especially for those which
    are a variant of GPL version 3 (which had been misclassified as being GPL version 2);
  - correctly parses conditional `<build_type>` tags;
  - changes the `ROS_UNRESOLVED_PLATFORM_PKG_` variable prefix to `ROS_UNRESOLVED_DEP-` because what's unresolved is not always a
    platform package and to prevent it from being interpreted as an override by **bitbake**, and changes the prefix of their
    generated values from `UNRESOLVED-` to `ROS_UNRESOLVED_DEP-` so as to make searching for where it's assigned easier;
  - hardcodes `ROS_PYTHON_VERSION` to be `2` for **melodic** and `3` otherwise.
- Keep the pins to the HEAD commits of the upstream OpenEmbedded layers current in `build/files/*.mcf`.
- Add entries to the `base.yaml` and `python.yaml` of `ros/rosdistro.git` for the platform packages for which
  `ROS_UNRESOLVED_DEP-*` settings were added to `conf/ros-distro/include/<ROS_DISTRO>/ros-distro.inc`. Remove most of the
  settings, re-run **ros-generate-cache** and **ros-generate-recipes**, and confirm that `bitbake world` parses successfully. Also
  update the mappings of the Python 2 platform packages in `python.yaml` to follow what's specified in
  [Superflore OE Recipe Generation Scheme](https://github.com/ros/meta-ros/wiki/Superflore-OE-Recipe-Generation-Scheme), ie,
  change them to have a `${PYTHON_PN}-` prefix so that they map to the packages for the version of Python specified by
  `ROS_PYTHON_VERSION` for the ROS distro. Create a PR for `ros/rosdistro.git` with the `*.yaml` changes.
- Move all but one of the items in **Phase 3** of **Layer Version 3** to a new **Phase 4**. Implement the remaining item:
  eliminate the requirement to set `ROS_DISTRO` in `conf/bblayers.conf`, and hence, in `build/files/*.mcf`
- Drop setting `MCF_OE_RELEASE_SERIES` in `build/files/*.mcf`.
- Adjust the default `BBFILE_PRIORITY_*` settings in `*/conf/layer.conf` so that layers are searched for recipes in the order of
  their dependency. This behavior will be more intuitive for those who aren't using `mcf` (which already arranges for this to
  happen).
- Drop the `.bbclass`-s deprecated in Milestone 12.
- Update `COPYING.MIT` with LG's copyright notice; drop `CONTENTS`.
- Update `.travis.yml` so that it does somthing useful; drop `.yottaci.yml` and its assocated GitHub Webhook
  (`https://bbcifunctions.azurewebsites.net/api/github_trigger (pull_request and push)`.
- Now that ROS distro releases are being tagged with `<ROS_DISTRO>/YYYY-MM-DD` in `ros/rosdistro.git` (see
  [Guidelines for gating a sync to main](https://github.com/ros-infrastructure/ros_buildfarm/blob/master/doc/ongoing_operations.rst#guidelines-for-gating-a-sync-to-main)),
  modify **ros-generate-cache** and **ros-generate-recipes** to follow this convention and start including hyphens in the names
  `meta-ros` uses for ROS distro releases.
- Done when:
    - `ros-image-{core,world}` (`DISTRO = "ros1"` or `DISTRO = "ros2"`) build successfully for their supported `MACHINES`-s for
      **melodic**, **dashing**, **eloquent**, **foxy**, and **rolling** with **dunfell**, **gatesgarth**, and **hardknott**;
    - `webos-image-ros-{core,world}` (`DISTRO = "webos"`) build successfully for their supported `MACHINES`-s for **melodic**,
      **dashing**, **eloquent**, **foxy**, and **rolling** with **dunfell**;
    - `ros-image-turtlebot3-all` (`DISTRO = "ros1"`) builds successfully for its supported `MACHINES`-s for **melodic** with
      **dunfell**, **gatesgarth**, and **hardknott**;
    - `webos-image-ros-turtlebot3-all` (`DISTRO = "webos"`) builds successfully for its supported `MACHINES`-s for **melodic**
      with **dunfell**;
    - `bitbake world` builds successfully for the supported `MACHINES`-s for **melodic**, **dashing**, **eloquent**, **foxy**, and
      **rolling** with **dunfell**, **gatesgarth**, and **hardknott**, or if it doesn't, the packages that fail to build are
      judged likely to be shortly fixed upstream and unlikely to be used by the ROS community;
    - the images pass the sanity tests;
    - a "best effort" has been made to have `ros-image-{core,world}` (`DISTRO = "ros1"` or `DISTRO = "ros2"`) build successfully
      for their supported `MACHINES`-s for **melodic**, **dashing**, and **foxy** with **zeus**;
    - a "best effort" has been made to have `ros-image-turtlebot3-all` (`DISTRO = "ros1"`) build successfully for its supported
      `MACHINES`-s for **melodic** with **zeus**.
- **COMPLETED 2020-12-23**

## Milestone 14
Support mid-year 2020 ROS distro releases (including ROS 2 **rolling**) with **dunfell** and **gatesgarth**, and support webOS OSE v2.6.0
- Generate recipes for these ROS distro releases and update their `.bbappend`-s so that they build `DISTRO = "ros1"` or
  `DISTRO = "ros2"` with **dunfell** and **gatesgarth** only:
    - **melodic** 2020-04-22
    - **melodic** 2020-05-28
    - **melodic** 2020-06-12
    - **melodic** 2020-07-07
    - **melodic** 2020-08-07
    - **dashing** 2020-05-29
    - **dashing** 2020-08-06
    - **eloquent** 2020-05-29
    - **eloquent** 2020-08-13
    - **foxy** 2020-07-10
    - **foxy** 2020-07-23
    - **foxy** 2020-08-07
- Add support for **rolling** using a snapshot from 2020-07-29 and only build `DISTRO = "ros2"` with only **dunfell** and
  **gatesgarth**.
- Update to webOS OSE v2.6.0, build 218, but only for the ROS distro releases as of Milestone 13.
- Keep the pins to the HEAD commits of the upstream OpenEmbedded layers current in `build/files/*.mcf`.
- Drop the `-draft` suffixed branches.
- Introduce `-next` suffixed branches. They are used in the same way as the `-next` suffixed branches in other OpenEmbedded
  layers: to hold commits that are pending being merged into their corresponding unsuffixed branch, but whose history can be
  rewritten before this happens.
- Allow the use of `rpm` as the OpenEmbedded package manager.
- Done when:
    - `bitbake world` builds successfully for the supported `MACHINES`-s for **melodic**, **dashing**, **eloquent**, and **foxy**
       with each of **thud**, **warrior**, **zeus**, **dunfell**, and **gatesgarth**;
    - `bitbake world` builds successfully for the supported `MACHINES`-s for **rolling** with **dunfell** and **gatesgarth**;
    - `ros-image-{core,world}` (`DISTRO = "ros2"`) build successfully for their supported `MACHINES`-s for **dashing**,
      **eloquent**. and **foxy** with each of **thud**, **warrior**, **zeus**, **dunfell**, and **gatesgarth**;
    - `ros-image-{core,world}` (`DISTRO = "ros2"`) build successfully for their supported `MACHINES`-s for **rolling** with
      **dunfell** and **gatesgarth**;
    - `webos-image-ros-{core,world}` (`DISTRO = "webos"`) build successfully for their supported `MACHINES`-s for **dashing**,
      **eloquent**, and **foxy** with **thud**;
    - `ros-image-{core,turtlebot3-all,world}` (`DISTRO = "ros1"`) build successfully for their supported `MACHINES`-s for
      **melodic** with each of **thud**, **warrior**, **zeus**, **dunfell**, and **gatesgarth**;
    - `webos-image-ros-{core,turtlebot3-all,world}` (`DISTRO = "webos"`) build successfully for their supported `MACHINES`-s for
      **melodic** with **thud**;
    - The images pass the sanity tests.
- **COMPLETED 2020-09-08**

## Milestone 13
Support ROS 2 **foxy** and OpenEmbedded **gatesgarth**
- Add support for **foxy** using the initial release from 2020-06-05 (see
  [ROS 2 Foxy Fitzroy](https://discourse.ros.org/t/ros-foxy-fitzroy-released/14495) only building `DISTRO = "ros2"` with
  OpenEmbedded **dunfell** and **gatesgarth**.
- Generate recipes for the second June **foxy** release (2020-06-25) and update its `.bbappend`-s so that it builds.
- Subsequently, add support for **foxy** with the remaining OpenEmbedded release series and `DISTRO = "webos"`. Tag the `[build]`
  branch with `build/milestones/13-all`.
- Keep the `-draft` suffixed branches coincident with the unsuffixed ones.
- Keep the pins to the HEAD commits of the upstream OpenEmbedded layers current in `build/files/*.mcf`.
- Done when:
    - `bitbake world` builds successfully for the supported `MACHINES`-s for **foxy**  with each of **thud**, **warrior**,
      **zeus**, **dunfell**, and **gatesgarth**;
    - `ros-image-{core,world}` (`DISTRO = "ros2"`) build successfully for their supported `MACHINES`-s for **foxy**  with each of
      **thud**, **warrior**, **zeus**, **dunfell**, and **gatesgarth**;
    - `webos-image-ros-{core,world}` (`DISTRO = "webos"`) build successfully for their supported `MACHINES`-s for **foxy**  with
      **thud**;
    - The images pass the sanity tests.
- **COMPLETED 2020-07-04**

## Milestone 12
Support OpenEmbedded **dunfell**, webOS OSE v2.5.0, and Q1 2020 releases of **melodic**, **dashing**, and **eloquent**
- OpenEmbedded **dunfell** has been released. Finalize support for building all current ROS distros with it. `[master-draft]` now
  targets the next OpenEmbedded release under active development: **gatesgarth**.
- Update to webOS OSE v2.5.0, build 197.
- Generate recipes for the March **melodic** release (2020-03-22) and update its `.bbappend`-s so that it builds.
- Generate recipes for the March **dashing** release (2020-03-19) and update its `.bbappend`-s so that it builds.
- Generate recipes for the February **eloquent** release (2020-02-20) and update its `.bbappend`-s so that it builds.
- Split off `[thud-draft]`, `[warrior-draft]`, `[zeus-draft]`, and `[dunfell-draft]` from being along `[master-draft]`. Changes
  common to all OpenEmbedded release series must now be applied to all five branches.
- Change how packages that do not build are excluded from the the `*-image-*-world` images. Instead of passing to **superflore** a
  list of packages for which not to generate recipes and using values in `DISTRO_FEATURES` to control removal
  of additional groups of packages, have **superflore** generate recipes for all packages in `cache.yaml` and use values in a new
  variable `ROS_WORLD_SKIP_GROUPS` to remove groups of packages based the reason(s) they don't build, including the absence of
  auxililary metadata layers and values defined by OpenEmbedded in `DISTRO_FEATURES`. Drop all other `ros-` `DISTRO_FEATURES`
  values.
- Use conditional `PNBLACKLIST`-s based on the values in `ROS_WORLD_SKIP_GROUPS` to exclude recipes for packages that do not build
  from `bitbake world`.
- Split off a number of items under **Phase 2** in the **Layer Version 3** section into a new **Phase 3** to be implemented in
  Milestone 14 [now split again to **Phase 3** and **Phase 4**, the former to be implemented in Milestone 15]. Implement those
  that remain in **Phase 2**.
- Change the policy for selecting versions of platform packages provided by OpenEmbedded: instead of attempting to match the
  versions provided by `ROS_DISTRO_BASELINE_PLATFORM` (`ubuntu-bionic`), use the default version provided by the OpenEmbedded
  release series being used and drop the `meta-ros-common/conf/ros-distro/include/ubuntu-bionic` subdirectory. Note that
  webOS OSE sets the preferred version to whatever works with it. When importing a recipe from another OpenEmbedded layer or
  creating a new recipe, use the latest version available at the time of import or creation, unless the ROS package(s) that are
  dependent on it require a different one in order to build. Update the [Policies](https://github.com/ros/meta-ros/wiki/Policies)
  wiki page for this change.
- Introduce a `ROS_OE_RELEASE_SERIES` setting in `meta-ros-common/conf/ros-distro/ros-distro.conf` and modify the
  `conf/layer.conf`-s to use it to set `LAYERSERIES_COMPAT_<LAYER>`. Also modify the example `conf/local.conf` to use it instead
  of `MCF_OE_RELEASE_SERIES` but don't drop setting `MCF_OE_RELEASE_SERIES` in `build/files/*.mcf` until Milestone 14 [now
  Milestone 15].
- Stop considering the branches to be rebaseable:
    - Finalize the commit messages:
      - Examine those with `DRAFT`, `SQUASH`, `WIP`, and `TEMP` summary line prefixes.
      - Add missing `{<ROS_DISTRO>}` summary line prefixes.
      - Remove `[<NAME>]` and `((pr/*))` summary lines prefixes.
      - Shorten summary lines whose `length(git log --oneline) > 130`.
      - Fix up those containing `XXX`.
      - etc.
    - Replace the commits that change `LAYERSERIES_COMPAT_<LAYER>` with ones that change `ROS_OE_RELEASE_SERIES`.
    - Add commits that set `ROS_DISTRO_METADATA_MILESTONE_*` in `meta-ros-common/conf/ros-distro/milestone.conf` and remove the
      `{{milestones/N}}` summary line prefix from existing commits.
    - Pin the commits of `meta-ros` and `meta-ros-webos` in `build/files/*.mcf`.
    - Create branches without the `-draft` suffix coincident with the `-draft` suffixed ones and change
      [OpenEmbedded Build Instructions](https://github.com/ros/meta-ros/wiki/OpenEmbedded-Build-Instructions) to reference them.
      Update the `README.md`-s along each branch for the new branch names.
    - Remove `meta-ros2-crystal` as the first commit of `[thud]`, `[warrior]`, and `[zeus]` branches after they are split off from
      being along `[master]`.
- Done when:
    - `bitbake world` builds successfully for the supported `MACHINES`-s for **melodic**, **dashing**, and **eloquent** with each
       of **thud**, **warrior**, **zeus**, and **dunfell**;
    - `ros-image-{core,world}` (`DISTRO = "ros2"`) build successfully for their supported `MACHINES`-s for **dashing**, and
      **eloquent** with each of **thud**, **warrior**, **zeus**, and **dunfell**;
    - `webos-image-ros-{core,world}` (`DISTRO = "webos"`) build successfully for their supported `MACHINES`-s for **dashing**, and
      **eloquent** with **thud**;
    - `ros-image-{core,turtlebot3-all,world}` (`DISTRO = "ros1"`) build successfully for their supported `MACHINES`-s for **melodic**
      with each of **thud**, **warrior**, **zeus**, and **dunfell**;
    - `webos-image-ros-{core,turtlebot3-all,world}` (`DISTRO = "webos"`) build successfully for their supported `MACHINES`-s for
      **melodic** with **thud**;
    - The images pass the sanity tests.
- **COMPLETED 2020-07-01**

## Milestone 11
Support newer OpenEmbedded release series and webOS OSE v2.2.0
- Update to webOS OSE v2.2.0, build 143. Add configuration for its **swupdate** feature to
  `meta-ros-webos/files/examples/webos-device-config/v1/rc.local`.
- Add support for **warrior**, **zeus**, and the currently under development **dunfell** OpenEmbedded release series for
  `DISTRO = "ros1"` and `DISTRO = "ros2"` only; webOS OSE is not supported. Create `[warrior-draft]` and `[zeus-draft]`; add
  **dunfell** support in `[master-draft]`.
- Publish the support policies for OpenEmbedded release series and `MACHINE`-s on a
  [Policies](https://github.com/ros/meta-ros/wiki/Policies) wiki page.
- Update [Package Version Differences](https://github.com/ros/meta-ros/wiki/Package-Version-Differences) for the platform packages
  provided by **warrior**, **zeus**, and **dunfell** (as of Milestone 11).
- Update the tables in [REP-2000](https://www.ros.org/reps/rep-2000.html) to show the versions for OpenEmbedded **zeus** instead
  of **thud**. Mention that multiple OpenEmbedded release series are supported and provide a link to
  [Package Version Differences](https://github.com/ros/meta-ros/wiki/Package-Version-Differences).
- Change the policy in **warrior** and later for selecting the version of the kernel to build: instead of choosing it based on
  that provided by `ROS_DISTRO_BASELINE_PLATFORM` (currently `ubuntu-bionic`), use the default version provided by the BSP layer
  for the OpenEmbedded release series being used. Note that webOS OSE sets the preferred version to whatever works with it.
- Change the repo used to determine the OpenEmbedded version portion of `DISTRO_VERSION` for `DISTRO = "ros1"` and
  `DISTRO = "ros2"` from `git.yoctoproject.org/poky.git` to `github.com/openembedded/openembedded-core.git`.
- Drop support for ROS 2 **crystal** because it's now past its EOL:
    - Move `build/files/*-crystal-*.mcf` to `build/files-contrib`.
    - Drop `meta-ros2-crystal` as first commit for **dunfell**. Backport to the other branches once they are no longer rebaseable
      in Milestone 13 [now Milestone 12].
    - Drop `build/files-contrib/*-crystal-*.mcf` as last commit pushed to `[build-draft]`.
- Done when:
    - `ros-image-{core,world}` (`DISTRO = "ros2"`) build successfully for their supported `MACHINES`-s for **dashing**, and
      **eloquent** with each of **thud**, **warrior**, **zeus**, and **dunfell**;
    - `webos-image-ros-{core,world}` (`DISTRO = "webos"`) build successfully for their supported `MACHINES`-s for **dashing**, and
      **eloquent** with **thud**;
    - `ros-image-{core,turtlebot3-all}` (`DISTRO = "ros1"`) build successfully for their supported `MACHINES`-s for **melodic**
      with each of **thud**, **warrior**, **zeus**, and **dunfell**;
    - `webos-image-ros-{core,turtlebot3-all}` (`DISTRO = "webos"`) build successfully for their supported `MACHINES`-s for
      **melodic** with **thud**;
    - The images pass the sanity tests.
- **COMPLETED 2020-02-07**

## Milestone 10
Support December 2019 releases of **melodic**, **crystal**, **dashing**, and **eloquent**
- Generate recipes for the latest **melodic** release (2019-12-10) and update its `.bbappend`-s so that it builds. Add support for
  `qemux86`.
- Generate recipes for the latest **crystal** release (2019-12-12) and update its `.bbappend`-s so that it builds.
- Generate recipes for the latest **dashing** release (2019-12-12) and update its `.bbappend`-s so that it builds.
- Generate recipes for the latest **eloquent** release (2019-12-14) and update its `.bbappend`-s so that it builds.
- Move the recipes for components found in `files/<ROS_DISTRO>/newer-platform-components.list` to
  `meta-ros-common/recipes-infrastructure`.
- Update the recipes for new versions of the infrastructure packages found in `newer-platform-components.list`.
- Have `ros-generate-cache.sh` write its version to the line 1 comments of `cache.* `and have `ros-generate-recipes.sh` write its
  version to a variable `ROS_GENERATE_RECIPES_PROGRAM_VERSION` appended to `superflore-ros-distro.inc`.
- Done when:
    - `ros-image-{core,world}` (`DISTRO = "ros2"`) and `webos-image-ros-{core,world}` (`DISTRO = "webos"`) build successfully for
      `qemux86` and `raspberrypi3` for **crystal**, **dashing**, and **eloquent**;
    - `ros-image-{core,turtlebot3-all}` (`DISTRO = "ros1"`) and `webos-image-ros-{core,turtlebot3-all}` (`DISTRO = "webos"`) build
      successfully for `qemux86` and `raspberrypi3` for **melodic**;
    - The images pass the sanity tests.
- **COMPLETED 2020-01-07**

## Milestone 9
Support ROS 2 **eloquent**
- Use the initial release from 2019-11-22 (see
  [ROS 2 Eloquent Elusor](https://discourse.ros.org/t/ros-2-eloquent-elusor-released/11624)
- Upgrade webOS OSE a bit from build 84 to 91 so that it doesn't use the old **libmpc** from `meta-gplv2`. This allows many
  components to be unblacklisted which weren't available because of that (most importantly, `python3-cryptography`, used by
  `sros2` in **eloquent**).
- Update the pins for the OpenEmbedded repos in `files/ros*.mcf` to match those now used in `files/webos-*.mcf` for webOS OSE
  build 91.
- Done when:
    - `ros-image-world` (`DISTRO = "ros2"`) builds successfully for `qemux86` and `raspberrypi3` for  **eloquent**;
    - `webos-image-ros-world` (`DISTRO = "webos"`) builds successfully for `qemux86` and  `raspberrypi3` for **crystal**,
      **dashing**, and **eloquent**;
    - `webos-image-ros-turtlebot3-all` (`DISTRO = "webos"`) builds successfully for `raspberrypi3` for **melodic**;
    - The images pass the sanity tests.
- **COMPLETED 2019-12-19**

## Milestone 8
Implement layer version 3 phase 1
- Implement the items under **Phase 1** in the **Layer Version 3** section.
- Update [Superflore OE Recipe Generation Scheme](https://github.com/ros/meta-ros/wiki/Superflore-OE-Recipe-Generation-Scheme)
  with the file layout and content changes for layer version 3.
- Update <https://github.com/ros/meta-ros/wiki/OpenEmbedded-Build-Instructions> with the new image names.
- Update **superflore** to implement ROS_SUPERFLORE_GENERATION_SCHEME 2 and submit PR-s for the changes.
- Create a new branch `[legacy-v2]`, whose `files/*.mcf` fetch from `[legacy-v2]`, from the existing `[thud-draft]` branch. Its
  files will not be changed nor its commits rebased.
- Move `scripts/mcf` and `files/*.mcf` into a new independently-rooted branch `[build-draft]`. Give the `.mcf` file basenames a
  `-thud` suffix.
- Add a rebaseable `[master-draft]` that is coincident with `[thud-draft]`.
- Done when:
    - `ros-image-world` (`DISTRO = "ros2"`) and `webos-image-ros-world` (`DISTRO = "webos"`) build successfully for `qemux86` and
      `raspberrypi3` for **crystal**, and **dashing**;
    - `ros-image-turtlebot3-all` (`DISTRO = "ros1"`) and `webos-image-ros-turtlebot3-all` (`DISTRO = "webos"`) build successfully
      for `raspberrypi3` for **melodic**;
    - The images pass the sanity tests.
- **COMPLETED 2019-12-11**

## Milestone 7
TurtleBot 3 Waffle Pi (using model B not B+) with webOS OSE (ROS 1 **melodic** and OpenEmbedded **thud**)
- Split off the generation of `files/<ROS_DISTRO>/cache.yaml` into own script **ros-generate-cache**.
- Change the name of the branch created during recipe generation from `superflore/<DATETIME> ` to
  `superflore/<ROS_DISTRO>/<RELEASE-YYYYMMDD>`.
- Introduce new images `core-image-ros-turtlebot3-core` and `webos-image-ros-turtlebot3-core` that contain the packages required
  for core TurtleBot 3 operation listed
  [here](http://emanual.robotis.com/docs/en/platform/turtlebot3/raspberry_pi_3_setup/#3-install-dependent-packages-on-turtlebot-pc)
  and [here](http://emanual.robotis.com/docs/en/platform/turtlebot3/appendix_raspi_cam/#installation). Introduce a
  `turtlebot3-remote-roscore` value for `IMAGE_FEATURES` that adds `turtlebot3-bringup` instead of `turtlebot3` to
  `IMAGE_INSTALL`.
- Introduce new images `core-image-ros-turtlebot3-all` and `webos-image-ros-turtlebot3-all` that contain all the non-simulation
  related `turtlebot3-` prefixed packages in ROS 1 **melodic** and their prerequisities mentioned in the
  [TurtleBot3 e-Manual](http://emanual.robotis.com/docs/en/platform/turtlebot3/overview/).
- Temporarily add settings for the `ROS_UNRESOLVED_PLATFORM_PKG_*` variables to `conf/ros-distro/include/melodic/ros-distro.inc`
  until `bitbake core-image-ros-turtlebot3-all` parses successfully. Use the
  [OpenEmbedded Layer Index](http://layers.openembedded.org/layerindex/branch/thud/recipes/) to see which recipes are provided by
  the **thud** branches of the layers in `open-embedded-core` and `meta-openembedded`. Import recipes that are found in other
  branches or layers. Create recipes for the remainder. Where possible, use the version of the component that appears in
  Ubuntu **bionic-updates**; if not, record the differences in the version differences tables.
- Add entries to `base.yaml`, `python.yaml`, and `ruby.yaml` for the platform packages for which `ROS_UNRESOLVED_PLATFORM_PKG_*`
  settings were added to `conf/ros-distro/include/melodic/ros-distro.inc`. Remove the settings, re-run **ros-generate-recipes**,
  and confirm that `bitbake core-image-ros-turtlebot3-all` parses successfully. Create a PR for the `*.yaml` changes.
- Re-run **ros-generate-recipes** for **melodic**, replacing the existing commits.
- Now that `[morty-draft]` is gone, drop all of the **morty**-related commits from `[thud-draft]`.
- Introduce a scheme under webOS OSE for per-device configuration using a USB flash drive.
- **Navigation2** now builds for **crystal** => drop having its inclusion in `-world` being conditional on
 `ros-behaviortree-cpp-v3` not appearing in `DISTRO_FEATURES` and unconditionally exclude `ros-behaviortree-cpp-v3`.
- Done when `core-image-ros-turtlebot3-all` (`DISTRO = "ros1"`) and `webos-image-ros-turtlebot3-all` (`DISTRO = "webos"`) build
  successfully for `raspberrypi3` and both the basic ROS 1 actions shown in Milestone 6 and the
  [TurtleBot 3 bringup instructions](http://emanual.robotis.com/docs/en/platform/turtlebot3/bringup/#run-roscore) run successfully
  on them. (If `[WARN] [<timestamp>]: Failed to get param: timeout expired` is output, restart and try again.) Additionally,
  when running `webos-image-ros-turtlebot3-all`, the webOS OSE menu must appear after pressing the **Windows** key and allow the
  settings for **Network** to be launched.
- **COMPLETED 2019-09-18**

## Milestone 6
ROS Core with webOS OSE on `qemux86` and `raspberrypi3` (ROS 1 **melodic** and OpenEmbedded **thud**)
- Decide whether the ROS packages should installed under `/opt/ros/<ROS_DISTRO>` or folded into the rest of the OS under `/usr`
  -- see [Issue #3](#Issues). Until this is decided. ROS 1 distros will install them under `/opt/ros/<ROS_DISTRO>` and ROS 2
  distros will continue to install them under `/usr`.
- Set `LAYERSERIES_COMPAT_ros-layer` to `thud` as it will be the only OpenEmbedded release series with which the **melodic**
  `meta-ros` will be tested.
- Add `melodic` to `ROS_DISTRO_COMPAT`.
- Don't support EusLisp and Lisp => add Lisp-related packages to the skip list for **melodic** (and **kinetic**).
- Temporarily add settings for the `ROS_UNRESOLVED_PLATFORM_PKG_*` variables to `conf/ros-distro/include/melodic/ros-distro.inc`
  until `bitbake core-image-core` parses successfully. Use the
  [OpenEmbedded Layer Index](http://layers.openembedded.org/layerindex/branch/thud/recipes/) to see which recipes are provided by
  the **thud** branches of the layers in `open-embedded-core` and `meta-openembedded`. Import recipes that are found in other
  branches or layers. Create recipes for the remainder. Where possible, use the version of the component that appears in
  Ubuntu **bionic-updates**; if not, record the differences in the version differences tables.
- Add entries to `base.yaml` or `python.yaml` for platform packages for which `ROS_UNRESOLVED_PLATFORM_PKG_*` settings were added
  to `conf/ros-distro/include/melodic/ros-distro.inc`. Remove the settings, re-run **ros-generate-recipes**, and confirm that
  `bitbake core-image-ros-roscore` parses successfully. Create a PR for the `base.yaml` and `python.yaml` changes.
- If a package that previously had a manually created recipe now has a generated one, add `inherit ros_recipe_now_generated` to
  its manually created recipe. Use `bitbake-layers show-recipes --multiple` after configuring with `ros1-melodic.mcf` to find
  these packages.
- Initially blacklist all packages that appear with different versions in multiple layers in the appropriate
  `ros-distro*-recipe-blacklist.inc` file. Use `bitbake-layers show-recipes --multiple` after configuring with
  `webos-melodic.mcf` to find these packages. When a dependency on a blacklisted package is found, select the version of it to
  use, make an entry in `ros-distro*-preferred-versions.inc`, and remove the entry from `ros-distro*-recipe-blacklist.inc`.
- Update the versions of recipes under `recipes-devtools/python` if any have changed in
  `files/melodic/newer-platform-components.list`.
- Migrate patches, etc. from `[legacy]` into the appropriate `.inc` file under `includes-ros1`. Create other
  `.inc` files where necessary, especially for build tools. Only do this for the packages needed for `core-image-ros-roscore`.
- Create any necessary patches and add them and any other metadata to `<BPN>-<PV>.inc`
  under `includes-ros1`. Create other `.inc`, where necessary, especially for new build tools.
- Update `catkin.bbclass` and `ros_opt_prefix.bbclass` for `meta-ros` layer version 2.
- Add **connman** to the images when `DISTRO = "ros1"` or `DISTRO = "ros2"` so that networking will start automatically when
  booting. Drop issuing `/etc/init.d/networking start` in the ROS sanity tests.
- Re-run **ros-generate-recipes** for **crystal** and **dashing**, replacing the existing commits. (Recipes generated from the
  latest upstream `dashing-cache.yaml` do not yet build because of missing dependencies, so use the existing
  `files/dashing/cache.yaml` for the 2019-06-14 release instead.)
- Drop all support for **bouncy** as its EOL has passed.
- Done when the `core-image-ros-roscore` (`DISTRO = "ros1"`) and `webos-image-ros-roscore` (`DISTRO = "webos"`) images for
  `qemux86` and `raspberrypi3` boot and can perform these basic ROS 1 actions:

  ``` text
    # ping lge.com
    # source /opt/ros/melodic/setup.sh
    # roscore &
    ...
    started core service [/rosout]
    # rosnode list
    /rosout
    # rosnode info /rosout
    --------------------------------------------------------------------------------
    Node [/rosout]
    Publications:
    * /rosout_agg [rosgraph_msgs/Log]

    Subscriptions:
    * /rosout [unknown type]

    Services:
    * /rosout/get_loggers
    * /rosout/set_logger_level


    contacting node http://127.0.0.1:34643/ ...
    Pid: 1363
  ```

  (from http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes). Additionally, when running `webos-image-ros-roscore`, the webOS OSE
  menu must appear after pressing the **Windows** key and allow the settings for **Network** to be launched.
- **COMPLETED 2019-06-27**

## Milestone 5
ROS World with webOS OSE on `qemux86` and `raspberrypi3` (ROS 2 **dashing** and OpenEmbedded **thud**)
- Add entries to `base.yaml` or `python.yaml` for platform packages whose mappings in `files/dashing/rosdep-resolve.yaml` have
  names that do not contain `@<OE-LAYER>`.
- Update any `<PV>`-specific files for the new version of ROS packages in **dashing**.
- For new packages added since **crystal**, create any necessary patches and add them and any other metadata to `<BPN>-<PV>.inc`
  under `includes-{ros1,ros2}`. Create other `.inc`, where necessary, especially for new build tools.
- If a package that previously had a manually created recipe now has a generated one, add `inherit ros_recipe_now_generated` to
  its manually created recipe. Use `bitbake-layers show-recipes --multiple` to find these packages.
- For existing packages whose versions have changed, determine whether to create copies of the existing `<PV>`-specific `.inc`
  files for the new version.
- Create recipes for the platform packages newly required by **dashing** that do not appear in
  <https://layers.openembedded.org/layerindex/branch/thud/recipes/>. Add them to the appropriate `recipes-*` tree. Build the
  versions that appear in Ubuntu **bionic** and `files/dashing/newer-platform-components.list`.
- `git rm -r v1-recipes-ros1 v1-recipes-ros2 unused-recipes-ros1`
- Done when `core-image-ros-world` (`DISTRO = "ros2"`) and `webos-image-ros-world` (`DISTRO = "webos"`) build successfully for
  `qemux86` and `raspberrypi3` and the basic ROS 2 actions shown in Milestone 2 run successfully on them. Additionally, when
  running `webos-image-ros-world`, the webOS OSE menu must appear after pressing the **Windows** key and allow the settings for
  **Network** to be launched. Note that webOS OSE automatically starts networking; issuing `/etc/init.d/networking start` is
  unnecessary.
- **COMPLETED 2019-04-17**

## Milestone 4
ROS World with webOS OSE on `qemux86` and `raspberrypi3` (ROS 2 **crystal** and OpenEmbedded **thud**)
- Set `LAYERSERIES_COMPAT_ros-layer` to `thud` as it will be the only OpenEmbedded release series with which the **crystal**
  `meta-ros` will continue to be tested.
- Add `dashing` to `ROS_DISTRO_COMPAT`.
- Drop the recipes for platform packages now provided by **thud** and revert the import of recipes done for **morty** that are no
  longer needed. Use `bitbake-layers show-recipes --multiple` to find these recipes.
- Update `files/*-crystal.mcf` to fetch from the `thud` branches.
- Done when `core-image-ros-world` (`DISTRO = "ros2"`) and `webos-image-ros-world` (`DISTRO = "webos"`) build successfully for
  `qemux86` and `raspberrypi3` and the basic ROS 2 actions shown in Milestone 2 run successfully on them. Additionally, when
  running `webos-image-ros-world`, the webOS OSE menu must appear after pressing the **Windows** key and allow the settings for
  **Network** to be launched. Note that webOS OSE automatically starts networking; issuing `/etc/init.d/networking start` is
  unnecessary.
- **COMPLETED**

## Milestone 3
ROS World with webOS OSE on `qemux86` and `raspberrypi3` (ROS 2 **crystal** and OpenEmbedded **morty**)
- Use the absence of `DISTRO_FEATURES` values to conditionally remove the "optional" packages associated with Gazebo, Navigation2,
  Mobile Robot Programming Toolkit 2, RealSense, Qt, rqt, and RViz from `packagegroup-ros-world`. Adding the value for
  BehaviorTree.CPP v3 to `DISTRO_FEATURES` removes the Navigation2 packages because they require v2 of BehaviorTree.CPP . Do this
  in `recipes-core/packagegroups/packagegroup-ros-world-<ROS_DISTRO>.inc`. Conditionalize the packages in `packagegroup-ros-world`
  that depend on `mesa` to require `opengl` in `DISTRO_FEATURES`.
- For the remainder of the packages that are in `packagegroup-ros-world` when no `DISTRO_FEATURES` are enabled, create any
  necessary patches and add them and any other metadata to `<BPN>-<PV>.inc` under `includes-{ros1,1ros2}`. Create other `.inc`-s
  where necessary.
- Remove any licenses under `licenses` that are now supplied upstream.
- Remove any scripts under `scripts` and `lib` that are no longer applicable.
- Done when `core-image-ros-world` (`DISTRO = "ros2"`) and `webos-image-ros-world` (`DISTRO = "webos"`) build successfully for
  `qemux86` and `raspberrypi3` and the basic ROS 2 actions shown in Milestone 2 run successfully on them. Additionally, when
  running `webos-image-ros-world`, the webOS OSE menu must appear after pressing the **Windows** key and allow the settings for
  **Network** to be launched. Note that webOS OSE automatically starts networking; issuing `/etc/init.d/networking start` is
  unnecessary.
- **COMPLETED**


## Milestone 2
ROS Core on `qemux86` and `raspberrypi3` (ROS 2 **crystal** and OpenEmbedded **morty**)
- Use `bitbake-layers show-overlayed` to find bbclass-s and recipes for platform packages in `meta-ros` that are no longer needed
  because they are now provided by OpenEmbedded **morty**.
- Upgrade the recipes included in `meta-ros` for the platform packages needed for **crystal** to the versions found in Ubuntu
  **bionic** and `files/<ROS_DISTRO>/newer-platform-components.list`.
- Add entries to `base.yaml` or `python.yaml` for platform packages whose mappings in `files/crystal/rosdep-resolve.yaml` do not
  contain `@<OE-LAYER>`.
- Create recipes for the platform packages required for **crystal** that do not appear in
  <https://layers.openembedded.org/layerindex/branch/morty/recipes/>. Copy recipes from layers that only supply one into
  `meta-ros`, ie, `meta-sca`, `meta-virtualization`, and `meta-openstack`. Add them to the appropriate `recipes-*` tree. Build the
  versions that appear in Ubuntu **bionic** and `files/<ROS_DISTRO>/newer-platform-components.list`.
- Use **superflore** to generate recipes for **melodic**, **bouncy**, **crystal**, and **dashing**. This will allow the next step
  to operate on all of the manually created recipes that will eventually have generated recipes.
- `git mv` the subdirectories `recipes-{ros1,ros2}/<ROS_SUPERFLORE_GENERATED_RECIPES_FOR_COMPONENTS>` for each of the four
  ROS_DISTROs. Use `bitbake-layers show-recipes --multiple` to ensure that there are no duplicated recipes: it uncovered that the
  recipes for these components that appear in `ROS_SUPERFLORE_GENERATED_RECIPES_FOR_COMPONENTS` are in different subdirectories
  from `recipes-{ros1,ros2}/<COMPONENT>`:

    | COMPONENT         | Subdirectory |
    | ----------------- | ------------ |
    | angles            | recipes-ros1/geometry-angles-utils |
    | ar-track-alvar    | recipes-ros1/{ar-track-alvar,ar-track-alvar-msgs} |
    | bfl               | recipes-extended/bfl |
    | common-interfaces | recipes-ros2/common-interfaces/ros2-* |
    | demos             | recipes-ros2/ros2-demos |
    | ecl-core          | recipes-ros1/{ecl-core,ecl-navigation} |
    | launch            | recipes-ros2/ros2-launch |
    | message-filters   | recipes-ros1/ros-comm/message-filters* (single package) |
    | ompl              | recipes-extended/ompl |
    | orocos-kinematics-dynamics | recipes-extended/kdl |
    | urdf              | recipes-ros1/robot-model |

- If a package that previously had a manually created recipe now has a generated one, add `inherit ros_recipe_now_generated` to
  its manually created recipe. Use `bitbake-layers show-recipes --multiple` to find these packages. Move any remaining recipes in
  `recipes-{ros1,ros2}` to `unused-recipes-{ros1,ros2}` except those in `recipes-{ros1,ros2}/packagegroups`, which are moved to
  `recipes-core/packagegroups`.
- Drop the `ros2-` prefixes from the packages in `RDEPENDS_${PN}` in `packagegroup-ros2-*.bb` because the recipes that
  **superflore** generates do not have them.
- Determine if any of the existing PR-s from <https://github.com/bmwcarit/meta-ros> should be applied.
- Examine the additions to `[devel]` of <https://github.com/lgsvl/meta-ros2> since it was branched from from `[master]` of
  <https://github.com/bmwcarit/meta-ros>, cherry-picking any that are still needed.
- Cherry-pick the changes from `[morty-superflore-bouncy-beanbirdbot]`, confirming that they are
  still needed. Update any `<PV>`-specific files for the new version of ROS packages in **crystal**.
- Migrate patches, etc. from `v1-recipes-{ros1,ros2}` into the appropriate `.inc` file under `includes-{ros1,ros2}` for packages
  added to **crystal** since **bouncy**. Create other `.inc` files where necessary, especially for new build tools. Only do this
  for packages needed for `core-image-ros-roscore`.
- Confirm that all of the builds of the `*-vendor` packages do the right thing.
- Prefix the setup scripts provided by `ros-workspace` with `ros_` and install them under `/usr/bin`.
- Done when the `core-image-ros-world` images for `qemux86` and `raspberrypi3` boot and can perform these basic ROS 2 actions:

  ``` text
    # /etc/init.d/networking start     # Without a network connection, there's no output from "ros2 topic echo /chatter"
    # ping lge.com
    # source ros_setup.sh
    # ros2 topic list
    /parameter_events
    /rosout

    # ros2 msg list
    ...

    # (sleep 5; ros2 topic pub /chatter std_msgs/String "data: Hello world") &
    # ros2 topic echo /chatter
    publisher: beginning loop
    publishing #1: std_msgs.msg.String(data='Hello world')

    data: Hello world

    publishing #2: std_msgs.msg.String(data='Hello world')

    data: Hello world
  ```
- **COMPLETED**

## Milestone 1
ROS 2 with webOS OSE on Beanbird Bot (ROS 2 **bouncy** and OpenEmbedded **morty**)
- Use the latest `[devel]` branch of `build-ros2-lgsvl.git` to select the commits to build from for the layers other than
 `meta-ros2`.
- Use `bitbake-layers show-overlayed` to find bbclass-s and recipes for platform packages in `meta-ros2` that are no longer needed
  because they are now provided by OpenEmbedded **morty**. Don't remove `python-pyyaml_3.11.bb` as **morty** doesn't provide a
  recipe for `python3-pyyaml`.
- Use **superflore** to generate recipes for **bouncy** from <http://repo.ros2.org/rosdistro_cache/bouncy-cache.yaml.gz>.
- Create a new branch `[morty-superflore-bouncy-beanbirdbot]` from `[devel]` of <https://github.com/lgsvl/meta-ros2>. `git mv`
  `recipes-{ros1,ros2}/<ROS_SUPERFLORE_GENERATED_RECIPES_FOR_COMPONENTS>` to `v1-recipes-{ros1,ros2}`. Use
  `bitbake-layers show-recipes --multiple` to ensure that there are no duplicated recipes: it uncovered that the recipes for these
  components that appear in `ROS_SUPERFLORE_GENERATED_RECIPES_FOR_COMPONENTS` are in different subdirectories from
  `recipes-{ros1,ros2}/<COMPONENT>`:

    | COMPONENT         | Subdirectory |
    | ----------------- | ------------ |
    | angles            | recipes-ros1/geometry-angles-utils |
    | common-interfaces | recipes-ros2/common-interfaces/ros2-* |
    | demos             | recipes-ros2/ros2-demos |
    | ecl-core          | recipes-ros1/ecl-navigation |
    | launch            | recipes-ros2/ros2-launch |
    | urdf              | recipes-ros1/robot-model |

  Also create a new branch `[morty-superflore-bouncy-beanbirdbot]` from `[devel]` of <https://github.com/lgsvl/meta-ros2-lgsvl>,
  as changes must be made to it to work with the generated recipes. Use these branches when building `webos-image` from `[devel]`
  of <https://github.com/lgsvl/build-ros2-lgsvl> (Beanbird Bot).
- Drop the `ros2-` prefixes from the packages in `RDEPENDS_${PN}` in `packagegroup-ros2-*.bb` because the recipes that
  **superflore** generates do not have them.
- Migrate patches, etc. from `v1-recipes-{ros1,ros2}` into the appropriate `.inc` file under `includes-{ros1,ros2}`. Create other
  `.inc` files where necessary, especially for build tools. Only do this for the packages needed for `webos-image`.
- Set `LAYERSERIES_COMPAT_ros-layer` to `morty` as it will be the only OpenEmbedded release series with which the **bouncy**
  `meta-ros` will be tested.
- Enhance `mcf` to recognize an optional `BblayersConfExtraLines` variable in `weboslayers.py` that will contain a tuple of
  strings to be appended to the `conf/bblayers.conf` that it generates.
- Done when the image for Beanbird Bot works.
- **COMPLETED**

## Change Log

### Revision 1
- Initial publication.
