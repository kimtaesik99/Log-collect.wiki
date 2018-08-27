username = 'root'
hostip = 'xxx.xxx.xxx.xxx' <!-- collect server`s IP -->
userpasswd = 'Passw0rd'
portnum = '22'

msg = hostip
strconcat msg ':22 /ssh /2 /auth=password /user='
strconcat msg username
strconcat msg ' /passwd='
strconcat msg userpasswd 

connect msg

wait "]#";

sendln "tar cvf /tmp/`hostname`_`date +%Y%m%d`_log.tar -C /var/log/ audit/audit.log secure messages" ;

sendln "scp /tmp/`hostname`_`date +%Y%m%d`_log.tar administrator@xxx.xxx.xxx.xxx:/LOG/" ; <!--Windows Server`s IP(need OpenSSH-Win64/32 Tool) -->

wait "password:" ;

sendln "Passw0rd" ;

sendln "rm /tmp/`hostname`_`date +%Y%m%d`_log.tar" ;

wait "?" ;

sendln "y" ;

sendln "exit" ;

end