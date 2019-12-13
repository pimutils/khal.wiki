A few usage examples to expand on the [official documentation](https://lostpackets.de/khal/usage.html#list) for `khal list`: 

`khal list --help` will pull up built in documentation.

## Including or excluding specific calendars

`khal list -d soccer` will display events, in list form, from every calendar *except* "soccer."

`khal list -a soccer` will display events, in list form, from only the "soccer" calendar.

## Working with date ranges

`khal list -a soccer today 30d` will show all events in next 30 days (from the "soccer" calendar).

`khal list 2019-12-01 31d` will show all all events for the 31 days following Dec 1, 2019. 