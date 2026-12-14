# DevOps Monitoring

Практическая работа № 14.

Выполнил: Крестин К.Б.
Группа: ЭФБО-05-24.

## Компоненты

- Prometheus
- Grafana
- Node Exporter
- cAdvisor
- monitoring-demo

## Запуск

Выполнить в каталоге monitoring:

sudo docker compose config -q
sudo docker compose up -d
sudo docker compose ps

## Доступ

Prometheus: 127.0.0.1:9090
Grafana: 127.0.0.1:3000

Для доступа с управляющего компьютера
используется SSH-туннель.

## Дашборд

Файл dashboard.json содержит настройки
пяти панелей Grafana и запросы PromQL.

## Остановка

sudo docker compose down

Именованные тома сохраняются.
Пароли и исторические метрики в Git
не публикуются.
