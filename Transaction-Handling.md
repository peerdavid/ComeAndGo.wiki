## Description
Our business layer is responsible for transaction handling. What we want is one transaction per use case. We know, that every public function of our business layer is nothing else, than a use case. So we can ue aspect oriented programming, to handle our transactions. So nobody has to write the code again.

## Usage
If you create a new public business logic interface, extend this interface from usecases. Now before
a function of (in this example) TimeTracking gets called, a transaction will be started. If the function is successfully finished, the changes will be commited and the transaction finished.

```java
public interface TimeTracking extends UseCases {
    // ...
}

```