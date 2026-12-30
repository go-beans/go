# go-beans

[![Go Reference](https://pkg.go.dev/badge/github.com/go-beans/go.svg)](https://pkg.go.dev/github.com/go-beans/go)
[![Release](https://img.shields.io/github/v/release/go-beans/go)](https://github.com/go-beans/go/releases)

Lightweight inversion of control implementation inspired by Spring, made for Go idioms

## Installation

```bash
go get github.com/go-beans/go
```

## Using the Container

The `ApplicationContext` is the service for an advanced factory capable of maintaining a registry of beans and their dependencies.  
For container-managed beans, use the `inject` field tag for dependencies:

```go
service type `inject:"optionalName"`
```

For non-container-managed objects:

```go
var service = ioc.Resolve[type]("optionalName")
```

## Bean Overview

An IoC container manages one or more beans. These beans are registered using the form that you supply to the container.

```go
ioc.Bean[type]().
  Scope("scope").
  Name("name").
  Profile("profileExpression").
  ConditionalOnProperty("property", "optionalValue").
  ConditionalOnExpression("expression").
  ConditionalOnBean(type, "optionalName").
  ConditionalOnMissingBean(type, "optionalName").
  Primary().
  Lazy().
  DependsOn("name").
  Order(order).
  Phase(phase).
  Factory(method).
  ConfigurationProperties(prefixes...).
  PostConstruct(method).
  PreDestroy(method).
  EventListener(method).
  Register()
```

All configuration methods are optional except `Factory(method)` and `Register()`.

Within the container itself, these bean definitions are represented as `BeanDefinition` objects, which contain (among other information) the following metadata:

- A type of the bean being defined.
- Bean behavioral configuration elements, which state how the bean should behave in the container (scope, lifecycle callbacks, and so forth).

This metadata translates to a set of properties that make up each bean definition.

## Instantiating Beans

A bean definition is essentially a recipe for creating one or more objects. The container looks at the recipe for a named bean when asked and uses the configuration metadata encapsulated by that bean definition to create (or acquire) an actual object. `type` can be pointer to a struct `*Service` or interface `MyInterface`. `*Service` implements (can be assigned to) `MyInterface` if methods have a pointer receiver. You can provide `factory` as a reference to `func NewService() *Service` or inline implementation.

Dedicate a file a.k.a. _context_ or _configuration_ for bean definitions inside package `init()` function. This allows preconfigured services and infrastructure components to be reused across applications simply by importing their context packages.

project/internal/component/context/context.go:

```go
func init() {
  ioc.Bean[*component.ServiceA]().Factory(component.NewServiceA).
    PostConstruct((*component.ServiceA).PostConstruct).Register()

  ioc.Bean[*component.ServiceB]().Factory(component.NewServiceB).Register()
  ioc.Bean[*component.ValidationProcessor]().Factory(component.NewValidationProcessor).Order(10).Register()
  ioc.Bean[*component.PublishingProcessor]().Factory(component.NewPublishingProcessor).Order(20).Register()

  ioc.Bean[*cron.Cron]().Factory(func() *cron.Cron { return cron.New() }).
    PostConstruct((*cron.Cron).Start).
    PreDestroy(func(c *cron.Cron) { <-c.Stop().Done() }).Register()

  ioc.Bean[*pgxpool.Pool]().Factory(func() *pgxpool.Pool {
    url := env.Value[string]("postgres://${db.user}:${db.password}@${db.addr}/${db.name}")
    return optional.OfCommaErr(pgxpool.New(context.Background(), url)).OrElsePanic("Unable to create connection pool")
  }).PreDestroy((*pgxpool.Pool).Close).Register()

  ioc.Bean[*http.Client]().Factory(func() *http.Client {
    return &http.Client{Transport: &http.Transport{}}
  }).ConfigurationProperties("httpClient", "component.httpClient").Register()

  ioc.Bean[*redis.Client]().Factory(func() *redis.Client {
    return redis.NewClient(env.ConfigurationProperties(&redis.Options{}, "redis", "component.redis"))
  }).PreDestroy(func(c *redis.Client) { c.Close() }).Register()

  ioc.Bean[*concurrent.Executor]().Name("publishExecutor").Factory(func() *concurrent.Executor {
    return concurrent.NewExecutor(env.Value[int]("${component.publishParallelism}"), 0)
  }).PreDestroy((*concurrent.Executor).Shutdown).Register()
}
```

## Dependencies

A typical enterprise application does not consist of a single object (or bean). Even the simplest application has a few objects that work together to present what the end-user sees as a coherent application. This next section explains how you go from defining a number of bean definitions that stand alone to a fully realized application where objects collaborate to achieve a goal.

### Dependency Injection

Dependency injection (DI) is a process whereby objects define their dependencies (that is, the other objects with which they work) only through arguments to a factory method, or properties that are set on the object instance after it is constructed or returned from a factory method. The container then injects those dependencies when it creates the bean. This process is fundamentally the inverse (hence the name, Inversion of Control) of the bean itself controlling the instantiation or location of its dependencies on its own by using direct construction of objects.

Code is cleaner with the DI principle, and decoupling is more effective when objects are provided with their dependencies. The object does not look up its dependencies and does not know the location or type of the dependencies. As a result, your services become easier to test, particularly when the dependencies are on interfaces, which allow for stub or mock implementations to be used in unit tests. Each service knows and cares only about its own dependencies when `Service A` uses `Service B` uses `Service C`.

The container binds fields marked with the `value` tag. Use `ConfigurationProperties(prefixes...)` to bind multiple fields from a common location 
in the configuration hierarchy. Properties are bound recursively by field name, following the configuration tree. Validation using the `validate` tag is performed after all configuration binding is complete, before bean initialization callbacks.

project/internal/component/ServiceA.go:

```go
type ServiceA struct {
  httpClient      *http.Client         `inject:""`
  redisClient     *redis.Client        `inject:""`
  scheduler       *cron.Cron           `inject:""`
  serviceB        *ServiceB            `inject:""`
  processors      []Processor          `inject:""`
  publishExecutor *concurrent.Executor `inject:"publishExecutor"`

  schedule string `value:"${component.schedule:0 * * * *}"`
  workDir  string `value:"${app.workDir:.}"`

  cronEntryId cron.EntryID
}

func NewServiceA() *ServiceA {
  return &ServiceA{}
}

func (this *ServiceA) PostConstruct() {
  err.Assert(os.MkdirAll(this.workDir, 0755), "Cannot create %s", this.workDir)
}

// Implements ioc.Lifecycle
func (this *ServiceA) Start() {
  this.cronEntryId = optional.OfCommaErr(this.scheduler.AddJob(this.schedule, this)).OrElsePanic("Failed to schedule ServiceA")
  slog.Info(fmt.Sprintf("Scheduled ServiceA with id %v, next run at %v", this.cronEntryId, this.scheduler.Entry(this.cronEntryId).Next))
}

// Implements ioc.Lifecycle
func (this *ServiceA) Stop() {
  this.scheduler.Remove(this.cronEntryId)
}

// Implements cron.Job
func (this *ServiceA) Run() {
  for _, processor := range this.processors {
    processor.Process()
  }
}
```

config/application.yaml:

```yaml
component:
  httpClient:
    timeout: 5s
  redis:
    DB: 1
  publishParallelism: 4
  schedule: "0 * * * *"
  workDir: ./work

httpClient: 
  timeout: 30s
  transport: 
    maxIdleConns: 10
    maxIdleConnsPerHost: 1
    idleConnTimeout: 90s

redis:
  addr: ${REDIS_ADDR}
  password: ${REDIS_PASSWORD}
  poolSize: 10
  minIdleConns: 1
  connMaxIdleTime: 5m
  dialTimeout: 5s
  readTimeout: 3s
  writeTimeout: 3s
```

The HTTP and Redis clients are configured using application-wide defaults, which can be overridden by component-specific properties.

## Bean Scopes

When you create a bean definition, you create a recipe for creating actual instances of the type defined by that bean definition. The idea that a bean definition is a recipe is important, because it means that, as with a type, you can create many object instances from a single recipe.

You can control not only the various dependencies and configuration values that are to be plugged into an object that is created from a particular bean definition but also control the scope of the objects created from a particular bean definition. This approach is powerful and flexible, because you can choose the scope of the objects you create through configuration instead of having to bake in the scope of an object at the type level. Beans can be defined to be deployed in one of a number of scopes.

| Scope     | Description                                                                              |
| --------- | ---------------------------------------------------------------------------------------- |
| singleton | (Default) Scopes a single bean definition to a single object instance for IoC container. |
| prototype | Scopes a single bean definition to any number of object instances.                       |

### The Singleton Scope

Only one shared instance of a singleton bean is managed, and all requests for beans with a name that match that bean definition result in that one specific bean instance being returned by the container.

To put it another way, when you define a bean definition and it is scoped as a singleton, the IoC container creates exactly one instance of the object defined by that bean definition. This single instance is stored in a cache of such singleton beans, and all subsequent requests and references for that named bean return the cached object.

### The Prototype Scope

The non-singleton prototype scope of bean deployment results in the creation of a new bean instance every time a request for that specific bean is made. That is, the bean is injected into another bean or you request it through an `ioc.Resolve()` method call on the container. You may want to use the prototype scope for some stateful beans but note that `PreDestroy(method)` is called for `singleton` beans only for `ioc.Close()`.

## Initialization and Destruction

Beans can participate in their initialization and destruction through callbacks explicitly registered in the bean definition or by implementing the corresponding lifecycle interfaces.

`PostConstruct(method)` is invoked after the bean has been instantiated and its dependencies have been injected. Non-lazy singleton beans are initialized during `ioc.Refresh()`. Lazy singleton beans are initialized when first required, including when another bean requests them during refresh. A lazy bean that is instantiated during refresh completes initialization before refresh finishes.

`PreDestroy(method)` is invoked during `ioc.Close()` for singleton beans, allowing them to release resources before the application shuts down.

In Go, a method expression is a function whose first argument is the receiver. This allows PostConstruct and PreDestroy to accept either a method expression of the bean type or an ordinary function receiving the bean instance. The latter makes it possible to define context-specific lifecycle callbacks directly in the bean definition, keeping reusable components independent of application-specific initialization and cleanup logic.

```go
// Method expression
.PostConstruct((*ServiceA).PostConstruct)

// Context-specific initialization
.PostConstruct(func(service *ServiceA) {
  // Configure the bean for this application
})
```

Beans implementing the `InitializingBean` interface receive the `AfterPropertiesSet()` callback after dependency injection and configuration binding have completed. If a `PostConstruct` callback is also registered, it is invoked before `AfterPropertiesSet()`.

Beans implementing the `DisposableBean` interface receive the `Destroy()` callback during `ioc.Close()`. If a `PreDestroy` callback is also registered, it is invoked before `Destroy()`. Destruction callbacks are invoked for singleton beans only.

Initialization callbacks run on the original bean instance, even when a `BeanPostProcessor` replaces the instance exposed by the container.

## Bean Post-Processors

A `BeanPostProcessor` can replace a singleton bean with another instance, such as a caching, monitoring, or security proxy.

Post-processors run before and after bean initialization, either during `ioc.Refresh()` or when a lazy bean is initialized later. They may return an updated instance or a replacement assignable to the bean's registered type.

When multiple post-processors replace the same bean, each processor receives the instance returned by the preceding processor. After `ioc.Refresh()` completes, dependency injection and providers returned by `ioc.Resolve()` expose the final bean replacement.

Only fields marked with `inject` are updated. Proxy delegate references should not use the `inject` tag when they intentionally refer to an earlier instance in the replacement chain.

## Initialization Order

Injecting a bean does not, by itself, establish an initialization dependency. Use `DependsOn` when a bean requires another bean’s initialization to have completed before its own initialization callbacks execute.

Beans are initialized in ascending order of their `Order(order)` value or `Ordered.Order()` result.

Beans with the same order are initialized in registration order. When bean definitions are registered in package `init()` functions, their registration order follows the order in which those functions execute.

`DependsOn("name")` declares an explicit initialization dependency. The container ensures that the named bean completes initialization before executing the dependent bean’s initialization callbacks. Unlike `Order(order)`, which controls the general initialization sequence, `DependsOn` establishes an initialization dependency between specific beans.

A missing named dependency or a circular `DependsOn` declaration causes bean initialization to fail.

`DependsOn` applies to lazy beans as well. When a lazy bean is instantiated after the context has been refreshed, its declared dependencies are resolved and initialized before its own initialization completes. An invalid dependency declaration causes that operation to fail.

Ordinary circular dependency injection is supported. However, circular `DependsOn` declarations cannot satisfy their initialization ordering requirements and therefore cause an error.

Use an explicit order when initialization callbacks must execute in a particular sequence. A bean may receive an injected dependency before that dependency's `PostConstruct` or `AfterPropertiesSet()` callback has executed.

## Startup and Shutdown

Beans implementing the `Lifecycle` interface participate in application startup and shutdown through their `Start()` and `Stop()` methods.

`Phase(phase)` controls the order in which lifecycle beans are started and stopped. Beans are started in ascending phase order and stopped in descending phase order.

Lifecycle beans within the same phase are started concurrently. The container waits for all beans in the current phase to complete startup before proceeding to the next phase.

Unlike `Order(order)`, which controls bean initialization order, `Phase(phase)` controls lifecycle startup and shutdown order.

## Application Runners

Beans implementing the `ApplicationRunner` interface are executed through their `Run()` method after the application context has been refreshed and all `Lifecycle` beans have started.

Application runners execute in ascending order of their `Order(order)` value or `Ordered.Order()` result. Runners with the same order execute in registration order.

Unlike `Lifecycle` beans, application runners are executed as part of `ioc.Run()` rather than `ioc.Refresh()`. All runners must complete before the `ApplicationReadyEvent` is published.

## Application Structure

A Go project may contain multiple executables that share common services and infrastructure while maintaining their own application-specific components.

Shared bean definitions can be registered in dedicated context packages and included through imports. Application-specific beans can be registered directly in the `init()` function of the executable's `main` package.

This approach keeps the `main()` function focused on application lifecycle management, while application behavior is encapsulated in container-managed beans.

### Short-Running Applications

Short-running applications, such as batch jobs, data importers, and command-line utilities, can encapsulate their application logic in beans implementing the `ApplicationRunner` interface.

cmd/importer/main.go:

```go
package main

import (
  _ "project/internal/storage/context"
  "github.com/go-beans/go/ioc"
)

func init() {
  ioc.Bean[*ImportRunner]().Factory(NewImportRunner).
    ConfigurationProperties("importer").
    Register()
}

func main() {
  ioc.Run()
  defer ioc.Close()
}
```

cmd/importer/ImportRunner.go:

```go
package main

import (
  "project/internal/storage"
  "github.com/go-log4g/core/log4g"
)

type ImportRunner struct {
  storageService *storage.StorageService `inject:""`

  // properties
  source string `validate:"notBlank"`
  ...
  
  // other fields
  ...
}

func NewImportRunner() *ImportRunner {
  return &ImportRunner{}
}

// Implements ioc.ApplicationRunner
func (this *ImportRunner) Run(args []string) {
  log4g.Info("Importing {}", this.source)
  this.storageService.Import(this.source)
}
```

config/application.yaml:

```yaml
importer:
  source: data/customers.csv
```

The shared context package registers the storage service, while the executable registers its own application runner. The factory binds and validates its configuration properties using [go-external-config](https://github.com/go-external-config/go). The container injects its dependencies and executes the runner as part of `ioc.Run()`.

After all application runners have completed, the application context is gracefully closed when `main()` returns.

### Long-Running Applications

Long-running applications, such as HTTP servers and background services, can use the Lifecycle interface to manage components that remain active throughout the application's lifetime.

The executable can register and configure its own HTTP server while reusing services registered in shared context packages.

cmd/dataservice/main.go:

```go
package main

import (
  "project/internal/customer"
  _ "project/internal/customer/context"
  "project/internal/product"
  _ "project/internal/product/context"
  "project/internal/services"
  "project/internal/grpc"
  "project/gen/dataservice/v1/dataservicev1connect"

  "connectrpc.com/connect"
  "github.com/go-beans/go/ioc"
  "github.com/go-external-config/go/env"
)

func init() {
  ioc.Bean[*services.HttpServer]().Factory(func() *services.HttpServer {
    return services.NewHttpServer(env.Value[string]("${dataservice.listen}"))
  }).PostConstruct(func(server *services.HttpServer) {
    interceptor := connect.WithInterceptors(grpc.NewErrorInterceptor())
    codec := connect.WithCodec(grpc.NewJsonCodec())
    server.Handle(dataservicev1connect.NewCustomerServiceHandler(ioc.Resolve[*customer.CustomerFacade]()(), interceptor, codec))
    server.Handle(dataservicev1connect.NewProductServiceHandler(ioc.Resolve[*product.ProductFacade]()(), interceptor, codec))
  }).EventListener((*services.HttpServer).OnContextRefreshed).
    EventListener((*services.HttpServer).OnContextClosed).
    Register()
}

func main() {
  ioc.Run()
  defer ioc.Close()
  ioc.AwaitTermination()
}
```

The `ioc.AwaitTermination()` call keeps the application running until termination is requested, after which deferred cleanup gracefully shuts down the server and releases other container-managed resources.

## Application Termination

If `ioc.AwaitTermination()` is not used, the application behaves like a batch job: `ioc.Run()` starts the context, executes application runners, publishes lifecycle events, and then the `main` function returns normally. Graceful shutdown still happens when `ioc.Close()` is deferred. `ioc.Close()` publishes `ContextClosedEvent`, stops `Lifecycle` beans, invokes destroy callbacks, and releases the global `ApplicationContext`.  
Both `ioc.Run()` and `ioc.Refresh()` automatically close the application context if startup fails. Deferred cleanup should therefore be registered after successful initialization.

```go
func main() {
  ioc.Run()
  defer ioc.Close()
}
```

For long-running applications, use `ioc.AwaitTermination()` to keep the main goroutine alive until the process receives a termination signal or the application is closed explicitly through `ioc.Exit`.

```go
func main() {
  ioc.Run()
  defer ioc.Close()
  ioc.AwaitTermination()
}
```

`ioc.Exit` gracefully closes the current ApplicationContext and terminates
the process with the specified exit code. It never returns.  
`ioc.Exit` is intended only for exceptional application-wide termination cases,
for example:

- fatal unrecoverable conditions requiring a specific process exit code
- command-line/batch applications returning operational status codes
- explicit user-triggered application termination (for example GUI "Exit")
- controlled process termination initiated by infrastructure components

## Application Lifecycle

The `ApplicationContext` manages the complete lifecycle of beans and application events.

### Startup Sequence

```text
0. Bean registration
   Bean definitions are registered in the ApplicationContext.

Refresh phase:

1. Bean instantiation
   Non-lazy singleton beans are created.

2. Aware callbacks
   BeanNameAware, ApplicationContextAware.

3. Configuration and dependency injection
   Bean properties are configured and dependencies are injected.

4. PostProcessBeforeInitialization
   Post-processors may replace bean instances.

5. PostConstruct
   The original bean receives its custom initialization callback.

6. InitializingBean.AfterPropertiesSet()
   The original bean receives its final initialization callback.

7. PostProcessAfterInitialization
   Post-processors may replace bean instances.

8. Lifecycle.Start()
   Lifecycle beans are started by phase.

9. ContextRefreshedEvent
   The context has been refreshed.

Run phase:

10. ApplicationStartedEvent
    Application has started, before runners.

11. ApplicationRunner.Run()
    Application runners are executed by order.

12a. ApplicationReadyEvent
     Application is ready to serve.

12b. ApplicationFailedEvent
     Startup failed.
```

### Shutdown Sequence

```text
13. ContextClosedEvent
    Context shutdown has been requested.

14. Lifecycle.Stop()
    Started lifecycle beans are stopped in reverse phase order.

15. PreDestroy
    Custom pre-destroy callback is invoked.

16. DisposableBean.Destroy()
    Bean receives final destroy callback.
```

## Application Events

go-beans provides support for application events and listeners.

### Built-in Application Events

| Event | Description |
| --- | --- |
| `ContextRefreshedEvent` | Published when the `ApplicationContext` is initialized or refreshed by calling `Refresh()`. At this stage, all non-lazy singleton beans are instantiated, dependencies are injected, initialization callbacks are completed, and `Lifecycle` beans are started. The context is fully initialized and ready for use. |
| `ApplicationStartedEvent` | Published when the application startup sequence begins after the context has been refreshed and before `ApplicationRunner` beans are executed. |
| `ApplicationReadyEvent` | Published after all `ApplicationRunner` beans have completed. At this stage, the application is considered ready to serve requests and report readiness. |
| `ApplicationFailedEvent` | Published when application startup fails during `ioc.Run()`, before the application context is closed. |
| `ContextStartedEvent` | Published when the `ApplicationContext` is explicitly started by calling `Start()`. Here, "started" means that all `Lifecycle` beans receive an explicit start signal. Typically, this event is used when restarting components after a previous `Stop()` call. |
| `ContextStoppedEvent` | Published when the `ApplicationContext` is explicitly stopped by calling `Stop()`. Here, "stopped" means that all started `Lifecycle` beans receive an explicit stop signal. A stopped context may later be restarted through `Start()`. |
| `ContextClosedEvent` | Published when the `ApplicationContext` is being closed by calling `Close()`. At this stage, the application shutdown sequence begins, `Lifecycle` beans are about to be stopped, and singleton beans are about to be destroyed. Once closed, the context reaches the end of its lifecycle and cannot be refreshed or restarted. |

### Listening for Application Events

Register one method (or more) using `.EventListener(...)`

```go
ioc.Bean[*ServiceA]().
  Factory(NewServiceA).
  EventListener((*ServiceA).OnApplicationReady).
  Register()
```

Method parameter type will be used to filter eligible events to pass to the consumer

```go
func (this *ServiceA) OnApplicationReady(event *ioc.ApplicationReadyEvent) {
  slog.Info("application ready")
}
```

### Publishing Custom Application Events

Any reference or value type may be used as an event.

```go
type UserCreatedEvent struct {
  UserID int64
}
```

Publisher service needs `ApplicationContext` to publish events

```go
type ServiceB struct {
  ctx *ioc.ApplicationContext
}

// Implements ApplicationContextAware
func (this *ServiceB) SetApplicationContext(ctx *ioc.ApplicationContext) {
  this.ctx = ctx
}

func (this *ServiceB) SomeMethod() {
    this.ctx.PublishEvent(&UserCreatedEvent{UserID: 123})
}
```

Consumer registration

```go
ioc.Bean[*app.ServiceA]().Factory(app.NewServiceA).
  EventListener((*app.ServiceA).OnUserCreated).
  Register()
```

Consumer service will receive _**all**_ events assignable to `*UserCreatedEvent`

```go
func (this *ServiceA) OnUserCreated(event *UserCreatedEvent) {
  ...
}
```

### Event Ordering

Application events are synchronous notifications. Application listeners are invoked according to bean ordering semantics:

- `Order(...)`
- `Ordered`

## Environment Abstraction

The `Environment` is an abstraction integrated in the container that models two key aspects of the application environment: `profiles` and `properties`.

A profile is a named, logical group of bean definitions to be registered with the container only if the given profile is active.

Properties play an important role in almost all applications and may originate from a variety of sources: properties files, system environment variables, command line parameters, and so on.

## Bean Definition Profiles

Bean definition profiles provide a mechanism in the core container that allows for registration of different beans in different environments. The word, “environment,” can mean different things to different users, and this feature can help with many use cases, including:

- Working against an in-memory datasource in development versus looking up some other datasource when in QA or production.
- Registering monitoring infrastructure only when deploying an application into a performance environment.
- Registering customized implementations of beans for customer A versus customer B deployments.

The profile string may contain a simple profile name (for example, `production`) or a logical expression combining profile names (for example, `production & us-east`). The following operators are supported in profile expressions:

- `!`: A logical NOT of the profile
- `&`: A logical AND of the profiles
- `|`: A logical OR of the profiles

If a `Component` is marked with `Profile("p1,p2")`, that bean is not registered or processed unless profiles 'p1' or 'p2' have been activated. If a given profile is prefixed with the NOT operator (`!`), the annotated element is registered only if the profile is not active. For example, given `Profile("p1,!p2")`, registration will occur if profile 'p1' is active or if profile 'p2' is not active.

You can use a `profiles.active` `Environment` property to specify which profiles are active. You can specify the property in any of the ways described [here](https://github.com/go-external-config/go). For example, you could include it in your `application.properties`, as shown in the following example:

    profiles.active=dev,hsqldb

The `profiles.active` property follows the same ordering rules as other properties. The highest `PropertySource` wins. This means that you can specify active profiles in `application.properties` and then replace them by using the command line switch.

### Programmatically Setting Profiles

You can programmatically set active profiles by calling `env.SetActiveProfiles("...")` before your application runs. This can be useful for tests to mock `Bean`s or other scenarios.

## Conditional Bean Registration

Bean definitions can be registered conditionally based on configuration properties, expressions, or the presence or absence of other beans.

Conditional registration allows applications and libraries to provide optional components, select implementations based on configuration, and supply fallback implementations when no matching bean is available.

### Configuration Conditions

`ConditionalOnProperty(name, optionalValue)` registers a bean when the specified configuration property exists or matches an expected value.

An explicit expected value requires an exact match:

```go
ioc.Bean[*SomeService]().
  ConditionalOnProperty("service.enabled", "true").
  Factory(NewSomeService).
  Register()
```

When no expected value is provided, nested properties also satisfy the condition. This supports configuration prefixes used by `env.ConfigurationProperties()`, even when the prefix itself has no direct value.

```go
ioc.Bean[*v9.Client]().ConditionalOnProperty("redis").Factory(func() *v9.Client {
  return v9.NewClient(env.ConfigurationProperties(&v9.Options{}, "redis"))
}).PreDestroy(func(c *v9.Client) { c.Close() }).Register()
```

For example, the condition matches the following configuration:

```yaml
redis:
  addr: localhost:6379
  password: secret
```

`ConditionalOnExpression(expression)` registers a bean when the specified expression evaluates to `true`. Expressions are evaluated by go-external-config through `env.Value[bool]`, using its general-purpose expression syntax rather than profile-expression syntax.

```go
ioc.Bean[*RedisService]().
  ConditionalOnExpression("${redis.enabled:false} && ${cache.enabled:true}").
  Factory(NewRedisService).
  Register()
```

### Bean Conditions

`ConditionalOnBean(type, optionalName)` registers a bean when another selected bean matches the specified type.

```go
ioc.Bean[*StorageManager]().
  ConditionalOnBean(reflect.TypeFor[Storage]()).
  Factory(NewStorageManager).
  Register()
```

`ConditionalOnMissingBean(type, optionalName)` registers a bean when no previously selected bean matches the specified type.

```go
ioc.Bean[*StorageImpl]().
  ConditionalOnMissingBean(reflect.TypeFor[Storage]()).
  Factory(NewStorageImpl).
  Register()
```

Both methods accept an optional bean name. When provided, the condition requires a match on both type and name.

Bean conditions support interface types and concrete types, using Go's type assignability rules.

### Condition Resolution

Bean definitions are evaluated during application context initialization, before bean instantiation.

- Profiles, property conditions, and expression conditions determine the initial candidates.
- Definitions without bean-dependent conditions are selected first.
- `ConditionalOnBean` conditions are evaluated repeatedly until no additional beans can be selected.
- `ConditionalOnMissingBean` conditions are then evaluated in registration order. The process repeats when new beans are selected.
- Beans selected through `ConditionalOnMissingBean` can activate other beans through `ConditionalOnBean`.
- Once a bean definition is selected, it remains selected throughout resolution.

Conditional registration does not change the original registration order of selected bean definitions.

Multiple conditions on the same definition must all be satisfied.

## Transparent startup diagnostics

`go-beans` uses Go's standard `log/slog` API. Logging levels are controlled by the application's `slog` configuration.

Enable `INFO` logging to see application context lifecycle information, including the process ID, startup time, shutdown time, and uptime.  
Enable `DEBUG` logging to see instantiated beans, including their names, types, attributes, and registration origins.  
See also [go-log4g](https://github.com/go-log4g/core).

One common concern about dependency injection frameworks is that startup failures become difficult to debug because abstraction layers hide the original cause.

`go-beans` uses `go-errr/go` to work with errors and preserve call stacks with source file names and line numbers.  
Each wrapped error contributes its own stack frames, while common frames are omitted for readability.

The stack trace below should be read in two directions:

- wrapped errors (`Caused by`) are read top-to-bottom, with the root cause at the bottom;
- call stacks (`at ...`) are read bottom-to-top, with outer callers at the bottom.

If startup fails after services have already been started, `go-beans`
gracefully stops them before the application exits.

```
D:\dev\playground>go run ./cmd/app
LOG4G INFO  Loaded configuration from config/log4g.yaml
2026-11-29 14:15:11.626 INFO  github.com/go-external-config/go/env/Environment:182 - Active profiles: prod, live
2026-11-29 14:15:11.627 INFO  github.com/go-external-config/go/env/Environment:187 - Loaded configuration from config/application.yaml
2026-11-29 14:15:11.628 INFO  github.com/go-external-config/go/env/Environment:187 - Loaded configuration from config/application-live.properties
2026-11-29 14:15:11.632 INFO  github.com/go-beans/go/ioc:61 - Starting application (PID 22716)
2026-11-29 14:15:11.633 DEBUG github.com/go-beans/go/ioc/ApplicationContext:221 - Service *github.com/go-perfstat/ioc/perfstat.PerfStatPostProcessor [singleton, BeanPostProcessor] from ../ioc.go
2026-11-29 14:15:11.633 DEBUG github.com/go-beans/go/ioc/ApplicationContext:221 - Service *bytes.Buffer 'fallbackReader1' [singleton] from main/main.go
2026-11-29 14:15:11.634 DEBUG github.com/go-beans/go/ioc/ApplicationContext:221 - Service *playground/internal/app.Service1 [singleton, Lifecycle] from main/main.go
2026-11-29 14:15:11.639 ERROR github.com/go-beans/go/ioc/ApplicationContext:636 - Application context run failed. *err.RuntimeException: Error creating bean *playground/internal/app.Service1 [singleton, Lifecycle]
        at github.com/go-beans/go/ioc.(*ApplicationContext).beanInstanceWithPath.func1 (D:/dev/go-beans/ioc/ApplicationContext.go:160)
        at github.com/go-beans/go/ioc.(*ApplicationContext).beanInstanceWithPath (D:/dev/go-beans/ioc/ApplicationContext.go:178)
        at github.com/go-beans/go/ioc.(*ApplicationContext).beanInstance (D:/dev/go-beans/ioc/ApplicationContext.go:155)
        at github.com/go-beans/go/ioc.(*ApplicationContext).orderedBeanInstances.func1 (D:/dev/go-beans/ioc/ApplicationContext.go:543)
        at github.com/go-beans/go/ioc.(*ApplicationContext).foreachBeanDefinition (D:/dev/go-beans/ioc/ApplicationContext.go:753)
        at github.com/go-beans/go/ioc.(*ApplicationContext).orderedBeanInstances (D:/dev/go-beans/ioc/ApplicationContext.go:542)
        at github.com/go-beans/go/ioc.(*ApplicationContext).initializeBeans (D:/dev/go-beans/ioc/ApplicationContext.go:354)
        at github.com/go-beans/go/ioc.(*ApplicationContext).doRefresh (D:/dev/go-beans/ioc/ApplicationContext.go:249)
        at github.com/go-beans/go/ioc.(*ApplicationContext).run (D:/dev/go-beans/ioc/ApplicationContext.go:578)
        at github.com/go-beans/go/ioc.Run (D:/dev/go-beans/ioc/ioc.go:281)
        at main.main (D:/dev/playground/cmd/app/main.go:67)
Caused by: *err.RuntimeException: Cannot bind configuration value '${db.pass}' to field 'dbPass'
        at github.com/go-external-config/go/env.BindPropertiesAny.func1.1 (D:/dev/go-external-config/env/env.go:75)
        at github.com/go-external-config/go/env.BindPropertiesAny (D:/dev/go-external-config/env/env.go:73)
        at github.com/go-beans/go/ioc.(*BeanDefinitionImpl[...]).injectDependencies (D:/dev/go-beans/ioc/BeanDefinition.go:446)
        ... 10 more
Caused by: *err.RuntimeException: Cannot get Consul property app/db/password
        at github.com/go-external-config/consul/env.(*ConsulPropertySource).getPropertyValue (D:/dev/go-external-config-consul/env/ConsulPropertySource.go:67)
        at github.com/go-external-config/consul/env.(*ConsulPropertySource).Property (D:/dev/go-external-config-consul/env/ConsulPropertySource.go:58)
        at github.com/go-external-config/go/env.(*Environment).lookupRawProperty (D:/dev/go-external-config/env/Environment.go:99)
        at github.com/go-external-config/go/env.(*ExprProcessor).Resolve (D:/dev/go-external-config/env/ExprProcessor.go:62)
        at github.com/go-jang/go/util/regex.(*PatternProcessor).OverrideResolve.func1 (D:/dev/go-jang/util/regex/PatternProcessor.go:73)
        at github.com/go-jang/go/util/regex.(*PatternProcessor).ProcessRecursive (D:/dev/go-jang/util/regex/PatternProcessor.go:47)
        at github.com/go-jang/go/util/regex.(*PatternProcessor).Process (D:/dev/go-jang/util/regex/PatternProcessor.go:24)
        at github.com/go-external-config/go/env.(*Environment).resolveRequiredPlaceholders (D:/dev/go-external-config/env/Environment.go:110)
        at github.com/go-external-config/go/env.ResolveRequiredPlaceholders (D:/dev/go-external-config/env/env.go:40)
        at github.com/go-external-config/go/env.BindPropertiesAny.func1 (D:/dev/go-external-config/env/env.go:77)
        at github.com/go-jang/go/lang/reflect.ForEachTaggedField (D:/dev/go-jang/lang/reflect/reflect.go:39)
        ... 12 more
Caused by: *url.Error: Get "http://127.0.0.1:8500/v1/kv/app/db/password"
Caused by: *net.OpError: dial tcp 127.0.0.1:8500
Caused by: *os.SyscallError: connectex
Caused by: syscall.Errno: No connection could be made because the target machine actively refused it.
2026-11-29 14:15:11.640 INFO  github.com/go-beans/go/ioc/ApplicationContext:603 - Closing application context with 3 services
2026-11-29 14:15:11.641 INFO  github.com/go-beans/go/ioc/ApplicationContext:611 - Application context closed in 1.101ms (uptime 10ms)
exit status 1
```

## Integration Testing

Integration tests use the application's IoC configuration and may replace production beans with mocks or test-specific implementations.

Use the `integration` build tag for integration-test files and the `TestIT` prefix for integration-test functions. This allows unit and integration tests to run independently.

### Test Context

Create a `package_test.go` file containing the integration-test context.

`internal/component/component_test.go`:

```go
//go:build integration
// +build integration

package component_test

import (
  "project/internal/component"
  _ "project/internal/component/context"
  "project/internal/services"
  "testing"

  "github.com/go-beans/go/ioc"
)

var service = ioc.Resolve[*component.Service]()

func init() {
  ioc.Bean[*services.ExternalClient]().Primary().Factory(NewMockExternalClient).Register()
  ioc.Bean[*services.HttpServer]().Factory(NewMockHttpServer).Register()
}

func TestMain(m *testing.M) {
  ioc.Refresh()
  defer ioc.Close()
  m.Run()
}
```

Importing the application's context package registers its beans. The test context then registers a mock `ExternalClient` with `Primary()`, making it the preferred implementation when resolving dependencies by type and registers a test-specific `HttpServer` bean.

`TestMain` initializes the container before running tests and closes it afterward.

### Integration Test

`internal/component/Service_test.go`:

```go
//go:build integration
// +build integration

package component_test

import "testing"

func TestITService(t *testing.T) {
  result := service().Execute()
  // assert result
}
```

### Running Tests

**Unit tests only:**

```bash
go test ./...
```

The `integration` build constraint excludes integration-test files.

**Integration tests only:**

```bash
go test -tags=integration -run '^TestIT' ./...
```

The build tag includes integration-test files, while the `TestIT` prefix filter excludes ordinary unit tests.

## Credits

[The IoC Container](https://docs.spring.io/spring-framework/reference/core/beans.html)

## See also

[github.com/go-external-config/go](https://github.com/go-external-config/go)  
[github.com/go-log4g](https://github.com/go-log4g/core)  
[github.com/go-errr/go](https://github.com/go-errr/go)  
