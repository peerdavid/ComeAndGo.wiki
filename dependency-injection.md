# Table of Contents
1. [Dependency Injection](#dependency-injection)
2. [Dependency Injection using Google Guice](#dependency-injection-using-google-guice)
3. [Google Guice in Play](#google-guice-in-play)

# Dependency Injection
Depedency Injection is a design pattern that removes the need for Factories or the `new`-Keyword.

Insted of
```java
public class AwesomeController {
  public Result doSomeWork(Request request) {
    ThatThing thing = ThatThingFactory.getInstance();
    ...
  }
}
```
you write 
```java
public class AwesomeController {
  final ThatThing thing;
  ...
  public AwesomeController(ThatThing realThing) {
    thing = realThing;
  }
  ...
  public Result doSomeWork(Request request) { ... }
}
```
So instead of using a factory, just keep a `final` instance of the dependency and pass it in to the constructor as parameter.
   
## Motivation - Why Dependency Injection?
But why bother passing in dependencies instead of getting them from a factory?
   
The big advantage is, that all dependencies get exposed, because they get passed in to the constructor. 
When using a factory, the dependencies are hidden in the code.
   
It also improves the testability of the code: consider following test `class`, which is using the factory approach:
```java
public class AwesomeControllerTest extends TestCase {
  private final Request _request = new Request(Request.ACTION_DO_AWESOME_THING);
  ...
  private final FakeThing _fake = new FakeThing();
  ... 
  @Override
  public void setUp() {
    ThatThingFactory.setInstance(_fake);
  }
  
  @Override
  public void tearDown() {
    ThatThingFactory.setInstance(null);
  }

  ...
  
  public void testTheDoAwesomeThing() {
    ...
    assert(...);
  }
}
```
There are some problems with this test:
* if the `tearDown()` method does not get called, the factory keeps pointing at our fake instance. This could cause problems for other tests.
* you can't run tests parallel, if they share some dependencies.
   
Another advantage is, that whenever the code gets changed for the controller and a dependency is added or removed, the compiler will tell us, where in the project changes are needed.
   
# Dependency injection using Google Guice
## Getting started
To use Google Guice for dependency injection, we first need to tell it how to map our interfaces to their implementations. This configuration is done in a so called Guice module, which is a `class` that simply implements the `AbstractModule` interface:
```java
public class AwesomeModule extends AbstractModule {
  @Override 
  protected void configure() {
    bind(ThatThing.class).to(RealThing.class);
    bind(AwesomeLog.class).to(DatabaseAwesomeLog.class);
    ... // possibly other dependencies
  }
}
```
These bindings get typechecked, so we get compile errors when binding a incompatible class.
   
Then we need to mark the constructor in our controller with the `@Inject` annotation, so Guice knows which constructor it should use:
```java
public class AwesomeController {
  final ThatThing thing;
  ...
  @Inject
  public AwesomeController(final ThatThing realThing, ...) {
    ...
  }
  ...
  public Result doSomeWork(Request request) { ... }
}
```
Guice will inspect the annotated constructor and lookup values for each parameter.
   
Finallay we can use the `Injector` to get an instance of our controller:
```java
  public static void main(String[] args) {
    Injector injector = Guice.createInjector(new AwesomeModule());
    AwesomeController controller = injector.getInstance(AwesomeController.class);
    ...
  }
```
## @Nullable
Guice forbids `null` bindings by default. If you want to inject `null`, mark the contructor parameter with the `@Nullable` annotation.
```java
  public AwesomeController(..., @Nullable DebugLog log) {
    ...
  }
```
## Singletons
If you want to declare a dependency as singleton, you need to add the `@Singleton` to the singleton class:
```java
@Singleton
public class SingletonDependency {
  public void set(...) { ... }

  public int get() { ... }
}
```
   
# Google Guice in Play 
Condider following controller in Play:
```java
public class Application extends Controller{
 final TestDependencyInterface test;

 @Inject
 public Application(TestDependencyInterface test) {
   this.test = test;
 }

 public Result index(){
   return ok(views.html.index.render("hello "));
 }
}
```
Note that `TestDependencyInterface` is a dependency of this controller and the constructor is annotated with `@Inject`. Also the `index()` method is non static, because it needs the `TestDependencyInterface`.
    
This controller needs a Module (extending `AbstractModule`) where a concrete class is bound to the dependency interface:
```java
public class ApplicationModule extends AbstractModule {
  @Override
  protected void configure() {
    bind(TestDependencyInterface.class).to(TestDependency.class);
  }
}
```
    
Now we must tell Play that this controller is non static. This is done by just adding a `@` in the routes file:
```
GET     /                           @controllers.Application.index
```
    
Play als needs to know, which `Injector` it should use to get a instance of the controller. Add the module path to `/conf/application.conf`:
```
# guice modules
play.modules.enabled += "modules.ApplicationModule"
```
