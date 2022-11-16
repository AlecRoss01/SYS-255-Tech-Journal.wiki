* required dependencies
* realmd
* samba
* samba-common
* oddjob
* oddjob-mkhomedir
* sssd
* once installed the command "realm join --user=alec.ross-adm@alec.local alec.local" will bind to your domain
* to check if it worked you can use the command "realm list"
* before you do this however you should make sure your systems are on the same time zone, you can check the linux time zone wiht the comman ls -l /etc/localtime