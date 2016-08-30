
# HOWTOs
## Creating a New Sudo User
```bash
# 1. connect to the sever
ssh root@server_ip_address
# 2. add a new user
adduser username
# 3. add a new user to sudo group
usermod -aG sudo username
# 4. Test sudo access on new user account
su - username
sudo ls -la /root
```