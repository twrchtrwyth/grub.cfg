# What is this for?

This file is to help get Arch Linux running on an Asus X205TA, which uses a 32-bit bootloader to launch a 64-bit OS.


# Creating a bootable Arch USB

Fundamentally this is largely the same process as in the official guide, but a 32-bit bootloader must also be added to the bootable medium (USB drive in my case).
We use this to generate a `bootia32.efi` file we will later transfer to the live installation USB.

First, download the `grub.cfg` file in this repo.

Before the next step, you must edit the `grub.cfg` file and ensure all instances of `ARCH_YYYYMM` match those of the ISO you are installing.

Once this is done, in the same directory as the `grub.cfg` file run the following command:

```sh
grub-mkstandalone -v \
    -d /usr/lib/grub/i386-efi \
    -O i386-efi \
    --modules='part_gpt part_msdos' \
    --fonts=unicode \
    --locales=uk \
    --themes='' \
    -o ./bootia32.efi \
    /boot/grub/grub.cfg=./grub.cfg
```

Prepare the USB:

```
# Typically on my machine the USB shows up as /dev/sdb - adjust as necessary.
mkfs.vfat -F 32 /dev/sdb1 -n ARCH_YYYYMM
mkdir /tmp/usb
mount /dev/sdb1 /tmp/usb
mkdir /tmp/iso
mount path/to/archlinux.iso /tmp/iso -o loop
cp -rv /tmp/iso/* /tmp/usb
# Then copy bootloader over
cp -v path/to/bootia32.efi /tmp/usb/EFI/BOOT/
umount /tmp/iso
umount /tmp/usb
```

Install as per the guide on the [Arch Wiki][].  After installation:

```sh
mount /dev/mmcblk2p2 /mnt
mount /dev/mmcblk2p1 /mnt/boot  # This is the EFI partition.
arch-chroot /mnt
grub-install \
    --target=i386-efi \
    --efi-directory=boot \
    --bootloader-id=grub_uefi \
    --recheck
grub-mkconfig -o boot/grub/grub.cfg
```

[Arch Wiki]: https://wiki.archlinux.org/title/Installation_guide
