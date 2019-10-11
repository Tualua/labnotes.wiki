Enable addons repo in /etc/yum.repos.d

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
