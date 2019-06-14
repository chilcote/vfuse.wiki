## Creating a vagrant box

`packer-template.json` is a stock template which can be used with [packer](https://packer.io) to create a [vagrant box](https://www.vagrantup.com) using the `vagrant-vmx` builder. To utilize a packer template, pass the `-p` or `--packer` argument with the path to `packer-template.json`, or use a [vfuse template](Templates). If you are using the `packer-template.json` file from the repo, only the `source_path` variable will be updated, otherwise a new generic `packer-template.json` file will be generated.

### Collateral

+ VMware Fusion 11.x Professional or above
+ OS X 10.14+
+ [AutoDMG](https://github.com/magervalp/autodmg)
+ [pycreateuserpkg](https://github.com/gregneagle/pycreateuserpkg) OR [MacUserGenerator](https://github.com/ninxsoft/MacUserGenerator)
+ [Packer](https://packer.io/downloads.html) 1.1.1+
+ [Vagrant](https://www.vagrantup.com/downloads.html) 1.7.2+
+ [Vagrant VMware Provider](https://www.vagrantup.com/vmware) (purchase required)
+ [Outset](https://github.com/chilcote/outset/releases)
+ [Outset scripts](https://github.com/chilcote/vagrant-outset)
+ [Setup Resistant](https://github.com/chilcote/setup-resistant)

### Building the base image

(Vagrant by default assumes that your base image contains a user named `vagrant` with ssh access and password-less sudo rights. See the [vagrant docs](https://docs.vagrantup.com/v2/boxes/base.html) for more info.)

Use [pycreateuserpkg](https://github.com/gregneagle/pycreateuserpkg) or [MacUserGenerator](https://github.com/ninxsoft/MacUserGenerator) to create a vagrant user.

![CreateUserPkg_screenshot](https://raw.githubusercontent.com/wiki/chilcote/vfuse/images/createuserpkg.png)

Download [outset](https://github.com/chilcote/outset/releases) and modify the [outset scripts](https://github.com/chilcote/vagrant-outset) as you see fit and create a package with the included [luggage](https://github.com/unixorn/luggage) Makefile or via whichever means you prefer.

Create a [package](https://github.com/chilcote/setup-resistant) to suppress the OS X Setup Assistant.

Launch AutoDMG and prepare your build.

![AutoDMG_prep_screenshot](https://raw.githubusercontent.com/wiki/chilcote/vfuse/images/autodmg_prep.png)

Build your image

![AutoDMG_build_screenshot](https://raw.githubusercontent.com/wiki/chilcote/vfuse/images/autodmg_build.png)

### Creating the VM

Now that you have a never-booted base dmg, use `vfuse` to convert it to a VMware Fusion VM. First, clone the repo.

    git clone git@github.com:chilcote/vfuse.git && cd vfuse

Make a copy of the `template.json` file and edit to your needs.
    
    cp -v template.json vagrant.json && vi vagrant.json

Here's the `vagrant.json` template I used for this exercise:

    {
        "input": "~/Desktop/vagrant-10.10.3-14D136.dmg",
        "output": "",
        "name": "osx-vagrant",
        "cache": false,
        "hw_version": 11,
        "mem_size": 4096,
        "disk_type": "",
        "bridged": false,
        "packer_template": "packer-template.json"
    }

Build your VM with `vfuse`.

    vfuse -t vagrant.json

You will see output indicating progress.

![vfuse_screenshot](https://raw.githubusercontent.com/wiki/chilcote/vfuse/images/vfuse_build.png)

### Building the vagrant box with packer

At this point, `packer-template.json` should have been updated by `vfuse` with the path of your VM. Now you can use packer to create the vagrant box. To help facilitate this, there are a few scripts in `packer-scripts` (forked from Tim Sutton's [osx-vm-templates scripts](https://github.com/timsutton/osx-vm-templates)) in the current working directory that packer will reference. These scripts will install VMware Tools, Apple's Command Line Tools, puppet, chef, and optionally run software update. 

The packer process will take quite a long time, since it launches the VM, runs these scripts, stops the VM, and compresses the disks. 

Run packer with the `build` argument to pass the template:

    packer build ./packer-template.json

VMware Fusion will launch and you will see the VM loading. You can ignore this window.

![fusion_screenshot](https://raw.githubusercontent.com/wiki/chilcote/vfuse/images/vmware_launch.png)

You will see some fairly verbose output about what packer is doing. You can see it waiting for an ssh connection and then running the scripts in `packer-scripts`.

![packer_screenshot](https://raw.githubusercontent.com/wiki/chilcote/vfuse/images/packer_build.png)

After several minutes of output, you will have a file named `packer_vmware-vmx_vmware.box` in the current directory.

![packer_end_screenshot](https://raw.githubusercontent.com/wiki/chilcote/vfuse/images/packer_end.png)

### Adding the vagrant box

Now that you have a vagrant box you can use, you can add it to your local vagrant boxes by using the `box add` argument

    vagrant box add osx103 packer_vmware-vmx_vmware.box

This process will also take several minutes.

![vagrant_add_screenshot](https://raw.githubusercontent.com/wiki/chilcote/vfuse/images/vagrant_add_output.png)

### Launching vagrant boxes

Now you can launch your vagrant box by initializing a Vagrantfile (if you don't have a custom one) and bringing it up.

    vagrant init osx103
    vagrant up

![vagrant_up_screenshot](https://raw.githubusercontent.com/wiki/chilcote/vfuse/images/vagrant_up.png)

If you're launching a 10.14 Mojave box, be sure to add this line to your Vagrantfile, or networking will not work: `ssh_info_public = true`