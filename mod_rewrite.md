MustardBlack supported a subset of mod_rewrite syntax, providing an easy and familiar DSL for writing redirect rules, typically for legacy/moved paths.

# Usage
## RewriteCond

`RewriteCond <test-string> <pattern> [flag1,flag2]`

`test-string` can take any of the following values:

* `%{http_host}` and/or `%{http:host}` - the hostname from the requested url, e.g. `www.mydomain.com`
* `%{request_uri}` the path from the requested url, e.g. `path/to/thing` - Note there is no leading slash
* `%{query_string}` the querystring from the requested url, e.g. `?foo=bar`

`<pattern>` is a .NET regex to match against the test-string

Valid values for `[flags]` are

* `nc` and/or `nocase` - makes the <pattern> case insensitive