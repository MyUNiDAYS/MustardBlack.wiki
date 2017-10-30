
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


# Status Codes

To return a non-200 status code, set it on the `IResult` you're returning. You almost never need to talk directly to `IResponse`:

```C#
var result = View("foo");
result.StatusCode = 418;
return result;
```

# Cache-control

To return cache control headers, set them on the `IResult`:


```C#
var result = View("foo");
result.CachePolicy = CachePolicy.Private;
result.CacheRevalidation = HttpCacheRevalidation.AllCaches;
result.Expires = DateTime.UtcNow.AddDays(1);
```