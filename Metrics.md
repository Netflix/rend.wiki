- [x] general info
- [ ] counters
- [ ] histograms
- [ ] gauges
- [ ] callback counters and gauges
- [ ] endpoint format

## Intro
The metrics package is a home grown package created during the development of Rend. There's a few reasons behind the decision to make a new package, but the primary driving force going forward is to have the freedom to maintain compatibility with the Atlas metrics system in use at Netflix. The histograms (to be described later) are an example of this.

In general, the package aims to stay out of the way as much as possible. It uses atomic operations on data as much as possible to avoid locks, though they are used in at least one place. The package gathers a variety of different metrics through package level calls (no counter structs exist) and reports all of the metrics created by the application on the HTTP endpoint `/metrics`. It is expected that the program has an HTTP server set up, which is the case for anyone exposing pprof endpoints in production. As well, if you require some namespaceing, the main method of the application should call `metrics.SetPrefix()` to se the prefix for all metrics. The data returned on the endpoint includes all system information (gc info and percentiles, memory usage, allocation statistics, etc.) as well as all metrics known to the package.

A metric is declared by using the Add* methods on the package, e.g. `metrics.AddCounter("foo", nil)`. The string passed in is recorded and a token is returned that allows you access to that same counter. The string is also the name of the metric reported from the endpoint (with the prefix attached) so it should make sense externally. The token must be used, passing in the same string to another call to `AddCounter` does not get you the same token back. The second parameter is that of type `metrics.Tags`, which is just a `map[string]string` of custom tags to append to the output of that metric. The output format of the endpoint is covered under the endpoint section.

In general, packages should just declare metrics at the file level in a big `var` block:

```go
var (
	MetricBinaryRequestHeadersParsed    = metrics.AddCounter("binary_request_headers_parsed", nil)
	MetricBinaryRequestHeadersBadMagic  = metrics.AddCounter("binary_request_headers_bad_magic", nil)
	MetricBinaryResponseHeadersParsed   = metrics.AddCounter("binary_response_headers_parsed", nil)
	MetricBinaryResponseHeadersBadMagic = metrics.AddCounter("binary_response_headers_bad_magic", nil)
)
```

The tokens from which can then be used later in the code:

```go
metrics.IncCounter(MetricBinaryRequestHeadersParsed)
```

## Types of metrics

There are several types of metrics:

* Counters (uint64 only)
* Gauges (uint64 and float64)
* Histograms (uint64 only)

Both types of gauges also have a callback version where the endpoint, while gathering metrics, will call the function given to retrieve the metric value rather than keep it internally. This supports things like the internal usage at Netflix where we need to retrieve RocksDB metrics and cannot directly update them when they change. There is also a bulk callback where the user can return slices of integer and float metrics, but the usage is more complicated because the user must properly set up the tags.