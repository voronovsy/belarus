# Скрипты автоматизации в CI/CD

## Введение

Данный документ содержит примеры скриптов автоматизации, используемых в системе непрерывной интеграции, доставки и сопровождения (CI/CD). Скрипты позволяют автоматизировать рутинные задачи и интегрировать различные инструменты.

## Jenkinsfile

Jenkinsfile - это файл, описывающий CI/CD пайплайн в Jenkins. Ниже приведен пример Jenkinsfile для Java-приложения:

```groovy
pipeline {
    agent any

    environment {
        // Определение переменных окружения
        MAVEN_OPTS = '-Xmx1g'
        NEXUS_URL = 'http://nexus:8081/repository/maven-public/'
        KUBERNETES_NAMESPACE = 'cicd'
    }

    stages {
        stage('Checkout') {
            steps {
                // Клонирование репозитория из Bitbucket
                checkout scm
            }
        }

        stage('Build') {
            steps {
                // Сборка приложения с помощью Maven
                sh 'mvn clean install'
            }
        }

        stage('Test') {
            parallel { // Параллельное выполнение тестов
                stage('Unit Tests') {
                    steps {
                        sh 'mvn test'
                    }
                }
                stage('Integration Tests') {
                    steps {
                        sh 'mvn verify -Pintegration-tests'
                    }
                }
                stage('Security Scan') {
                    steps {
                        // Пример запуска SonarQube
                        sh 'mvn sonar:sonar -Dsonar.projectKey=myproject -Dsonar.host.url=http://sonarqube:9000'
                    }
                }
            }
        }

        stage('Deploy to Dev') {
            when {
                branch 'develop' // Развертывание на dev только для ветки develop
            }
            steps {
                // Развертывание на стенд dev с помощью Kubernetes
                sh 'kubectl apply -f k8s/dev/ -n ${KUBERNETES_NAMESPACE}'
            }
        }

        stage('Deploy to Prod') {
            when {
                branch 'master' // Развертывание на prod только для ветки master
            }
            steps {
                // Развертывание на продакшн стенд с помощью Kubernetes
                sh 'kubectl apply -f k8s/prod/ -n ${KUBERNETES_NAMESPACE}'
            }
        }
    }

    post {
        always {
            // Архивация артефактов
            archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
        }
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
            // Отправка уведомления о сбое
            sh 'curl -X POST -H "Content-Type: application/json" -d \'{"text":"Pipeline failed!"}\' http://slack-webhook-url'
        }
    }
}
```

## Ansible Playbook

Ansible Playbook - это файл, описывающий задачи для настройки инфраструктуры и приложений. Ниже приведен пример playbook для настройки сервера приложений:

```yaml
---
- name: Configure Application Server
  hosts: app_servers
  become: yes
  vars:
    app_user: appuser
    app_home: /opt/myapp
    app_port: 8080

  tasks:
    - name: Create application user
      user:
        name: "{{ app_user }}"
        system: yes
        shell: /bin/false
        state: present

    - name: Create application directory
      file:
        path: "{{ app_home }}"
        state: directory
        owner: "{{ app_user }}"
        group: "{{ app_user }}"
        mode: '0755'

    - name: Copy application JAR
      copy:
        src: myapp.jar
        dest: "{{ app_home }}/myapp.jar"
        owner: "{{ app_user }}"
        group: "{{ app_user }}"
        mode: '0644'

    - name: Create systemd service file
      template:
        src: myapp.service.j2
        dest: /etc/systemd/system/myapp.service
        mode: '0644'
      notify: restart myapp

    - name: Enable and start myapp service
      systemd:
        name: myapp
        enabled: yes
        state: started

  handlers:
    - name: restart myapp
      systemd:
        name: myapp
        state: restarted
```

## Terraform Configuration

Terraform Configuration - это файл, описывающий инфраструктуру. Ниже приведен пример конфигурации для создания виртуальной машины в AWS:

