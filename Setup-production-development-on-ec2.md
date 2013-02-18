## EC2 Basic Setting

public DNS : xxx.compute.amazonaws.com
info : Ubuntu 12.04 LTS
EBS : 300GB

## Login

`ssh -i ~/.ec2/xx-project.pem ubuntu@xxx.compute.amazonaws.com`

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