# Интеграция HashiCorp Vault в CI/CD

## Введение

HashiCorp Vault - это инструмент для безопасного хранения, управления и доступа к секретам (пароли, токены, ключи шифрования и т.д.). Интеграция Vault в CI/CD пайплайн позволяет безопасно использовать секреты в процессе сборки, тестирования и развертывания приложений.

## Архитектура

```mermaid
graph TB
    subgraph "Разработка"
        A[Bitbucket - Репозиторий исходного кода]
    end

    subgraph "CI/CD"
        B[Jenkins - Автоматизация]
        C[Nexus - Хранилище артефактов]
        D[Сборка Maven/Gradle]
        E[Тестирование SonarQube, JUnit/TestNG, JMeter]
    end

    subgraph "Инфраструктура"
        F[Kubernetes - Оркестрация]
        G[Terraform - Управление инфраструктурой]
        H[Ansible - Управление конфигурациями]
    end

    subgraph "Безопасность"
        I[Vault - Хранилище секретов]
    end

    subgraph "Мониторинг и логирование"
        J[ELK Stack - Логирование]
        K[Prometheus/Grafana - Мониторинг]
    end

    subgraph "Управление инцидентами"
        L[Jira - Управление задачами]
    end

    subgraph "Стенды"
        M[dev]
        N[ift]
        O[nt]
        P[psi]
        Q[prom]
    end

    A --> B
    B --> D
    D --> C
    B --> E
    E --> F
    F --> M
    F --> N
    F --> O
    F --> P
    F --> Q
    G --> F
    H --> F
    I --> B
    I --> G
    I --> H
    I --> F
    J --> L
    K --> J
    K --> L
    B --> L

    style A fill:#cde4ff,stroke:#6495ED,stroke-width:2px
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#ccf,stroke:#333,stroke-width:2px
    style D fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#ccf,stroke:#333,stroke-width:2px
    style F fill:#f9f,stroke:#33,stroke-width:2px
    style G fill:#ccf,stroke:#333,stroke-width:2px
    style H fill:#f9f,stroke:#33,stroke-width:2px
    style I fill:#FFD700,stroke:#333,stroke-width:2px
    style J fill:#ccf,stroke:#333,stroke-width:2px
    style K fill:#f9f,stroke:#333,stroke-width:2px
    style L fill:#ccf,stroke:#333,stroke-width:2px
    style M fill:#f9f,stroke:#333,stroke-width:2px
    style N fill:#ccf,stroke:#333,stroke-width:2px
    style O fill:#f9f,stroke:#333,stroke-width:2px
    style P fill:#ccf,stroke:#333,stroke-width:2px
    style Q fill:#f9f,stroke:#333,stroke-width:2px
```

## Использование Vault в CI/CD

### 1. Доступ к секретам в Jenkins

Jenkins может быть настроен на получение секретов из Vault перед выполнением задач сборки, тестирования или развертывания. Это можно реализовать с помощью плагина Jenkins для Vault или с помощью вызовов API Vault из скриптов в Jenkinsfile.

**Пример использования в Jenkinsfile:**

```groovy
pipeline {
    agent any

    environment {
        // Получение токена из Vault
        VAULT_TOKEN = credentials('vault-token')
    }

    stages {
        stage('Get Secrets from Vault') {
            steps {
                script {
                    // Загрузка секрета из Vault
                    def secret = sh(
                        script: "vault kv get -field=username secret/myapp",
                        returnStdout: true
                    ).trim()
                    env.DB_USERNAME = secret
                }
            }
        }
        // ... остальные этапы
    }
}
```

### 2. Управление секретами в Terraform

Terraform может использовать Vault в качестве бэкенда для хранения состояния (state), а также как источник секретов при создании инфраструктуры.

**Пример конфигурации Terraform:**

```hcl
# Использование Vault в качестве бэкенда
terraform {
  backend "vault" {
    address = "http://vault:8200"
    path    = "secret/terraform/myapp"
  }
}

# Использование провайдера Vault для получения секретов
provider "vault" {
  address = "http://vault:8200"
}

# Получение секрета
data "vault_generic_secret" "db_creds" {
  path = "secret/myapp/database"
}

# Использование секрета в ресурсе
resource "kubernetes_secret" "db_creds" {
  metadata {
    name      = "db-creds"
    namespace = "default"
  }
  data = {
    username = data.vault_generic_secret.db_creds.data["username"]
    password = data.vault_generic_secret.db_creds.data["password"]
  }
}
```

### 3. Управление секретами в Ansible

Ansible может использовать Vault для шифрования чувствительных данных в плейбуках и инвентарях, а также для получения секретов во время выполнения плейбука.

**Пример использования в Ansible:**

```yaml
---
- name: Configure Application Server
  hosts: app_servers
  vars:
    # Получение секрета из Vault
    db_password: !vault |
          $ANSIBLE_VAULT;1.1;AES256
          663864393936653...
  tasks:
    - name: Create application configuration file
      template:
        src: app.conf.j2
        dest: /opt/myapp/app.conf
      vars:
        database_password: "{{ db_password }}"
```

### 4. Управление секретами в Kubernetes

Kubernetes может интегрироваться с Vault через проекты, такие как `vault-agent` или `kubernetes-external-secrets`, для автоматического монтирования секретов из Vault в поды.

**Пример конфигурации для vault-agent:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
  - name: myapp
    image: myapp:latest
    volumeMounts:
    - name: secrets
      mountPath: /vault/secrets
      readOnly: true
  volumes:
  - name: secrets
    csi:
      driver: secrets-store.csi.k8s.io
      readOnly: true
      volumeAttributes:
        secretProviderClass: vault-database
---
apiVersion: secrets-store.csi.x-k8s.io/v1alpha1
kind: SecretProviderClass
metadata:
  name: vault-database
spec:
  provider: vault
  parameters:
    vaultAddress: "http://vault:8200"
    roleName: "myapp-role"
    objects: |
      - objectName: "database-username"
        secretPath: "secret/data/myapp/database"
        secretKey: "username"
      - objectName: "database-password"
        secretPath: "secret/data/myapp/database"
        secretKey: "password"