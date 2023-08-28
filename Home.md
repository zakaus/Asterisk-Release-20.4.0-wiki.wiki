Welcome to the Asterisk-Release-20.4.0-wiki wiki!
# Asterisk-Release-20.4.0-wiki
Install Asterisk v20.4.0 on Ubuntu or Debian 12
Step1: Install Debian 12 or Ubuntu

Step 2: Install the dependencies

apt-get install libedit-dev git curl wget libnewt-dev libssl-dev libncurses5-dev subversion libsqlite3-dev build-essential libjansson-dev libxml2-dev uuid-dev

Step 3: Download the source code

cd /usr/src/ wget https://downloads.asterisk.org/pub/telephony/asterisk/asterisk-20.4.0.tar.gz

Step 4: Extract tar xfv asterisk-20.4.0.tar.gz

Step 5 : Install Asterisk 

cd asterisk-20*/ 
contrib/scripts/install_prereq install 
./configure

contrib/scripts/get_mp3_source.sh 
make menuselect 
-----exit

make
make install
make samples #tes etc
make basic-pbx #test accounts trunk outbound etc.
make config

Step 6: Test Asterisk 20.4.0

service asterisk status<p>
service asterisk start
service asterisk status
asterisk -rvvvv