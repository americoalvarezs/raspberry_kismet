
Hardware 
raspberry pi 3 b+
antena wifi tp-link con chipset
Software 
raspbian CLI

Una vez conectado con SSH al raspberry realizar los siguientes
pasos:
1- sudo apt update
2- sudo apt install -y linux-headers-rpi-v8
3- sudo apt install -y build-essential

Verifica que ya está instalado
gcc --version

4- cd /usr/src
5- sudo git clone https://github.com/morrownr/8812au-20210820.git
6- cd 8812au-20210820
7- sudo ./install-driver.sh

Si da error de permisos
sudo chmod +x install-driver.sh
sudo ./install-driver.sh

CONFIGURACIÓN RECOMENDADA (IMPORTANTE)
Cuando se abra el archivo, busca esta línea:
options 8812au rtw_switch_usb_mode=0 rtw_led_ctrl=1
Y cámbiala por esta:
options 8812au rtw_switch_usb_mode=0 rtw_led_ctrl=0 rtw_power_mgnt=0 rtw_enusbss=0

8- sudo reboot

conectar la antena y verificar si reconoce en mi caso mi TPLINK con estos comandos
9- ip link
10-  lsusb
Debe aparecer algo como:  ID 2357:xxxx TP-Link

REALIZANDO PRUEBAS CON aircrack-ng
1- sudo apt install -y aircrack-ng
2- sudo airmon-ng check kill
3- 






