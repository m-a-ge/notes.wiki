
## Installation
Debian based Linux System:
```sh
apt-get install openvpn easy-rsa
```
easy-rsa will help to create rsa keys

The following directory contains useful examples:
```sh
cd /usr/share/doc/openvpn/examples/
cd sample-config-files

gunzip -c server.conf.gz > /etc/openvpn/server.conf
```

Modify the following settings in `server.conf`
```sh
nano /etc/openvpn/server.conf

> dh dh2048.pem # change to
> push "redirect-gateway def1 bypass-dhcp" # uncomment

> push "dhcp-option DNS 8.8.8.8"
> push "dhcp-option DNS 8.8.4.4"

> user nobody
> group nogroup
```
`push` command sends settings to clients

Forwarding traffic:
```sh
cat /proc/sys/net/ipv4/ip_forward

echo 1 > /proc/sys/net/ipv4/ip_forward

nano /etc/sysctl.conf
> net.ipv4.ip._forward=1 # uncomment
```

iptable configuration using `ufw`
```sh
nano /etc/default/ufw

> DEFAULT_FORWARD_POLICY="ACCEPT" # change

nano /etc/ufw/before.rules
> * nat
> :POSTROUTING ACCEPT [0.0]
> - A POSTROUTING -s 10.8.0.0/8 -o eth0 -j MASQUERADE
> COMMIT

ufw enable
ufw status
```
## Generating Server Keys with easy-rsa
```sh
cd /usr/share/easy-rsa/

cp -r /usr/share/easy-rsa/ /etc/openvpn
mkdir /etc/openvpn/keys

nano /etc/openvpn/easy-rsa/vars
> export KEY_ORG="" # change accordingly
> export KEY_EMAIL="" # change accordingly

openssl dhparam -out /etc/openvpn/dh2048.pem 2048

cd /etc/openvpn/easy-rsa/
. ./vars
./clean-all
# certificate authority
./build-ca
# key server
./build-key-server server

ls keys
cp server.crt server.key ca.crt /etc/openvpn/
ls /etc/openvpn/

service openvpn start
service openvpn status
```

## Generating Client Keys with easy-rsa
```sh
cd /etc/openvpn/easy-rsa/
./build-key client_name

# move created keys to separate directory for better management
mkdir ~/client_name

# copy configuration file for the client
cd /usr/share/doc/openvpn/examples/sample-config-files/
cp client.conf ~/client_name/
cd ~/client_name/
# rename conf file to .ovpn since the client software is expecting this extension
mv client_name.conf client_name.ovpn

# copy keys and certificates to client dedicated directory
cd /etc/openvpn/easy-rsa/keys
cp ca.crt client_name.crt client_name.key ~/client_name/

# Change settings for client_name
cd ~/client_name/
nano client_name.ovpn
> remote x.x.x.x 1194 # change accrodingly to your server ip

> user nobody   # uncomment
> group nogroup # uncomment

# comment the following lines because unified will be created
# ca ca.crt
# cert client.crt
# key client.key

echo "<ca>" >> client_name.ovpn
echo ca.crt >> client_name.ovpn
echo "</ca>" >> client_name.ovpn

echo "<cert>" >> client_name.ovpn
echo client_name.crt >> client_name.ovpn
echo </cert> >> client_name.ovpn

echo "<key>" >> client_name.ovpn
echo client_name.key>> client_name.ovpn
echo </key> >> client_name.ovpn

# get .ovpn file on client machine
> scp user@x.x.x.x:client_name/client_name.ovpn .
> sudo openvpn client_name.ovpn 
```