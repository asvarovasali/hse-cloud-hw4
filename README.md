# ДЗ №4. Облака

**ФИО** — Асваров Асали  
**Ожидаемая оценка** — 6 баллов  
**Бонус Terraform** — 0 баллов  
**Дата проверки** — 13 декабря 2026 года

## Инфраструктура

В Yandex Cloud создана отдельная сеть `hw4-network`. В ней создана подсеть `hw4-subnet` в зоне `ru-central1-a`. К подсети подключена виртуальная машина `hw4-vm` со статусом `Running` на момент проверки.

| Параметр | Значение |
|---|---|
| IPv4 CIDR подсети | `10.42.0.0/24` |
| Внутренний IPv4-адрес ВМ | `10.42.0.14` |
| Публичный IPv4-адрес на момент проверки | `89.169.155.105` (динамический) |
| ОС | Ubuntu 26.04 LTS |
| Конфигурация | 2 vCPU с гарантированной долей 50%, 2 ГиБ RAM, HDD 10 ГиБ |

## Проверка по SSH

Подключение выполнено из Cloud Shell через OS Login командой `yc compute ssh --id fhm0u75spqpdumhgc8dt`. На виртуальной машине выполнены команды:

```text
$ hostname
hw4-vm
$ ip -brief address
lo    UNKNOWN  127.0.0.1/8 ::1/128
eth0  UP       10.42.0.14/24 metric 100 fe80::d20d:f1ff:fecb:cceb/64
```

Интерфейс `eth0` поднят. Его внутренний IPv4-адрес входит в диапазон созданной подсети.

## Скриншоты

### Вход в консоль Yandex Cloud

![Вход в консоль Yandex Cloud](https://github.com/user-attachments/assets/43faefa2-d738-4275-8a36-b9f7ad3df130)

### Облачная сеть

![Облачная сеть](https://github.com/user-attachments/assets/7e605b9d-bc64-4326-b8b0-cb83988e062e)

### Подсеть и диапазон адресов

![Подсеть и диапазон адресов](https://github.com/user-attachments/assets/6ed7b82a-95e3-4fca-87fb-f0f5d35b5cb4)

### ВМ в статусе Running и привязка к подсети

![ВМ в статусе Running и привязка к подсети](https://github.com/user-attachments/assets/bd01afa8-886d-4bd1-b7c7-a983c809c4f4)

### Результаты команд по SSH

![Результаты команд по SSH](https://github.com/user-attachments/assets/78d8085f-bb4b-4cb9-aa88-fb940f56798f)
