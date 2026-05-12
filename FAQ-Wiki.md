<a name="locked-wiki"></a>
### <ins>Q: Как запретить изменять Wiki всем пользователям?</ins>

**A:** Установть галку в разделе "Features" как указано в п.&nbsp;3 [документации по работе с Wiki].

[документации по работе с Wiki]: https://docs.github.com/ru/communities/documenting-your-project-with-wikis/changing-access-permissions-for-wikis


# <a name="clone-wiki"></a>
### <ins>Q: Как клонировать Вилку (*Fork*) репозиторий Wiki на локальную машину?</ins>

**A:** Первым делом на сайте github необходимо создать новую страницу.  
  Нажать на кнопку ![Create the first page](https://github.com/h8nor/docs/wiki/images/wiki_create.png)
  * Затем командой из директории основного репозитория создать директорию 
  на локальной машине docs-wiki, и инициировать работу с **docs.wiki.git**
    ``` nix
    U=$(git config --get remote.origin.url) \
      && cd .. && git init $(basename -s .git $U)-wiki \
      && cd $_ && git remote add origin ${U//.git/.wiki.git}
    ```
  > [!CAUTION]
  > Проблема https://stackoverflow.com/questions/1976007/31976060#31976060
  * После инициирования извлечь (pull) единственную страницу
    ``` nix
    git pull --rebase origin master
    ```
  * Если требуется, то можно [[соединить последние изменения|FAQ-GitHub#user-content-add-file-on-branch]].  
  Теперь нужно отправить (push) изменения (commits) в удалённый (origin) репозиторий.


# <a name="sidelink-wiki"></a>
### <ins>Q: Как добавлять относительные ссылки в Wiki?</ins>

**A:** Ссылка относительно расположения репозитория добавляется `[[Page Title|Link]]`  
  Где `Link` имя файла без расширения `.md`.
  > [!IMPORTANT]
  > Битые ссылки будут отображаться красным цветом.

