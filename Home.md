Welcome to the Asterisk-Release-20.4.0-wiki!
# Asterisk-Release-20.4.0

Step1: Install Debian 12 or Ubuntu

Step 2: Install the dependencies<p>

apt-get install libedit-dev git curl wget libnewt-dev libssl-dev libncurses5-dev subversion libsqlite3-dev build-essential libjansson-dev libxml2-dev uuid-dev<p>

Step 3: Download the source code<p>

cd /usr/src/ <p> wget https://downloads.asterisk.org/pub/telephony/asterisk/asterisk-20.4.0.tar.gz<p>

Step 4: Extract <p> tar xfv asterisk-20.4.0.tar.gz<p>

Step 5 : Install Asterisk <p>

cd asterisk-20*/ <p>
contrib/scripts/install_prereq install <p>
./configure<p>

contrib/scripts/get_mp3_source.sh <p>
make menuselect <p>
-----exit

make<p>
make install<p>
make samples #tes etc<p>
make basic-pbx #test accounts trunk outbound etc.<p>
make config

Step 6: Test Asterisk 20.4.0

service asterisk status<p>
service asterisk start<p>
service asterisk status<p>
asterisk -rvvvv<p>

Step 7: Install testing tool

apt-get install sngrep <p> 
<p>

_______ Environment for instalation GUI _____________ <p>

===== 1 =====<p>
groupadd asterisk && useradd -d /var/lib/asterisk -g asterisk asterisk <p>
===== 2 ===== <p>
sed -i 's/#AST_USER="asterisk"/AST_USER="asterisk"/g' /etc/default/asterisk && sed -i 's/#AST_GROUP="asterisk"/AST_GROUP="asterisk"/g'  /etc/default/asterisk <p>
===== 3 ===== <p>
sed -i 's/;runuser = asterisk/runuser = asterisk/g' /etc/asterisk/asterisk.conf && sed -i 's/;rungroup = asterisk/rungroup = asterisk/g' /etc/asterisk/asterisk.conf <p>
===== 4 ===== <p>
chown -R asterisk:asterisk /var/spool/asterisk /var/run/asterisk /etc/asterisk /var/{lib,log,spool}/asterisk /usr/lib/asterisk <p>
===== 5 ===== <p>
systemctl start asterisk <p>
===== 6 ===== <p>
asterisk -rvvv <p>


==================== Asterisk GUI Web Interfaces ==================== <p>

cd /usr/src && svn co http://svn.digium.com/svn/asterisk-gui/trunk asterisk-gui <p>
===== 1 ===== <p>
cd /usr/src && cd asterisk-gui && ./configure && make && make install && cd /usr/src && cd asterisk-13.23.0 && make samples <p>

===== 2 ===== <p>

nano /etc/asterisk/http.conf <p>

enabled=yes <p>
bindaddr=0.0.0.0 <p>
bindport=8145 <p>
prefix=NIKO <p>
enable_static=yes <p>
redirect = / /NIKO/static/config/index.html <p>
CTRL + X > Y    For save Config <p>


nano /etc/asterisk/manager.conf <p>
enabled = yes <p>
webenabled = yes <p>
bindaddr = 0.0.0.0 <p>
[user] <p>
secret = usermysecret <p>
read = system,call,log,verbose,agent,user,config,dtmf,reporting,cdr,dialplan <p>
write = system,call,agent,user,config,command,reporting,originate,message <p>
CTRL + X > Y    For save Config <p>

user = USER	<p>
pass = Pass     <p>

===== 3 ===== <p>

chown -R asterisk:asterisk /var/spool/asterisk /var/run/asterisk /etc/asterisk /var/{lib,log,spool}/asterisk /usr/lib/asterisk <p>
ldconfig <p>
===== 4 ===== <p>
systemctl start asterisk <p>


asterisk -rvvv <p>

reload <p>

IP:8145 


