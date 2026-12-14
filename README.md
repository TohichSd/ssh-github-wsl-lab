# Настройка SSH-доступа к GitHub в WSL

Практическое задание по теме «Работа с серверами и протокол удалённого управления SSH». Среда выполнения: Ubuntu 26.04.1 LTS под WSL 2, OpenSSH 10.2p1, Git 2.53.0.

[Отчёт по лабораторной работе в PDF](report.pdf)

## 1. Клиент OpenSSH и ключ Ed25519

Наличие SSH-клиента проверялось в Ubuntu под WSL 2. Для подключения к GitHub сгенерирована пара ключей Ed25519 с парольной фразой.

```bash
ssh -V
git --version
ssh-keygen -t ed25519 -a 64 -C "GitHub WSL SSH lab" -f ~/.ssh/id_ed25519
stat -c '%a %n' ~/.ssh/id_ed25519{,.pub}
ssh-keygen -lf ~/.ssh/id_ed25519.pub
ssh-keygen -y -P '' -f ~/.ssh/id_ed25519
eval "$(ssh-agent -s)"
ssh-add -t 8h ~/.ssh/id_ed25519
ssh-add -l
```

Для приватного ключа установлены права `600`, для публичного ключа — `644`. Попытка прочитать приватный ключ с пустой парольной фразой завершилась отказом. После ввода правильной фразы ключ загружен в агент на восемь часов. Команда `ssh-add -l` вывела тот же отпечаток, что и `ssh-keygen -lf ~/.ssh/id_ed25519.pub`.

![Проверка OpenSSH, генерация ключа и загрузка в ssh-agent](evidence/01_wsl_key.png)

## 2. Добавление публичного ключа в GitHub

При регистрации использовалось содержимое файла `~/.ssh/id_ed25519.pub` из WSL. В разделе [Settings → SSH and GPG keys](https://github.com/settings/keys) ключ добавлен для аутентификации под именем **GitHub WSL SSH lab**.

Отпечаток ключа в GitHub совпал с выводом `ssh-keygen -lf ~/.ssh/id_ed25519.pub`: `SHA256:cOkDH+ZlCkFyx38hQebTBFshETmwLtNDM+wijOoVaos`.

![Подтверждение регистрации публичного ключа в GitHub](evidence/02_github_key.png)

## 3. Проверка аутентификации

```bash
ssh -T git@github.com
ssh -o BatchMode=yes -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519 -vT git@github.com
```

GitHub вернул приветствие для `TohichSd`. При повторной проверке диагностический вывод подтвердил, что сервер принял новый ключ. Код выхода `1` соответствует успешной аутентификации в этом тесте. [Документация GitHub о проверке SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)

![Приветствие GitHub и отпечаток принятого ключа](evidence/03_ssh_test.png)

## 4. Клонирование, коммит и отправка по SSH

```bash
export GIT_SSH_COMMAND='ssh -o BatchMode=yes -o IdentitiesOnly=yes -o StrictHostKeyChecking=yes -i ~/.ssh/id_ed25519'
git clone git@github.com:TohichSd/ssh-github-wsl-lab.git
cd ssh-github-wsl-lab
git remote -v
git add README.md evidence/
git commit -m "Document GitHub SSH setup in WSL"
git push -u origin main
git rev-parse HEAD
git ls-remote origin refs/heads/main
```

`BatchMode=yes` исключает интерактивные запросы SSH. После отправки коммита в ветку `main` локальный `HEAD` и удалённая ветка указывали на один и тот же хеш [`6ea90241129ea13ba13795f70b76c7aae627aa79`](https://github.com/TohichSd/ssh-github-wsl-lab/commit/6ea90241129ea13ba13795f70b76c7aae627aa79).

![Клонирование по SSH, создание и отправка коммита, сверка хеша](evidence/04_git_push.png)

После однократной загрузки нового ключа Ed25519 в агент проверка подключения, клонирование и отправка коммита прошли без интерактивного ввода пароля.
