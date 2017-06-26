To trigger email sending for testing:

1. SQL: `update oc_activity_mq set amq_timestamp=0,amq_latest_send=0;`
2. SQL: `update oc_jobs set last_run=0,last_checked=0,reserved_at=0;`
3. CLI: `php cron.php`

This will send out the activity email currently in the queue.