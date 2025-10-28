# Схемы архитектуры CI/CD

## Общая архитектура

Ниже представлена схема общей архитектуры системы CI/CD.

```mermaid
graph TB
    subgraph "Разработка"
        A[Bitbucket - Репозиторий исходного кода]
    end

    subgraph "CI/CD"
        B[Jenkins - Автоматизация]
        P[Vault - Хранилище секретов]
        Q[F5 BIG-IP - Управление трафиком]
        C[Nexus - Хранилище артефактов]
        D[Сборка Maven/Gradle]
        E[Тестирование SonarQube, JUnit/TestNG, JMeter]
    end

    subgraph "Инфраструктура"
        F[Kubernetes - Оркестрация]
        G[Terraform - Управление инфраструктурой]
        H[Ansible - Управление конфигурациями]
    end

    subgraph "Мониторинг и логирование"
        I[ELK Stack - Логирование]
        J[Prometheus/Grafana - Мониторинг]
    end

    subgraph "Управление инцидентами"
        K[Jira - Управление задачами]
    end

    subgraph "Стенды"
        L[dev]
        M[ift]
        N[nt]
        O[psi]
        R[prod]
    end

    A --> B
    B --> D
    D --> C
    B --> E
    E --> F
    F --> L
    F --> M
    F --> N
    F --> O
    F --> R
    G --> F
    H --> F
    I --> K
    J --> I
    J --> K
    B --> K
    B --> P
    B --> Q
    Q --> F

    style A fill:#cde4ff,stroke:#6495ED,stroke-width:2px
    style B fill:#f9f,stroke:#33,stroke-width:2px
    style P fill:#FFD700,stroke:#333,stroke-width:2px
    style Q fill:#ADD8E6,stroke:#333,stroke-width:2px
    style C fill:#ccf,stroke:#333,stroke-width:2px
    style D fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#ccf,stroke:#333,stroke-width:2px
    style F fill:#f9f,stroke:#33,stroke-width:2px
    style G fill:#ccf,stroke:#333,stroke-width:2px
    style H fill:#f9f,stroke:#333,stroke-width:2px
    style I fill:#ccf,stroke:#333,stroke-width:2px
    style J fill:#f9f,stroke:#333,stroke-width:2px
    style K fill:#ccf,stroke:#333,stroke-width:2px
    style L fill:#f9f,stroke:#333,stroke-width:2px
    style M fill:#ccf,stroke:#333,stroke-width:2px
    style N fill:#f9f,stroke:#333,stroke-width:2px
    style O fill:#ccf,stroke:#333,stroke-width:2px
    style R fill:#f9f,stroke:#333,stroke-width:2px
```

## Пайплайн CI/CD

Ниже представлена схема пайплайна CI/CD.

```mermaid
graph LR
    A[Коммит в Bitbucket] --> B{Jenkins запускает сборку}
    B --> C[Сборка Maven/Gradle]
    C --> D{Проверка статуса сборки}
    D -->|Успешно| E[Загрузка артефакта в Nexus]
    D -->|Ошибка| F[Отправка уведомления об ошибке]
    E --> G[Запуск тестов SonarQube, JUnit/TestNG, JMeter]
    G --> H{Проверка статуса тестов}
    H -->|Успешно| I[Развертывание на стенд dev]
    H -->|Ошибка| J[Отправка уведомления об ошибке]
    I --> K[Тестирование на стенде dev]
    K --> L{Проверка результатов тестирования}
    L -->|Успешно| M[Развертывание на стенд ift]
    L -->|Ошибка| N[Отправка уведомления об ошибке]
    M --> O[Тестирование на стенде ift]
    O --> P{Проверка результатов тестирования}
    P -->|Успешно| Q[Развертывание на стенд nt]
    P -->|Ошибка| R[Отправка уведомления об ошибке]
    Q --> S[Тестирование на стенде nt]
    S --> T{Проверка результатов тестирования}
    T -->|Успешно| U[Развертывание на стенд psi]
    T -->|Ошибка| V[Отправка уведомления об ошибке]
    U --> W[Тестирование на стенде psi]
    W --> X{Проверка результатов тестирования}
    X -->|Успешно| Y[Развертывание на продакшн стенд prom]
    X -->|Ошибка| Z[Отправка уведомления об ошибке]
    Y --> AA[Мониторинг и логирование ELK/Prometheus]
    AA --> BB{Обнаружение проблем}
    BB -->|Да| CC[Создание задачи в Jira]
    BB -->|Нет| DD[Продолжение мониторинга]

    style A fill:#cde4ff,stroke:#6495ED,stroke-width:2px
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#ccf,stroke:#33,stroke-width:2px
    style D fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#ccf,stroke:#333,stroke-width:2px
    style F fill:#ffcccc,stroke:#333,stroke-width:2px
    style G fill:#f9f,stroke:#33,stroke-width:2px
    style H fill:#ccf,stroke:#333,stroke-width:2px
    style I fill:#f9f,stroke:#33,stroke-width:2px
    style J fill:#ffcccc,stroke:#33,stroke-width:2px
    style K fill:#ccf,stroke:#333,stroke-width:2px
    style L fill:#f9f,stroke:#333,stroke-width:2px
    style M fill:#ccf,stroke:#33,stroke-width:2px
    style N fill:#ffcccc,stroke:#33,stroke-width:2px
    style O fill:#f9f,stroke:#333,stroke-width:2px
    style P fill:#ccf,stroke:#333,stroke-width:2px
    style Q fill:#f9f,stroke:#333,stroke-width:2px
    style R fill:#ffcccc,stroke:#33,stroke-width:2px
    style S fill:#ccf,stroke:#333,stroke-width:2px
    style T fill:#f9f,stroke:#33,stroke-width:2px
    style U fill:#ccf,stroke:#333,stroke-width:2px
    style V fill:#ffcccc,stroke:#333,stroke-width:2px
    style W fill:#f9f,stroke:#333,stroke-width:2px
    style X fill:#ccf,stroke:#333,stroke-width:2px
    style Y fill:#f9f,stroke:#333,stroke-width:2px
    style Z fill:#ffcccc,stroke:#333,stroke-width:2px
    style AA fill:#ccf,stroke:#333,stroke-width:2px
    style BB fill:#f9f,stroke:#333,stroke-width:2px
    style CC fill:#ffcccc,stroke:#33,stroke-width:2px
    style DD fill:#ccf,stroke:#333,stroke-width:2px
```

