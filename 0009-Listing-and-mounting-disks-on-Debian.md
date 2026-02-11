To list and mount disks on a Debian system, you will

==use standard Linux command-line tools==. The process involves identifying available drives and partitions, creating a mount point, and then using the `mount` command. 

1. Listing Disks

Several commands can be used to list disks and their partitions:

- **`lsblk`**: This command lists all block devices (disks) in a tree-like format, showing their size, type, and current mount points. This is generally the preferred tool as it provides a clear overview.
    
    bash
    

- ```
    lsblk -f
    ```
    
    The `-f` option shows filesystem information (UUID, FSTYPE, etc.), which is helpful for permanent mounting configurations.
- **`fdisk -l`**: This command displays partition tables and partitions on the system.
    
    bash
    
- ```
    sudo fdisk -l
    ```
    
- **`df`**: This command is used to check disk space usage and lists currently mounted filesystems and their mount points.
    
    bash
    

```
df -hT
```

The `-h` option provides human-readable output (e.g., GB, MB), and `-T` shows the filesystem type. 

2. Mounting Disks

Once you've identified the disk/partition you want to mount (e.g., `/dev/sdb1`), the process is as follows:

A. Temporary Mounting (mount is lost after reboot) 

1. **Create a mount point**: A mount point is simply a directory where the disk's contents will be accessible.
    
    bash
    

- ```
    sudo mkdir /mnt/mydata
    ```
    
    (You can replace `/mnt/mydata` with any empty directory you prefer, e.g., `/data01`).
- **Mount the disk**: Use the `mount` command, specifying the device and the mount point.
    
    bash
    
- ```
    sudo mount /dev/sdb1 /mnt/mydata
    ```
    
    If it's an NTFS filesystem, you might need the `ntfs-3g` package (install with `sudo apt install ntfs-3g`).
- **Verify the mount**: Run `lsblk` or `df` again to confirm it is mounted correctly. 

B. Permanent Mounting (mount persists after reboot) 

To make a disk mount automatically at boot time, you need to edit the File Systems Table (`/etc/fstab`). 

1. **Get the disk's UUID**: Using the UUID is more reliable than using the device name (like `/dev/sdb1`) because device names can change if you add or remove other drives.
    
    bash
    

- ```
    lsblk -f
    # or
    sudo blkid
    ```
    
    Copy the UUID for your target partition.
- **Edit the `fstab` file**: Use a text editor like `nano` or `vim` to open the file with root privileges:
    
    bash
    
- ```
    sudo nano /etc/fstab
    ```
    
- **Add an entry to the `fstab`**: Add a new line at the end of the file using the following format. Replace the UUID and mount point with your specific information:
    
    ```
    UUID=YOUR_UUID_HERE   /mnt/mydata   ext4   defaults   0 0
    ```
    
    - **YOUR_UUID_HERE**: The UUID you copied earlier.
    - **/mnt/mydata**: Your chosen mount point.
    - **ext4**: The filesystem type (e.g., `ext4`, `ntfs-3g`, `xfs`).
    - **defaults**: Standard mount options.
    - **0 0**: Used by the `dump` utility and `fsck` check order, generally leave as `0 0`.
- **Save and exit** the editor.
- **Test the entry**: You can use the `mount -a` command to attempt mounting all entries in `fstab`. If there are no errors, your configuration is likely correct and will work after a reboot.
    
    bash
    

```
sudo mount -a
```