If you use bonding (or how you call it), you may have to disable FCoE services to avoid issues, even if you don't use them.

```
systemctl stop fcoe
systemctl stop xs-fcoe
systemctl disable fcoe
systemctl disable xs-fcoe
```

See also https://support.citrix.com/article/CTX229847