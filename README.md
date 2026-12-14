# Настройка SSH-доступа к GitHub в WSL

Практическое задание по теме «Работа с серверами и протокол удалённого управления SSH». Среда выполнения: Ubuntu 26.04.1 LTS под WSL 2, OpenSSH 10.2p1, Git 2.53.0.

## 1. Клиент OpenSSH и ключ Ed25519

Проверяем версии клиента и Git. Создаём пару Ed25519 и задаём парольную фразу в запросе `ssh-keygen`.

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

Для приватного ключа установлены права `600`, для публичного ключа — `644`. Прочитать приватный ключ с пустой парольной фразой не удалось. При загрузке ключа с правильной фразой `ssh-add` показал совпадающий отпечаток.

![Проверка OpenSSH, генерация ключа и загрузка в ssh-agent](evidence/01_wsl_key.png)

## 2. Добавление публичного ключа в GitHub

Скопировали содержимое `~/.ssh/id_ed25519.pub` из WSL и добавили в [Settings → SSH and GPG keys](https://github.com/settings/keys) как **Authentication Key** с названием **GitHub WSL SSH lab**.

Отпечаток ключа в GitHub совпал с выводом `ssh-keygen -lf ~/.ssh/id_ed25519.pub`: `SHA256:cOkDH+ZlCkFyx38hQebTBFshETmwLtNDM+wijOoVaos`.

![Подтверждение регистрации публичного ключа в GitHub](evidence/02_github_key.png)

## 3. Проверка аутентификации

```bash
ssh -T git@github.com
ssh -o BatchMode=yes -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519 -vT git@github.com
```

GitHub вернул приветствие для `TohichSd`. Диагностический вывод подтвердил, что сервер принял именно новый ключ. Для этой проверки код выхода `1` ожидаем: GitHub подтверждает аутентификацию, но не предоставляет интерактивную оболочку. [Документация GitHub о проверке SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)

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

`BatchMode=yes` исключает интерактивные запросы SSH. Команда `git push` создала ветку `main` на GitHub. Локальный `HEAD` и `git ls-remote origin refs/heads/main` вернули один хеш: [`6ea90241129ea13ba13795f70b76c7aae627aa79`](https://github.com/TohichSd/ssh-github-wsl-lab/commit/6ea90241129ea13ba13795f70b76c7aae627aa79).

![Клонирование по SSH, создание и отправка коммита, сверка хеша](evidence/04_git_push.png)

После однократной загрузки нового ключа Ed25519 в агент проверка подключения, клонирование и отправка коммита прошли без интерактивного ввода пароля.
