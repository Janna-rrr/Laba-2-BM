# Laba-2-BM
# Лабораторная работа №2. Управление системой и пользователями
ФИО студента: Редькова Жанна Владимировна
Группа ИЭ-25

## 1. Создание пользователей и групп

### 1.1. Создание пользователей

С помощью утилиты `adduser` созданы три новых пользователя: `admin`, `user1` и `user2`. При создании для `admin`, `user1` `user2` заполнены дополнительные сведения (имя `Zhanna`, `Alica` и `Okcana` соответственно):

```bash
sudo adduser admin
sudo adduser user1
sudo adduser user2
```

<img width="673" height="667" alt="user" src="https://github.com/user-attachments/assets/1ec67f76-9250-4d37-83ff-be42318bee2a" />


Дополнительно проверено создание пользователя с домашним каталогом через низкоуровневую команду `useradd`:

<img width="367" height="46" alt="2user" src="https://github.com/user-attachments/assets/8a23cc5d-a0fd-4db9-8770-ff7b87074eca" />


### 1.2. Создание групп и добавление пользователей

Созданы две группы - `testers` и `developers` - с помощью команды `groupadd`:

<img width="382" height="19" alt="grp" src="https://github.com/user-attachments/assets/2790a94c-6d88-4e84-98fe-b588394abe5c" />
<img width="401" height="20" alt="grp1" src="https://github.com/user-attachments/assets/3af1cf1f-bd60-4a96-b5c1-ea86ff24c9bd" />


Далее пользователи распределены по группам с помощью `gpasswd -a` и `usermod -aG`: пользователь `admin` добавлен в группу `developers`, а `user1`, `user2` и `test` - в группу `testers`:

<img width="477" height="145" alt="grp2" src="https://github.com/user-attachments/assets/b30c4d56-a211-4461-bcf3-57153d708b6f" />


Проверка состава созданных групп выполнена командой `getent`:

<img width="466" height="73" alt="grp3" src="https://github.com/user-attachments/assets/6c8077cb-2073-4323-bf88-30aadc973fca" />

---


## 2. Настройка прав доступа

### 2.1. Создание каталогов

В домашнем каталоге пользователя `admin` созданы подкаталоги `/home/admin/data` и `/home/admin/logs`:

<img width="607" height="73" alt="kt" src="https://github.com/user-attachments/assets/3c3ce9eb-e85f-4b90-9458-ba623ccfc0cc" />


### 2.2. Настройка владельцев и прав доступа

Согласно заданию, только пользователь `admin` должен иметь права на редактирование файлов в каталоге `data` (`700` - полный доступ только владельцу `admin`), а группа `developers` должна иметь права на чтение и запись в каталог `logs` (`770` - полный доступ владельцу `admin` и группе `developers`):

<img width="581" height="95" alt="kt1" src="https://github.com/user-attachments/assets/6c64da84-8d41-4743-b10d-9953218fbbc5" />

Проверка назначенных прав доступа показала:
- для `data`: `drwx------ 2 admin admin` - доступ есть только у пользователя `admin`;
- для `logs`: `drwxrwx--- 2 admin developers` - чтение, запись и вход в каталог доступны владельцу `admin` и участникам группы `developers`.

<img width="595" height="73" alt="kt2" src="https://github.com/user-attachments/assets/a9694b3a-3d89-4feb-8e61-494bb8a2004a" />

---

## 3. Изучение команд для работы с пользователями

### 3.1. Основные команды

| Команда | Назначение | Пример использования |
| --- | --- | --- |
| `useradd` | Создание новой учётной записи пользователя | `sudo useradd -m test` |
| `usermod` | Изменение параметров существующего пользователя | `sudo usermod -aG testers test` |
| `groupadd` | Создание новой группы пользователей | `sudo groupadd developers` |
| `passwd` | Установка или изменение пароля, блокировка/разблокировка | `sudo passwd user1` |
| `chown` | Изменение владельца и группы файла или каталога | `sudo chown admin:developers /home/admin/logs` |
| `chmod` | Изменение прав доступа к файлу или каталогу | `sudo chmod 770 /home/admin/logs` |

### 3.2. Изменение пароля пользователя user1

Для смены пароля пользователя `user1` выполнена команда `passwd`:

<img width="349" height="95" alt="3 2" src="https://github.com/user-attachments/assets/c340c038-aafe-4130-9fbe-d7e3bb9004be" />


### 3.3. Блокировка учётной записи пользователя user2

Для блокировки учётной записи пользователя `user2` использована команда `usermod -L`, после чего выполнена попытка входа под этим пользователем (`su - user2`), завершившаяся ошибкой аутентификации:

<img width="381" height="93" alt="3 3" src="https://github.com/user-attachments/assets/8020aae6-46a3-461f-9f19-837250348c12" />


---

## 4. Мониторинг активности пользователей

Для отслеживания активных сессий и истории входов в систему используются три основные утилиты:

| Команда | Смысл и назначение | 
| --- | --- |
| `who` | Показывает список пользователей, вошедших в систему в данный момент, их терминалы (`tty`/`pts`), время входа и IP-адрес хоста. | 
| `w` | Показывает, кто находится в системе, чем именно занят каждый пользователь (текущий процесс), время простоя (`IDLE`) и нагрузку на систему (`load average`). | 
| `last` | Выводит историю входов и выходов пользователей (из файла `/var/log/wtmp` / `wtmpdb`), включая перезагрузки системы и длительность сессий. | 

Выполнение команд `who` и `w` в терминале показало активную SSH-сессию пользователя `zgu` на `pts/0` с хоста `10.0.2.2`, а также системные сессии `Debian-gdm` (`seat0`, `tty1`):

<img width="721" height="145" alt="4 1" src="https://github.com/user-attachments/assets/b5c36102-02f6-4d52-8ba7-880b826b1e3d" />

Просмотр последних 10 записей истории входов и перезагрузок системы выполнен командой `last -n 10`:

<img width="675" height="256" alt="4 2" src="https://github.com/user-attachments/assets/e4bc7839-3674-4351-a258-a0fab6ed1d61" />


---

## 5. Автоматизация управления пользователями

### 5.1. Подготовка текстового файла со списком пользователей

В каталоге `~/bash_script` создан текстовый файл `create_users.txt` со списком пользователей и групп в формате `пользователь:группа`. Содержимое файла `create_users.txt`:

<img width="474" height="72" alt="5 1" src="https://github.com/user-attachments/assets/7ccf9ed4-379a-43f1-ac68-b8a4ec135901" />


### 5.2. Создание и запуск bash-скрипта

Создан скрипт `create_user`, который запрашивает имя входного файла, проверяет его существование, построчно считывает пары `username:group`, создаёт группу (если она отсутствует, с флагом `-f`) и создаёт пользователя с домашним каталогом и добавлением в указанную группу (если пользователь ещё не существует):


<img width="583" height="468" alt="5 2" src="https://github.com/user-attachments/assets/da5cc1a9-d32b-4e68-a302-936571dc0c74" />


```bash
chmod +x create_user.sh # добавляет право на выполнение для всех пользователей.
```


Скрипт запущен с правами суперпользователя, введено имя файла `create_users.txt`:

<img width="506" height="92" alt="5 3" src="https://github.com/user-attachments/assets/1f568a1b-efdb-454e-be7d-0c178adb9c0c" />



После выполнения скрипта проверено наличие созданных пользователей (`Zhanna`, `Alica`, `Okcana`) и обновлённый состав групп `developers` и `testers`:

<img width="599" height="148" alt="5 4" src="https://github.com/user-attachments/assets/86f2627f-48a3-4852-b839-e67739987de1" />



## Вывод

В ходе лабораторной работы освоены базовые инструменты администрирования пользователей и групп в Debian (`adduser`, `useradd`, `groupadd`, `gpasswd`, `usermod`, `passwd`). Созданы пользователи `admin`, `user1`, `user2`, `test` и группы `developers`, `testers` с распределением участников. Настроены права доступа для каталогов `/home/admin/data` (`700`, только `admin`) и `/home/admin/logs` (`770`, `admin` и группа `developers`) с использованием `chown` и `chmod`. Выполнены смена пароля для `user1` и блокировка учётной записи `user2` с проверкой через `su`. Изучены команды мониторинга активности пользователей (`who`, `w`, `last`) и разработан bash-скрипт `create_user` для автоматического создания пользователей и групп из текстового файла `create_users.txt`.