```hcl
# Определение провайдера
provider "aws" {
  region = "us-east-1"
}

# Создание VPC
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "main-vpc"
  }
}

# Создание подсети
resource "aws_subnet" "main" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"

  tags = {
    Name = "main-subnet"
  }
}

# Создание инстанса
resource "aws_instance" "app_server" {
  ami           = "ami-0c55b159cbfafe1d0" # Amazon Linux 2 AMI
  instance_type = "t2.micro"
  subnet_id     = aws_subnet.main.id

  tags = {
    Name = "app-server"
  }
}
```

## Bash-скрипты

Пример bash-скрипта для выполнения нагрузочного тестирования с помощью JMeter:

```bash
#!/bin/bash

JMETER_HOME="/path/to/jmeter"
TEST_PLAN="$JMETER_HOME/examples/test-plan.jmx"
REPORT_DIR="/path/to/reports"
REPORT_NAME="report_$(date +%Y%m%d_%H%M%S)"

# Запуск JMeter в headless режиме
$JMETER_HOME/bin/jmeter.sh -n -t $TEST_PLAN -l $REPORT_DIR/$REPORT_NAME.jtl -e -o $REPORT_DIR/$REPORT_NAME

# Terraform-конфигурация для F5 BIG-IP

Пример Terraform-конфигурации для создания и управления ресурсами F5 BIG-IP:

```hcl
# Определение провайдера F5
terraform {
  required_providers {
    bigip = {
      source  = "F5Networks/bigip"
      version = "1.10.1"
    }
  }
}

provider "bigip" {
  address  = var.bigip_address
  username = var.bigip_username
  password = var.bigip_password
}

# Переменные для конфигурации
variable "bigip_address" {
  description = "Адрес F5 BIG-IP"
  type        = string
}

variable "bigip_username" {
  description = "Имя пользователя F5 BIG-IP"
  type        = string
}

variable "bigip_password" {
  description = "Пароль F5 BIG-IP"
  type        = string
}

variable "pool_members_dc1" {
  description = "Участники пула для ЦОД-1"
  type        = list(object({
    address = string
    port    = number
  }))
  default = [
    { address = "10.1.1.10", port = 80 },
    { address = "10.1.1.11", port = 80 }
  ]
}

variable "pool_members_dc2" {
  description = "Участники пула для ЦОД-2"
  type        = list(object({
    address = string
    port    = number
  }))
  default = [
    { address = "10.2.1.10", port = 80 },
    { address = "10.2.1.11", port = 80 }
  ]
}

# Монитор для проверки состояния серверов
resource "bigip_ltm_monitor" "http_monitor" {
  name     = "/Common/http_monitor"
  parent   = "/Common/http"
  interval = 5
  timeout  = 16
  send     = "GET /health HTTP/1.1\r\nHost: localhost\r\nConnection: Close\r\n\r\n"
  recv     = "200 OK"
}

# Пул для ЦОД-1
resource "bigip_ltm_pool" "pool_dc1" {
  name            = "/Common/pool_dc1"
  monitors        = [bigip_ltm_monitor.http_monitor.name]
  load_balancing_mode = "round-robin"
  allow_snat      = "yes"
  allow_nat       = "yes"

  dynamic "members" {
    for_each = var.pool_members_dc1
    content {
      address = members.value.address
      port    = members.value.port
      connection_limit = 0
      dynamic_ratio    = 1
      inherit_profile  = "yes"
      priority_group   = 0
      state            = "user-up"
    }
 }
}

# Пул для ЦОД-2
resource "bigip_ltm_pool" "pool_dc2" {
  name            = "/Common/pool_dc2"
  monitors        = [bigip_ltm_monitor.http_monitor.name]
  load_balancing_mode = "round-robin"
  allow_snat      = "yes"
  allow_nat       = "yes"

  dynamic "members" {
    for_each = var.pool_members_dc2
    content {
      address = members.value.address
      port    = members.value.port
      connection_limit = 0
      dynamic_ratio    = 1
      inherit_profile  = "yes"
      priority_group   = 0
      state            = "user-up"
    }
  }
}

