# ligero-validation

Annotation-based request validation for Ligero using Jakarta Bean Validation (Hibernate Validator).

## Dependency

Gradle:

```groovy
dependencies {
    implementation 'com.ligeroframework:ligero-validation:0.2.0-SNAPSHOT'
}
```

## Minimal Example

Annotate your request record with Jakarta Bean Validation constraints and validate incoming payloads with `Validate.orThrow(...)` or `Validate.errors(...)`:

```java
import com.ligero.validate.Validate;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import java.util.List;

record NewUser(
    @NotBlank String name,
    @Email String email,
    @Min(18) int age
) {}

NewUser user = new NewUser("Ada", "ada@example.com", 30);

// Returns the bean when valid; throws BadRequestException (400) with sorted
// "field: message" violations when invalid.
NewUser validated = Validate.orThrow(user);

// Or inspect sorted violation messages directly (empty list when valid).
List<String> errors = Validate.errors(user);
```

`BeanValidationRequestValidator` is also registered via `ServiceLoader` (`com.ligero.spi.RequestValidator`), enabling `@Body @Valid` parameter validation in typed controllers when `ligero-validation` is on the classpath. For reflection-free programmatic validation without adding this module, use Ligero core's `ctx.bodyValidator(...)`.