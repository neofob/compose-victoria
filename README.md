# A Simple VictoriaMetrics Stack
*This docker-compose setup is modelled after [`victoriametrics`][0] `docker-compose.yml`*


# Services
* `grafana`: Grafana Visualizer
* `pve_exporter`: scrape metrics from Proxmox hosts and export as Prometheus metrics
* `victoriametrics`: Time series Datasource
* `vmagent`: scraping Prometheus exporters (node exporter, pve exporter..etc.)



__author__: *tuan t. pham*


[0]: https://github.com/victoriametrics/VictoriaMetrics
