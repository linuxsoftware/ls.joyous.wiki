Draft/working notes for Joyous User Documentation.  Please feel free to add your own edits.
***
# Joyous
_A calendar application for Wagtail_

# Getting Started

### Demo
Yet another demonstration Wagtail website code | live

### Installation
Install the package.

`$ pip install ls.joyous`

Add ls.joyous and wagtail.contrib.modeladmin to your INSTALLED_APPS

`INSTALLED_APPS = [`
    `'ls.joyous',`
    `'wagtail.contrib.modeladmin',`
    `# ... etc ...`
    `]`


### Compatibility
I am aiming to support the latest releases of Wagtail and Django. Older versions may be dropped without much notice. Let me know if that is a problem for you. Other versions may work - YMMV.

### Getting Help
Please report bugs or ask questions using the Issue Tracker.


### Settings

*  `JOYOUS_DEFAULT_EVENTS_VIEW`: Monthly, List or Weekly view
*  `JOYOUS_HOLIDAYS`: Observed holidays - e.g. NZ[WGN]
*  `JOYOUS_GROUP_SELECTABLE`: Enable group selection? False or True
*  `JOYOUS_GROUP_MODEL`: To swap out the group model
*  `JOYOUS_TIME_INPUT`: Prompt for 12 or 24 hour times
