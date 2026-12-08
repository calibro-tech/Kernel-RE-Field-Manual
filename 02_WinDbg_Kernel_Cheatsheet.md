# 02. WinDbg Kernel Cheatsheet

## объекты драйверов и устройств
* **lmDvm<driver>** — базовый адрес и размер загруженного модуля.
* **!drvobj \Driver\<Name> 7** — дамп DRIVER_OBJECT и таблицы обработчиков MajorFunction.
* **!devobj <addr>** — информация о DEVICE_OBJECT.
* **!irp <addr> 1** — разбор пакета запроса IRP.

## память и процессы
* **!pool <addr>** — тип пула ядра (Paged / NonPaged), тег и размер.
* **!process 0 0** — список активных процессов.
* **dt nt!_EPROCESS <addr>** — структура процесса.

## Точки останова
* **bu <driver>!DriverEntry** — брейкпоинт на загрузку драйвера.
* **ba w4 <addr>** — аппаратный брейкпоинт на запись 4 байт.