## Стратегия развертывания Blue/Green

Ниже представлена схема стратегии развертывания Blue/Green.

```mermaid
graph LR
    subgraph "Синий (Blue) кластер"
        A1[Приложение v1]
        A2[Приложение v1]
        A3[Приложение v1]
    end

    subgraph "Зеленый (Green) кластер"
        B1[Приложение v2]
        B2[Приложение v2]
        B3[Приложение v2]
    end

    subgraph "Балансировщик нагрузки"
        C[Трафик]
    end

    C --> A1
    C --> A2
    C --> A3

    style A1 fill:#98FB98,stroke:#333,stroke-width:2px
    style A2 fill:#98FB98,stroke:#333,stroke-width:2px
    style A3 fill:#98FB98,stroke:#333,stroke-width:2px
    style B1 fill:#FFB6C1,stroke:#333,stroke-width:2px
    style B2 fill:#FFB6C1,stroke:#333,stroke-width:2px
    style B3 fill:#FFB6C1,stroke:#333,stroke-width:2px
    style C fill:#f9f,stroke:#333,stroke-width:2px

    click A1 "cicd_architecture_diagram.md" "Синий кластер"
    click A2 "cicd_architecture_diagram.md" "Синий кластер"
    click A3 "cicd_architecture_diagram.md" "Синий кластер"
    click B1 "cicd_architecture_diagram.md" "Зеленый кластер"
    click B2 "cicd_architecture_diagram.md" "Зеленый кластер"
    click B3 "cicd_architecture_diagram.md" "Зеленый кластер"
    click C "cicd_architecture_diagram.md" "Балансировщик нагрузки"
```

## Стратегия развертывания Rolling Updates

Ниже представлена схема стратегии развертывания Rolling Updates.

```mermaid
graph LR
    subgraph "Кластер приложений"
        A1[Приложение v1]
        A2[Приложение v1]
        A3[Приложение v1]
    end

    A1 --> B1[Приложение v2]
    A2 --> B2[Приложение v2]
    A3 --> B3[Приложение v2]

    style A1 fill:#98FB98,stroke:#333,stroke-width:2px
    style A2 fill:#98FB98,stroke:#333,stroke-width:2px
    style A3 fill:#98FB98,stroke:#333,stroke-width:2px
    style B1 fill:#FFB6C1,stroke:#333,stroke-width:2px
    style B2 fill:#FFB6C1,stroke:#333,stroke-width:2px
    style B3 fill:#FFB6C1,stroke:#333,stroke-width:2px

    click A1 "cicd_architecture_diagram.md" "Старая версия"
    click A2 "cicd_architecture_diagram.md" "Старая версия"
    click A3 "cicd_architecture_diagram.md" "Старая версия"
    click B1 "cicd_architecture_diagram.md" "Новая версия"
    click B2 "cicd_architecture_diagram.md" "Новая версия"
    click B3 "cicd_architecture_diagram.md" "Новая версия"
```

