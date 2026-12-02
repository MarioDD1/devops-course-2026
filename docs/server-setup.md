# Конфигурация виртуальной машины

## 1. Параметры машины

ОС: Ubuntu Server 24.04 LTS.
Гипервизор: VirtualBox.

Параметры VirtualBox:
- Оперативная память: 2048
- Процессоры: 3
- Виртуальный диск: 25

## 2. Сетевые интерфейсы

Адаптер 1: NAT, обеспечивает доступ в интернет.
Адаптер 2: Host-only, обеспечивает связь с Windows.
Адрес Host-only на момент настройки: 192.168.56.101.
Для enp0s8 включён DHCP в /etc/netplan/60-host-only.yaml.

## 3. Правило проброса портов

Протокол: TCP.
Адрес хоста: 127.0.0.1.
Порт хоста: 2222.
Адрес гостя: не задан.
Начальный порт гостя: 22.
После усиления SSH порт гостя изменён на 2222.

## 4. Учётные записи

sa — исходная учётная запись администратора.
devops — отдельная учётная запись, включена в группу sudo.
Пользователь devops входит по ключу Ed25519.

Закрытый ключ находится только на Windows:
~/.ssh/devops_vm

Открытый ключ на сервере:
~devops/.ssh/authorized_keys

Права каталога .ssh: 700.
Права authorized_keys: 600.

## 5. Служба SSH

Отдельный файл настроек:
/etc/ssh/sshd_config.d/00-devops-hardening.conf

Исходный файл сохранён:
/etc/ssh/sshd_config.backup

Порядок восстановления после исходного снимка:
1. Установить openssh-server.
2. Создать devops и включить его в sudo.
3. Разместить открытый ключ, установить права и проверить вход.
4. Создать файл настройки с параметрами, приведёнными ниже.
5. Выполнить sudo sshd -t и проверить sudo sshd -T.
6. Выполнить:
   sudo systemctl disable --now ssh.socket
   sudo systemctl enable --now ssh.service
   sudo systemctl restart ssh
7. Изменить гостевой порт проброса с 22 на 2222.
8. Проверить новое подключение, сохраняя прежнюю сессию открытой.

## 6. Межсетевой экран

Порядок настройки:
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit 2222/tcp comment 'SSH rate-limited'
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'
sudo ufw logging medium
sudo ufw enable

Правило SSH создаётся до включения экрана.

## 7. Снимки состояния

01-clean-install — до настройки пользователя devops и защиты SSH.
02-keys-configured — после проверки входа по ключу.
03-ssh-hardened — после изменения порта и запрета паролей/root.

## 8. Локальное имя

В hosts Windows добавлено:
192.168.56.101 devops.local

В Ubuntu выполнено:
sudo hostnamectl set-hostname devops-vm

В /etc/hosts Ubuntu добавлено:
127.0.1.1 devops-vm.devops.local devops-vm

## 9. Настройка SSH-клиента Windows

Файл: ~/.ssh/config

Host devops
    HostName 127.0.0.1
    Port 2222
    User devops
    IdentityFile ~/.ssh/devops_vm
    IdentitiesOnly yes

Host devops.local
    HostName devops.local
    Port 2222
    User devops
    IdentityFile ~/.ssh/devops_vm
    IdentitiesOnly yes

## 10. Проверка

Скрипт: scripts/audit.sh.
Запуск: bash scripts/audit.sh
Успешная проверка возвращает 0.
При временном MaxAuthTries 10 проверка возвращает 1.
После проверки восстановлено MaxAuthTries 3.

## 11. Фактические сетевые адреса

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128 
enp0s3           UP             10.0.2.15/24 metric 100 fd17:625c:f037:2:a00:27ff:feeb:22c0/64 fe80::a00:27ff:feeb:22c0/64 
enp0s8           UP             192.168.56.101/24 metric 100 fe80::a00:27ff:fe18:c04/64 
docker0          DOWN           172.17.0.1/16 
```

## 12. Содержимое файла SSH

```text
Port 2222
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 30
AllowUsers devops
X11Forwarding no
ClientAliveInterval 300
ClientAliveCountMax 2
```

## 13. Конфигурация Host-only

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: true
      optional: true
```

## 14. Фактические правила UFW

