Here is a list of mini-projects that would be very helpful to the group.  They are a great way to learn and get involved.  Please reach out to [Rob Woolley](mailto:rob.woolley@windriver.com) if you have any questions or are looking for ideas on how to get started.

## Infrastructure
* Terraform/OpenTofu scripts to set up secure runners with a Bastion host, storage, security groups, etc.
*Do rough calculations on costs involved with providing binary artifacts (eg. what files should be provided, which boards, cost per download, login required?, retention, CDN?)  See NixOS as an example of the problem to avoid: https://discourse.nixos.org/t/the-nixos-foundations-call-to-action-s3-costs-require-community-support/28672 

## Maintenance
* Look in the common layers for recipes that need upreving (eg. meta-ros/meta-*/recipes-*/*/*.bb)

## Tooling
* Figure out how to add the SPDX attribute to the packages.xml file (according to schema) and have it detected by superflore
* Build a desktop for OE (Xfce? LxQt?) and get the GUI tools (Rviz, Gazebo, etc running)

## Community Advocacy / Conferences
* Build a robot demo for the OpenEmbedded booth
* Research the work done by Automotive Grade Linux (AGL) to integrate with meta-ros
* Investigate work being done by SpaceROS and how to create a SpaceROS image with meta-ros
* Create a 1-day beginning workshop for the OSS Summit on using ROS and OE
* Go through the ROS Tutorials with the SDK

## R&D
* Investigate VSCode extensions useful to ROS
* Investigate using ROS devcontainers and/or Rocker for development
* Investigate how to containerize ROS nodes and create container images using OE
   * Try running OE containers on other hosts (eg Ubuntu and Debian)
* Figure out why ros-default-runtime and rosidl-adapter packages need to be explicitly added
* Attempt to build ROS Noetic and ROS 2 (Humble?) side-by-side in one image