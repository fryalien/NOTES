UEFI firmware's internal storage (NVRAM) is full.
It is related to Secure Boot and the storage of security keys.

The likely problem is that your UM350's UEFI NVRAM has insufficient free space.


>List all the entries

```
sudo efibootmgr
```

>See available space

```
df -h /sys/firmware/efi/efivars
```

>Delete specific entry

```
sudo efibootmgr -b 0004 -B
```

>Don't delete the one with a * and your disk

>Look at the boot order
