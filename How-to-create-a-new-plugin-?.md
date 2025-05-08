First of all, have a look [on existing plugins](https://glances.readthedocs.io/en/latest/aoa) and ask you a simple question: is it possible to improve an existing plugin instead of create a new one ? 

Second question, is it possible to use an AMP configuration ? Glances proposes [an Application Monitoring Process (AMP)](http://glances.readthedocs.io/en/stable/aoa/amps.html) where you can monitor and run action (script).

If you answer "no" to the previous questions, this page will drive you in the process of creating a new Glances plugin.

# Create an issue on the official Github to explain your need

Open an issue (feature request) in order to explain your need and how you plan to the plugin.

# Configure your development environment 

Read the following Wiki page: https://github.com/nicolargo/glances/wiki/How-to-contribute-to-Glances-%3F

# Start coding the new _foo_ plugin

foo is an example... to be replace by your plugin name.

## Create the plugin script

In the glances/plugins folder, create a foo sub-folder and a foo/__init__.py file. 

You can use the following skeleton for the __init__.py file: https://gist.github.com/nicolargo/505e5603217c8c4f8adf779dda558841

**fields_description** is a global variable with fields description for API

It's a dict of dict with key=field name and value=dict.
Value is a dict with the following keys/values:
* description (string): Human readable description
* short_name (string): Shortname to use in TUI and WebUI
* unit (string): unit type (percent, byte, bytepersecond, megabyte, timestamp, hertz, dBm, number, string, float, int, list)
* rate (bool): if True then compute and add *_gauge and *_rate_per_is fields
* min_symbol (char): Auto unit should be used if value > than 1 'X' (K, M, G)...  
* log: alert (display with a specific color) and log (in the alert panel) this field regarding threshold 
* alert: alert (display with a specific color) this field regarding threshold
* optional: the field is tagged as optional, so it can be hidden in the UI if space is not available
* display: should display the stat in the UIs (default is True)

**items_history_list** (optional) is a global variable list of field to be saved in the history

**class <Plugin name>Plugin** is the main class (example for the foo plugin: FooPlugin), all the followings methods should be defined inside this class, it's a child of GlancesPluginModel.

### __init__ method

self.display_curse = True should be True if you want to display it in UI 
Variables from the configuration file (where a [foo] section should be created) can be reached with:

    config.get_bool_value(self.plugin_name, 'variable_name', default=<default value if not defined>)

### get_key method (optional)

In case of foo return a list of dict, define the key in the dict.

For example, for the DiskIO plugin, the key is th disk_name.

### update method

Call at every refresh, it should set the self.stats variable with the stats used by the plugin. 

self.stats should be init with get_init_value method.

### update_views method (optional)

Call at every refresh, it should set the self.views variable with the information needed to display the stats in the UI.

### msg_curse method

Call by the TUI in order to define how to display the stats.

## Init your plugin in the main script

Edit the glances/main.py script and add the following line in the init_args method of the GlancesMain classe:

    parser.add_argument('--disable-foo', action='store_true', default=False, dest='disable_foo', help='disable Foo module')

## Add your plugin in the curses interface

Edit the glances/outputs/glances_curses.py script and add your plugin to one of the following variable in the _GlancesCurses class:

* _top
* _left_sidebar
* _right_sidebar

Also add shortcut to the _hotkeys variable in the same _GlancesCurses class.

## Add your plugin in the Web interface

In the glances/outputs/static/js/App.vue file, add:

    import GlancesPluginFoo from './components/plugin-foo.vue';

also in App.vue, add shortcut in setupHotKeys method.

If your plugin is in the left menu, add it in the glances/outputs/static/js/uiconfig.json file

In glances/outputs/static/js/components create a new plugin-foo.vue file (you can use another plugin-*.vue file to create the new one).

The rebuild the WebUI with:

    make webui

And test it with:

    make run-webserver

## Test 

If relevant, create a new unit test in the unitest.py file.

## Pull request

When everything is ok then create a pull request on the DEVELOP branch !

