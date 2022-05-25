### Q: Совместная работа. Ветвление.

**A:** Для совместной работы рекомендуется не работать в ветви *master*, а создать новую ветвь 
для внесения изменений (commits). Такой подход позволит не прерывать ветвление (fast&#8209;forward) 
и избежать [конфликтов слияния], которые могут возникать при работе в одной ветви.
  * Нужно [создать Fork] общего (repo) репозитория через веб&#8209;интерфейс github
  Нажать на кнопку ![Fork](//github.com/bopoh13/docs/wiki/images/site_fork.png)
  * Переключиться на основную (master) ветвь
  ``` nix
  git checkout master
  ```
  * Создать из основной ветви новую (future) ветвь для внесения изменений
  ``` nix
  git checkout -b future
  ```
  * *Находясь в новой ветви.* Изменения (commits) из новой (future) ветви необходимо отправить 
  в удалённый (origin) репозиторий
  ``` nix
  git push origin future
  ```

[конфликтов слияния]: //docs-github-com.translate.goog/en/get-started/using-git/dealing-with-non-fast-forward-errors?_x_tr_sl=auto&_x_tr_tl=ru&_x_tr_hl=ru
[создать Fork]: //docs-github-com.translate.goog/en/get-started/quickstart/fork-a-repo?_x_tr_sl=auto&_x_tr_tl=ru&_x_tr_hl=ru

#
### Q: Как обновить основную (master) ветвь из общего репозитория (repo)?

**A:** В основной ветви *master* договорились не работать, значит можно не прерывать ветвление 
(fast&#8209;forward) с общим репозиторием (repo).
  * Нужно получить изменения (commits) и теги в удалённых (remote) ветвях из общего репозитория 
  (repo)
  ``` nix
  git fetch repo
  ```
  * Затем нужно объединить (merge) полученные изменения (commits) с основной (master) ветвью 
  своего Fork
  ``` nix
  git merge --ff-only repo/master
  ```
  * Если не произошло конфликтов, и ветвление продолжается, - консоль выдаст
  ``` console
  Updating e01c5ha..e0fc5ha
  Fast-forward
  ```
  * *Находясь в основной ветви.* Изменения (commits) из основной (master) ветви необходимо отправить 
  в удалённый (origin) репозиторий
  ``` nix
  git push origin master
  ```

