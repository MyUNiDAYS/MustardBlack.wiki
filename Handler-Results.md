
# Result Types

There are many types of `IResult`, the most common being `ViewResult`, `JsonResult` and `RedirectResult`.

`ViewResults` are best created using the `Handler.View()` method.

`RedirectResults` are best created using the static methods on `RedirectResult`, e.g.:

```C#
RedirectResult.SeeOther("/elsewhere");
```

`JsonResults` are best created using its constructor, e.g.

```C#
new JsonResult(new { foo = "bar" });
```