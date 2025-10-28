# Пошаговый процесс деплоя

## Введение

Ниже представлена схема пошагового процесса деплоя, включающая все этапы CI/CD пайплайна от коммита кода до развертывания на продакшен стенде. Деплой приложения осуществляется с помощью Ansible, который вызывается из Jenkins.

## Пошаговая процедура бесшовного поцодового деплоя

1.  **Подготовка:**
    *   Проверка состояния F5 BIG-IP: Jenkins проверяет доступность и работоспособность F5 BIG-IP с помощью API.
    *   Получение текущей конфигурации F5 BIG-IP: Jenkins получает текущую конфигурацию F5 BIG-IP с помощью Terraform (terraform show) или API.
    *   Сохранение текущей конфигурации F5 BIG-IP (резервное копирование): Jenkins сохраняет полученную конфигурацию F5 BIG-IP в файл (например, f5\_backup.tfstate) или в Vault.

2.  **Переключение трафика:**
    *   Перевод всего трафика на "плечо 1" (ЦОД-1) с использованием Ansible и API F5 BIG-IP: Ansible выполняет задачу на F5 BIG-IP, которая переключает трафик на "плечо 1". Используются ресурсы F5 BIG-IP Virtual Server и Pool.
        *   Ansible задача: `bigip_virtual_server traffic_policy=redirect pool=pool_cod1`
    *   Проверка переключения трафика (мониторинг метрик): Jenkins проверяет метрики трафика (например, количество запросов, время отклика) на "плече 1" с помощью Prometheus/Grafana API.

3.  **Обновление "плеча 2" (ЦОД-2):**
    *   Отключение мониторов для "плеча 2": Ansible выполняет задачу на F5 BIG-IP, которая отключает мониторы для пула "плеча 2". Используются ресурсы F5 BIG-IP Monitor и Pool.
        *   Ansible задача: `bigip_monitor state=disabled pool=pool_cod2`
    *   Вывод "плеча 2" из пула: Ansible выполняет задачу на F5 BIG-IP, которая выводит серверы "плеча 2" из пула. Используется ресурс F5 BIG-IP Pool.
        *   Ansible задача: `bigip_pool member_state=disabled pool=pool_cod2`
    *   Обновление приложения на "плече 2" с использованием Ansible: Jenkins запускает Ansible плейбук, который обновляет приложение на серверах "плеча 2".

4.  **Тестирование "плеча 2":**
    *   Включение мониторов для "плеча 2": Ansible выполняет задачу на F5 BIG-IP, которая включает мониторы для пула "плеча 2". Используются ресурсы F5 BIG-IP Monitor и Pool.
        *   Ansible задача: `bigip_monitor state=enabled pool=pool_cod2`
    *   Добавление "плеча 2" в пул: Ansible выполняет задачу на F5 BIG-IP, которая добавляет серверы "плеча 2" в пул. Используется ресурс F5 BIG-IP Pool.
        *   Ansible задача: `bigip_pool member_state=enabled pool=pool_cod2`
    *   Перевод 5% трафика на обновленное "плечо 2" с использованием Ansible и API F5 BIG-IP (iRules, веса): Ansible выполняет задачу на F5 BIG-IP, которая перенаправляет 5% трафика на "плечо 2" с использованием iRule или весов на пуле. Используются ресурсы F5 BIG-IP iRule и Pool.
        *   Ansible задача: `bigip_irule definition='if { (random() % 100) < 5 } { pool pool_cod2 } else { pool pool_cod1 }' virtual_server=vs_main`
    *   Проверка стабильности приложения на "плече 2" (мониторинг метрик): Jenkins проверяет метрики трафика (например, количество запросов, время отклика, ошибки) на "плече 2" с помощью Prometheus/Grafana API.

