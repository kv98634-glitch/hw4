# ДЗ-4: облака

**ФИО:** Васин Кирилл Максимович
**Провайдер:** Yandex Cloud
**Ожидаемое количество баллов:** 8
**Terraform-бонусы:** не выполнялись

Минимальные конфигурации: ВМ на 2 vCPU (гарантированная доля 20%), 2 ГБ RAM, HDD 10 ГБ. Все ресурсы после демонстрации удалены.

## 4 балла: регистрация в облаке

![Консоль Yandex Cloud](screenshots/01-console.jpg)

## 6 баллов: ВМ и сеть

- Сеть: `hw-4`
- Подсеть: `hw4_subnet`, диапазон `10.10.0.0/24`, зона `ru-central1-d`
- ВМ `hw4-vm`: внутренний IP `10.10.0.24`, внешний IP `81.26.184.158`

![Сеть](screenshots/02-network.jpg)
![Подсеть](screenshots/03-subnet.jpg)
![ВМ и привязка к подсети](screenshots/04-vm-subnet.jpg)
![SSH, hostname и ip -brief address](screenshots/05-ssh-hostname-ip.jpg)

## 8 баллов: ВМ за балансировщиком

![Схема инфраструктуры](screenshots/14-scheme.jpg)

Выполненные шаги:
- две ВМ `vm-1` (`10.10.0.33`) и `vm-2` (`10.10.0.27`) в подсети `hw4_subnet`, без публичных IP;
- HTTP-сервис на порту 80 на Python (`python3 -m http.server`), запускается через cloud-init (`user-data.yaml`), ответ содержит имя ВМ: `Hello from vm-1` и `Hello from vm-2`;
- внешний Application Load Balancer `hw4-alb` (публичный IP `51.250.83.169`, HTTP, порт 80), целевая группа `hw4-tg`, группа бэкендов `hw4-bg`, роутер `hw4-router`;
- health checks: HTTP, путь `/`, порт 80, интервал 2 с, таймаут 2 с;
- группы безопасности: `sg-alb` (вход TCP 80 из интернета), `sg-app` (вход TCP 80 только от `sg-alb`, TCP 22 только от default-группы).

### Проверка 1: запросы на балансировщик отвечают обе ВМ

![Ответы от vm-1 и vm-2](screenshots/06-curl-both-vms.jpg)

### Проверка 2: отказ одной ВМ

Сервис на `vm-1` (`10.10.0.33`) остановлен (`sudo systemctl stop hello`). Health check пометил её как `UNHEALTHY`, все новые запросы обслуживает `vm-2` (`10.10.0.27`).

![vm-1 UNHEALTHY](screenshots/07-unhealthy.jpg)
![Ответы только от vm-2](screenshots/08-curl-one-vm.jpg)

### Проверка 3: прямой доступ в обход балансировщика закрыт

У `vm-1` и `vm-2` нет публичных IP:

![vm-1 без публичного IP](screenshots/09-no-public-ip-vm1.jpg)
![vm-2 без публичного IP](screenshots/10-no-public-ip-vm2.jpg)

Сетевые правила: порт 80 у ВМ открыт только для `sg-alb`.

![Правила sg-app](screenshots/11-sg-app.jpg)
![Правила sg-alb](screenshots/12-sg-alb.jpg)

Попытка подключиться к `10.10.0.27:80` с другой ВМ сети (`hw4-vm`) завершается таймаутом:

![Таймаут при прямом доступе](screenshots/13-timeout-direct.jpg)

## Файлы

- `user-data.yaml`: cloud-init для `vm-1` и `vm-2`
