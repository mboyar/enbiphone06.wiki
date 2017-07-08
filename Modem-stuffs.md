////////////////////////
**device at livingroom, 08/Jul/2017**

`Welcome to minicom 2.7

OPTIONS: I18n 
Compiled on May  7 2017, 05:18:49.
Port /dev/ttyS0, 11:43:29

Press CTRL-A Z for help on special keys

at
OK
at+csq
+CSQ: 9,0

OK`
////////////////////////

GPIO reset

`pi@rpi0w:~ $ gpio -g mode 25 out`

`pi@rpi0w:~ $ gpio -g write 25 1; sleep 2; gpio -g write 25 0`

[http://sixfab.com/product/gsmgprs-shield/](http://sixfab.com/product/gsmgprs-shield/)

[http://sixfab.com/updated-tutorial-2-make-a-ppp-internet-connection-with-sixfab-gprs-shield-on-raspberry-pi/](http://sixfab.com/updated-tutorial-2-make-a-ppp-internet-connection-with-sixfab-gprs-shield-on-raspberry-pi/)