# Комбинированный пул для переключения трафика между ЦОД
resource "bigip_ltm_pool" "combined_pool" {
 name            = "/Common/combined_pool"
  monitors        = [bigip_ltm_monitor.http_monitor.name]
  load_balancing_mode = "ratio-member"
  allow_snat      = "yes"
  allow_nat       = "yes"
}

# Виртуальный сервер
resource "bigip_ltm_virtual_server" "vs_main" {
  name          = "/Common/vs_main"
  destination   = "192.168.1.100"
  port          = 80
  pool          = bigip_ltm_pool.combined_pool.name
  profiles      = [
    "/Common/http",
    "/Common/oneconnect",
    "/Common/tcp"
  ]
  source_address_translation = "automap"
}

# iRule для управления трафиком между ЦОД
resource "bigip_ltm_irule" "traffic_distribution" {
  name = "/Common/traffic_distribution_irule"
  rule = <<EOF
when CLIENT_ACCEPTED {
 # Логика распределения трафика между ЦОД-1 и ЦОД-2
  # В данном примере используется простое переключение по времени
  set hour [clock format [clock seconds] -format %H]
  
  if {$hour >= 9 && $hour < 17} {
    # В рабочее время использовать ЦОД-1
    pool pool_dc1
  } else {
    # В нерабочее время использовать ЦОД-2
    pool pool_dc2
  }
}
EOF
}

