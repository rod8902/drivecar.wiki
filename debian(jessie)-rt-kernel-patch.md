real-time kernel 다운로드 및 sdcard에 업로드

https://eewiki.net/display/linuxonarm/BeagleBone+Black#BeagleBoneBlack-BackupBootloader


보드에 커널 올린후에 apt-get 명령어 안될 경우

인터넷설정

/etc/resolv.conf :

nameserver 8.8.8.8

/etc/apt/sources.list :

deb http://ftp.kr.debian.org/debian/ jessie main contrib non-free <br/>
deb-src http://ftp.kr.debian.org/debian/ jessie main contrib non-free

/etc/network/interfaces :

auto wlan0<br/>
iface wlan0 inet static<br/>
        address ip<br/>
        netmask 255.255.255.0<br/>
        network 10.0.1.0<br/>
        broadcast 10.0.1.255<br/>
        gateway 10.0.1.1<br/>
        wpa-ssid 와이파이아이디<br/>
        wpa-psk 와이파이비밀번호<br/>
