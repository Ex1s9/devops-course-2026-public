# Мониторинг devops-vm

На учебной Ubuntu VM с rootful Docker и Compose V2 от 2.15 перейдите в каталог с тремя YAML-файлами. Для cAdvisor нужен привилегированный доступ к VM.

1. Проверьте конфигурацию командой `sudo docker compose config -q`.
2. Выполните `sudo docker compose up -d` и проверьте пять контейнеров через `sudo docker compose ps`.
3. На Mac подставьте адрес VM и откройте туннель командой `ssh -i ~/.ssh/devops_vm -N -L 127.0.0.1:9090:127.0.0.1:9090 -L 127.0.0.1:3000:127.0.0.1:3000 devops@IP_VM`.
4. Проверьте три UP на http://127.0.0.1:9090/targets. Войдите в Grafana на http://127.0.0.1:3000 и смените начальный пароль. На новом экземпляре через Dashboards → New → Import загрузите dashboard.json. Источник Prometheus с UID prometheus-lab подключается автоматически.
5. Для остановки выполните `sudo docker compose down` на VM и закройте туннель через Ctrl+C. Именованные тома сохранятся.
