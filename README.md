
# Лабораторная работа №2

## Управление системой и пользователями


## 1. Создание пользователей и групп

На данном этапе были созданы три пользователя: `admin`, `user1`, `user2`.

```bash
useradd -m -s /bin/bash admin
useradd -m -s /bin/bash user1
useradd -m -s /bin/bash user2
```

Были созданы две группы: `developers` и `testers`.

```bash
groupadd developers
groupadd testers
```

Пользователь `user1` был добавлен в группу `developers`, а `user2` — в группу `testers`.

```bash
usermod -aG developers user1
usermod -aG testers user2
```

Для проверки пользователей и групп использовались команды:

```bash
id admin
id user1
id user2
getent group developers testers
```
<img width="600" height="400" alt="скрин 1" src="https://github.com/user-attachments/assets/d084061c-804a-42ea-b602-84f6462806c2" />
<img width="600" height="200" alt="скрин 2" src="https://github.com/user-attachments/assets/30f51218-71da-4b7d-adc9-3debffbf1c35" />

## 2. Настройка прав доступа

Были созданы два каталога: `data` и `logs`.

```bash
mkdir -p /home/admin/data /home/admin/logs
```

Назначены владельцы и группы каталогов:

```bash
chown admin:admin /home/admin/data
chown admin:developers /home/admin/logs
```

Настроены права доступа:

```bash
chmod 700 /home/admin/data
chmod 770 /home/admin/logs
chmod 755 /home/admin
```
<img width="600" height="200" alt="скрин3" src="https://github.com/user-attachments/assets/c8323c1b-d975-4cb2-8af1-7e4159aff42f" />

### Установленные права

/home/admin - 755 - владелец имеет полный доступ, остальные могут читать содержимое и переходить в каталог
/home/admin/data - 700 - доступ только владельцу
/home/admin/logs - 770 - полный доступ владельцу и группе developers

Проверка прав доступа:

```bash
ls -la /home/admin
```
<img width="600" height="200" alt="скрин3" src="https://github.com/user-attachments/assets/c8323c1b-d975-4cb2-8af1-7e4159aff42f" />
<img width="600" height="50" alt="проверка 3 скрин" src="https://github.com/user-attachments/assets/7f7404bb-b76b-41e7-a098-4984c770d3bf" />

## 3. Изучение команд управления пользователями

В ходе работы были изучены следующие команды:

Команда - назначение 
useradd - создание пользователя 
usermod - изменение параметров пользователя 
groupadd - создание группы 
passwd - изменение пароля 
chown - изменение владельца и группы 
chmod - изменение прав доступа 
id - просмотр информации о пользователе 
getent - получение информации о пользователях и группах 

### Изменение пароля пользователя

Был изменён пароль пользователя `user1`.

```bash
passwd user1
```

### Блокировка пользователя

Была выполнена блокировка пользователя `user2`.

```bash
usermod -L user2
```

Проверка состояния учётной записи:

```bash
passwd -S user2
```

Статус `L` означает, что пользователь заблокирован. Так-же после пользователя разблорировал.

<img width="600" height="300" alt="скрин 4" src="https://github.com/user-attachments/assets/08d78b6c-b2d2-4818-a996-bd6f871411f2" />

## 4. Мониторинг активности пользователей

Для мониторинга активности пользователей были изучены три команды.

### Команда who

Отображает пользователей, которые в данный момент вошли в систему.

```bash
who
```

### Команда w

Отображает информацию о вошедших пользователях, времени входа, времени бездействия и выполняемых процессах.

```bash
w
```

### Команда last

Отображает историю входов и выходов пользователей из системы.

```bash
last
```
<img width="600" height="400" alt="скрин 5" src="https://github.com/user-attachments/assets/175b399e-d484-473d-b7d4-3ab6f17b94f9" />

## 5. Автоматизация управления пользователями

Был создан Bash-скрипт для автоматического создания пользователей и групп на основе текстового файла.

### Файл users.txt

```text
user3 developers
user4 testers
user5 developers
```

Первый столбец содержит имя пользователя, второй — имя группы.

### Скрипт create_users.sh

```bash
#!/bin/bash

FILE="users.txt"

while read user grp; do

    # Пропускаем пустые строки
    [ -z "$user" ] && continue

    # Создаём группу, если её ещё нет
    if ! getent group "$grp" > /dev/null; then
        groupadd "$grp"
        echo "Группа $grp создана"
    fi

    # Создаём пользователя, если его ещё нет
    if id "$user" > /dev/null 2>&1; then
        echo "Пользователь $user уже существует"
    else
        useradd -m -s /bin/bash "$user"
        echo "Пользователь $user создан"
    fi

    # Добавляем пользователя в группу
    usermod -aG "$grp" "$user"

    echo "$user добавлен в группу $grp"

done < "$FILE"

echo "Работа завершена!"
```

### Запуск скрипта

Назначаем права на выполнение:

```bash
chmod +x create_users.sh
```

Запускаем скрипт от имени root:

```bash
./create_users.sh
```

### Проверка пользователей

```bash
id user3
id user4
id user5
```

### Проверка групп

```bash
getent group developers testers
```
<img width="600" height="250" alt="результат скрипта" src="https://github.com/user-attachments/assets/5048029f-49f6-44c6-b564-0c186fc1d220" />

### Принцип работы скрипта

- Читает имена пользователей и групп из текстового файла.
- Проверяет наличие группы.
- Создаёт группу, если она отсутствует.
- Проверяет наличие пользователя.
- Создаёт пользователя, если он отсутствует.
- Добавляет пользователя в указанную группу.

## Вывод

В ходе выполнения лабораторной работы были изучены основные команды управления пользователями и группами в операционной системе Debian. Были настроены права доступа к каталогам, изменён пароль пользователя, выполнена блокировка пароля учётной записи и изучены команды мониторинга активности пользователей.

Также был разработан Bash-скрипт для автоматического создания пользователей и групп из текстового файла. Полученные навыки позволяют автоматизировать основные задачи администрирования Linux.
