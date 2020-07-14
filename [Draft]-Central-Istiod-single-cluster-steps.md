1. Setup required config on remote cluster (c2).  Deploy the following istio operator config:

```
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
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
      caAddress: xx:31236

    istiodRemote:
      injectionURL: https://xx:31239/inject

    base:
      validationURL: https://xx:31239/validate

    telemetry:
      enabled: true
      v1:
        enabled: false
      v2:
        enabled: true
```


2. Create c2's kube config as secret on control plane cluster(c1), e.g.

```
k create secret generic remote-kube-config --from-file=/Users/linsun/go/src/istio.io/testingdir/config --from-file=/Users/linsun/go/src/istio.io/testingdir/ca-aaa00-linistio10.pem -n istio-system
```

3. Deploy istiod on control plane cluster(c1):

```
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    defaultConfig:
      discoveryAddress: xx:31236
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
      caAddress: xx:31236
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

