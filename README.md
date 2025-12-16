# Early `vfio-pci` Isolate

Automates very early isolation of PCIe devices for passthrough to virtual machines. This tool solves a few problems at
once:
1. Some devices are bound to their drivers very early in the boot process, and cannot be re-bound to `vfio-pci` later
2. Initializing some storage devices on the host *(e.g. containing RAIDs)* can delay or prevent boot, or be dangerous   
3. It's common to use multiple similar NVMe devices that share the same `vendor:device` pairs. This allows for isolation
   of NVMe devices by their serial numbers instead.

This tool started as a [hacky script in ~2015](https://gist.github.com/kiler129/4f765e8fdc41e1709f1f34f7f8f41706) in
attempt to prevent a second SATA controller from being bound by the early `ahci` driver. This is a more robust and
improved version, that will survive updates.

## Installation
Currently, there isn't a premade package. To install the tool, simply files from `etc` directory to their respective 
locations in `/etc`. Make sure to make scripts executable:
```bash
chmod +x /etc/initramfs-tools/scripts/init-top/00-early-vfio-pci-isolate
chmod +x /etc/initramfs-tools/hooks/vfio-pci-isolate
```

## Usage
### Configuration
The `/etc/initramfs-tools/conf.d/vfio-pci-isolate` contains an example configuration:

- `ISOLATE_PCI_IDS`
   - List of comma-separated PCIe devices IDs to bind during early boot, e.g.: `10de:1cb3,10de:0fb9,8086:1c02`
   - You can get IDs of devices by running `lspci -tvnn`. Example below shows Quadro P400 GPU with ID `10de:1cb3`:
     ```
     # lspci -tvnn
     -[0000:00]-+-00.0  Intel Corporation 82G33/G31/P35/P31 Express DRAM Controller [8086:29c0]
                #...
                +-1c.1-[02]--+-00.0  NVIDIA Corporation GP107GL [Quadro P400] [10de:1cb3]
                |            \-00.1  NVIDIA Corporation GP107GL High Definition Audio Controller [10de:0fb9]
                +-1c.2-[03]--
     ```
- `ISOLATE_NVME_SNS`
  - List of comma-separated S/Ns of NVMe devices to be isolated/excluded from host access and dedicated for passthrough,
    e.g. `ISOLATE_NVME_SNS=BADC0FFEE,S1234foo`
  - You can get IDs of NVMe devices by running `nvme list` *(on Proxmox it needs to be installed using `apt install nvme-cli`):
    ```
    # nvme list
    Node                  Generic               SN                   Model
    --------------------- --------------------- -------------------- ----------------------------------------
    /dev/nvme0n1          /dev/ng0n1            deadbeef             QEMU NVMe Ctrl    
    /dev/nvme1n1          /dev/ng1n1            BADC0FFEE            QEMU NVMe Ctrl    
    ```

### Persisting changes
**After every change** of the configuration [the `initramfs`](https://wiki.debian.org/initramfs#What_is_an_initramfs) 
must be rebuilt:
- `update-initramfs -u -k $(uname -r)`
- Additionally, if using Proxmox 7+ on UEFI: `proxmox-boot-tool refresh`

## Troubleshooting
### Overwriting isolation without a working system
If you happen to land on `(initramfs)` recovery/emergency screen, you probably accidentally isolated your boot device.
Reboot and in the boot menu press `e` and then add `ISOLATE_PCI_IDS=` or `ISOLATE_NVME_SNS=` to the end of the line 
starting with `linux /boot`.

### Previously isolated devices are not anymore
Some tutorials recommend isolating devices by creating a file similar to this:
```
# cat /etc/modprobe.d/vfio-pci.conf
options vfio-pci ids=1234:5678
```

As this tool loads `vfio-pci`, there could only be a single list of PCIe IDs. Simply move all IDs from the old file
to `ISOLATE_PCI_IDS` configuration variable. During the initramfs rebuild the tool will actually warn you if such 
configuration is detected:
```
# update-initramfs -u -k $(uname -r)
update-initramfs: Generating /boot/initrd.img-6.14.8-2-pve
W: Your modprobe config contains ids for "vfio-pci" - these options will be ignored!   <====
/etc/modprobe.d/vfio-pci.conf:options vfio-pci foo=bar ids=1234:5678                   <====
```

### It doesn't seem to work at all?
1. Check `lspci -knn`: it should list `vfio-pci` as an active driver:
   ```
   # lspci -knn
   ...
   00:1f.2 SATA controller [0106]: Intel Corporation 6 Series/C200 Series Chipset Family SATA AHCI Controller [8086:1c02] (rev 05)
       Subsystem: Hewlett-Packard Company 6 Series/C200 Series Chipset Family 6 port Desktop SATA AHCI Controller [103c:330d]
       Kernel driver in use: vfio-pci
       Kernel modules: ahci   
   ```
2. Check if `vfio-pci` is able to capture the device. You may see errors in `dmesg | grep vfio-pci`
3. Check initramfs log (advanced)
   - Reboot
   - Press `e` in the boot menu
   - Remove `quiet` add `debug` to the line containing something like `linux /boot/...`
   - After system boots, check log file in `/run/initramfs/initramfs.debug` that should list what the `00-early-vfio...`
     script is doing

### `Unable to change power state from D0 to D3hot, device inaccessible`
Your device's power management and bus reset is broken, so it's either a device from nVidia or Google. Disable hotplug
in the BIOS on the port where device is plugged in. If that fails you may need to add `pcie_aspm=off` to your kernel
boot params.

## Technical details
So what is *the* actual problem that led to this tool?

### Isolating devices early is hard
Normally preventing drivers on the host from binding a device is quite simple:
1. If you have only one device using a driver (e.g. `nouveau`) you can add it to `/etc/modprobe.d/some-file.conf` as 
   `blacklist nouveau`. It will never load and `vfio-pci` will grab the device on first start of a virtual machine.
2. If you have multiple, and they're normal devices you just add `options vfio-pci ids=8086:1c02` to some file in
   `/etc/modprobe.d/`. The first time VM starts, it will load `vfio-pci` 

However, these will not work if your device is handled by something loaded very early in the boot process... like a 
driver for your second SATA controller:
1. You cannot blacklist `ahci` because you will prevent all controllers from working (=no boot volume)
2. You cannot use `modprobe.d` to set options because `vfio-pci` loads way later than root fs mounting

To fix this the `vfio-pci` kernel module must be available before rootfs is attached, and it must load before any other
modules load. Failing to do so can create a mess, e.g. when a device containing ZFS is yanked out of the host.

### Isolating by anything but PCIe ID is hard
PCI Express [doesn't have a way to uniquely identify devices](https://en.wikipedia.org/wiki/PCI_configuration_space#Standardized_registers). 
All subsystems in the kernel can generally identify devices based on either their `VendorId:DeviceId` pairs, or location 
in the [PCIe tree](https://tldp.org/LDP/tlk/dd/pci.html). The former is often shared by multiple *similar* devices 
(e.g. all sizes of the same NVMe SSD from the same product series). The later *shouldn't* change all that much, but in 
practice it does with BIOS settings/BIOS updates/reboots/adding-and-removing devices. On server platforms, it's 
sometimes possible to use physical slot locations, but even that isn't 100% stable.

Thus, it's in my opinion sane to use serial numbers of NVMe disks. All of them have them, and they should be reasonably
unique. However, as S/N isn't a property of a PCIe device but NVMe device (a layer lower), the `vfio-pci` doesn't 
support it out of the box.

It's worth mentioning that the guaranteed-globally-unique identifier for SSDs is usually EUI64. However, it is a 
property of an NVMe namespace and not device. Thus, it is only identifying devices on consumer drives that don't support
more than one namespace and happen to print EUI64 on the label.

## Useful commands
Here's a list of common commands you may need while playing with `vfio-pci` isolation. It's mostly here to save ~~anyone~~
myself from googling *"how to do X"*.

### Check if the proper drive is in use
```shell
# Query by VID:DID
# lspci -knn -d '144d:a80a'
45:00.0 Non-Volatile memory controller [0108]: Samsung Electronics Co Ltd NVMe SSD Controller PM9A1/PM9A3/980PRO [144d:a80a]
	Subsystem: Samsung Electronics Co Ltd NVMe SSD Controller PM9A1/PM9A3/980PRO (SSD 980 PRO) [144d:a801]
	Kernel driver in use: vfio-pci
	Kernel modules: nvme

# Query by address
# lspci -knn -s '0000:c1:00.0'
c1:00.0 Non-Volatile memory controller [0108]: Samsung Electronics Co Ltd NVMe SSD Controller PM9A1/PM9A3/980PRO [144d:a80a]
	Subsystem: Samsung Electronics Co Ltd NVMe SSD Controller PM9A1/PM9A3/980PRO (SSD 980 PRO) [144d:a801]
	Kernel driver in use: vfio-pci
	Kernel modules: nvme
```

### Rebind NVMe to host without reboot
```shell
# echo '0000:c1:00.0' > /sys/bus/pci/drivers/vfio-pci/unbind
# echo '0000:c1:00.0' > /sys/bus/pci/drivers/nvme/bind
# dmesg | tail -n 10
...
[559739.769676] nvme nvme0: pci function 0000:c1:00.0
[559739.780328] nvme nvme0: D3 entry latency set to 10 seconds
[559739.802114] nvme nvme0: 64/0/0 default/read/poll queues
[559739.820818]  nvme0n1: p1 p2 p3 p4
```
