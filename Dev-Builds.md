# Dev Release Information

> Dev releases aren't meant for general consumption

Releases are published to https://gcsweb.istio.io/gcs/istio-build/dev/.  Each commit triggers a new build and a new dev release.

Each commit triggers a new build which is published.  To find the latest commits for each release the following format is used: `https://storage.googleapis.com/istio-build/dev/<release-dev>.`

Pointers to the latest commits are here:
* Latest master commit: https://storage.googleapis.com/istio-build/dev/latest
* Latest 1.6 commit: https://storage.googleapis.com/istio-build/dev/1.6-dev
* Latest 1.7 commit: https://storage.googleapis.com/istio-build/dev/1.7-dev
* Latest 1.8 commit: https://storage.googleapis.com/istio-build/dev/1.8-dev
* Latest 1.9 commit: https://storage.googleapis.com/istio-build/dev/1.9-dev
* Latest 1.10 commit: https://storage.googleapis.com/istio-build/dev/1.10-dev
* Latest 1.11 commit: https://storage.googleapis.com/istio-build/dev/1.11-dev
* Latest 1.12 commit: https://storage.googleapis.com/istio-build/dev/1.12-dev
* Latest 1.13 commit: https://storage.googleapis.com/istio-build/dev/1.13-dev
* Latest 1.14 commit: https://storage.googleapis.com/istio-build/dev/1.14-dev
* Latest 1.15 commit: https://storage.googleapis.com/istio-build/dev/1.15-dev
* Latest 1.16 commit: https://storage.googleapis.com/istio-build/dev/1.16-dev
* Latest 1.17 commit: https://storage.googleapis.com/istio-build/dev/1.17-dev
* Latest 1.18 commit: https://storage.googleapis.com/istio-build/dev/1.18-dev



These build point to docker images published at gcr.io/istio-testing. The tag will match the builds above, as well as pointers to the latest commit like `latest`.

To install the latest build using istioctl, run:

```
TAG=$(curl https://storage.googleapis.com/istio-build/dev/latest)
# on Linux
wget https://storage.googleapis.com/istio-build/dev/$TAG/istioctl-$TAG-linux-amd64.tar.gz
# on macOS
wget https://storage.googleapis.com/istio-build/dev/$TAG/istioctl-$TAG-osx.tar.gz
# on Windows
wget https://storage.googleapis.com/istio-build/dev/$TAG/istioctl-$TAG-win.zip

tar -xvf istioctl-$TAG-linux-amd64.tar.gz
./istioctl install --set tag=$TAG --set hub=gcr.io/istio-testing
```