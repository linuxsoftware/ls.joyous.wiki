
## Integration
### Subscribe
You can subscribe to a Joyous calendar in GoogleCalendar. To do this:

Log in to your GoogleCalendar
1. Click "Other calendars +" (Add other calendars)
1. Choose "From URL"
1. Enter the url of your Joyous calendar with "?format=ical" on the end, e.g. http://demo.linuxsoftware.nz/joyous/?format=ical
1. Change any other settings you like (e.g. the calendar name)
1. Exit settings by clicking "<-" up the top-left.

GoogleCalendar will now display your Joyous events and will sync with changes that are made.
### Import
You can also export from GoogleCalendar and import in to a Joyous calendar. To do this:

1. Log in to your GoogleCalendar
1. Choose Settings | Import & export | Export
1. Unzip the file that is downloaded
1. Log in to your Joyous calendar
1. Pick a calendar page, or create a new one.
1. Select the Settings tab
1. Choose the calendar (not the address book) file that you unzipped
1. Select “Publish” and events will be imported as published pages.

Joyous will now display your GoogleCalendar events, but you will have to manually repeat the process to re-sync them

## Bugs in GoogleCalendar

These bugs in GoogleCalendar's iCal import cause me problems

1.  Cannot import a recurring event with more than about 80 EXDATEs.
    See https://issuetracker.google.com/issues/36760387

2.  Importing a recurring event with an EXDATE for the first occurence does not work.  (The first occurence remains un-cancelled.)
    This is a problem even with an iCal file exported from GoogleCalendar.
    See https://issuetracker.google.com/issues/161939820

    Example

        BEGIN:VCALENDAR
        PRODID:-//Google Inc//Google Calendar 70.9054//EN
        VERSION:2.0
        CALSCALE:GREGORIAN
        METHOD:PUBLISH
        X-WR-CALNAME:Blank2
        X-WR-TIMEZONE:Pacific/Auckland
        BEGIN:VTIMEZONE
        TZID:Pacific/Auckland
        X-LIC-LOCATION:Pacific/Auckland
        BEGIN:DAYLIGHT
        TZOFFSETFROM:+1200
        TZOFFSETTO:+1300
        TZNAME:NZDT
        DTSTART:19700927T020000
        RRULE:FREQ=YEARLY;BYMONTH=9;BYDAY=-1SU
        END:DAYLIGHT
        BEGIN:STANDARD
        TZOFFSETFROM:+1300
        TZOFFSETTO:+1200
        TZNAME:NZST
        DTSTART:19700405T030000
        RRULE:FREQ=YEARLY;BYMONTH=4;BYDAY=1SU
        END:STANDARD
        END:VTIMEZONE
        BEGIN:VEVENT
        DTSTART;TZID=Pacific/Auckland:20200723T180000
        DTEND;TZID=Pacific/Auckland:20200723T210000
        RRULE:FREQ=DAILY;WKST=SU;UNTIL=20200725T115959Z
        EXDATE;TZID=Pacific/Auckland:20200723T180000
        DTSTAMP:20200722T223136Z
        UID:ffff1460-60b7-4372-9c9a-31436dc3acf7
        URL:http://demo.linuxsoftware.nz/joyous/dinner-party/
        CREATED:20200722T222618Z
        DESCRIPTION:
        LAST-MODIFIED:20200722T222756Z
        LOCATION:
        SEQUENCE:1
        STATUS:CONFIRMED
        SUMMARY:Dinner Party
        TRANSP:OPAQUE
        END:VEVENT
        END:VCALENDAR