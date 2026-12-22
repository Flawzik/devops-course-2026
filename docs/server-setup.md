# Конфигурация виртуальной машины devops-vm

## 1. Параметры машины
Объём оперативной памяти: 2048 МБ.
Количество ядер процессора: 2.
Объём диска: 25 ГБ, динамически расширяемый (VDI).

## 2. Сетевые интерфейсы
Адаптер 1 — NAT: адрес 10.0.2.15, используется для доступа к репозиториям пакетов.
Адаптер 2 — Host-only (VirtualBox Host-Only Ethernet Adapter): адрес 192.168.56.101, используется для доступа к серверу с хостовой системы (SSH, HTTP/HTTPS).

## 3. Правило проброса портов
Порт хостовой системы: 2222 (адаптер NAT, протокол TCP).
Порт гостевой системы: 2222 (после задания 2 практической работы № 5; изначально 22).

## 4. Учётные записи
student — создана при установке системы, член группы sudo (создаётся инсталлятором), используется только для первичной настройки.
devops — создана вручную, включена в группу sudo, аутентификация только по ключу ed25519 (~/.ssh/devops_vm на хостовой системе, ~/.ssh/authorized_keys на сервере), права ~/.ssh — 700, authorized_keys — 600.

## 5. Служба SSH
Порт: 2222 (сокет ssh.socket отключён, активирована служба ssh.service).
Изменённые директивы (файл /etc/ssh/sshd_config.d/99-hardening.conf):
Port 2222
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 30
AllowUsers devops
X11Forwarding no
ClientAliveInterval 300
ClientAliveCountMax 2
Основной файл /etc/ssh/sshd_config не изменялся; эталонная копия сохранена в /etc/ssh/sshd_config.backup.
В файле /etc/ssh/sshd_config.d/50-cloud-init.conf закомментирована строка PasswordAuthentication yes во избежание конфликта директив.

## 6. Правила межсетевого экрана
Политики по умолчанию: default deny incoming, default allow outgoing.
Правила:
- 2222/tcp LIMIT (SSH rate-limited)
- 80/tcp ALLOW (HTTP)
- 443/tcp ALLOW (HTTPS)
Журналирование: ufw logging medium.

## 7. Снимки состояния
01-clean-install — после установки системы и обновления пакетов.
02-keys-configured — после настройки ключевой аутентификации (задание 1).
03-ssh-hardened — после усиления защиты SSH (задание 2).
04-nginx-https (создаётся в ПР № 6) — после перевода веб-сервера на HTTPS.
05-docker-compose (создаётся в ПР № 7) — после развёртывания приложения в контейнерах.

## 8. Веб-сервер
Устанавливаемый пакет: nginx (версия 1.28.3, Ubuntu); для доставки содержимого дополнительно установлен rsync.
Конфигурация ресурса: /etc/nginx/sites-available/devops-site, подключена символической ссылкой в /etc/nginx/sites-enabled/; стандартный ресурс default отключён (ссылка удалена).
Блок 1 (порт 80): перенаправление return 301 https://$host$request_uri. Блок 2 (порт 443, ssl): root /var/www/devops-site, протоколы TLSv1.2 и TLSv1.3, собственные журналы /var/log/nginx/devops-site.access.log и devops-site.error.log, страница ошибки 404.html.
Каталог ресурса: /var/www/devops-site, владелец devops:devops, права 755 для каталога и 644 для файлов; файлов с правом записи для всех нет (проверка: find /var/www/devops-site -perm -o+w). Доставка выполняется scripts/deploy.sh (rsync --delete --chmod=D755,F644).
Сертификат: /etc/ssl/certs/devops.crt, владелец root, права 644. Ключ: /etc/ssl/private/devops.key, владелец root, права 600.
Команда формирования сертификата (самоподписанный, RSA 2048, срок 365 дней, поле SAN обязательно):
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/devops.key -out /etc/ssl/certs/devops.crt -subj "/CN=devops.local" -addext "subjectAltName=DNS:devops.local"
Срок действия: 365 дней с момента формирования (2026-12-21); продление выполняется повторным формированием с последующим копированием devops.crt на клиентские узлы.
Порядок применения изменений: sudo nginx -t && sudo systemctl reload nginx.

