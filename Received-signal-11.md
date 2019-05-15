## What's up with Fusion 11?

> This issue was fixed in 11.1.0. See [here](https://docs.vmware.com/en/VMware-Fusion/11.1.0/rn/VMware-Fusion-1110-Release-Notes.html)

VMware Fusion 11 was [released](https://docs.vmware.com/en/VMware-Fusion/11/rn/fusion-11-release-notes.html) on September 25, 2018 (with 11.0.1 [following](https://docs.vmware.com/en/VMware-Fusion/11/rn/fusion-1101-release-notes.html) on November 9, 2018). This release brought support for Windows 10 and macOS Mojave, and as such has been hotly anticipated by the community, myself included especially for the IPV6 bug fixes that were killing us in Fusion 10 and below.

When the [Tech Preview](https://blogs.vmware.com/teamfusion/2018/06/fusion-tech-preview-2018.html) was released in June, one of the first things I did was install it and add support in `vfuse` to use the new version. However, I was greeted with this sad trombone baritone of an error:

    Unable to create the source raw disk: The file specified is not a virtual disk (15)

Now, I had seen this sort of error before, and knew where to look.


### It's all a facade 

The damning truth about `vfuse` is that it's just a bunch of poorly written window dressing built around [two central VMware commands](https://github.com/chilcote/vfuse/blob/master/pkgroot/usr/local/vfuse/bin/vfuse#L364-L415). So when I saw the error above, I removed `vfuse` from the equation and tried out these commands directly.

First I created a bootable macOS DMG with AutoDMG(https://github.com/MagerValp/AutoDMG), then mounted the DMG with `hdiutil attach /path/to/dmg`, taking note of the device mount with `diskutil list`. For the sake of this example, assuming the device was mounted at `/dev/disk2`, I tried to create a VMware virtual disk backed by the partitions of the physical disk with:

    $ sudo "/Applications/VMware Fusion.app/Contents/Library/vmware-rawdiskCreator" create /dev/disk2 fullDevice ./disk2-link lsilogic

Expected result is that a link file named _disk2-link.vmdk_ should have been created in the current directory; however, `vmware-rawdiskCreator` exited with the error above.

Armed with this data, I opened a ticket with VMware, and thanks to some great champions within the company (Hi @mikeroysoft and @jr!), I got some traction on a fix, and I was thrilled to discover that the bug was indeed fixed in the shipping release of Fusion 11.

### Wait. If it got fixed why is it still broke? 

Unfortunately, VMware was unable to provide me a build with which to test, so while that particular bug that I reported was indeed fixed, I was unable to ascertain that _the entire process would work._

Remember how I just said that `vfuse` is built around _two_ commands? Well, those commands run in serial, and it was the first one that was broken and fixed via the bug report during the Tech Preview phase. I bet you can guess what happened when `vfuse` successfully ran that first command, and made its way to the second one.

Yep. 

So, back to square one. I ran the commands manually, and sure enough, it was the second one that fails with the new error:

    $ sudo /Applications/VMware\ Fusion.app/Contents/Library/vmware-vdiskmanager -r ./disk2-link.vmdk -t 0 ./macos-disk.vmdk
    Received signal 11.


I have a bug currently open with VMware and I'm hopeful that it will be fixed in a future release. I would encourage everyone who relies on this functionality to open their own bug report with VMware, and reference report no. 18931231409 if you want to pile on. More info and a quick example to replicate can be found [here](https://gist.github.com/chilcote/e044f844dcb28353446dd01f7415914c). 

> Note: Please be kind in your bug reports! We should be super grateful to VMware's support and management teams who have been very patient with these obscure issues.

### Enough with the bad news

OK. With all that background taken care of, let's talk about how you can continue to use `vfuse` alongside Fusion 11.

The first, obvious suggestion is that you can simply go back to using Fusion 10. Nothing has been removed in `vfuse` to stop supporting Fusion 10. Additionally, as suggested by @emily in the macadmin slack, you could move Fusion 10 to an alternate directory (put it on the Desktop, or in /Users/Shared), and then you can install Fusion 11 into /Applications and continue to use Fusion 10 as the source for `vfuse` by declaring it in your [template](https://github.com/chilcote/vfuse/wiki/Templates) with:

    "fusion_path": "/Path/To/Wherever/You/Put/VMware Fusion.app"

Done! Now you can make use of Fusion 10 to _build_ your VMs with `vfuse`, and Fusion 11 to _load_ them. You may get a prompt when starting up a VM that it needs to be "upgraded," and in my experience clicking OK results in a perfectly healthy bouncing baby VM.

### QEMU and Not U

As an alternative, you can use `qemu-img` to create your VMs. Now, I know I mentioned already, twice, that `vfuse` is just a thin wrapper around those fancy VMware binaries. But I'll let you in on a dirty little secret: _we don't need no stinking vmware-vdiskmanager_.

QEMU is a is a [free and open-source emulator that performs hardware virtualization](https://en.wikipedia.org/wiki/QEMU), while `qemu-img` is its corresponding disk image utility. Adding support for `qemu-img` was suggested by @tvsutton way back in [Feburary 2016](https://github.com/chilcote/vfuse/issues/24).

> Let's just take a moment to pause and think back to those halcyon days of early 2016, why don't we. _sigh_

Anyway, so the pieces are already in place to do an endrun around this bug, and get your business done without having to keep that old lump of Fusion 10 around, like some decorative lamp your Aunt gave you for your birthday in 2002. 

First, you need to install `qemu-img`. Now, you could use [homebrew](https://brew.sh/), like an animal. Which is fine. I mean, if you have to. But the more discerning among you will prefer to install it with [macports](https://www.macports.org/) like so:

    $ sudo port install qemu

Regardless of how you install it, `qemu-ing` will exist at some location, and you can instruct `vfuse` to use it by passing the `--use-qemu` flag:

    $ sudo vfuse -i foo.dmg --use-qemu /path/to/wherever/you/installed/qemu-img

If you don't supply a path, then `vfuse` will plug its nose and assume you installed it with `brew` and look for it at `/usr/local/bin/qemu-img`. Additionally, you can use a template and define the path to `qemu-img` there. Here is a sanitized Mojave template I'm currently providing out for folks who have Fusion 11 installed:

    {
      "output_name": "Mojave",
      "source_dmg": "https://example.com/vms/osx-10.14.1-18B75.apfs.dmg",
      "checksum": "ef4db95ce9e363399b7645140c46222f1978f709b8ec0cbb3ec0021f27ef1f79",
      "cache": true,
      "snapshot": true,
      "serial_number": "random",
      "use_qemu": true,
      "qemu_path": "/opt/local/bin/qemu-img"
    }

Again, you can edit the `qemu_path` in that template to point to where you have installed `qemu-img`, and if you leave it blank, then `vfuse` will try to find it in `/usr/local/bin/qemu-img`.

### Conclusion

While it's a bit of a pain to work around the Fusion 11 bug at this time, we have options available to us to continue building macOS VMs.