# Привязка iRule к виртуальному серверу
resource "bigip_ltm_virtual_server" "vs_main_with_irule" {
  depends_on    = [bigip_ltm_irule.traffic_distribution]
  name          = "/Common/vs_main_with_irule"
  destination   = "192.168.1.101"
  port          = 80
  pool          = bigip_ltm_pool.combined_pool.name
  irules        = [bigip_ltm_irule.traffic_distribution.name]
  profiles      = [
    "/Common/http",
    "/Common/oneconnect",
    "/Common/tcp"
  ]
  source_address_translation = "automap"
}
```

## Ansible-плейбук для динамического управления трафиком на F5 BIG-IP

Пример Ansible-плейбука для переключения трафика между ЦОД-1 и ЦОД-2:

```yaml
---
- name: Управление трафиком на F5 BIG-IP
 hosts: f5_hosts
  gather_facts: no
  vars:
    bigip_provider:
      server: "{{ f5_server }}"
      user: "{{ f5_username }}"
      password: "{{ f5_password }}"
      validate_certs: no

    # Определение пулов для каждого ЦОД
    dc1_pool_name: "/Common/pool_dc1"
    dc2_pool_name: "/Common/pool_dc2"
    combined_pool_name: "/Common/combined_pool"

  tasks:
    - name: Получение информации о пуле ЦОД-1
      bigip_pool_info:
        name: "{{ dc1_pool_name }}"
        provider: "{{ bigip_provider }}"
      register: dc1_pool_info

    - name: Получение информации о пуле ЦОД-2
      bigip_pool_info:
        name: "{{ dc2_pool_name }}"
        provider: "{{ bigip_provider }}"
      register: dc2_pool_info

    - name: Вывод состояния пулов
      debug:
        msg: |
          Состояние пула ЦОД-1: {{ dc1_pool_info.pool.members | map(attribute='state') | list }}
          Состояние пула ЦОД-2: {{ dc2_pool_info.pool.members | map(attribute='state') | list }}

    - name: Переключение трафика на ЦОД-1
      block:
        - name: Удаление участников из комбинированного пула
          bigip_pool_member:
            pool: "{{ combined_pool_name }}"
            name: "{{ item.name }}"
            host: "{{ item.address }}"
            port: "{{ item.port }}"
            state: absent
            provider: "{{ bigip_provider }}"
          loop: "{{ dc2_pool_info.pool.members }}"
          when: "'user-up' in dc1_pool_info.pool.members | map(attribute='state') | list"

        - name: Добавление участников ЦОД-1 в комбинированный пул
          bigip_pool_member:
            pool: "{{ combined_pool_name }}"
            name: "{{ item.name }}"
            host: "{{ item.address }}"
            port: "{{ item.port }}"
            state: present
            provider: "{{ bigip_provider }}"
          loop: "{{ dc1_pool_info.pool.members }}"

        - name: Установка весов для участников пула ЦОД-1
          bigip_pool_member:
            pool: "{{ combined_pool_name }}"
            name: "{{ item.name }}"
            host: "{{ item.address }}"
            port: "{{ item.port }}"
            ratio: "{{ item.ratio | default(1) }}"
            provider: "{{ bigip_provider }}"
          loop: "{{ dc1_pool_info.pool.members }}"

      when: target_dc == "dc1"

    - name: Переключение трафика на ЦОД-2
      block:
        - name: Удаление участников из комбинированного пула
          bigip_pool_member:
            pool: "{{ combined_pool_name }}"
            name: "{{ item.name }}"
            host: "{{ item.address }}"
            port: "{{ item.port }}"
            state: absent
            provider: "{{ bigip_provider }}"
          loop: "{{ dc1_pool_info.pool.members }}"
          when: "'user-up' in dc2_pool_info.pool.members | map(attribute='state') | list"

        - name: Добавление участников ЦОД-2 в комбинированный пул
          bigip_pool_member:
            pool: "{{ combined_pool_name }}"
            name: "{{ item.name }}"
            host: "{{ item.address }}"
            port: "{{ item.port }}"
            state: present
            provider: "{{ bigip_provider }}"
          loop: "{{ dc2_pool_info.pool.members }}"

        - name: Установка весов для участников пула ЦОД-2
          bigip_pool_member:
            pool: "{{ combined_pool_name }}"
            name: "{{ item.name }}"
            host: "{{ item.address }}"
            port: "{{ item.port }}"
            ratio: "{{ item.ratio | default(1) }}"
            provider: "{{ bigip_provider }}"
          loop: "{{ dc2_pool_info.pool.members }}"

      when: target_dc == "dc2"

    - name: Активация режима Active/Active с распределением трафика
      block:
        - name: Добавление участников ЦОД-1 в комбинированный пул
          bigip_pool_member:
            pool: "{{ combined_pool_name }}"
            name: "{{ item.name }}"
            host: "{{ item.address }}"
            port: "{{ item.port }}"
            state: present
            ratio: 2  # Установка веса 2 для ЦОД-1
            provider: "{{ bigip_provider }}"
          loop: "{{ dc1_pool_info.pool.members }}"

        - name: Добавление участников ЦОД-2 в комбинированный пул
          bigip_pool_member:
            pool: "{{ combined_pool_name }}"
            name: "{{ item.name }}"
            host: "{{ item.address }}"
            port: "{{ item.port }}"
            state: present
            ratio: 1  # Установка веса 1 для ЦОД-2
            provider: "{{ bigip_provider }}"
          loop: "{{ dc2_pool_info.pool.members }}"

      when: target_dc == "active_active"

    - name: Вывод сообщения о завершении операции
      debug:
        msg: "Трафик успешно переключен на {{ target_dc }}"
```

### Пример вызова плейбука с разными сценариями:

```bash
# Переключение трафика на ЦОД-1
ansible-playbook -i inventory f5_traffic_control.yml -e "target_dc=dc1"

# Переключение трафика на ЦОД-2
ansible-playbook -i inventory f5_traffic_control.yml -e "target_dc=dc2"

# Активация режима Active/Active с распределением 2:1
ansible-playbook -i inventory f5_traffic_control.yml -e "target_dc=active_active"
```

### Инвентарь (inventory):

```ini
[f5_hosts]
f5-bigip-01 ansible_host=192.168.1.5

[all:vars]
f5_server=192.168.1.5
f5_username=admin
f5_password=secretpassword
```
echo "JMeter test completed. Report: $REPORT_DIR/$REPORT_NAME"