### App: GitHub Desktop 2.9.2 x64

Официальное приложение GithHub после покупки Microsoft для Windows 10.  
Минимально требует 110 Мб RAM.

Имеет встроенный Git, но при установке из Store любые приложения и скрипты недоступны 
пользователю для запуска, из-за чего есть [проблемы] с выполнением `git push origin`.

Также возникают проблемы при установке пакета MSI. Рекомендуется сверху ставить MinTTY.

Для обхода проблемы необходимо:  
* Создать token https://github.com/settings/tokens 
* [Указать] в названии репозитория https://**login:token**@repo

[проблемы]: //github.com/desktop/desktop/issues/8961#issuecomment-599360637 "EN, 2020-03-16"
[Указать]: //translate.google.com/translate?sl=en&tl=ru&u=%2F%2Fhelp.github.com%2Fen%2Fdesktop%2Fcontributing-to-projects%2Fchanging-a-remotes-url-from-github-desktop

#
### App: GitHub Desktop 3.3.6 x32

Официальное приложение GithHub для Windows 7 (имеет Git 2.14, MSYS 2.7.7, OpenSSH_7.5p1, GnuPG 1.4.21, Flow 1.11).  
Минимально требует 170 Мб RAM.

Не обновляется (проверяет вшитый CRC).

#
### Примечание

Поскольку при работе с UTF-8 в Notepad любой версии Windows будет оставаться BOM, необходимо в каждый локальный 
репозиторий установить [[клиентский хук|Conflicts-Git#q-Как-удалить-bom-у-проиндексированных-файлов-в-windows]].

