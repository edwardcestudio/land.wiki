安裝完 Appserv 後, 當時裝的是 v8.3.0 版
Appserv v8.2.0 http://prdownloads.sourceforge.net/appserv/appserv-win32-8.2.0.exe?download
Appserv v8.3.0 http://prdownloads.sourceforge.net/appserv/appserv-win32-8.3.0.exe?download

啟用 php 撩充套件(安裝 composer 必要條件)

打開 c:\Appserv\php5\php.ini
找到字段 ;extension=php_openssl.dll，把前面的 ; 拿掉後存檔

把 c:\Appserv\php5\ext\php_openssl.dll 複制到 c:\Appserv\php5\php_openssl.dll

安裝 composer

進入 command line 模式，切換至 C:\AppServ\www 目錄，並輸入以下指令
C:\AppServ\www>  php -r "readfile('https://getcomposer.org/installer');" | php

完成後會出現
Composer successfully installed to: C:\AppServ\www\composer.phar
Use it: php composer.phar

再執行
C:\AppServ\www> echo @php "%~dp0composer.phar" %*>composer.bat

測試 composer
執行
C:\AppServ\www> composer -v
應該會出現
   ______
  / ____/___  ____ ___  ____  ____  _______
 / /   / __ \/ __ `__ \/ __ \/ __ \/ ___/ _
/ /___/ /_/ / / / / / / /_/ / /_/ (__  )  _
\____/\____/_/ /_/ /_/ .___/\____/____/\___
                    /_/
Composer version 1.0.3 2016-04-29 16:30:15

能執行到這裡，代表安裝成功了。

參考文件：
Laravel 開發環境 on Windows7 - part I - 安裝Composer
http://laravel.com/docs/quick
https://getcomposer.org/doc/00-intro.md

