# Bash Commands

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


