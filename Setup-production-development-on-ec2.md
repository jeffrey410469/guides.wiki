
### 把 PasswordAuthentication 改成 yes

`sudo vim /etc/ssh/sshd_config setting`

把 `PasswordAuthentication no` 改成 `PasswordAuthentication yes`

`sudo /etc/init.d/sshd restart`

## Mount EBS

```
sudo mv /home /backhome
sudo mkfs.ext3 /dev/xvdc
sudo mount -t ext3 /dev/xvdc /home
sudo /backhome/ubuntu /home/ubuntu
```
