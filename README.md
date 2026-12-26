# KeenGram

KeenGram превращает Telegram в файловое хранилище для вашей домашней сети. Он работает на роутере Keenetic или Netcraze и показывает файлы из «Избранного» и выбранных чатов как обычные папки.

- Открывайте документы и фотографии Telegram через сетевую папку на компьютере.
- Копируйте новые файлы в папку загрузки, чтобы отправить их в выбранный чат.
- Подключайте аккаунт по QR-коду и выбирайте папки через веб-панель.

## Установка

Нужен роутер Keenetic или Netcraze с FUSE и Entware `aarch64-k3.10` или `mipselsf-k3.4` (MIPS little-endian). Установщик сам выбирает подходящий архив.

Сборок для MIPS big-endian (`mipssf-k3.4`) не будет. TDLib поддерживает только little-endian.

Подключитесь к роутеру по SSH и выполните от имени root.

```sh
opkg update && opkg install curl ca-bundle && kg_install=$(curl -fsSL https://github.com/likDanil/KeenGram/releases/latest/download/install-keengram.sh) && sh -c "$kg_install" --
```

Откройте в браузере адрес роутера с портом `8787`, например [http://192.168.1.1:8787/](http://192.168.1.1:8787/). Если у вашего роутера другой адрес, допишите его после `--` в команде установки. Войдите с учётной записью роутера и подключите Telegram. Для доступа к папкам с компьютера используйте сетевой ресурс роутера.

Используйте панель в доверенной локальной сети. [Скачать релиз](https://github.com/likDanil/KeenGram/releases/latest).

## Удаление

Выполните по SSH от имени root:

```sh
kg_uninstall=$(curl -fsSL https://github.com/likDanil/KeenGram/releases/download/v0.1.0/uninstall-keengram.sh) && sh -c "$kg_uninstall" --
```

Команда остановит и удалит веб-панель. Сессия Telegram и настройки сохранятся для повторной установки. Чтобы удалить и локальные данные, добавьте `--purge` после `--` в той же команде. Сообщения и файлы в Telegram сохранятся.

## Благодарность

Спасибо авторам Tele2Drive за исходную идею KeenGram. [Tele2Drive](https://github.com/dimzfrantic/Tele2Drive)
