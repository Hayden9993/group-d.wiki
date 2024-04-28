#### downloading prometheus onto the backup vm home directory
```
wget https://github.com/prometheus/prometheus/releases/download/v2.51.2/prometheus-2.51.2.linux-amd64.tar.gz
tar xvfz prometheus-2.51.2.linux-amd64.tar.gz -C prometheus
```

#### running prometheus
```
./prometheus --config.file=prometheus.yml
```