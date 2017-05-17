## Monitoring VMs

`vfuse` can be used in conjunction with [vserv](https://github.com/chilcote/vserv) to monitor VMs to ensure they are running.

### Installing vserv

[Create](https://github.com/chilcote/vserv/blob/master/Makefile) a `vserv` installer using [luggage](https://github.com/unixorn/luggage) or your package creation tool of choice.

Install `vserv` and load the LaunchAgent plist.

    sudo launchctl load -w /Library/LaunchAgents/com.github.vserv.monitor.plist

### Loading a VM to monitor

In this example, I'm sharing the dmg on `localhost` and want to cache the dmg. Here's the template I'm using:

    {
        "input": "http://localhost:8000/vagrant-10.10.3-14D136.dmg",
        "output": "~/Downloads",
        "name": "osx-10.10.3",
        "cache": true,
        "hw_version": 11,
        "mem_size": 2048,
        "disk_type": 0,
        "bridged": true
        "packer_template": ""
    }

Running `vfuse` with the `--start` argument against this template will download and cache the dmg, convert it to a VM, and then flag the VM for monitoring by `vserv`.

    vfuse -t 10.10.3.json --start

![vfuse_monitor_screenshot](https://raw.githubusercontent.com/wiki/chilcote/vfuse/images/vfuse_monitor.png)

After a few seconds, the VM will be loaded by the `vserv` service.

![vserv_load_screenshot](https://raw.githubusercontent.com/wiki/chilcote/vfuse/images/vserv_load.png)

You can run `vserv.py --list` to query what VMs are currently being monitored.  

![vserv_load_screenshot](https://raw.githubusercontent.com/wiki/chilcote/vfuse/images/vserv_list.png)

Any monitored VMs will automatically be re-loaded if they are inadvertently shut down. `vserv` logs to syslog so you can view the recent actions by tail-ing the system.log.

    tail -f /var/log/system.log |grep vserv

You can stop the VM from being monitored, and delete the VM, by running `vfuse --stop` against the Job ID. In the example above, the Job ID is `5676`.

    vfuse --stop 5676

![vserv_stop_screenshot](https://raw.githubusercontent.com/wiki/chilcote/vfuse/images/vserv_stop.png)
