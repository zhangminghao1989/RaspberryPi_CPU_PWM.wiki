# 文件下载
运行以下命令下载脚本
```Bash
git clone https://github.com/tankririri/RaspberryPi_CPU_PWM.git
```

# 配置系统环境
我这里装的是xbian的系统，所以用户名是xbian，如果用的是官方rasbian系统，用户名就是pi。
由于脚本运行在一般用户下，所以对日志文件的访问会产生权限问题，第一次运行的时候需要将/var/log/cpu-fan/cpu-fan.log文件的组和拥有者改为root，文件权限改为666
```Bash
mkdir /var/log/cpu-fan
chown root:root /var/log/cpu-fan
chmod 777 /var/log/cpu-fan
touch /var/log/cpu-fan/cpu-fan.log
chown root:root /var/log/cpu-fan/cpu-fan.log
chmod 666 /var/log/cpu-fan/cpu-fan.log
```

# 安装为系统服务
运行以下命令
```Bash
cd RaspberryPi_CPU_PWM
cp .cpu-fan.conf ~/.cpu-fan.conf
sudo ./install.sh
```


这里需要注意的是，如果使用root用户开机运行脚本，会发生bug，脚本不会发生作用。另外还需要关闭lirc服务，否则会导致cpu占用率100%。

如果开机完成后手动运行脚本则没有任何问题，目前尚不知道bug产生的具体原因，上述问题可能都跟gpio驱动有关系。