## 9. Контейнеризация
Docker Engine (docker-ce, плагин docker compose) установлен из официального репозитория Docker (на ВМ использовано зеркало mirrors.ustc.edu.cn, так как основной CDN отдавал данные слишком медленно). Пользователь devops состоит в группе docker, что фактически равно правам root на хосте.
Приложение: каталог ~/app (Flask + gunicorn, образ devops-app:1.0 на основе python:3.12-slim, запуск от непривилегированного пользователя app) и PostgreSQL 16 (postgres:16-alpine). Состав описан в app/docker-compose.yml, проект называется app, контейнеры app-app-1 и app-db-1.
Сеть: пользовательская сеть app_backend, контейнеры обращаются друг к другу по имени сервиса (db). База данных наружу не публикуется. Приложение опубликовано только на 127.0.0.1:5000.
Данные: именованный том app_db_data (сохраняется при docker compose down, удаляется только при docker compose down -v).
Секреты: файл ~/app/.env, права 600, в репозиторий не попадает (.gitignore); шаблон - app/.env.example. Пароль генерируется командой openssl rand -hex 16.
Публикация портов обходит UFW: Docker сам добавляет правила в таблицу nat (цепочка DOCKER), поэтому запись "-p 5001:5000" делает порт доступным извне при отсутствии правила в ufw status. Поэтому порты публикуются только на 127.0.0.1, а наружу приложение выставлено через Nginx.
Обратный прокси: в блок 443 сайта devops.local добавлен location /app/ с proxy_pass http://127.0.0.1:5000/ и заголовками Host, X-Real-IP, X-Forwarded-For, X-Forwarded-Proto. Проверка: curl --cacert devops.crt https://devops.local/app/. При остановленном контейнере приложения Nginx отвечает 502 Bad Gateway, в devops-site.error.log появляется запись connect() failed (111: Connection refused).
Запуск и обслуживание: cd ~/app && docker compose up -d --build; остановка - docker compose down; логи - docker compose logs.
Снимок ВМ: 05-docker-compose.

## 10. Ansible

**Расположение проекта.** Каталог `ansible/` в репозитории; на управляющем узле — `~/devops-course-2026/ansible`.

**Узлы.** Управляющий узел — `devops-vm` (Ansible 2.20, sshpass, коллекции `ansible.posix`, `community.docker`, `community.general`); управляемый узел — та же VM, `192.168.56.101` (Host-only). Агент на управляемом узле не нужен: модули передаются по SSH и выполняются там временно.

**Inventory.**

- `inventory/bootstrap.ini` — первичный запуск от пользователя `student` с паролем (пароль передаётся только параметром `-e @файл` во временном файле, в репозитории его нет);
- `inventory/prod.ini` — рабочий запуск от `devops` по ключу `~/.ssh/devops_vm`, без паролей.

**Роли.**

| Роль | Ответственность |
|---|---|
| `base` | проверка платформы, базовые пакеты, `python3-requests`, официальный репозиторий Docker (deb822), Docker Engine |
| `ssh` | пользователь `devops`, публичный ключ, `sudoers.d` с проверкой `visudo`, ужесточение `sshd` (проверка `sshd -t`), UFW: 22 и 80 |
| `nginx` | Nginx как reverse proxy на `127.0.0.1:5000`, отключён default site, проверка `nginx -t` перед reload |
| `app` | pull образа по SHA, запуск контейнера, ожидание `/health` |

**Приложение.** Образ `ghcr.io/flawzik/devops-ci-app`, тег — полный SHA коммита (в `group_vars/all.yml`; в конвейере переопределяется `-e app_tag=$GITHUB_SHA`). Порт контейнера `5000` публикуется только на `127.0.0.1`, наружу доступен лишь Nginx на порту 80. Health endpoint: `/health`.

**Команды.**

```bash
cd ~/devops-course-2026/ansible
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventory/bootstrap.ini site.yml -e @/tmp/pw.yml   # первичный запуск (временный файл с паролями)
ansible-playbook site.yml                                               # повторный запуск, ожидается changed=0
ansible-playbook verify.yml                                             # read-only аудит, ожидается changed=0
```
