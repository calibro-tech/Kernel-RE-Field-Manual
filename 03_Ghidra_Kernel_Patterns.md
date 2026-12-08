# 03. Паттерны ядра Windows в Ghidra

## 1. WPP Software Tracing
Конструкция вида: PTR_LOOP_... != &PTR_LOOP_... — стандартный макрос логирования DoTraceMessage (WPP_GLOBAL_Control). е является гонкой потоков.

## 2. Control Flow Guard (CFG)
ызов вида: (*(code *)PTR__guard_dispatch_icall_...)(...) — проверка валидности целевого адреса косвенного вызова.

## 3. астые коды NTSTATUS
* **0x00000000** — STATUS_SUCCESS
* **0xC0000005** — STATUS_ACCESS_VIOLATION
* **0xC000000D** — STATUS_INVALID_PARAMETER
* **0xC0000010** — STATUS_INVALID_DEVICE_REQUEST
* **0xC0000022** — STATUS_ACCESS_DENIED
* **0xC000009A** — STATUS_INSUFFICIENT_RESOURCES
