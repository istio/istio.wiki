This document helps you get started using the Istio code base.
If you follow this guide and find some problem, please take
a few minutes to update this page.

- [Setting up environment variables](#setting-up-the-environment-variables)
- [Building the code](#building-the-code)
- [Run the code](#run-the-code)
- [Building and pushing the containers](#building-and-pushing-the-containers)
- [Building and pushing a specific container](#building-and-pushing-a-container)
- [Cleaning outputs](#cleaning-outputs)
- [Debug an Istio container with Delve](#debug-an-istio-container-with-delve)
- [Running tests](#running-tests)
- [Health of tests](#health-of-tests)
- [Getting coverage numbers](#getting-coverage-numbers)
- [Auto-formatting source code](#auto-formatting-source-code)
- [Running the linters](#running-the-linters)
- [Running race detection tests](#running-race-detection-tests)
- [Adding dependencies](#adding-dependencies)
- [About testing](#about-testing)


## Cloning the code

You will need to clone the main `istio` repo to `$GOPATH/src/istio.io/istio` for
the below commands to work correctly.

## Setting up environment variables

Set up your HUB, TAG, and ISTIO. These environment variables are typically added to your `~/.profile`:

```shell
# This defines the docker hub to use when running integration tests and building docker images
# eg: HUB="docker.io/istio", HUB="gcr.io/istio-testing"
export HUB="docker.io/$USER"

# This defines the docker tag to use when running integration tests and
# building docker images to be your user id. You may also set this variable
# this to any other legitimate docker tag.
export TAG=$USER

# This defines a shortcut to change directories to $HOME/istio.io
export ISTIO=$GOPATH/src/istio.io/istio
```

## Building the code

To build all components, such as Pilot, Mixer, and Citadel and Galley for your host architecture, go to
the source root and run:

```bash
make build
```

This build command figures out what it needs to do and does not need any
input from you.

To build those components with debugger information so that a debugger such as
[Delve](https://github.com/go-delve/delve) can be used to debug them, run

```bash
make DEBUG=1 build
```

## Building and pushing the containers

Build the containers in your local docker cache:

```bash
make docker
```

To build the containers with the debugger information so that they can be
debugged with a debugger such as [Delve](https://github.com/go-delve/delve), run

```bash
make DEBUG=1 docker
```

Push the containers to your registry:

This may be needed if your Kubernetes environment does not have access to the images you built locally.

```bash
make docker.push
```

## Run the code

In order to install Istio built from the previous step, execute the following command.

```go
go run ./istioctl/cmd/istioctl install --set hub=$HUB --set tag=$TAG
```

## Building and pushing a specific container.

If you want to make a local change and test some component, say Pilot, you
could run: `make push.docker.pilot`

## Cleaning outputs

You can delete any build artifacts with:

```bash
make clean
```

You can deleted you installed Istio environment using (you might need to add an `x` after install):

```bash
go run ./istioctl/cmd/istioctl install uninstall --purge
```

## Debug an Istio container with Delve

To debug an Istio container with Delve in a Kubernetes environment:

* Locate the Kubernetes node on which your container is running.
* Make sure that the node has Go tool installed as described in above.
* Make sure the node has [Delve installed](https://github.com/go-delve/delve/tree/master/Documentation/installation).
* Clone the Istio repo from which your debuggable executables
   have been built onto the node.
* Log on to the node and find out the process id that you'd like to debug. For
   example, if you want to debug Pilot, the process name is pilot-discovery.
   Issue command ```ps -ef | grep pilot-discovery``` to find the process id.
* Issue the command ```sudo dlv attach <pilot-pid>``` to start the debug
   session.

You may find this [Delve tutorial](http://blog.ralch.com/tutorial/golang-debug-with-delve/) is useful.

Alternatively, you can use [Squash](https://github.com/solo-io/squash) with
Delve to debug your container. You may need to modify the Istio Dockerfile to
use a base image such as alpine (versus scratch in Pilot Dockerfiles). One of
the benefits of using Squash is that you don't need to install Go tool and Delve
on every Kubernetes nodes.

## Running tests

You can run all the available unit tests with:

```bash
make test
```

Or for a single test:

```bash
go test ./pilot/pkg/networking/core/v1alpha3/ -v
```

For information about running non-unit tests, see:
* [Running integration tests](https://github.com/istio/istio/blob/master/tests/integration/README.md#running-tests)


## Health of tests

You can watch the health of different tests at https://testgrid.k8s.io/istio_istio_postsubmit. 

## Getting coverage numbers

You can get the current unit test coverage numbers on your local repo by going to the top of the repo and entering:

```bash
make coverage
```

## Auto-formatting source code

You can automatically format the source code to follow our conventions by going to the
top of the repo and entering:

```bash
make format
```

## Running the linters

You can run all the linters we require on your local repo by going to the top of the repo and entering:

```bash
make lint
```

## Race detection tests

You can run the test suite using the Go race detection tools using:

```bash
make racetest
```

## Adding dependencies

Please see [the Dependency FAQ](https://github.com/istio/istio/wiki/Dependency-FAQ#how-do-i-add--change-a-dependency)

## About testing

Before sending pull requests you should at least make sure your changes have
passed both unit and integration tests. We only merge pull requests when
**all** tests are passing.

- Unit tests should be fully hermetic
  - Only access resources in the test binary.
- All packages and any significant files require unit tests.
- Unit tests are written using the standard Go testing package.
- The preferred method of testing multiple scenarios or input is
  [table driven testing](https://github.com/golang/go/wiki/TableDrivenTests)
- Concurrent unit test runs must pass.
