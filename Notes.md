Draft/working notes for Joyous User Documentation.  Please feel free to add your own edits.
***

# Joyous
_A calendar application for Wagtail_
May all your events be joyous.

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


# Usage Guide

For Developers:


Joyous is a reuseable Wagtail application for events.

# Models #

Jouous provides several model classes

* CalendarPage
* GeneralCalendarPage
* SpecificCalendarPage
* GroupPage
* SimpleEventPage
* MultidayEventPage
* RecurringEventPage
* MultidayRecurringEventPage [TODO]
* ExtraInfoPage
* CancellationPage
* PostponementPage

These can be customized by inheritance and by extending their templates.

## CalendarPage ##

The CalendarPage is the heart of the Joyous application.

Users can display the calendar in a Monthly, Weekly, or List* View. 
(TODO Joyous view settings?)

There are actually multiple list views

* All upcoming events
* All past events
* and a "secret" all events of a day - unless there's only one - in which case just redirect straight to that view

Override the calendar template to limit these options.

A CalendarPage displays all the events in the same Wagtail Site[link] as itself.

If that isn't what you want, then have a look at..

* GeneralCalendarPage which displays all the events in the database ignoring site boundaries
* SpecificCalendarPage which displays only those events which are children of itself

Have a look at the source-code of these classes if you would like some other kind of event selection.  The methods _getEventsOnDay, _getEventsByDay, _getEventsByWeek, _getUpcomingEvents, and _getPastEvents determine what events are displayed.  The methods _getEventFromUid and _getAllEvents are for import and export.

### Features:
Recurring Events
Time zones
ICal Export/Import

		
### Settings		
		
*  `JOYOUS_DEFAULT_EVENTS_VIEW`: Monthly, List or Weekly view		
*  `JOYOUS_HOLIDAYS`: Observed holidays - e.g. NZ[WGN]		
*  `JOYOUS_GROUP_SELECTABLE`: Enable group selection? False or True		
*  `JOYOUS_GROUP_MODEL`: To swap out the group model		
*  `JOYOUS_TIME_INPUT`: Prompt for 12 or 24 hour times

## What about

### A party that starts on 2018-12-31 at 9pm and finishes on 2019-01-01 at 2am

This party spans 2 days, so the most accurate way of recording it would be with a MultidayEventPage.

But you might not consider the party as //really// being on January 1.  (After all who is going to turn up after midnight?)  So you could record it as a SimpleEventPage, but leave the time_to field blank, or enter it as 24:59:59.  It is technically not as accurate, but it is up to you.  Happy happy joy joy. 

# Import/Export

## Import ##

iCalendar is the common calendar file format.  Google, Meetup, Facebook, Outlook, Thunderbird, etc can generate iCalendar (.ics) files for a whole calendar of events or just one event.

Importing events from an iCalendar file is done via the settings tab of editing a calendar page.  The events will be imported as the children of this page.

Steps for iCalendar import
Pick a calendar page, or create a new one.
Select the settings tab
Choose you iCalendar file 

Select "Save Draft" and events will be imported as draft pages
or "Publish" and events will be imported as published pages

Note:
Before Joyous imports an event it checks if that event already exists. 
(the UID property is used for matching)
If it already does then it will only be updated as a new revision if if this is a newer version
(The last-modified or timestamp property is used.)
This avoids duplicates and unessary revisions 

Joyous converts events from the iCalendar file into simple, multiday or
recurring event pages as appropriate.

## Export ##

Steps for iCalendar export

Joyous can export a iCalendar file with a whole calendar of event, or just one event.

To export a single event 
view the event
click the iCalendar file

# View Restrictions

Just like other Wagtail pages Joyous event pages can be made [Private](http://docs.wagtail.io/en/stable/advanced_topics/privacy.html).

When an event is private and you do not have authority to view it, it will not show up on the calendar or in any list of events.  But, if it is a Cancellation or Postponement it will still have an effect upon its parent RecurringEvent.  E.g. If an event that occurs weekly is postponed for this week, BUT the postponement is hidden from you, then you will see there is not an occurrence of that event this week, but you will not see why.  [I can't imagine why anyone would want to hide the postponement, but not the recurring event - but if they do, this is the design decision Joyous implements.]

For password protected events: "authority to view" means you have viewed that page by entering the correct password once in this login-session already.  Joyous is not going to prompt for passwords itself.

When exporting if the user has publish rights (includes the rights to change the view restriction) to the event then it will be exported, otherwise it'll be based upon their view rights.

# Template Tags

# joyous_tags #

## Tags ##
###     events_this_week ###
A weeks worth of events.   Start week with Monday, unless today is Sunday.

###     minicalendar ###
Little version of the calendar.

###     all_upcoming_events ###
###     subsite_upcoming_events ###
###     group_upcoming_events ###
###     future_exceptions ###
###     next_on ###

## Filters ##
###     time_display ###
###     at_time_display ###
###     date_di