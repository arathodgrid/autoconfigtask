# Run With Auto-Configuration Debug

Start the app and print the auto-configuration condition report on startup:

```sh
mvn spring-boot:run -Dspring-boot.run.arguments=--debug
```

What you can see with `--debug` (ConditionEvaluationReport):

- **Positive matches**: auto-configurations that applied, and *which condition(s)* made them match.
- **Negative matches**: auto-configurations that did not apply, and *why* (missing class, missing bean, property value, not a web app, etc.).
- **Unconditional classes**: auto-configurations that are always loaded.

Also available at runtime via Actuator:

- `GET http://localhost:8080/actuator/conditions` shows the same **positive/negative matches** grouped by auto-configuration class.

# Disabling Auto-Configuration By Flipping Conditions

This repo already disables one auto-configuration explicitly:

- `spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration`

You can also disable auto-configurations by making their **conditions evaluate to false**. Examples:

1. Disable the H2 console auto-config (condition uses a property):

Set:

```properties
spring.h2.console.enabled=false
```

Then rerun with `--debug` and you’ll see `H2ConsoleAutoConfiguration` move from **positive** to **negative** match.

2. Disable the embedded Tomcat web server (condition is “servlet web app”):

Run with:

```sh
mvn spring-boot:run -Dspring-boot.run.arguments=--spring.main.web-application-type=none
```

Now the “servlet web server factory” auto-configurations will be **negative matches** because the app is no longer a servlet web application.
