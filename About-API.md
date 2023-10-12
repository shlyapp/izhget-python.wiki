
# API requests
## Getting the list of stations
- `request`: POST
- `url`: https://xn--c1aff6b0c.xn--p1ai/rasp/list_station.php
- `data`:
    - 'route' - streetcar id
    - 'dt' - current date ('day.month.year')

- `response`: html code with stations name and id


## Getting a list of destinations
- `request`: POST
- `url`: https://xn--c1aff6b0c.xn--p1ai/rasp/list_station.php
- `data`:
    - 'route' - streetcar id
    - 'dt' - current date ('date.month.year')
    - 'stn' - starting stations id

- `response`: html code with stations name and id

## Getting a list of routes
- `request`: POST
- `url`: https://xn--c1aff6b0c.xn--p1ai/rasp/load_station.php
- `data`:
    - 'route' - streetcar id
    - 'stn' - start station id
    - 'dstn' - final station id
    - 'dt'- current date ('date.month.year')
    - 'th_rasp' - current hours
    - 'tm_rasp' - current minute
    - 'timeint' - time interval

- `response`: html code with streetcar id, route name, departure time and arrival time