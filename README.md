# Elastic stack (ELK)

***

## Components and versions

- Elasticsearch 9.2.1
- Kibana 9.2.1
- APM-server 9.2.1
- OpenTelemetry collector 0.141.0

***

## List of ports

- 9200
  - Elastic REST
- 9300
  - Elastic node
- 5601
  - Kibana
- 8200
  - APM-server
- 4317
  - Otel GRPC
- 4318 
  - Otel HTTP

***

## Container deployment

To begin, you need to download the images and create the containers.

```sh
  docker-compose up
```

There are several methods to modify and retrieve data. Personally, I use the container console in Docker Desktop, but it's also possible to use the Elasticsearch API.

Next, you need to set up the password for the Elastic user.
To do this, go to the bin directory of the Elasticsearch container and execute:

```sh
  elasticsearch-reset-password -u elastic 
```

A new password will then be displayed in the terminal.

You need to update the password in the **apm-server.yml** file.

The password for kibana_system also needs to be retrieved:

```sh
  elasticsearch-reset-password -u kibana_system 
```

And update the kibana.yml file.

To avoid errors, you need to generate Kibana encryption keys.

To do this, go to the bin directory of the Kibana container and execute:

```sh
  kibana-encryption-keys generate
```

The output will be three encryption keys that need to be added to the **kibana.yml** file.

To view the data sent to ELK, you need to connect to Kibana via the URL: http://localhost:5601.

***

## OpenTelemetry SDK 

You now need to configure the OpenTelemetry SDK in the **application.yml** file of your Java project.

Example configuration:

```yml
otel:
  sdk:
    disabled: false
  traces:
    exporter: otlp
  metrics:
    exporter: otlp
  logs:
    exporter: otlp
  exporter:
    otlp:
      endpoint: http://localhost:4318
      protocol: http/protobuf
  service:
    name: ${spring.application.name}
  instrumentation:
    micrometer:
      enabled: true
```

***
