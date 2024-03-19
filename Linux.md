# SSH
在使用SSH連線時，如果發現了現有的連線與以往在電腦上的紀錄不同時會出現`WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`的警告。  
如果這是一個已知的原因，可以通過清除對應的紀錄。  
``` sh
ssh-keygen -R <IP-Address>
rm -rf  /root/.ssh/known_hosts
vim /root/.ssh/known_hosts
```
## SSH Reference
[SSH連線出現錯誤 WARNING REMOTE HOST IDENTIFICATION HAS CHANGED](https://ithelp.ithome.com.tw/articles/10083004)  

# Command
## `systemctl`
`systemctl`用於控制systemd系統和管理系統上運行的服務  

## `apt`
`apt`用於取代`apt-get`，`apt`對於處理每個套件的依賴上有更好的處理，會判斷以正確順序安裝套件的複雜相依性鏈結，同時會提供可升級的套件  
`apt`整合了`apt-get`和`apt-cache`的功能  
兩者間更多的差異可參考[aws上的文件](https://aws.amazon.com/tw/compare/the-difference-between-apt-and-apt-get/)  

## `lsblk`
列出块设备信息  
[lsblk](https://wangchujiang.com/linux-command/c/lsblk.html)  
[lsblk命令 – 查看系统的磁盘使用情况](https://www.linuxcool.com/lsblk)  

## `cfdisk`
磁盘分区  
[cfdisk命令 – 用于磁盘分区](https://www.linuxcool.com/cfdisk)  

## `sfdisk`
[sfdisk命令 – 硬盘分区工具](https://www.linuxcool.com/sfdisk)  

## `repquota`
[repquota命令 – 显示文件系统配额的汇总信息](https://www.linuxcool.com/repquota)

## `getent`
[getent命令 – 查看系统数据库中的记录信息](https://www.linuxcool.com/getent)

# Service Unit
Linux上使用Service Unit來建立與Windows Service類似的服務，要建立Service Unit我們先要建一個`.service`檔案  

## Automount
Automount need to use with Mount  
Quota from [Mount vs automount systemd units: which one to use for what?](https://unix.stackexchange.com/questions/570958/mount-vs-automount-systemd-units-which-one-to-use-for-what)  
> automount units are optional; but, when they exist, corresponding mount units must also exist.

## Service Unit Reference
- [Running a .NET application as a service on Linux with Systemd](https://blog.maartenballiauw.be/post/2021/05/25/running-a-net-application-as-a-service-on-linux-with-systemd.html)
- [How To Use Systemctl to Manage Systemd Services and Units](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units)
- [How to start program at Linux boot automatically](https://www.simplified.guide/linux/automatically-run-program-on-startup)
- [How to Specify a Working Directory for a systemd Service](https://www.baeldung.com/linux/systemd-service-working-directory)
- [Systemd Unit File Permissions](https://www.baeldung.com/linux/systemd-unit-file-permissions)
- [Chapter 10. Managing Services with systemd](https://access.redhat.com/documentation/zh-tw/red_hat_enterprise_linux/7/html/system_administrators_guide/chap-managing_services_with_systemd)
- [automount(8) - Linux man page](https://linux.die.net/man/8/automount)
- [Automatic mounts with systemd](https://blog.tomecek.net/post/automount-with-systemd/)
- [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html#)
- [systemd.mount](https://www.freedesktop.org/software/systemd/man/latest/systemd.mount.html#)
- [How to mount partition using systemd unit file?](https://www.golinuxcloud.com/mount-partition-using-systemd/)
- [Where do I put my systemd service? [duplicate]](https://unix.stackexchange.com/questions/379411/where-do-i-put-my-systemd-service)


# Ubuntu
## Reference
[samwhelp - Ubuntu Basic Skill](https://samwhelp.github.io/book-ubuntu-basic-skill/book/index.html)  

# Timestamp & DateTime
- Unix Timestamp sample: `1704271981`
- Unix DateTime sample: `2024-01-03T07:20:50.022686119Z`

| Command | Purpose |
| --- | --- |
| `DateTimeOffset.FromUnixTimeSeconds(Timestamp).DateTime` | Convert Unix Timestamp to DateTime in C# |
| `DATEADD(s, CAST(Timestamp as float), '1970-01-01')` | Convert Unix Timestamp to DateTime in SQL Server |
| `CAST(Timestamp as datetime2)` | Convert Unix DateTime to DateTime2 in SQL Server |
| `(Get-Date -Date "1970-01-01 00:00:00Z").toUniversalTime().addSeconds(1704272015)` | Convert Unix Timestamp to DateTime in PowerShell |

## References (Timestamp & DateTime)
- [C# conversion between Unix timestamps and DateTime](https://aske.wachs.dk/06/07/2021/c-conversion-between-unix-timestamps-and-datetime/)
- [How can I convert bigint (UNIX timestamp) to datetime in SQL Server?](https://stackoverflow.com/a/8236811)
- [How to Convert a Unix Timestamp to a Date/Time in SQL](https://database.guide/how-to-convert-a-unix-timestamp-to-a-date-time-in-sql/) 
