If you use bonding (or how you call it), you _have_ to disable FCoE!

```
systemctl stop fcoe
systemctl stop xs-fcoe
systemctl disable fcoe
systemctl disable xs-fcoe
```

See also https://support.citrix.com/article/CTX229847