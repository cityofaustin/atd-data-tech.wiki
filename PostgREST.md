### [Pypgrest](https://github.com/cityofaustin/pypgrest)

Python client for interacting with PostgREST APIs.

### Useful commands

Delete old jobs

`delete from api.jobs where start_date < now() - interval '10 days' and status != 'success`