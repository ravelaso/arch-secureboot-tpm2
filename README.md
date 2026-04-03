# Arch + SecureBoot + TPM2 + UKI + systemd-boot

This "guide" is the end result of my exploration trying to setup secureboot and having the TPM2 chip auto-unlock the root partition. Also, you will learn how to do it in a separate UKI (Unified Kernel Image) so that we don't mess up our initial image.

## Before Start.

I use archinstall to quickly install arch with the desktop I need and already setup LUKS, and UKI, straight out of the box.

So if you are installing it from scratch, make sure you have LUKS encryption setup and you are using UKI.

This guide only works with systemd-boot not GRUB.

## 1. BIOS Setup

We need to enable setup mode for SecureBoot in our BIOS, this depends on the manufacturer, sometimes you just need to remove all keys or set it to custom and set it manually in setup mode etc... Research how to set the SecureBoot to setup mode and then boot into your installed arch system.

## 2. SecureBoot

We will use `sbctl` an utility that will help us generate keys and sign our images. It contains already a hook for `mkinitcpio` so whenever even `pacman` installs a new kernel, it will be signed automatically.

To do this we install the package:

```bash
sudo pacman -S sbctl
```

We can check our secure boot is in setup mode by:

```bash
sbctl status
```

We should get a message with; sbctl is not installed, and setup mode is enabled. This is fine, we will start now by generating our keys:

```bash
sudo sbctl create-keys
```

Then we will enroll them (also including microsoft ones, just to be safe):

```bash
sudo sbctl enroll-keys -m
```

Then we can get the list of files to sign by doing:

```bash
sudo sbctl verify
```

This will show us a list of files but we commonly just need the.efi files...

```bash
sudo sbctl sign -s /boot/EFI/Linux/arch-linux-fallback.efi
sudo sbctl sign -s /boot/EFI/Linux/arch-linux.efi
sudo sbctl sign -s /boot/EFI/systemd/systemd-bootx64.efi
sudo sbctl sign -s /boot/EFI/BOOT/BOOTX64.EFI
```
We can proceed to reboot now, and when comming back, SecureBoot should be enabled and if we run `sbctl status` we should see something like this:

```bash
Installed:      ✓ sbctl is installed
Owner GUID:     some-random-guid
Setup Mode:     ✓ Disabled
Secure Boot:    ✓ Enabled
Vendor Keys:    microsoft
```

## 3. MKINITCPIO

Before we mess with TPM2 since we need to change the mkinitcpio hooks to use the **systemd** and **sd-encrypt** instead of **udev** and **encrypt** hooks. We can create a new image to boot and keep our current so in case of a fatal error, we can still just boot to our original one.

To do so **first backup the existing preset**

```bash
sudo cp /etc/mkinitcpio.d/linux.preset /etc/mkinitcpio.d/linux.preset.bak
```

Let's create a **new config based on the default** for `mkinitcpio`

```bash
sudo cp /etc/mkinitcpio.conf /etc/mkinitcpio-tpm2.conf
```

Edit the new one:

```bash
sudo nano /etc/mkinitcpio-tpm2.conf
```

**Replace** the whole HOOKs line with:

```bash
HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole sd-encrypt block filesystems fsck)
```

Now we can edit the preset file:

```bash
sudo nano /etc/mkinitcpio.d/linux.preset
```

You will see something like this:

```bash
# mkinitcpio preset file for the 'linux' package

#ALL_config="/etc/mkinitcpio.conf"
ALL_kver="/boot/vmlinuz-linux"

PRESETS=('default' 'fallback')

#default_config="/etc/mkinitcpio.conf"
#default_image="/boot/initramfs-linux.img"
default_uki="esp/EFI/Linux/arch-linux.efi"
default_options="--splash=/usr/share/systemd/bootctl/splash-arch.bmp"

#fallback_config="/etc/mkinitcpio.conf"
#fallback_image="/boot/initramfs-linux-fallback.img"
fallback_uki="esp/EFI/Linux/arch-linux-fallback.efi"
fallback_options="-S autodetect"
```

We will edit the PRESETS to add a new one, I will call it tpm2 then we can uncomment the default and fallback _config to keep them pointing to our default **mkinitcpio.conf** but our tpm2_config will point to the new **mkinitcpio-tpm2.conf** which contains the new hooks.

It should look like this:

```bash
# mkinitcpio preset file for the 'linux' package

#ALL_config="/etc/mkinitcpio.conf"
ALL_kver="/boot/vmlinuz-linux"

# Add tpm2
PRESETS=('default' 'fallback' 'tpm2')

# Uncomment default config
default_config="/etc/mkinitcpio.conf"
#default_image="/boot/initramfs-linux.img"
default_uki="esp/EFI/Linux/arch-linux.efi"
default_options="--splash=/usr/share/systemd/bootctl/splash-arch.bmp"

# Uncomment fallback config
fallback_config="/etc/mkinitcpio.conf"
#fallback_image="/boot/initramfs-linux-fallback.img"
fallback_uki="esp/EFI/Linux/arch-linux-fallback.efi"
fallback_options="-S autodetect"

# Add new uki image with its own config
tpm2_config="/etc/mkinitcpio-tpm2.conf"
tpm2_uki="/boot/EFI/Linux/arch-tpm2.efi"
```


Now we have an issue, all these configurations are loading the same `/etc/kernel/cmdline` file. If you installed using **archinstall** you should see in that file a crypdevice that tells the encrypt hook what to do to decrypt the drive.

