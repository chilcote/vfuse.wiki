## What's up with Fusion 11.5?

VMware Fusion 11.5 was [released](https://blogs.vmware.com/teamfusion/2019/09/vmware-fusion-11-5-available-now.html) on September 16, 2019. This release brought once again breaks the VMware tooling that `vfuse` utilizes to build a VMDK. You will see the following error:

    Error: Unable to create the source raw disk: The specified device is not a valid physical disk device (20)

### QEMU

As an alternative, you can use `qemu-img` to create your VMs. For more info, see the [QEMU page](https://github.com/chilcote/vfuse/wiki/QEMU).
