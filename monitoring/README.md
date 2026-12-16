# Мониторинг devops-vm (ПР № 14)

Prometheus, Grafana, Node Exporter и cAdvisor в Docker Compose. Все службы слушают только `127.0.0.1` VM (`network_mode: host`), доступ с хоста — через SSH-туннель.

```bash
# [VM] каталог ~/monitoring с этими файлами
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d

# [Control] туннель к Prometheus и Grafana
ssh -i ~/.ssh/devops_vm -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9090:127.0.0.1:9090 -L 127.0.0.1:3000:127.0.0.1:3000 devops@<адрес-VM>
```

Grafana: http://127.0.0.1:3000, вход `admin`, пароль задаётся при первом входе и в репозиторий не попадает. Источник данных создаётся из `datasources.yml` (uid `prometheus-lab`), дашборд импортируется из `dashboard.json` (Dashboards → New → Import).

Данные Prometheus и база Grafana хранятся в именованных томах `prometheus-data` и `grafana-data`; `docker compose down` их сохраняет, `down -v` удаляет.

Особенности песочницы Daytona, где работает учебная VM: без systemd корень не смонтирован как shared, поэтому перед первым запуском нужен `sudo mount --make-rshared /` (иначе Node Exporter не стартует с `rslave`), а для cAdvisor сокет containerd ручного `dockerd` связан со штатным `/run/containerd/containerd.sock`.