5.  **Переключение трафика на "плечо 2":**
    *   Перевод 100% трафика на "плечо 2" с использованием Ansible и API F5 BIG-IP: Ansible выполняет задачу на F5 BIG-IP, которая переключает весь трафик на "плечо 2". Используются ресурсы F5 BIG-IP Virtual Server и Pool.
        *   Ansible задача: `bigip_virtual_server traffic_policy=redirect pool=pool_cod2`
    *   Проверка переключения трафика (мониторинг метрик): Jenkins проверяет метрики трафика на "плече 2" с помощью Prometheus/Grafana API.

6.  **Обновление "плеча 1" (ЦОД-1):**
    *   Отключение мониторов для "плеча 1": Ansible выполняет задачу на F5 BIG-IP, которая отключает мониторы для пула "плеча 1". Используются ресурсы F5 BIG-IP Monitor и Pool.
        *   Ansible задача: `bigip_monitor state=disabled pool=pool_cod1`
    *   Вывод "плеча 1" из пула: Ansible выполняет задачу на F5 BIG-IP, которая выводит серверы "плеча 1" из пула. Используется ресурс F5 BIG-IP Pool.
        *   Ansible задача: `bigip_pool member_state=disabled pool=pool_cod1`
    *   Обновление приложения на "плече 1" с использованием Ansible: Jenkins запускает Ansible плейбук, который обновляет приложение на серверах "плеча 1".

7.  **Возврат трафика на "плечо 1":**
    *   Включение мониторов для "плеча 1": Ansible выполняет задачу на F5 BIG-IP, которая включает мониторы для пула "плеча 1". Используются ресурсы F5 BIG-IP Monitor и Pool.
         *  Ansible задача: `bigip_monitor state=enabled pool=pool_cod1`
    *   Добавление "плеча 1" в пул: Ansible выполняет задачу на F5 BIG-IP, которая добавляет серверы "плеча 1" в пул. Используется ресурс F5 BIG-IP Pool.
         *  Ansible задача: `bigip_pool member_state=enabled pool=pool_cod1`
    *   Перевод 100% трафика на "плечо 1" с использованием Ansible и API F5 BIG-IP: Ansible выполняет задачу на F5 BIG-IP, которая переключает весь трафик на "плечо 1". Используются ресурсы F5 BIG-IP Virtual Server и Pool.
         *  Ansible задача: `bigip_virtual_server traffic_policy=redirect pool=pool_cod1`
    *   Проверка переключения трафика (мониторинг метрик): Jenkins проверяет метрики трафика на "плече 1" с помощью Prometheus/Grafana API.

## Сценарии отката

На каждом этапе деплоя необходимо предусмотреть сценарии отката в случае сбоя.

*   Если на этапе переключения трафика на "плечо 1" произошла ошибка, необходимо вернуть трафик на предыдущее плечо.
*   Если на этапе обновления "плеча 2" произошла ошибка, необходимо вернуть "плечо 2" в исходное состояние и отправить уведомление об ошибке.
*   Если на этапе тестирования "плеча 2" произошла ошибка, необходимо вернуть трафик на "плечо 1", вернуть "плечо 2" в исходное состояние и отправить уведомление об ошибке.
*   И т.д.

Для автоматизации отката можно использовать Ansible и Terraform.

## Пример кода Ansible

```yaml
- name: Переключение трафика на F5 BIG-IP
  hosts: f5_bigip
  gather_facts: no
  connection: local

  tasks:
    - name: Переключить трафик на pool_cod1
      bigip_virtual_server:
        name: vs_main
        partition: Common
        traffic_policy: redirect
        pool: pool_cod1
        provider: "{{ bigip_provider }}"
```

## Пример кода Terraform

```hcl
resource "bigip_pool" "pool_cod1" {
  name = "pool_cod1"
  partition = "Common"
  load_balancing_mode = "ratio-member"
}

resource "bigip_virtual_server" "vs_main" {
  name = "vs_main"
  destination = "10.1.10.10:80"
  ip_protocol = "tcp"
  pool = "pool_cod1"
  profile_tcp_client = "tcp"
  profile_tcp_server = "tcp"
  source_address_translation_type = "automap"
  partition = "Common"
}