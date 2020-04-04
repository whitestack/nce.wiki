You can change some XAPI values for some specific cases.

⚠️ Those changes aren't officially supported, and will be also wiped after an ISO upgrade ⚠️ 

### 24h task timeout

Edit the `/etc/xapi.conf` file, and uncomment/change that line:

```
# pending_task_timeout = 86400 # 1 day in seconds
```

To:


```
# pending_task_timeout = 172800 # 2 days in seconds
```

Don't forget to restart the toolstack after that with a `xe-toolstack-restart`.