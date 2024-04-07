![](https://raw.githubusercontent.com/nicolargo/glances/develop/docs/_static/glances-summary.png)


# Breaking changes

## Python version

Support of Python 2 has been removed. Glances needs **Python 3.8 or higher**.

# Python dependencies

- Bottle has been replaced by FastAPI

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

# Ready to install/upgrade ?

Have a look to the [documentation](https://github.com/nicolargo/glances?tab=readme-ov-file#installation).