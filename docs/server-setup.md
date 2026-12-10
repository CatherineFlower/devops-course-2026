# Server setup


## 10. Ansible (ПР11)

Управляющий узел: macOS; управляемый: отдельный учебный Linux-сервер. Inventory использует SSH-алиас без публикации адресов и ключей. Роли: base (пакеты), ssh (пользователь и права), nginx (reverse proxy), app (образ и health). Образ ghcr.io/catherineflower/devops-ci-app:a2e9ce548bd259c28039b15eec5f83b769df2d78. Контейнер слушает 5000, публикация 127.0.0.1:5003. Проверка: ansible-playbook verify.yml. Запуск из ansible/: ansible-playbook site.yml.
