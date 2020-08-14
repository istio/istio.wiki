When writing integration tests it's important to keep in mind:

- These are run for every PR - long test times can hurt the developer experience. 
- Features should work in different environments. 
- We want to track which features are covered, use feature labels. 
- Avoid flakiness - utilize retries to make sure your tests pass consistently. False negatives can slow down development across all PRs. 

## Keeping test times low

### Avoid Creating Suites

If possible, add your test to an existing suite. Creating a new suite means we have to teardown and redeploy Istio. 

### Re-use echos

Spinning up services for tests is one of the slower pieces of writing a test. Wherever possible, keep this setup in your suite's `Setup` to avoid long test times. 

```go
var (
   a, b echo.Instance
)

func TestMain(m *testing.M) {
  framework.
  NewSuite(m).
  Setup(istio.Setup(nil, nil)).
  Setup(func(ctx resource.Context) (err error) {
     echoboot.NewBuilder(ctx).
       With(&a, cfgA).
       With(&b, cfgB).
       Build()
  })
}

func TestFeatureA(t *testing.T) {
    framework.
      NewTest(t).
      Run(func(ctx framework.TestContext) {
        ctx.Config().ApplyYAMLOrFail(...)
        defer ctx.Config().DeleteYAMLOrFail(...) // make sure to cleanup test-specific config
        /* test the config on the existing echo services instead of creating/deleting new ones just for this test */
      })
}
```

## Support all Environments (Multi-cluster, Multi-network, etc.)

The test framework supports running with a variable number of clusters with different control-plane and network topologies. Thesee environmental concerns are configured outside the tests themselves. New tests should take this into account and support running and exercising the environment they're running in. Currently, there are plenty of existing tests don't follow this and are skipped using `RequireSingleCluster` or other mechanisms. In the future, we should avoid this to make sure features work everywhere. 

Supporting multicluster requires:
- Avoiding `RequireSingleCluster` or `RequireMaxClusters` on the suite/test.
- Deploying services in all clusters from the environment. (using [ctx.Clusters()](https://godoc.org/istio.io/istio/pkg/test/framework/resource#Context.Clusters) from the test context)
- Ensuring all interactions between services are tested between every pair of clusters. 
- Use [ParsedResponse](https://godoc.org/istio.io/istio/pkg/test/echo/client#ParsedResponse) from echo calls to investigate where traffic actually went. 

*Setup echos in all clusters:*
```go
func TestMain(m *testing.M) {
  framework.
  NewSuite(m).
  Setup(istio.Setup(nil, nil)).
  Setup(func(ctx resource.Context) (err error) {
     builder := echoboot.NewBuilder(ctx)
     for _, c := ctx.Clusters() {
       builder.
         With(nil, echo.Config{Service: "a", Cluster: a}).
         With(nil, echo.Config{Service: "b", Cluster: b}).
         With(nil, echo.Config{Service: fmt.Sprintf("c-%d", c.Index()), Cluster: c})
     }
     echos, _ := builder.Build()
     // package-level echos!
     a = echos.Match(echo.Service("a"))
     b = echos.Match(echo.Service("b"))
     c = echos.Match(echo.ServicePrefix("c-"))
  })
}
```

*Test cross-cluster reachability with service that is the same across clusters:*
```go
func TestCrossClusterLoadBalancing(t *testing.T) {
  framework.NewTest(t).Run(func(ctx framework.TestContext) {
    // loop through the source services
    for _, a := a {
    a := a
    t.NewSubtest(a.Config().Cluster.Name()).Run(func(ctx framework.TestContext) {
      // we only need to target b[0]; all `b` services should be hit since they have the same name
      // set Count to something proportional to the number of possible targets to give load-balancing a chance to work
      res := a.CallOrFail(ctx, echo.CallOptions{Target: b[0], Count: 2*len(b)})
      // ensure 100% success
      res.CheckOKOrFail(ctx)
      // verify we reached all instances by using ParsedResponse
      clusterHits := map[string]int{}
      for _, r := range responses {
          clusterHits[r.Cluster]++
      }
      if len(hits) < targetCount {
        ctx.Fatal("did not hit all clsuters")
      }
    })
  })
}
```

*Test cross-cluster reachability with services that are unique per cluster:*
```go
func TestCrossClusterLoadBalancing(t *testing.T) {
    framework.NewTest(t).Run(func(ctx framework.TestContext) {
      // loop through the all sources and destinations
      for _, a := range a {
        for _, c := range c {
          a, c := a, c
          t.NewSubtest(a.Config().Cluster.Name()).Run(func(ctx framework.TestContext) {
            // no need to set Count or verify that responses went to all instances
            a.CallOrFail(ctx, echo.CallOptions{Target: c}).CheckOKOrFail(ctx)
          })
        }
      }
    })
}
```

## Taking Advantage of the Framework

### Use `framework.TestContext` over `*testing.T`

Wherever possible, use the Istio test framework for tasks like creating subtests or marking tests as failed. Failure to do so can break assumptions about when things are cleaned up or cause a test to miss out on valuable features of the test framework, like context dumping. 

```go
// bad
t.Run("subtest", func(t *testing.T) {...})
// good
ctx.NewSubtest("subtest").Run(func(ctx framework.TestContext) {...})
```

### Proper Cleanup - use `WhenDone`/`CleanupOrFail` over `defer`

The test framework will dump the current state of pods, proxies and logs on test failures. To take full advantage of this, avoid cleaning up resources with `defer` statements and prefer `ctx.WhenDone`. This will cause the cleanup to execute after the framework has a chance to dump the current state of things. 

> NOTE: `WhenDone` will not be skipped by `--istio.test.nocleanup`. `ctx.Cleanup` or `ctx.CleanupOrFail` should be used for cleanup that can be safely skipped without affecting other tests. 

```go
// bad - the config will be removed before we have a chance to dump config; you'll be missing out on valuable debug info
ctx.Config().ApplyYamlOrFail(ctx, ns, cfg...)
defer ctx.Config().DeleteYamlOrFail(ctx, ns, cfg...)

// good - we will dump the logs, proxy configs, and pods before we start removing the config under test
ctx.Config().ApplyYamlOrFail(ctx, ns, cfg...)
ctx.WhenDone(func() error {
  return ctx.Config().DeleteYAML(ns, cfg...)
})
```