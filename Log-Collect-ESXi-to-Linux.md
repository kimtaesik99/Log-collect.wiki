#!/usr/bin/bash
#!/usr/bin/expect

#LinuxサーバからESXiサーバのログを収集
PW=Passw0rd
CMD="tar cvf /tmp/esxilog.tar /scratch/log/*.*"

expect -c "
set timeout 3
spawn ssh root@xxx.xxx.xxx.xxx $CMD <!--ESXi server`s IP -->
expect 'Password:'
sleep 3
        send \"$PW\\r\"
#send \Passw0rd\\r\

spawn scp root@xxx.xxx.xxx.xxx:/tmp/esxilog.tar /tmp/ <!--ESXi server`s IP -->
expect 'Password:'
sleep 3
        send \"$PW\\r\"
#send \Passw0rd\\r\

expect eof
"