DRAFT UNDER CONSTRUCTION
***

![](https://raw.githubusercontent.com/nicolargo/glances/develop/docs/_static/glances-summary.png)

# New Features

## Export individual processes stats

Thanks to the new software architecture it is now possible to export individual processes stats.

You should define the processes to export from the configuration file (section processlist /option export) 
or via the --export-process-filter option on the command line.

Those options are a comma separated list of Glances filter (example bellow):

* python.*: Filter processes name or command line starting with python
* .*python.*: Filter processes name or command line containing python
* username:nicolargo: Processes belong to nicolargo user
* cmdline:\/usr\/bin.*: Processes starting by /usr/bin

The following example exports all processes with the name 'python' or 'bash':

    [processlist]
    export=.*python.*,.*bash.*

Note: or the --export-process-filter ".python.,.bash." option in the command line.

Another example exports all processes belong to 'nicolargo' user:

    [processlist]
    export=username:nicolargo

Note: or the --export-process-filter "username:nicolargo" option in the command line.

Last example with the output result in a CSV file, with the following command line example:

    glances -C ./conf/glances.conf --export csv --export-csv-file /tmp/glances.csv --disable-plugin all --enable-plugin processlist --quiet

the output CSV file (with the PID as primary key) will look like:

    timestamp,845992.memory_percent,845992.status,845992.num_threads,845992.cpu_timesuser,845992.cpu_timessystem,845992.cpu_timeschildren_user,845992.cpu_timeschildren_system,845992.cpu_timesiowait,845992.memory_inforss,845992.memory_infovms,845992.memory_infoshared,845992.memory_infotext,845992.memory_infolib,845992.memory_infodata,845992.memory_infodirty,845992.name,845992.io_counters,845992.nice,845992.cpu_percent,845992.pid,845992.gidsreal,845992.gidseffective,845992.gidssaved,845992.key,845992.time_since_update,845992.cmdline,845992.username,total,running,sleeping,thread,pid_max
    2024-04-03 18:39:55,3.692938041968513,S,138,1702.88,567.89,1752.79,244.18,0.0,288919552,12871561216,95182848,856064,0,984535040,0,firefox,1863281664,0,0.5,845992,1000,1000,1000,pid,2.2084147930145264,/snap/firefox/3836/usr/lib/firefox/firefox,nicolargo,403,1,333,1511,0
    2024-04-03 18:39:57,3.692938041968513,S,138,1702.88,567.89,1752.79,244.18,0.0,288919552,12871561216,95182848,856064,0,984535040,0,firefox,1863281664,0,0.5,845992,1000,1000,1000,pid,2.2084147930145264,/snap/firefox/3836/usr/lib/firefox/firefox,nicolargo,403,1,333,1511,0

Note: more details in issue #794.

## GPU plugin now support AMD GPU

Lasts Linux Kernel expose the GPU stats in the /sys/class/drm folder. 

So, additionally to NVidia cards and without any external lib, Glances can display AMD GPU stats: 

![image](https://github.com/nicolargo/glances/assets/776747/01d8cd20-6483-4922-a611-aeff2b104971)

GPU plugin software architecture has been re-factorized in order to easily add others cards in the future (Intel).

Note: more details in issue #993.

## Wifi plugin is back

As Glances version 4 is no longer supported Python 2, Wifi plugin has been refactor and do not need any external library.

Glances parses the /proc/net/wireless file on new Linux kernel.

[Wifi plugin](https://github.com/nicolargo/glances/blob/develop/docs/_static/wifi.png?raw=true) 

Note: more details in issue #1377.

## Refactor alias configuration

Alias has been completely refactor for all plugins in order to make it easier to configure.

Glances version 3.x and lower:

    sda1_alias=InternalDisk 
    sdb1_alias=ExternalDisk

Glances version 4.x and higher:

    alias=sda1:InternalDisk,sdb1:ExternalDisk

Note: more details in issue #1735.
  
## Fields descriptions and units are now available through the API 

You can now get stat description and unit through the Glances version 4 API.

    $ curl http://0.0.0.0:61208/api/4/cpu/total
    {"total":6.3}
    $ curl http://0.0.0.0:61208/api/4/cpu/total/description
    "Sum of all CPU percentages (except idle)."
    $ curl http://0.0.0.0:61208/api/4/cpu/total/unit
    "percent"

Note: more details in issue #2630.

## Make the left menu configurable

It is now possible to configure the plugins list displayed in the Curses and Web interfaces thanks to the left_menu option in the outputs section of the Glances configuration file: 

    [outputs]
    left_menu=network,diskio

Display:

![Configurable left menu](https://private-user-images.githubusercontent.com/776747/320296498-db67403b-de23-4edb-a503-84c6e8235cf2.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTI1MDc3MTUsIm5iZiI6MTcxMjUwNzQxNSwicGF0aCI6Ii83NzY3NDcvMzIwMjk2NDk4LWRiNjc0MDNiLWRlMjMtNGVkYi1hNTAzLTg0YzZlODIzNWNmMi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNDA3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDQwN1QxNjMwMTVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03NWJhNDJkMjZlOWQ4YjE3OGUzNDQ4M2Q2NDk1NDk1YmNkNGJkYTYzMGNmMjhhNWNhMzFlZjQ0OTYyYzQ3MWZlJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.yWp63T1-KfhAugw0b_KNCxUm1uc87zZgLTGrhAFBIuk)

# Quick look plugin is now configurable

By default it displays CPU, Memory and Load information.

    [quicklook]
    # Stats list (default is cpu,mem,load)
    # Available stats are: cpu,mem,load,swap
    list=cpu,mem,swap
    # Graphical bar char used in the terminal user interface (default is |)
    bar_char=|

Note: More information in issue #2662.

- Display guest CPU statistic in the CPU plugin

- Ability to hide Engine and Pod columns in Containers #2423

# Improvements

TODO:
- Speed up Glances launch #1534 
- Huge improvement of the Restful API documentation: https://github.com/nicolargo/glances/blob/develop/docs/api.rst

# Bug fixes

TODO:
- 

# Breaking changes

## Python version

Support of Python 2 has been removed. Glances needs **Python 3.8 or higher**.

# Python dependencies

Minimal requirements for Glances version 4:
- psutil
- defusedxml
- packaging
- ujson
- pytz
- pydantic

Changes done between the version 3 and the version 4:
- Bottle has been replaced by FastAPI and Uvicorn
- CouchDB has been replaced by PyCouchDB
- nvidia-ml-py has been replaced by py3nvml

## APIs

- **XML/RPC API** have changed between Glances 3 and Glances 4. It is **not** possible to use a Glances 3.x client with a Glances 4.x.
- **Restful API** upgraded to version 4 (default entry point is http://localhost:61208/api/4).

# Ready to install/upgrade ?

Have a look to the [documentation](https://github.com/nicolargo/glances?tab=readme-ov-file#installation).