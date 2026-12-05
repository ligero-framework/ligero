# ligero-validation

Annotation-based request validation for [Ligero](../README.md). Annotate a request record with the
standard Jakarta Bean Validation constraints and an invalid request becomes a `400` with every
violation listed, in one line of route code.

## Dependency

`ligero-validation` brings Hibernate Validator and the Jakarta Validation API, so the constraints
ship with it. The latest release is `0.8.0`.

Kotlin DSL:

```kotlin
implementation("com.ligeroframework:ligero-validation:0.8.0")
```

Groovy DSL:

```groovy
implementation 'com.ligeroframework:ligero-validation:0.8.0'
```

Maven:

```xml
<dependency>
  <groupId>com.ligeroframework</groupId>
  <artifactId>ligero-validation</artifactId>
  <version>0.8.0</version>
</dependency>
```

## Usage

```java
record NewUser(@NotBlank String name, @Email String email, @Min(18) int age) {}

Ligero app = Ligero.create(8080);

app.post("/users", ctx -> {
    NewUser user = Validate.orThrow(ctx.body(NewUser.class));
    ctx.status(201).json(service.create(user));
});
```

`Validate.orThrow(bean)` returns the bean when it is valid. When it is not, it throws
`BadRequestException`, which Ligero turns into `400 Bad Request` with one entry per violation:

```text
age: must be greater than or equal to 18; email: must be a well-formed email address
```

## API

- `Validate.orThrow(T bean)` returns `bean`, or throws a `400` naming every violation.
- `Validate.errors(T bean)` returns the violations as `"field: message"` strings, sorted, and an
  empty list when the bean is valid. Use it when you want to shape the error response yourself.

Both validate the object you pass, so a record taken from `ctx.body(...)`, a query object or a
hand-built value all work the same way.

## Reflection

Bean Validation uses reflection, which is why it lives in its own module instead of the
reflection-free core. If reflection is not acceptable in your deployment, the core's
`ctx.bodyValidator(...)` gives you programmatic checks with the same `400` behaviour.

## Tests

```bash
./gradlew :validation:test
```
