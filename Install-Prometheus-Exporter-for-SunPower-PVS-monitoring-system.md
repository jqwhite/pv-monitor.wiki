***

**Overview**

`cherrypi.local` is acting as a bridge between the PVS5x and my local network.

It makes the module info available via http:

`http://cherrypi.local/cgi-bin/dl_cgi?Command=DeviceList`

It runs a `cron` job that archives the data directly once per minute in a text file.

For analysis, I will run Prometheus and Grafana on a separate Raspberry Pi 4 (`pecanpi.local`).

***

**Sources**

Sunpower PVS Exporter from [Geno Ledesma](https://github.com/ginoledesma)

[GitHub Repository](https://github.com/ginoledesma/sunpower-pvs-exporter)

[Local fork](https://github.com/jqwhite/sunpower-pvs-exporter) in case Geno archives the project.

[Notes from Geno](https://github.com/ginoledesma/sunpower-pvs-exporter/blob/master/sunpower_pvs_notes.md) about configuring a bridge and details about the HTTP API from the PVS.

**Installation**

I installed the exporter on a Raspberry Pi 4 with 8GB of RAM (`pecanpi.local`) connected to an UPS.

The exporter is [install-able via PIP](https://pypi.org/project/sunpower-pvs-exporter/):

`pip install sunpower-pvs-exporter`

In case Geno's repo is unavailable, it can be installed from [my fork](https://github.com/jqwhite/sunpower-pvs-exporter).




