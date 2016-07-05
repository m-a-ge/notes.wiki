## Configure git to use proxy

Check what settings are used right now:
```bash
git config --global --get http.proxy
```

Use the following command to change http proxy server:
```bash
git config --global http.proxy http://proxyuser:proxypwd@proxy.server.com:8080
```

Reset settings:
```bash
git config --global --unset http.proxy
```