```text
Status: active
Logging: on (medium)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere                  
2222/tcp                   LIMIT IN    Anywhere                   # SSH rate-limited
80/tcp                     ALLOW IN    Anywhere                   # HTTP
443/tcp                    ALLOW IN    Anywhere                   # HTTPS
22/tcp (v6)                ALLOW IN    Anywhere (v6)             
2222/tcp (v6)              LIMIT IN    Anywhere (v6)              # SSH rate-limited
80/tcp (v6)                ALLOW IN    Anywhere (v6)              # HTTP
443/tcp (v6)               ALLOW IN    Anywhere (v6)              # HTTPS

```

## Веб-сервер — практическая работа 6

- Пакеты: nginx и rsync.
- Имя сайта: devops.local.
- HTTP на порту 80 перенаправляет на HTTPS кодом 301.
- HTTPS на порту 443 использует TLS 1.2 и TLS 1.3.
- Каталог сайта: /var/www/devops-site, владелец devops:devops.
- Права каталогов — 755, файлов — 644. Пользователь www-data может читать страницы, но не изменять их.
- Сертификат: /etc/ssl/certs/devops.crt, владелец root:root, права 644.
- Закрытый ключ: /etc/ssl/private/devops.key, владелец root:root, права 600.
- Сертификат выпущен на 365 дней. SAN: DNS:devops.local.

Команда выпуска сертификата:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/devops.key \
  -out /etc/ssl/certs/devops.crt \
  -subj "/CN=devops.local" \
  -addext "subjectAltName=DNS:devops.local"
```

Конфигурация хранится в configs/nginx/devops-site.conf. На сервере
она размещается в /etc/nginx/sites-available/devops-site и подключается
ссылкой /etc/nginx/sites-enabled/devops-site. Стандартный сайт отключён
удалением ссылки sites-enabled/default. Изменения применяются командой
sudo nginx -t && sudo systemctl reload nginx.

Содержимое site/ доставляется сценарием scripts/deploy.sh через rsync.
Пробный запуск: bash scripts/deploy.sh --dry-run.
Проверка HTTPS использует публичный сертификат ~/devops.crt,
полученный с сервера по SSH. Закрытый ключ остаётся на сервере.

Журналы:
- /var/log/nginx/devops-site.access.log
- /var/log/nginx/devops-site.error.log

Снимок VirtualBox: 04-nginx-https.

## Ansible — практическая работа 11

Ansible запускается из Ubuntu WSL и управляет Ubuntu Server 24.04 в VirtualBox по SSH. Адрес VM в сети Host-only — `192.168.56.101`.

- `inventory/bootstrap.ini` используется для первого запуска под пользователем `student` по паролю.
- `inventory/prod.ini` используется для дальнейших запусков под пользователем `devops` по SSH-ключу `~/.ssh/devops_vm`.
- Роль `base` устанавливает системные пакеты и Docker Engine из официального репозитория.
- Роль `ssh` добавляет открытый ключ для `devops`, настраивает SSH и открывает в UFW порты `22/tcp` и `80/tcp`.
- Роль `nginx` настраивает обратный прокси на порту `80` и проверяет конфигурацию перед её перезагрузкой.
- Роль `app` загружает образ из GHCR, запускает контейнер `devops-ci-app` и проверяет `/health`.

Образ приложения — `ghcr.io/mariodd1/devops-ci-app:82607f2af6e8e03850c99745f1ece16ac6efe46e`. Контейнер доступен на `127.0.0.1:5000` внутри VM. Из WSL приложение проверяется через Nginx по адресу `http://192.168.56.101/health`.

Команды из Ubuntu WSL:

```bash
cd ~/devops-course-2026/ansible
ansible-galaxy collection install -r requirements.yml

# Первичная настройка чистой VM
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass

# Повторное применение конфигурации и аудит через prod
ansible-playbook site.yml
ansible-playbook verify.yml

# Проверка приложения через Nginx
curl --noproxy '*' -i http://192.168.56.101/health
```

Повторное применение конфигурации завершилось с `changed=0`. После ручного изменения конфигурации Nginx и удаления контейнера `site.yml` восстановил сервис, и `/health` снова вернул HTTP 200. Попытка загрузить образ с несуществующим тегом завершилась ошибкой, а запущенный контейнер продолжил обслуживать запросы. `verify.yml` обнаружил остановленный контейнер и успешно прошёл после его восстановления через `site.yml`.
