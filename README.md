🔥 Loki-based Logging Stack                      
--------------------------------
A Loki-based logging stack provides a powerful way to collect, store, and visualize logs in real-time. It consists of three main components:

🧩 Components for **Loki-based Logging Stack**
----------------------------------


📥 Promtail (Agent)
----------------------------------
Promtail is an agent designed to collect and ship log data from local sources to a Grafana Loki instance or Grafana Cloud.
Mainly is used to capture logs and send to the Loki It serves as a log collector specifically built to work efficiently with Loki.
( Alloy(Agent) is its next-gen replacement.)

📦 Loki (Log Aggregator) (By Default Port--->3100)
----------------------------------
Loki is a log aggregation system inspired by Prometheus.
--Stores logs efficiently.
--Acts as a data source for Grafana.

📊 Grafana (Visualization Platform)  (By Default Port--->3000)
----------------------------------
Grafana is an open-source analytics and visualization platform. It lets you collect and visualize metrics, logs, and traces from different sources.

📊 Dashboards → Create beautiful charts and panels (CPU usage, memory, app logs, etc.).
🔎 Monitoring → Observe servers, applications, and containers. 
🔔 Alerting → Send alerts (email, Slack, PagerDuty, etc.) when thresholds are crossed. 
🛠 Observability → Combine metrics (Prometheus), logs (Loki), and traces (Tempo/Jaeger) in one UI.

🚀 Why this stack?
----------------------------------
✅ Lightweight compared to traditional ELK stack (Elasticsearch, Logstash, Kibana).

✅ Cost-efficient (indexes metadata, not full log text).

✅ Easy to integrate with Kubernetes, Docker, and cloud-native systems.

📌 Quick Flow
--------------------------------------------------------------------------
Logs → Promtail (Agent) → Loki (Store & Query) → Grafana (Visualize)
--------------------------------------------------------------------------


⚡ Hands-On:
------------------


Install Grafana on Debian(Ubuntu)
---------------------------------

~Install prerequisites & fetch security key...........
------------------------
sudo apt-get install -y apt-transport-https
sudo apt-get install -y software-properties-common wget
sudo wget -q -O /usr/share/keyrings/grafana.key https://apt.grafana.com/gpg.key

~Add Grafana repository......
---------------------------------------------------
echo "deb [signed-by=/usr/share/keyrings/grafana.key] https://apt.grafana.com stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list

# Update the list of available packages
sudo apt update

# Install the latest OSS release:
sudo apt-get install grafana

# To start Grafana Server
sudo systemctl start grafana-server
and make it enable...
sudo systemctl enable grafana-server

Install Loki and Promtail using Docker
-----------------------------------------

~Download Loki Config
--------------------
wget https://raw.githubusercontent.com/grafana/loki/v2.8.0/cmd/loki/loki-local-config.yaml -O loki-config.yaml

~Run Loki Docker container
-------------------------
docker run -d --name loki -v $(pwd):/mnt/config -p 3100:3100 grafana/loki:2.8.0 --config.file=/mnt/config/loki-config.yaml

~Download Promtail Config
------------------------
wget https://raw.githubusercontent.com/grafana/loki/v2.8.0/clients/cmd/promtail/promtail-docker-config.yaml -O promtail-config.yaml

~Run Promtail Docker container
-----------------------------
docker run -d --name promtail -v $(pwd):/mnt/config -v /var/log:/var/log --link loki grafana/promtail:2.8.0 --config.file=/mnt/config/promtail-config.yaml

