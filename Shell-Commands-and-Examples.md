Useful shell commands and exaples

### OS version

```bash
lsb_release -a # Ubuntu specific version information

uname -a
```

## Network
### Donwload files with `cURL`
```bash
curl -OL example.com/code.zip
# -O -> save file using the same name as on the server
# -L -> follow redirects
```
```bash
netstat -tlpn | grep mysql
```


--------
```bash
ps -ef | grep mysql

grep port /etc/mysql/my.cnf

grep -riI ssmtp /var/log  # finds ssmtp logs
```

```bash
date

cal

df

free

pwd

cd

ls

```
