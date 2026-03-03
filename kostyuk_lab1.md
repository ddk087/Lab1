# Отчет по лабораторной работе №1
## «Установка операционной системы Linux (Fedora Sway) на виртуальную машину»

**Дисциплина:** Основы информационной культуры

**Студент:** Костюк Дмитрий Иванович
**Группа:** НКНбд-02-25
**Логин (UID):** dikostyuk
**Дата выполнения:** 03 марта 2026 г.

---

## 1. Цель работы

Приобретение практических навыков установки операционной системы (на примере дистрибутива Fedora Sway) на виртуальную машину (Oracle VirtualBox), а также настройки минимально необходимых сервисов для дальнейшей работы.

## 2. Выполнение работы

### 2.1. Создание виртуальной машины

Работа выполнялась на персональном компьютере (macOS) с использованием Oracle VirtualBox версии 7.0. В соответствии с заданием, для установки был выбран дистрибутив Fedora-Sway-Live-x86_64-41-1.4.iso.

**Действия:**
1. Создана новая виртуальная машина с именем, соответствующим моему логину — `dikostyuk`. Тип ОС: Linux, версия: Fedora (64-bit).
2. Выделен объем оперативной памяти: **2048 МБ**.
3. Создан новый виртуальный жесткий диск: тип VDI, формат **динамический**, размер **80 ГБ**.
4. В настройках ВМ изменен графический контроллер на VMSVGA и включено ускорение 3D.
5. В настройках системы включена поддержка **UEFI**.
6. В носители подключен ISO-образ Fedora Sway.
7. Включен общий буфер обмена и Drag'n'Drop в режиме "Двунаправленный".

**Результат:** Виртуальная машина `dikostyuk` успешно создана и готова к установке ОС.

### 2.2. Установка операционной системы Fedora Sway

**Действия:**
1. Запущена виртуальная машина. Произошла загрузка Live-окружения.
2. В окне приветствия дважды нажат `Enter`.
3. Для запуска терминала использована комбинация **Win+Enter**.
4. В терминале введена команда для запуска установщика: `liveinst`.
5. В графическом установщике Anaconda выбраны следующие параметры:
   - Язык интерфейса: **English (United States)**.
   - Раскладка клавиатуры: добавлены **English (US)** и **Russian**.
   - Место установки: выбран созданный виртуальный диск.
   - Сетевое имя хоста: задано **dikostyuk**.
   - Пароль для root: задан.
   - Создан пользователь: логин **dikostyuk**, полное имя "Dmitriy Kostyuk", задан пароль. Отмечена опция "Make this user administrator".
6. Нажата кнопка "Begin Installation".
7. После завершения установки выполнена перезагрузка ВМ.

**Результат:** Операционная система Fedora Linux 41 (Sway Spin) успешно установлена. Имя хоста и имя пользователя: `dikostyuk`.

### 2.3. Настройка системы после установки

#### 2.3.1. Установка драйверов VirtualBox

1. Выполнен вход в систему под пользователем `dikostyuk`.
2. В терминале запущен `tmux`.
3. Получены права суперпользователя: `sudo -i`.
4. Установлены средства разработки и DKMS:
   ```bash
   dnf -y group install development-tools
   dnf -y install dkms
В меню VirtualBox выбран пункт "Подключить образ диска Дополнений гостевой ОС".
Смонтирован диск и запущен установщик:

bash
mount /dev/sr0 /media
/media/VBoxLinuxAdditions.run
Выполнена перезагрузка: reboot.
2.3.2. Настройка раскладки клавиатуры

Создан конфигурационный файл Sway:

bash
mkdir -p ~/.config/sway/config.d/
echo "exec_always /usr/libexec/sway-systemd/locale1-xkb-config --oneshot" > ~/.config/sway/config.d/95-system-keyboard-config.conf
Отредактирован файл /etc/X11/xorg.conf.d/00-keyboard.conf:

bash
cat > /etc/X11/xorg.conf.d/00-keyboard.conf <<EOF
Section "InputClass"
            Identifier "system-keyboard"
            MatchIsKeyboard "on"
            Option "XkbLayout" "us,ru"
            Option "XkbVariant" ",winkeys"
            Option "XkbOptions" "grp:rctrl_toggle,compose:ralt,terminate:ctrl_alt_bksp"
EndSection
EOF
Выполнена перезагрузка: systemctl reboot.
Результат: Переключение раскладки работает по нажатию правого Ctrl.

2.3.3. Обновление системы и установка ПО

Выполнено обновление всех пакетов:

bash
sudo dnf -y update
Установлены консольные утилиты:

bash
sudo dnf -y install tmux mc kitty
Отключение SELinux (переведен в permissive mode):

bash
sudo sed -i 's/SELINUX=enforcing/SELINUX=permissive/' /etc/selinux/config
sudo reboot
2.3.4. Установка ПО для создания документации

Установка texlive:

bash
sudo dnf -y install texlive-scheme-full
Установка pandoc:

bash
sudo dnf -y install pandoc
2.4. Анализ загрузки системы (команда dmesg)

В терминале была выполнена команда dmesg для анализа журнала ядра.

Версия ядра Linux:

bash
[dikostyuk@dikostyuk ~]$ dmesg | grep "Linux version"
Результат: Linux version 6.12.4-200.fc41.x86_64
Частота процессора:

bash
[dikostyuk@dikostyuk ~]$ dmesg | grep -i "Detected.*MHz"
Результат: Detected 3192.004 MHz processor.
Модель процессора:

bash
[dikostyuk@dikostyuk ~]$ dmesg | grep "model name"
Результат: model name : Intel(R) Core(TM) i3-550 CPU @ 3.20GHz
Объём доступной оперативной памяти:

bash
[dikostyuk@dikostyuk ~]$ dmesg | grep -i "Memory available"
Результат: Memory: 1953368K/2096128K available
Тип обнаруженного гипервизора:

bash
[dikostyuk@dikostyuk ~]$ dmesg | grep -i "hypervisor detected"
Результат: Hypervisor detected: KVM
Тип файловой системы корневого раздела:

bash
[dikostyuk@dikostyuk ~]$ findmnt -n -o FSTYPE /
Результат: btrfs
3. Выводы

В ходе выполнения лабораторной работы были приобретены практические навыки установки операционной системы Linux (дистрибутив Fedora Sway) на виртуальную машину VirtualBox.

Были выполнены следующие этапы:

Создана виртуальная машина с заданными параметрами (ОЗУ 2ГБ, HDD 80ГБ, UEFI).
Проведена установка ОС с соблюдением правил именования (логин и хостнейм dikostyuk).
Выполнена первичная настройка: установлены драйверы гостевой ОС, настроена раскладка клавиатуры, произведено обновление пакетов.
Установлен инструментарий для дальнейшей работы (tmux, mc, pandoc, texlive).
Освоена работа с командой dmesg для анализа загрузки системы.
Система настроена и готова к выполнению дальнейших лабораторных работ.