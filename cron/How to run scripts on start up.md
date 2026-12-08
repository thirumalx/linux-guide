## How to run scripts automatically when Ubuntu starts up?

### Use cron

Running `crontab -e` will allow you to edit your cron.

Adding a line like this to it:

```bash
@reboot /path/to/script >> /var/log/daily-backup.log 2>&1
```

will execute that script once your computer boots up.


### Start job after few minitues delay

```bash
@reboot sleep 60 ; /opt/janusgraph-1.0.0-rc2/bin/janusgraph-server.sh start
```

### Java  process

```bash
@reboot sleep 60 && cd /home/ubuntu/git/eureka-server && /usr/bin/java -jar /home/ubuntu/git/eureka-server/eureka-server.jar > /dev/null 2>&1 &
```