Описанная на этой странице сборка CoreArray происходила в Ubuntu 15, под Windows он не собирается нормально (но собрать возможно), но судя по коду, автор писал версию и под него.
 
Заходим сюда:
https://github.com/CoreArray/GDSFormat
-> clone or download -> download ZIP.  
Распаковываем архив и переходим в папку src.
В ней нужно подменить makefile. 

/*
Напишу в течение недели.
Пока положу сюда важные для статьи ссылки:
http://linuxtortures.blogspot.ru/2012/02/shared-libraries-with-eclipse.html
https://ubuntuforums.org/showthread.php?t=1873479
*/

В конце нужно положить скомпилированные библиотеки в /lib/ или куда-нибудь еще, где их найдет ldconfig, тогда программа сможет подключить библиотеки в рантайме.

