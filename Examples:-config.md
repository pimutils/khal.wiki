If you're looking for examples of Khal configuration files, you can [search for them on GitHub](https://github.com/search?q=filename%3Akhal.conf). If you have an example to share, link to it below.  Additional information can be found on the official khal [configuration](https://lostpackets.de/khal/configure.html) documentation.

* A [Nextcloud configuration and setup](https://gist.github.com/amandabee/6823142b8ba0c40272d374fc133b5ab0#file-khal-conf) that uses vdirsyncer to sync and khard and khal for addressbook and calendaring. 


```
[calendars]

[[CalendarOne]]
path = ~/.calendars/calendar_one/calendar
type = calendar
color = light green

[locale]
timeformat = %H:%M
dateformat = %Y-%m-%d
longdateformat = %Y-%m-%d
datetimeformat = %Y-%m-%d %H:%M
longdatetimeformat = %Y-%m-%d %H:%M

[highlight_days]
multiple = yellow

[default]
highlight_event_days = True

[view]
frame = top
event_view_always_visible = True
agenda_event_format = {calendar-color}{cancelled}{start-end-time-style} {title}{repeat-symbol}{description-separator}{location}{reset}
```