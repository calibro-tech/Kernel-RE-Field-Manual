# 01. Анатомия IOCTL и IRP

## Структура CTL_CODE
формула: (DeviceType << 16) | (Access << 14) | (Function << 2) | Method

* **Bits [31:16] DeviceType:** тип устройства (0x0022 = FILE_DEVICE_UNKNOWN).
* **Bits [15:14] Access:** права доступа (0 = ANY, 1 = READ, 2 = WRITE, 3 = READ/WRITE).
* **Bits [13:2] Function:** номер функции (0x800..0xFFF — коды драйвера).
* **Bits [1:0] Method:** способ передачи буферов в ядро.

## методы буферизации
* **METHOD_BUFFERED (0):** данные копируются в Irp->AssociatedIrp.SystemBuffer.
* **METHOD_IN_DIRECT (1) / OUT_DIRECT (2):** вход в SystemBuffer, выход через Irp->MdlAddress.
* **METHOD_NEITHER (3):** прямые указатели User-Mode (Type3InputBuffer / UserBuffer). ез ProbeForRead/ProbeForWrite в __try/__except ведёт к произвольной записи/чтению в ядре.
