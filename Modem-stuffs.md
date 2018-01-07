***
  
#### Signal strentgh

_(deviceat livingroom, 08/Jul/2017)_


```
Welcome to minicom 2.7

OPTIONS: I18n 
Compiled on May  7 2017, 05:18:49.
Port /dev/ttyS0, 11:43:29

Press CTRL-A Z for help on special keys

at
OK
at+csq
+CSQ: 9,0

OK
```

***

#### GPIO reset

`pi@rpi0w:~ $ gpio -g mode 25 out`

`pi@rpi0w:~ $ gpio -g write 25 1; sleep 2; gpio -g write 25 0`

[http://sixfab.com/product/gsmgprs-shield/](http://sixfab.com/product/gsmgprs-shield/)

[http://sixfab.com/updated-tutorial-2-make-a-ppp-internet-connection-with-sixfab-gprs-shield-on-raspberry-pi/](http://sixfab.com/updated-tutorial-2-make-a-ppp-internet-connection-with-sixfab-gprs-shield-on-raspberry-pi/)

***

#### Timesys gsm package list from beaglexm as reference: 
```
#
# Telephony
#
# TSWO_SOFTWARE_asterisk is not set
# TSWO_SOFTWARE_libpri is not set
# TSWO_SOFTWARE_libss7 is not set
# TSWO_SOFTWARE_ofono is not set
# TSWO_SOFTWARE_opal is not set
# TSWO_SOFTWARE_ser is not set
# TSWO_SOFTWARE_yate is not set
```
***

[M66 datasheet](http://www.eddywireless.com/yahoo_site_admin/assets/docs/Quectel_Manual/M66/Common_files/GSM_ATC_Application_Notes_V1.1.pdf)
To get voice from headset through sixfab's audio jack
>AT+QAUDCH=1 // Swap the audio channels, <n>=1 indicates switching to auxiliary channel (headset channel)  
>OK

***
~~~
ATI
Quectel_Ltd
Quectel_M66
Revision: M66FAR01A08BT
~~~

#### IMEI

~~~
AT+GSN
****2502840****
~~~

***
|||
|-|-|
AT command | Description
ATI        | Query version information
AT&F       | Restore to factory settings
AT&W       | Save current settings
AT&V       | Display current settings
AT+GSN     | Query IMEI
AT+QCCID   | Query CCID
AT+CIMI    | Query IMSI

***

#### SIM PIN
|||
|-|-|
AT | command Description
AT+CLCK | Lock function
AT+CPIN | Query the status of PIN or enter PIN
AT+CPWD | Change password

~~~
AT+CPIN=3206
+CPIN: READY

OK

Call Ready

SMS Ready

AT+CLCK="SC",0,"3206"  
OK

~~~