## Схема проведения автотестов

Ниже представлена схема проведения автотестов в CI/CD пайплайне.

```mermaid
graph TD
    A[Jenkins - Запуск тестов] --> B[Запуск unit-тестов Maven/Gradle]
    B --> C{Проверка результатов unit-тестов}
    C -->|Успешно| D[Запуск интеграционных тестов JUnit/TestNG]
    C -->|Ошибка| E[Отправка уведомления об ошибке]
    D --> F{Проверка результатов интеграционных тестов}
    F -->|Успешно| G[Запуск статического анализа SonarQube]
    F -->|Ошибка| H[Отправка уведомления об ошибке]
    G --> I{Проверка результатов статического анализа}
    I -->|Успешно| J[Запуск нагрузочных тестов JMeter]
    I -->|Ошибка| K[Отправка уведомления об ошибке]
    J --> L{Проверка результатов нагрузочных тестов}
    L -->|Успешно| M[Тестирование завершено успешно]
    L -->|Ошибка| N[Отправка уведомления об ошибке]

    style A fill:#f9f,stroke:#33,stroke-width:2px
    style B fill:#ccf,stroke:#333,stroke-width:2px
    style C fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#ccf,stroke:#333,stroke-width:2px
    style E fill:#ffcccc,stroke:#333,stroke-width:2px
    style F fill:#f9f,stroke:#333,stroke-width:2px
    style G fill:#ccf,stroke:#333,stroke-width:2px
    style H fill:#ffcccc,stroke:#33,stroke-width:2px
    style I fill:#f9f,stroke:#333,stroke-width:2px
    style J fill:#ccf,stroke:#333,stroke-width:2px
    style K fill:#ffcccc,stroke:#333,stroke-width:2px
    style L fill:#f9f,stroke:#333,stroke-width:2px
    style M fill:#98FB98,stroke:#33,stroke-width:2px
    style N fill:#ffcccc,stroke:#33,stroke-width:2px
```

## Схема наката релиза на 2 плеча (георезерв)

Ниже представлена схема наката релиза на 2 плеча (георезерв).

```mermaid
graph TB
    subgraph "Основное плечо (Регион 1)"
        A[Jenkins - Основной]
        B[Kubernetes - Основной кластер]
        C[Приложение v2 - Основное]
        D[Мониторинг - Основной]
    end

    subgraph "Резервное плечо (Регион 2)"
        E[Jenkins - Резервный]
        F[Kubernetes - Резервный кластер]
        G[Приложение v1 - Резервное]
        H[Мониторинг - Резервный]
    end

    subgraph "Балансировщик нагрузки"
        I[Трафик]
    end

    I --> C
    D --> A
    H --> E

    style A fill:#98FB98,stroke:#33,stroke-width:2px
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#98FB98,stroke:#333,stroke-width:2px
    style D fill:#ccf,stroke:#333,stroke-width:2px
    style E fill:#FFB6C1,stroke:#333,stroke-width:2px
    style F fill:#f9f,stroke:#333,stroke-width:2px
    style G fill:#FFB6C1,stroke:#333,stroke-width:2px
    style H fill:#ccf,stroke:#333,stroke-width:2px
   style I fill:#f9f,stroke:#333,stroke-width:2px
```

## Схема взаимодействия CI/CD с F5 BIG-IP для автоматизации переключения трафика между ЦОД-1 и ЦОД-2

Ниже представлена схема взаимодействия CI/CD (Jenkins) с F5 BIG-IP для автоматизации переключения трафика между ЦОД-1 и ЦОД-2.

```mermaid
graph LR
    A[Начало CI/CD] --> B{Перевод трафика на "Плечо 1" (ЦОД-1)};
    B --> C[Обновление приложения на "Плече 2" (ЦОД-2)];
    C --> D{Перевод 5% трафика на "Плечо 2"};
    D --> E{Проверка стабильности "Плеча 2"};
    E -- Стабильно --> F{Перевод 100% трафика на "Плечо 2"};
    E -- Нестабильно --> G[Откат к "Плечу 1"];
    F --> H[Обновление приложения на "Плече 1"];
    H --> I{Проверка стабильности "Плеча 1"};
    I -- Стабильно --> J{Перевод 100% трафика на "Плечо 1"};
    I -- Нестабильно --> K[Откат к "Плечу 2"];
    J --> L[Конец CI/CD];
    G --> L;
    K --> L;
    B --> M[API F5: Перевод трафика на ЦОД-1];
    D --> N[API F5: Перевод 5% трафика на ЦОД-2];
    F --> O[API F5: Перевод 100% трафика на ЦОД-2];
    J --> P[API F5: Перевод 100% трафика на ЦОД-1];
    C --> Q[API Jenkins: Запуск обновления ЦОД-2];
    H --> R[API Jenkins: Запуск обновления ЦОД-1];
    E --> S[API Jenkins: Запуск тестов ЦОД-2];
    I --> T[API Jenkins: Запуск тестов ЦОД-1];
    M --> C;
    N --> E;
    O --> H;
    P --> L;
    Q --> D;
    R --> I;
    S -- Тесты Пройдены --> F;
    S -- Тесты Не Пройдены --> G;
    T -- Тесты Пройдены --> J;
    T -- Тесты Не Пройдены --> K;
```

