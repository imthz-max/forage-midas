# Midas Core

Spring Boot starter project for the JPMorgan Chase Advanced Software Engineering Forage exercises. The `flow` branch includes the application, transaction and balance models, a JPA user repository, and the task verifiers.

## Run the startup verifier

Use Java 17 and Maven from the repository root.

```sh
mvn -Dtest=TaskOneTests test
```

Run each later verifier individually (for example, `mvn -Dtest=TaskTwoTests test`). Some tasks deliberately wait in a loop for debugger inspection. Stop the process when you have collected the task output.
