## Script Management

[Data Publication Log](http://transportation.austintexas.io/publisher/)
- The page shows the most recent status of each job with a log for the last 500 when you click on one.

- watch job server from timing out

knack-proxy is a flask app, link to repo. It takes 311 service request from CTM ESB. Proxy for knack api since certificates. If it goes down it will break the 311 integration with the data tracker with TMC relies on. The flask app has never had issues but sometimes the ESB to proxy integration goes down. TMC will say that they aren't getting update Service Requests in data tracker. Omar is the person to talk to if ESB is having errors.

311 -> ESB -> knack-proxy -> Knack

cctv-service is a sanic app, link to repo. 
Since we converted it Sanic we haven't had issues with it failing. But we did with Flask and never found the root issues.
If it goes down, log into atd-data01 via ssh and restart the containerized app with `docker restart cctv-service`.

If atd-data01 crashes, it would just need to be restarted insert bash command `sudo reboot`. All of the data scripts are on cron jobs and will restart at various times. The two service app in docker containers do need to be restarted manually.
## Bash Commands

### Allocate Disk Space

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


