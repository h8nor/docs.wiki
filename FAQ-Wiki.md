### Q: Как запретить изменять Wiki всем пользователям?

**A:** Установть галку в настройках, как показано [на картинке] в п.&nbsp;3.

[на картинке]: //docs-github-com.translate.goog/en/communities/documenting-your-project-with-wikis/changing-access-permissions-for-wikis?_x_tr_sl=auto&_x_tr_tl=ru&_x_tr_hl=ru

#
### Q: Как клонировать репозиторий Wiki на локальную машину?

**A:** Первым делом на сайте github необходимо создать новую страницу
  Нажать на кнопку ![Create the first page](//github.com/bopoh13/docs/wiki/images/wiki_create.png).
  * Затем командой из директории основного репозитория нужно создать директорию 
  на локальной машине docs-wiki, и инициировать работу с docs.wiki.git  
  Проблема https://stackoverflow.com/questions/1976007/31976060#31976060
  ``` nix
  U=$(git config --get remote.origin.url) \
    && cd .. && git init $(basename -s .git $U)-wiki \
    && cd $_ && git remote add origin ${U//.git/.wiki.git}
  ```
  * После инициирования тянем (pull) единственную страницу  
  ``` nix
  git pull --rebase origin master
  ```
  * Если требуется, то можно [[соединить последние изменения|FAQ-GitHub#user-content-q-Как-соединить-последние-изменения-в-одно-целое]].  
  Теперь нужно отправить (push) изменения (commits) в удалённый (origin) репозиторий.

#
### Q: Как добавлять относительные ссылки в Wiki?

**A:** Ссылка относительно расположения репозитория добавляется `[[Page Title|Link]]`  
  Где `Link` имя файла без расширения `.md`. Битые ссылки будут отображаться красным цветом.