## Схема взаимодействия CI/CD с виртуальными машинами (без Kubernetes)

Ниже представлена схема взаимодействия CI/CD с виртуальными машинами, без использования Kubernetes.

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
        F[Terraform - Управление инфраструктурой]
        G[Ansible - Управление конфигурациями]
    end

    subgraph "Безопасность"
        P[Vault - Хранилище секретов]
    subgraph "Инфраструктура"
        F[Terraform - Управление инфраструктурой]
        G[Ansible - Управление конфигурациями]
        Q[F5 BIG-IP - Балансировка трафика]
    end

    subgraph "Безопасность"
        P[Vault - Хранилище секретов]
    end

    subgraph "Мониторинг и логирование"
        H[ELK Stack - Логирование]
        I[Prometheus/Grafana - Мониторинг]
    end

    subgraph "Управление инцидентами"
        J[Jira - Управление задачами]
    end

    subgraph "Виртуальные машины"
        K[dev VM]
        L[ift VM]
        M[nt VM]
        N[psi VM]
        O[prom VM]
    end

    A --> B
    B --> D
    D --> C
    B --> E
    E --> G
    G --> K
    G --> L
    G --> M
    G --> N
    G --> O
    F --> G
    P --> B
    P --> G
    H --> J
    I --> H
    I --> J
    B --> J

    style A fill:#cde4ff,stroke:#6495ED,stroke-width:2px
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#ccf,stroke:#333,stroke-width:2px
    style D fill:#f9f,stroke:#33,stroke-width:2px
    style E fill:#ccf,stroke:#333,stroke-width:2px
    style F fill:#f9f,stroke:#333,stroke-width:2px
    style G fill:#ccf,stroke:#333,stroke-width:2px
    style P fill:#FFD700,stroke:#333,stroke-width:2px
    style H fill:#f9f,stroke:#333,stroke-width:2px
    style I fill:#ccf,stroke:#333,stroke-width:2px
    style J fill:#f9f,stroke:#333,stroke-width:2px
    style K fill:#ccf,stroke:#333,stroke-width:2px
    style L fill:#f9f,stroke:#333,stroke-width:2px
    style M fill:#ccf,stroke:#333,stroke-width:2px
    style N fill:#f9f,stroke:#333,stroke-width:2px
    style O fill:#ccf,stroke:#333,stroke-width:2px
```

## Схема деплоя и движения кода по веткам и деплоем в разные стенды (окружения)

Ниже представлена схема деплоя и движения кода по веткам и деплоем в разные стенды (окружения) в соответствии с GitFlow.

```mermaid
graph TB
    subgraph "Репозиторий"
        A[main<br/>Стабильный код]
        B[develop<br/>Текущая разработка]
        C[feature/*<br/>Новые функции]
        D[release/*<br/>Подготовка релиза]
        E[hotfix/*<br/>Срочные исправления]
    end

    subgraph "CI/CD"
        F[Jenkins<br/>Автоматизация]
    end

    subgraph "Стенды"
        G[dev<br/>Разработка]
        H[ift<br/>Интеграционное тестирование]
        I[nt<br/>Нагрузочное тестирование]
        J[psi<br/>Предпродакшен]
        K[prom<br/>Продакшен]
    end

    A --> F
    B --> F
    C --> F
    D --> F
    E --> F
    
    F --> G
    F --> H
    F --> I
    F --> J
    F --> K

    style A fill:#FFB6C1,stroke:#333,stroke-width:2px
    style B fill:#ADD8E6,stroke:#333,stroke-width:2px
    style C fill:#90EE90,stroke:#333,stroke-width:2px
    style D fill:#FFD700,stroke:#333,stroke-width:2px
    style E fill:#FFA07A,stroke:#333,stroke-width:2px
    style F fill:#f9f,stroke:#333,stroke-width:2px
    style G fill:#f9f,stroke:#333,stroke-width:2px
    style H fill:#ccf,stroke:#333,stroke-width:2px
    style I fill:#f9f,stroke:#333,stroke-width:2px
    style J fill:#ccf,stroke:#333,stroke-width:2px
    style K fill:#f9f,stroke:#333,stroke-width:2px