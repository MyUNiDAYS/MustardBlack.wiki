
# Error Handling

In the registry of each application there's a line like this:

```C#
container.Register<IDefaultErrorHandler, ErrorHandler>(Lifecycle.HttpContextOrThreadLocal);
````

`IDefaultErrorHandler` defines the handler within the application which is capable of handling common error conditions.

When faced with an error condition in a Handler or other pre-handler-execution pipelineoperator, you normally want to return an appropriate ErrorResult. Throwing an exception is an anti-pattern.

```C#
return ErrorResult.NotFound();
```

This will trigger the `NotFound` method in the default error handler to be executed