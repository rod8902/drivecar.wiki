## how to format usb drive on ubuntu 
https://itsfoss.com/how-to-format-a-sd-card-or-usb-drive-in-ubuntu-12-10/

## connect beagle bone 
http://dave.cheney.net/2013/09/22/two-point-five-ways-to-access-the-serial-console-on-your-beaglebone-black

## 비글본 이미지 sdcard
http://www.armhf.com/boards/beaglebone-black/bbb-sd-install/

# static ip 설정 후 apt-get install  실행 시 ports.ubuntu.com 에러 발생
해결 : /etc/hosts 파일에 91.189.88.151 ports.ubuntu.com 문장 추가

# uart 설정
http://beaglebone.cameon.net/home/serial-ports-uart

sudo mkdir /media/BEAGLEBONE
sudo vim /media/BEAGLEBONE/uEnv.txt
Add " optargs=quiet drm.debug=7 capemgr.enable_partno=BB-UART1 "
