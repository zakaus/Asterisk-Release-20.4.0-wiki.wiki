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

apt-get install sngrep
