
* LVM

    * 500 MiB /boot with the product's default fstype (ext4 on Fedora)

    On each disk that has free space, create a single LVM PV and grow it
    as large as possible.

    Create a single VG using all of the newly-allocated PVs.

    Create LVs for root, swap and, depending on VG size, home as follows:

    * root is growable up to 50 GiB
    * swap size depends on the amount of memory present and is limited to
      10% of total initial free space
    * home is only created if the initial free space exceeds 50 GiB and
      grows to fill the VG

* Partition

    * 500 MiB /boot with the product's default fstype (ext4 on Fedora)
    * swap partition sized based on available memory and limited to 10% of
      initial free space
    * root partition that grows as large as possible

* LVM Thin Provisioning

    Same as LVM except that root and home are allocated as thin volumes
    from a thin pool which occupies the remainder of the VG after swap is
    allocated.

* BTRFS

    * 500 MiB /boot with the product's default fstype (ext4 on Fedora)
    * swap partition sized based on available memory and limited to 10% of
      initial free space

    On each disk that has free space, create a single member partition and
    grow it as large as possible.

    Create a single BTRFS volume using the growable member partitions.

    Create BTRFS subvolumes for root and home within the BTRFS volume.


