#### Downloading prometheus onto the backup vm home directory
```
wget https://github.com/prometheus/prometheus/releases/download/v2.51.2/prometheus-2.51.2.linux-amd64.tar.gz
mkdir prometheus
tar xvfz prometheus-2.51.2.linux-amd64.tar.gz -C prometheus
```

#### Running prometheus
```
./prometheus --config.file=prometheus.yml
```

#### Downloading Node Exporter
```
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.0/node_exporter-1.8.0.linux-amd64.tar.gz
mkdir node_exporter
tar xvfz node_exporter-1.8.0.linux-amd64.tar.gz -C node_exporter
```

#### Running Node Exporter in background
```
./node_exporter &
```

#### Modify config prometheus config at ```~/prometheus/prometheus.yml```
  
Add This Line under the **scrape_config** section
```
- job_name: ’node’
  static_configs:
  - targets: [’localhost:9100’]
```

#### Running prometheus again with Node Exporter active
```
./prometheus --config.file=prometheus.yml
```
