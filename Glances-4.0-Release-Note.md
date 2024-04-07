![](https://raw.githubusercontent.com/nicolargo/glances/develop/docs/_static/glances-summary.png)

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

## Configuration file

Alias definition change in the configuration file (see #1735 for details).

Glances version 3.x and lower:

    sda1_alias=InternalDisk 
    sdb1_alias=ExternalDisk

Glances version 4.x and higher:

    alias=sda1:InternalDisk,sdb1:ExternalDisk

# New Features

TODO:
- GPU monitoring (AMD / ATI) #993 
- Export individual processes stats #794 
- Refactor alias configuration and allow alias for fs devices #1735 
- Wifi plugin is back #1377

[Wifi plugin](https://github.com/nicolargo/glances/blob/develop/docs/_static/wifi.png?raw=true) 

- Fields descriptions and units are now available through the Restful API #2630

    # curl http://0.0.0.0:61208/api/4/cpu/total
    {"total":6.3}
    # curl http://0.0.0.0:61208/api/4/cpu/total/description
    "Sum of all CPU percentages (except idle)."

- Make the left menu configurable (in Curses and WebUI) #2648 

    [outputs]
    # Set the the Curses and WebUI interface left menu plugin list (comma-separated)
    left_menu=network,diskio

Display:

![Configurable left menu](https://private-user-images.githubusercontent.com/776747/320296498-db67403b-de23-4edb-a503-84c6e8235cf2.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTI1MDc3MTUsIm5iZiI6MTcxMjUwNzQxNSwicGF0aCI6Ii83NzY3NDcvMzIwMjk2NDk4LWRiNjc0MDNiLWRlMjMtNGVkYi1hNTAzLTg0YzZlODIzNWNmMi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNDA3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDQwN1QxNjMwMTVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03NWJhNDJkMjZlOWQ4YjE3OGUzNDQ4M2Q2NDk1NDk1YmNkNGJkYTYzMGNmMjhhNWNhMzFlZjQ0OTYyYzQ3MWZlJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.yWp63T1-KfhAugw0b_KNCxUm1uc87zZgLTGrhAFBIuk)

- Quick look plugin is now configurable. By default it displays CPU, Memory and Load information #2662

- Display guest CPU statistic in the CPU plugin

- Ability to hide Engine and Pod columns in Containers #2423

# Improvements

TODO:
- Speed up Glances launch #1534 
- Huge improvement of the Restful API documentation: https://github.com/nicolargo/glances/blob/develop/docs/api.rst

# Bug fixes

TODO:
- 

# Ready to install/upgrade ?

Have a look to the [documentation](https://github.com/nicolargo/glances?tab=readme-ov-file#installation).