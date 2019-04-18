Delete old jobs

`delete from api.jobs where start_date < now() - interval '10 days' and status != 'success``