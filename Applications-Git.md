<a name="x64-app"></a>
### <ins>App: GitHub Desktop 3.4.16 x64</ins>

Официальное приложение GithHub для Windows 10 и новее (после покупки Microsoft).  
*Минимально требует 16 Мб RAM.*

Имеет встроенный Git, но при установке из Microsoft Store любые приложения 
и скрипты недоступны пользователю для запуска, из-за чего могут быть [проблемы] 
с выполнением `git push origin`. Редко возникают проблемы при установке MSI-пакета.  
По сравнению с другими редакторами легко отображает изменения в десятках тысяч файлов; 
команда для подсчета количества измененных (и проиндексированных с ключом `-uno`) файлов `git status -s -uno | wc -l`.

Рекомендуемая последовательность установки:

1. [Git for Windows] 2.39.2
2. [MSYS2] ([mintty] 3.6.3)
3. [Gpg4win] 4.1.0 (OpenSSH_9.1p1, OpenSSL 1.1.1s, GnuPG 2.4.0)
4. [GitHub Desktop] 3.4.16 (Git 2.45.2)

После установки необходимо проверить:  
* [SSH-токен]. Без файла `config` команда должна выполняться без ошибки:
  ``` console
  ssh -T git@ssh.github.com -p 443
  ```  
  <details>
    <summary>Содержание файла конфигурации <b>~/.ssh/config/</b> для GitHub</summary><br />
    
    ``` nginx
    Host *
      ServerAliveInterval 120
      IdentitiesOnly yes
      ConnectTimeout 5
      AddKeysToAgent yes
    Host cli.github.com
      User cli
      Port 443
      HostName ssh.github.com
      HostkeyAlgorithms +ssh-ed25519
      IdentityFile ~/.ssh/id_github_ed25519
      IdentitiesOnly yes
    ```
    
  </details>

* После клонирования Вилки (*Fork*) репозитория в настройках локального репозитория [сменить] протокол в `[remote "origin"]` на SSH: 
  ``` diff
  +	url = git@github.com:<USER>/<REPO>.git
  -	url = https://github.com/<USER>/<REPO>.git
  ```


[проблемы]: https://github.com/desktop/desktop/issues/8961#issuecomment-599360637/ "EN, 2020-03-16"
[сменить]: https://docs.github.com/ru/desktop/contributing-and-collaborating-using-github-desktop/working-with-your-remote-repository-on-github-or-github-enterprise/changing-the-remote-url-for-a-repository-from-github-desktop/
[SSH-токен]: https://docs.github.com/ru/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection/

[GitHub Desktop]: https://desktop.github.com/
[Gpg4win]: https://www.gpg4win.org/get-gpg4win.html "PayPal, click on $0"
[Git for Windows]: https://gitforwindows.org/
[mintty]: https://www.msys2.org/docs/terminals/
[MSYS2]: https://repo.msys2.org/distrib/


# <a name="x32-app"></a>
### <ins>App: GitHub Desktop 3.3.6 x32</ins>

Официальное приложение GithHub для Windows 7 (имеет Git 2.14, MSYS 2.7.7, OpenSSH_7.5p1, GnuPG 1.4.21, Flow 1.11).  
*Минимально требует 170 Мб RAM.*

Не обновляется (проверяет вшитый CRC).


# <a name="note-app"></a>
### <ins>Примечание</ins>

Используйте современный IDE, например [vscode], поскольку одного GitHub Desktop 
с большой вероятностью для правки исходного кода будет недостаточно.  
При работе с UTF-8 в Notepad в операционной системе старше Windows 10 будет 
оставаться BOM. Необходимо в каждый локальный репозиторий установить 
[[клиентский хук|Conflicts-Git#q-Как-удалить-bom-у-проиндексированных-файлов-в-windows]].

[vscode]: https://code.visualstudio.com/download/

