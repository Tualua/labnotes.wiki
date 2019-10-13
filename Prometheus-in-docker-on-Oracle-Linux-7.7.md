Enable addons repo in /etc/yum.repos.d

    sudo nano /etc/yum.repos.d/oracle-linux-ol7.repo

Install docker

    sudo yum install docker docker-compose
    sudo systemctl enable docker
    sudo systemctl start docker

Add user

    sudo useradd -rs /bin/false prometheus

Create directories

    sudo mkdir /etc/prometheus
    cd /etc/prometheus/ && sudo touch prometheus.yml
    sudo mkdir -p /data/prometheus
    sudo chown prometheus:prometheus /data/prometheus /etc/prometheus/*

Find prometheus user id

    cat /etc/passwd | grep prometheus

Note userid xxx:xxx

Edit /etc/prometheus/prometheus.yml

    sudo nano /etc/prometheus/prometheus.yml

    scrape_configs:
      # Scrape Prometheus itself every 5 seconds.
      - job_name: 'prometheus'
        scrape_interval: 5s
        static_configs:
          - targets: ['localhost:9090']


Setup firewalld

    sudo firewall-cmd --permanent --new-service=prometheus
    sudo firewall-cmd --permanent --service=prometheus --add-port=9090/tcp
    sudo firewall-cmd --permanent --zone=public --add-service=prometheus
    sudo firewall-cmd --reload

Run container

     sudo docker run -d --restart=always --user xxx:xxx --net=host -v /etc/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml -v /data/prometheus:/data/prometheus:Z prom/prometheus --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/data/prometheus

sudo useradd -rs /bin/false blackbox_exporter
sudo mkdir /etc/blackbox_exporter
cd /etc/blackbox_exporter/ && sudo touch blackbox_exporter.yml
sudo chown blackbox_exporter:blackbox_exporter /etc/blackbox_exporter/*
cat /etc/passwd|grep blackbox_exporter
sudo nano /etc/blackbox_exporter/blackbox_exporter.yml

modules:
  http_2xx:
    prober: http
    http:
  http_post_2xx:
    prober: http
    http:
      method: POST
sudo docker run -d --restart=always --user 996:992 --net=host -v /etc/blackbox_exporter/blackbox_exporter.yml:/etc/blackbox_exporter/blackbox_exporter.yml prom/blackbox-exporter --config.file=/etc/blackbox_exporter/blackbox_exporter.yml