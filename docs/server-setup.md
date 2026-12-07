## 10. Ansible

Управляющий узел: Ubuntu WSL.
Управляемый узел: Ubuntu Server 24.04 в VirtualBox.

Адрес VM: 192.168.56.10
SSH-порт: 22.

Проект автоматизации расположен в каталоге ansible.

Inventory:
- bootstrap.ini — первоначальный вход student.
- prod.ini — подключение devops по SSH-ключу.

Роли:
- base — установка Docker и базовых пакетов.
- ssh — настройка пользователя, SSH и UFW.
- nginx — настройка reverse proxy.
- app — развёртывание приложения.

Образ: ghcr.io/krazykrush/devops-ci-app
Версия: a635cd48dc89406b8053d3ea0b809b628442e0ba

Внешний порт Nginx: 80.
Внутренний порт приложения: 5000.
Health endpoint: /health.

Первичный запуск:
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass

Повторный запуск:
ansible-playbook site.yml

Проверка конфигурации:
ansible-playbook verify.yml
