# Инструкция по установке и настройке Samba в РЕД ОС

[![OS](https://img.shields.io/badge/OS-RED_OS-E31E24?style=for-the-badge)](https://redos.ru/)
[![Compatibility](https://img.shields.io/badge/Совместимость-Astra_Linux_SE_%7C_Windows_10/11-0078D6?style=for-the-badge)]
[![Service](https://img.shields.io/badge/Сервис-Samba_SMB/CIFS-green?style=for-the-badge)]
[![Security](https://img.shields.io/badge/Безопасность-SELinux_%2B_Firewalld-orange?style=for-the-badge)]
[![Access](https://img.shields.io/badge/Доступ-Публичный_%26_Приватный-purple?style=for-the-badge)]

Инструкция по настройке файлового сервера Samba с публичным и приватным доступом, с учётом особенностей РЕД ОС (SELinux, firewalld).

---

## Шаг 1. Установка необходимых пакетов

```bash
sudo dnf install samba samba-client policycoreutils-python3
```

**Возможные проблемы:**

- Если видите ошибку `Bad GPG signature` для сторонних репозиториев (например, `max`) — это не влияет на установку Samba. Можно отключить проблемный репозиторий:

```bash
sudo dnf config-manager --set-disabled max
```

---

## Шаг 2. Настройка Firewall

В РЕД ОС служба `firewalld` может быть отключена или замаскирована по умолчанию.

### 2.1. Включаем firewalld

```bash
# Снимаем блокировку (если сервис замаскирован)
sudo systemctl unmask firewalld

# Включаем автозагрузку и запускаем сервис
sudo systemctl enable --now firewalld

# Проверяем статус
sudo systemctl status firewalld
```

В выводе должно быть `active (running)`.

### 2.2. Открываем порты Samba

```bash
sudo firewall-cmd --permanent --add-service=samba
sudo firewall-cmd --reload

# Проверяем, что правило применилось
sudo firewall-cmd --list-services
```

В списке должен появиться `samba`.

**Альтернатива (если firewalld не используется):**

```bash
sudo iptables -I INPUT -p tcp --dport 445 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 139 -j ACCEPT
sudo iptables -I INPUT -p udp --dport 137 -j ACCEPT
sudo iptables -I INPUT -p udp --dport 138 -j ACCEPT
sudo service iptables save
```

---

## Шаг 3. Создание папок

**Важно:** Создавайте папки ДО настройки SELinux-контекстов, иначе `restorecon` выдаст ошибку `No such file or directory`.

```bash
# Создаём корневую директорию и подпапки
sudo mkdir -p /srv/samba/public
sudo mkdir -p /srv/samba/private
```

---

## Шаг 4. Настройка SELinux

SELinux в РЕД ОС по умолчанию блокирует доступ Samba к произвольным папкам. Нужно назначить правильный контекст безопасности.

### 4.1. Назначаем контексты

```bash
# Контекст для родительской папки
sudo semanage fcontext -a -t samba_share_t "/srv/samba(/.*)?"

# Контексты для подпапок
sudo semanage fcontext -a -t samba_share_t "/srv/samba/public(/.*)?"
sudo semanage fcontext -a -t samba_share_t "/srv/samba/private(/.*)?"
```

**Примечание:** Если при повторном выполнении видите `ValueError: Контекст файла для ... уже определен` — это нормально, можно игнорировать.

### 4.2. Применяем контексты

```bash
sudo restorecon -Rv /srv/samba/
```

В выводе должно быть `Relabeled ... to ... samba_share_t:s0`.

### 4.3. Проверяем

```bash
ls -laZ /srv/samba/
```

У всех папок (включая `/srv/samba/`) в 4-й колонке должен быть контекст `samba_share_t`.

---

## Шаг 5. Настройка прав Linux

```bash
# Публичная папка — доступ всем (чтение/запись)
sudo chmod 0777 /srv/samba/public

# Приватная папка — создаём пользователя и закрываем доступ
sudo useradd -M -s /sbin/nologin smbuser
sudo chown smbuser:smbuser /srv/samba/private
sudo chmod 0700 /srv/samba/private
```

Проверяем:

```bash
ls -la /srv/samba/
```

---

## Шаг 6. Конфигурация Samba

### 6.1. Создаём резервную копию

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.backup
```

### 6.2. Редактируем конфигурацию

```bash
sudo nano /etc/samba/smb.conf
```

Удалите всё содержимое и вставьте:

```ini
[global]
    # Укажите вашу рабочую группу (обычно WORKGROUP)
    workgroup = WORKGROUP
    server string = RED OS File Server
    security = user
    # Разрешаем гостевой доступ
    map to guest = Bad User
    # Отключаем устаревший SMB1 (безопасность + совместимость с Win10/11 и ALSE)
    server min protocol = SMB2_02

[public]
    comment = Public Share
    path = /srv/samba/public
    browsable = yes
    # Доступ без пароля
    guest ok = yes
    # Разрешена запись
    read only = no
    create mask = 0777
    directory mask = 0777

[private]
    comment = Private Share
    path = /srv/samba/private
    browsable = yes
    # Требуется авторизация
    guest ok = no
    read only = no
    # Доступ только для пользователя smbuser
    valid users = smbuser
```

**⚠️ Критично:** Не добавляйте inline-комментарии (после `#` в той же строке) в значения параметров. Samba воспримет их как часть значения и выдаст ошибку. Если нужен комментарий — перенесите на отдельную строку.

### 6.3. Проверяем синтаксис

```bash
testparm
```

Нажмите `Enter`, когда появится `Press enter to see a dump of your service definitions`.

В конце должно быть `Loaded services file OK`.

---

## Шаг 7. Создание пароля пользователя Samba

Пароль Linux и пароль Samba — это разные вещи. Нужно задать пароль именно для Samba:

```bash
# Добавляем пользователя в базу Samba
sudo smbpasswd -a smbuser

# Активируем пользователя (на случай, если заблокирован)
sudo smbpasswd -e smbuser
```

Введите пароль дважды (например, `StrongPass123`). Запомните его — он нужен для подключения к приватной папке.

---

## Шаг 8. Запуск сервисов

```bash
sudo systemctl enable --now smb nmb
sudo systemctl status smb nmb --no-pager
```

В статусе должно быть `active (running)`.

Проверяем, что порты слушаются:

```bash
sudo ss -tlnp | grep -E "445|139"
```

Должны быть строки с `smbd` на портах 445 и 139.

---

## Шаг 9. Тестирование

### 9.1. Локальный тест (с сервера РЕД ОС)

Список шар:

```bash
smbclient -L //localhost -N
```

Подключение к публичной папке:

```bash
smbclient //localhost/public -N
```

Внутри создайте тестовый файл:

```bash
smb: \> put /etc/hostname testfile.txt
smb: \> ls
smb: \> exit
```

Подключение к приватной папке:

```bash
smbclient //localhost/private -U smbuser
```

Введите пароль. Если вошли — всё работает.

### 9.2. Узнаём IP-адрес сервера

```bash
ip a | grep inet
```

Запомните IP (например, `192.168.1.100`).

---

## Шаг 10. Подключение с клиентских машин

### 10.1. Из Windows (10/11)

1. Откройте Проводник.
2. В адресной строке введите: `\\<IP-сервера>` (например, `\\192.168.1.100`).
3. **public** — откроется сразу, можно создавать/удалять файлы.
4. **private** — запросит логин и пароль:
   - Логин: `smbuser`
   - Пароль: тот, что задали в `smbpasswd`.

**Совет:** Чтобы не вводить пароль каждый раз, подключите сетевой диск с галочкой «Запомнить учётные данные».

### 10.2. Из РЕД ОС (через GUI)

1. Откройте файловый менеджер.
2. В боковой панели выберите «Сеть» → «Сеть Windows».
3. Зайдите на сервер.
4. **public** — откроется сразу.
5. **private** — запросит логин (`smbuser`) и пароль.

### 10.3. Из Astra Linux Special Edition (ALSE)

**Вариант А: Через GUI**
Аналогично РЕД ОС: в файловом менеджере в адресной строке введите `smb://<IP-сервера>/`.

**Вариант Б: Монтирование через консоль**

Установите утилиты:

```bash
sudo apt install cifs-utils
```

Создайте точки монтирования:

```bash
sudo mkdir /mnt/samba_public
sudo mkdir /mnt/samba_private
```

Монтирование публичной папки:

```bash
sudo mount -t cifs -o guest,vers=2.0 //<IP-сервера>/public /mnt/samba_public
```

Монтирование приватной папки:

```bash
sudo mount -t cifs -o username=smbuser,vers=2.0 //<IP-сервера>/private /mnt/samba_private
```

При выполнении второй команды введите пароль `smbuser`.

---

## Итоговая таблица

| Ресурс | Путь на сервере | Доступ |
|---|---|---|
| `public` | `/srv/samba/public` | Любой пользователь (гость), чтение/запись |
| `private` | `/srv/samba/private` | Только `smbuser` по паролю |

**Защитный слой:**

- ✅ Firewall: открыт сервис `samba`
- ✅ SELinux: контекст `samba_share_t` на всех папках
- ✅ Права Linux: 777 на public, 700 на private (владелец `smbuser`)
- ✅ Samba: SMB2+ (совместимо с Windows 10/11 и Astra Linux)

---

## Возможные проблемы и решения

**Проблема:** `FirewallD is not running`
**Решение:** Выполните `sudo systemctl unmask firewalld && sudo systemctl enable --now firewalld`

**Проблема:** `restorecon: lstat(/srv/samba) failed: No such file or directory`
**Решение:** Создайте папки ДО выполнения `restorecon`

**Проблема:** `Invalid value 'Bad User # ...' for parameter 'map to guest'`
**Решение:** Удалите inline-комментарий из строки `map to guest = Bad User`

**Проблема:** При подключении к `private` пишет «Отказано в доступе»
**Решение:** Проверьте, что задали пароль: `sudo smbpasswd -a smbuser` и активировали: `sudo smbpasswd -e smbuser`

**Проблема:** Папки видны, но нельзя писать в `public`
**Решение:** Проверьте SELinux-контексты: `ls -laZ /srv/samba/`. Если контекст не `samba_share_t`, выполните `sudo restorecon -Rv /srv/samba/`
