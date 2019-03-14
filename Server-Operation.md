# Bash Commands

### Allocated Disk Space

1. List volumes and usage:
```bash
$ df -h
```

2. Check the free available space in the Volume group
```bash
$ vgdisplay /dev/mapper/root_vg
```

3. Extend the volume (here, adding 8GB)
```bash
$ lvextend -L +8G /dev/mapper/root_vg-var_lv
```

4. Expand the volume:
```bash
$ sudo xfs_growfs /dev/mapper/root_vg-var_lv
```
5. All done.

### Miscellaneous:

run all shell scripts inside a folder

```
for shfile in *.sh; do sudo bash ./$shfile; done
```

scp transfer files from local to remote directory:

```
scp /Users/ZWL/Documents/GitHub/transportation-data-publishing/transportation-data-publishing/config/secrets.py liangz@atdatmsscript:transportation-data-publishing/transportation-data-publishing/config/
```

### Amazon AWS

connect to instance

```
ssh -i "<rse_key_filename>"  ec2-user@<server_ip>
```

CiscoAnyConnectVPN:

162.89.0.30/Telework


