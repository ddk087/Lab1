# Установка ОС Linux на виртуальную машину
## Лабораторная работа №1

**Студент:** Костюк Дмитрий Иванович  
**Группа:** Нбибд-02-25  
**Логин:** dikostyuk  
**Дата:** 03 марта 2026 г.

---

## Цель работы

Приобретение практических навыков установки операционной системы на виртуальную машину и настройки минимально необходимых сервисов.

---

## Задачи

1. Создать виртуальную машину в VirtualBox
2. Установить Fedora Sway 41
3. Настроить систему после установки
4. Установить ПО для документации
5. Проанализировать загрузку системы

---

## Характеристики оборудования

**Хост-система:**
- Процессор: Intel Core i3-550 3.2 GHz
- ОЗУ: 4 GB
- VirtualBox 7.0

**Виртуальная машина:**
- Имя: dikostyuk
- ОЗУ: 2048 MB
- HDD: 80 GB (динамический)
- UEFI: включен

---

## Создание виртуальной машины

**Команды для создания:**
```bash
# Создание диска
vboxmanage createhd --filename dikostyuk.vdi --size 80000

# Создание ВМ
vboxmanage createvm --name dikostyuk --ostype Fedora_64 --register

# Настройка параметров
vboxmanage modifyvm dikostyuk --memory 2048 --firmware=efi
vboxmanage modifyvm dikostyuk --graphicscontroller=vmsvga
vboxmanage modifyvm dikostyuk --clipboard-mode=bidirectional
Установка Fedora Sway

Этапы установки:

Загрузка с LiveCD
Запуск liveinst в терминале
Настройка параметров:

Язык: English (US)
Раскладки: us, ru
Хостнейм: dikostyuk
Пользователь: dikostyuk
Завершение установки
После установки

Обновление системы:

bash
sudo dnf -y update
sudo dnf -y group install development-tools
Установка полезных утилит:

bash
sudo dnf -y install tmux mc kitty
Установка дополнений гостевой ОС

bash
# Подключение образа через меню VirtualBox
sudo mount /dev/sr0 /media
sudo /media/VBoxLinuxAdditions.run
sudo reboot
Результат: работают общий буфер обмена и Drag'n'Drop

Настройка раскладки клавиатуры

Файл /etc/X11/xorg.conf.d/00-keyboard.conf:

text
Section "InputClass"
    Identifier "system-keyboard"
    MatchIsKeyboard "on"
    Option "XkbLayout" "us,ru"
    Option "XkbVariant" ",winkeys"
    Option "XkbOptions" "grp:rctrl_toggle"
EndSection
Результат: переключение по правому Ctrl

Отключение SELinux

bash
sudo sed -i 's/SELINUX=enforcing/SELINUX=permissive/' /etc/selinux/config
sudo reboot
Для учебных целей SELinux переведен в permissive mode

Установка ПО для документации

bash
# Pandoc для конвертации Markdown
sudo dnf -y install pandoc

# TeX Live для генерации PDF
sudo dnf -y install texlive-scheme-full
Анализ загрузки (dmesg)

Версия ядра:

bash
$ dmesg | grep "Linux version"
Linux version 6.12.4-200.fc41.x86_64
Процессор:

bash
$ dmesg | grep "model name"
model name: Intel(R) Core(TM) i3-550 CPU @ 3.20GHz
Анализ загрузки (продолжение)

Оперативная память:

bash
$ dmesg | grep -i "Memory available"
Memory: 1953368K/2096128K available
Гипервизор:

bash
$ dmesg | grep -i "hypervisor detected"
Hypervisor detected: KVM
Файловая система

Тип корневой ФС:

bash
$ findmnt -n -o FSTYPE /
btrfs
Btrfs — современная файловая система CoW, используется в Fedora по умолчанию

Результаты работы

Виртуальная машина создана
Fedora Sway установлена
Имя хоста и пользователя: dikostyuk
Настроена раскладка клавиатуры
Установлены дополнения гостевой ОС
Установлен Pandoc и TeX Live
Выводы

В ходе работы приобретены навыки:

Создания виртуальных машин в VirtualBox
Установки Linux (Fedora Sway)
Настройки системы после установки
Анализа загрузки с помощью dmesg
Система готова к выполнению дальнейших лабораторных работ.

Вопросы?