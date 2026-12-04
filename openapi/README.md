# ligero-openapi

OpenAPI 3.0.3 specification generation and optional Swagger UI serving for Ligero applications.

## Installation

### Gradle

```groovy
dependencies {
    implementation 'com.ligeroframework:ligero-openapi:0.8.1-SNAPSHOT'
}
```

### Maven

```xml
<dependency>
    <groupId>com.ligeroframework</groupId>
    <artifactId>ligero-openapi</artifactId>
    <version>0.8.1-SNAPSHOT</version>
</dependency>
```

## Quick Start

Register the `OpenApi` middleware on your `Ligero` application to generate an OpenAPI 3.0.3 JSON document from your registered routes:

```java
import com.ligero.Ligero;
import com.ligero.config.LigeroConfig;
import com.ligero.openapi.OpenApi;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Ligero app = Ligero.create(LigeroConfig.builder()
            .environment(Map.of())
            .host("127.0.0.1")
            .port(8080)
            .build());

        // Serves OpenAPI JSON at /openapi.json by default
        app.use(OpenApi.of(app, "Demo API", "1.0.0"));

        app.get("/ping", ctx -> ctx.text("pong"));
        app.start();
    }
}
```

## Custom Spec Path & Swagger UI

Use `.at(path)` to change the OpenAPI JSON endpoint and `.withSwaggerUi(path)` to enable the opt-in Swagger UI page pointing at that specification:

```java
app.use(OpenApi.of(app, "Demo API", "1.0.0")
    .at("/spec.json")
    .withSwaggerUi("/docs"));
```

## Behavior

- **GET-only interception:** `OpenApi` handles `GET` requests matching the spec path (default `/openapi.json`) and optional Swagger UI path.
- **Pass-through:** All other paths and non-`GET` requests pass through untouched to your application routes.