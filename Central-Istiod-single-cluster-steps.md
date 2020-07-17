1. Setup required config on remote cluster (c2) using a given ns (istio2).  Deploy the following istio operator config:

```
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  namespace: istio2
spec:
  meshConfig:
    defaultConfig:
      discoveryAddress: x.x:31236
      controlPlaneAuthPolicy: MUTUAL_TLS  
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
k create secret generic istio-kubeconfig --from-file=/Users/linsun/go/src/istio.io/testingdir/config -n istio2
```

3. Deploy istiod on control plane cluster(c1), also in the same ns (istio2):

Note: 
- base is not enabled, you need to create `istiod-service-account` in ns istio2 first.
```
k create sa istiod-service-account -n istio2
```
- for testing convenience, istiod is deployed on node port for discovery/ca (31236) and webhook (31239).  You will need to modify the service yaml accordingly
- You may generate the yaml using istioctl cmd, then deploy it:  
```
go run "${GOPATH}"/src/istio.io/istio/istioctl/cmd/istioctl/main.go manifest generate -f istiod-cluster.yaml --charts manifests > ../testingdir/istiod-cluster-deploy.yaml
```

```
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  namespace: istio2
spec:
  meshConfig:
    defaultConfig:
      discoveryAddress: x.x:31236
      controlPlaneAuthPolicy: MUTUAL_TLS  
  components:
    base:
      enabled: false
    pilot:
      enabled: true
    ingressGateways:
    - name: istio-ingressgateway
      enabled: false      
  values:
    global:
      caAddress: x.x:31236
      istioNamespace: istio2
      operatorManageWebhooks: true

    meshConfig:
      rootNamespace: istio2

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

4. You may need to restart the istio ingress gw  pod(on c2) to allow it reach running status.