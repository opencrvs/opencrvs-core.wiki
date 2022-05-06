# Kibana APM not listing any services


You might also see something like this in the logs:
```
{"log.level":"error","@timestamp":"2022-05-06T07:05:23.321Z","log":{"logger":"elastic-apm-node"},"ecs":{"version":"1.6.0"},"message":"APM Server transport error (503): Unexpected APM Server response\nAPM Server accepted 0 events in the last request\nError: queue is full"}
```

### How to fix this? 
Login as ElasticSearch super user, navigate to Sidebar -> Dev Tools and run the following commands

```
DELETE /.apm*
DELETE /*apm
```

🚨 Notice that this will delete all collected APM data


