# No logs in Observability -> Stream

The logging pipeline consists of

- `Docker Swarm` - configured to send logs to Logstash
- `Logstash` - receiving logs and writing them to Elasticsearch
- `Elasticsearch` - storing log entries and deleting entries older than 7 days
- `Kibana` - reading logs from Elasticsearch and showing them in the stream view

There are many reasons why you wouldn't see logs including

### 1. Logstash crashed and Docker Swarm not reconnecting automatically. 

Check logstash logs by running `docker service logs opencrvs_logstash`

If you see this at the end of the logfile

```
SIGTERM received. Shutting down.
Pipeline terminated {"pipeline.id"=>".monitoring-logstash"}
Pipeline terminated {"pipeline.id"=>"main"}
Logstash shut down.
```

You can safely assume Logstash did crash. In most cases, this is because it lost connection to Elasticsearch.

### 2. Elasticsearch is not accepting connections

This might be for instance because the disk is full

Check `docker service opencrvs_elasticsearch` for more information. `high disk watermark [90%] exceeded on` is a sign you're running low on disk space.

If the disk is indeed full, it's worth navigating to `Stack Management -> Index Management`. No rotating index should be stored more than 7 days, so if you see tens of pages in this view, something must be wrong.

Once you've identified and fixed the root cause of the issue, you need to either redeploy or restart all services in the stack again. You can do this by running 

```
docker service ls --format '{{.Name}}' | xargs -n1 docker service update --force
```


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

# Service not starting

## network sandbox join failed

```
network sandbox join failed: subnet sandbox join failed for "10.0.11.0/24": error creating vxlan interface: file exists
```

Root cause and solution explained [here](https://github.com/moby/libnetwork/issues/562#issuecomment-1155015141).