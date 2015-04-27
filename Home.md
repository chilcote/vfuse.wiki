##Introduction to vfuse

`vfuse` is a command line utility that converts a bootable DMG to a VMware Fusion VM. The typical use case for `vfuse` is to quickly test your [AutoDMG](https://github.com/MagerValp/AutoDMG)-derived image. However, with a bit of elbow grease, one could utilize `vfuse` to clone existing OS X system drives, create [vagrant boxes](https://www.vagrantup.com/vmware), or manage an on-demand [virtual machine service](https://github.com/chilcote/vserv), just to name a few examples.

###Requirements

+ VMware Fusion 7.x Professional
+ OS X 10.9.5+ (compatible with 10.10)
+ A never-booted image created with your [favorite](https://github.com/chilcote/stew) [image creation tool](https://github.com/magervalp/autodmg).
+ (optional) [Packer](https://packer.io) 0.7.2 (or above) for building a vagrant box.
+ (optional) [vserv](https://github.com/chilcote/vserv) for monitoring virtual machines.

###Basic usage

Running `vfuse` does not necessarily require sudo rights, but if you don't want to be prompted in the GUI for an admin password, you will want to run it with `sudo`. (Escalated privileges is required to run the `vmware-vdiskmanager` binary, which `vfuse` uses.)

The only required argument is `-i` or `--input`, which will create a virtual machine called `osx-vm.vmwarevm` in the current working directory:

    sudo ./vfuse -i /path/to/OSX10.10.3_14D136.dmg

