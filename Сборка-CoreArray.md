Описаная на этой странице сборка CoreArray происходила в Ubuntu 15, под Windows он не собирается, но судя по коду, автор писал версию и под нее.

Напишу в течение недели.
Пока положу сюда важные для статьи ссылки:
http://linuxtortures.blogspot.ru/2012/02/shared-libraries-with-eclipse.html
https://ubuntuforums.org/showthread.php?t=1873479
http://stackoverflow.com/questions/480764/linux-error-while-loading-shared-libraries-cannot-open-shared-object-file-no-s

В конце нужно положить скомпилированные библиотеки в /lib/ или куда-нибудь еще, где их найдет ldconfig, тогда программа сможет подключить библиотеки в рантайме.

