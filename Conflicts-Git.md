### Q: Как изменить символ перевода строки у файлов в репозитории?

**A:** Когда автор не задал свойства бывает невозможно проследить дальнейшие изменения.
  * Первым делом нужно узнать символы перевода строки (line-ending) в репозитории по команде `git ls-files -mo --eol`. Атрибут `-mo` выберет только изменённые файлы.
  * Далее нужно открыть файл [.gitattributes] и прописать свойство `eol`  
  ``` gitattributes
  # для всех файлов
  *.js		text	eol=lf
  # или для конкретного файла
  <FILE>.js	text	eol=lf
  ```
  * Если символы перевода строки (line-ending) будут заменены, то после добавления файлов в индекс в консоли появится предупреждение  
  ```  console
  warning: CRLF will be replaced by LF in <FILE>.
  The file will have its original line endings in your working directory.
  ```
  * По завершению нужно сохранить изменения (commit); до этого изменения нельзя будет увидеть.
  
  Репозиторий для практики: https://github.com/teamtam/git-line-endings

[.gitattributes]://help.github.com/en/articles/dealing-with-line-endings#per-repository-settings

