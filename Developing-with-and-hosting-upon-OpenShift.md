# Developing with and hosting upon OpenShift

Istio includes a [configuration profile](https://istio.io/latest/docs/setup/additional-setup/config-profiles/) to function using OpenShift.

## Installing the open source Istio Control Plane upon OpenShift clusters

Istio provides [instructions](https://istio.io/latest/docs/setup/platform-setup/openshift/) for using OpenShift.

Istio includes an OpenShift profile.  It is not sufficient to merely `istioctl install --set profile=openshift`.  There are steps to take before and after installing that are shown in the document referenced above.

The only difference in the 1.8.0 OpenShift profile is the Istio CNI configuration.  (To understand the differences between profiles I use `sdiff <(istioctl profile dump default) <(istioctl profile dump openshift)`.)

## Installing the Istio Control Plane on OpenShift in an external configuration with non-OpenShift data plane clusters.

