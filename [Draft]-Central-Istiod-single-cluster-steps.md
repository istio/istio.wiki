1. Setup required config on remote cluster (c2) using a given ns (istio2).  Deploy the following istio operator config:

```
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  namespace: istio2
spec:
  components:
    base:
      enabled: true
    pilot:
      enabled: false
    istiodRemote:
      enabled: true
    ingressGateways:
    - name: istio-ingressgateway
      enabled: true

  addonComponents:
    prometheus:
      enabled: false
  values:
    global:
      caAddress: x.x:31236
      istioNamespace: istio2

    meshConfig:
      rootNamespace: istio2

    istiodRemote:
      injectionURL: https://x.x:31239/inject

    base:
      validationURL: https://x.x:31239/validate

    telemetry:
      enabled: false
      v1:
        enabled: false
      v2:
        enabled: false
```


2. Create c2's kube config as secret on control plane cluster(c1), e.g.

```
k create secret generic istio-kubeconfig --from-file=/Users/linsun/go/src/istio.io/testingdir/config --from-file=/Users/linsun/go/src/istio.io/testingdir/ca-aaa00-linistio10.pem -n istio-system
```

3. Deploy istiod on control plane cluster(c1):

```
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    defaultConfig:
      discoveryAddress: x.x:31236
      controlPlaneAuthPolicy: MUTUAL_TLS  
  components:
    base:
      enabled: true
    pilot:
      enabled: true
    ingressGateways:
    - name: istio-ingressgateway
      enabled: false      
  values:
    global:
      caAddress: x.x:31236
    telemetry:
      enabled: false
      v1:
        enabled: false
      v2:
        enabled: false
        metadataExchange: {}
        prometheus:
          enabled: false
```