If we want to use TPM2 and also keep our default images in case of issues, we need different cmdlines for each image. Fear not, there is a solution, in the `*_options=` section we can add a flag `--cmdline /path/to/it`. 

Here is my version and you can see you can keep the --splash if you wish to.

```bash
# mkinitcpio preset file for the 'linux' package

#ALL_config="/etc/mkinitcpio.conf"
ALL_kver="/boot/vmlinuz-linux"

PRESETS=('default' 'fallback' 'tpm2')

default_config="/etc/mkinitcpio.conf"
#default_image="/boot/initramfs-linux.img"
default_uki="/boot/EFI/Linux/arch-linux.efi"
default_options="--cmdline=/etc/kernel/cmdline.d/linux.conf --splash /usr/share/systemd/bootctl/splash-arch.bmp"

fallback_config="/etc/mkinitcpio.conf"
#fallback_image="/boot/initramfs-linux-fallback.img"
fallback_uki="/boot/EFI/Linux/arch-linux-fallback.efi"
fallback_options="--cmdline=/etc/kernel/cmdline.d/linux.conf -S autodetect"

tpm2_config="/etc/mkinitcpio-tpm2.conf"
tpm2_uki="/boot/EFI/Linux/arch-tpm2.efi"
tpm2_options="--cmdline /etc/kernel/cmdline.d/linux-tpm2.conf --splash /usr/share/systemd/bootctl/splash-arch.bmp"

```

The new change is, I am now pointing to new conf files for cmdline files.
So we can already copy the default one we are going to use, which is already located in `/etc/kernel/cmdline` so we can easily leave it as a back up and copy it to the new folder.

(In case you dont have the folder)
```bash
sudo mkdir /etc/kernel/cmdline.d
```

Copy the default cmdline:

```bash
sudo cp /etc/kernel/cmdline /etc/kernel/cmdline.d/linux.conf
```


For the new file, we need the UUID of the LUKS container and the decrypted volume, we can get it easily by running:

```bash
lsblk -o NAME,TYPE,UUID,PARTUUID,MOUNTPOINTS
```

My output is:

```bash
NAME        TYPE  UUID                                 PARTUUID                             MOUNTPOINTS
sda         disk
└─sda1      part  02806CB0806CAC3B                     957cfb37-919d-40a4-82ee-39e401ba872b
sdb         disk
└─sdb1      part  b81dd27f-3ff6-428e-be20-2aa8efbb84ff b837d58b-72f4-4763-a244-fa1115003836 /mnt/870EVO
zram0       disk  10b6517b-6378-4c15-82dc-51ebdd14a963                                      [SWAP]
nvme0n1     disk
├─nvme0n1p1 part  1323-33A8                            b8891265-7b5c-4622-88f9-8cfb03941213 /boot
└─nvme0n1p2 part  f1ad6bb4-f532-4c2e-bb01-45427b2f6cf4 a041c7dc-031f-4e7c-8f21-6040c1acc016
  └─root    crypt 3e0b1c66-ffa6-4f21-877b-faa027359773                                      /
```

So the container is **nvme0n1p2** so: f1ad6bb4-f532-4c2e-bb01-45427b2f6cf4 and the decrypted partition is **root**, so: 3e0b1c66-ffa6-4f21-877b-faa027359773.
Cryptdevice in the default image might use PARTUUID instead.

Now we can create our new config for the new image

```bash
sudo nano /etc/kernel/cmdline.d/linux-tpm2.conf
```

So now we map them by:

```sh
luks.uuid=<UUID of LUKS container> root=UUID=<UUID of decrypted dm-crypt volume> rw
```

In my case, like this (I also have some other flags like rootfstype etc): 

```bash 
luks.uuid=f1ad6bb4-f532-4c2e-bb01-45427b2f6cf4 root=UUID=3e0b1c66-ffa6-4f21-877b-faa027359773 zswap.enabled=0 rw rootfstype=ext4
```

Now we can build them all:

```bash
sudo mkinitcpio -P
```


## Enabling TPM2

We are secure, to now have always a default system boot, and one where we will work on the TPM so we are protected to break our system now!

To enroll the TPM2 keys we can use this command, where `container` must be replaced where you have the container encrypted, you just saw in the last step, in my case is nvme0n1p2 so:

```bash
sudo systemd-cryptenroll /dev/nvme0n1p2 --tpm2-device=auto --tpm2-pcrs=7+15
```

This will ask you your passphrase to unlock and setup the tpm.

You can also verify there is a TPM slot now with:

```bash
sudo cryptsetup luksDump /dev/nvme0n1p2
```

Finally we need to rebuild again:
```bash
sudo mkinitcpio -P
```

If we reboot now we should be able to test the tpm2 and if that fails and hangs we can always come back to the default image where we enter the passphrase and we can keep troubleshooting...




# Multiple device unlock

If you have /home partition on a different device than root */*

I did this without the cmdline file.

You can create a /etc/crypttab.initramfs file:

```bash
root UUID=e3a1f2c7-7292-4d48-8443-0cd67bb484d6 none luks tpm2-device=auto
home UUID=e2e91803-fe74-4560-baaa-1f69865d63b4 none luks tpm2-device=auto
```
After enabling the tpm2, this file will be loaded into initramfs when you perform

```bash
sudo mkinitcpio -P
```



This is a very quick guide, I will update further...










****
