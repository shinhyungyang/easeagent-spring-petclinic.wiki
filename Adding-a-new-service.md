* `prometheus/prometheus.yaml`

```yaml
  - job_name: "new-service"
    static_configs:
      - targets: ["[LOCALHOST-IP]:9900"]
    metrics_path: "/prometheus/metrics"
```

* launching
```sh
java -javaagent:/home/sya/git/_megaease/easeagent/build/target/easeagent-dep.jar -Deaseagent.config.path=/home/sya/git/_megaease/easeagent-spring-petclinic/easeagent/agent_demo.properties -Deaseagent.name="new-service" -Deaseagent.server.port=9900 -cp new-service.jar EntryPoint
```