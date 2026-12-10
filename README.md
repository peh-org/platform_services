# platform_services
Platform Services

## About
- Deploy services needed for Platform
    - base (Namespaces, StorageClass, ClusterSecretStore)
    - istio (istio-base, istiod, istio-ingress)
    - openbao
    - ExternalSecretsOperator
    - Secrets (create k8s resources)
    - Gatekeeper
    - cert-manager
    - CloudNative-PG Postgres
    - Keycloak

## Istio (via Helm)
- Istio Base
- Istiod
- Istio Ingress

## OpenBao and ESO
- Store secrets in OpenBao server
- ESO extracts and injects secrets into cluster

## Postgres
- Installed via CloudNative-PG Operator
- Using local storage

## Keycloak (NOT Keycloak Operator)
- Installed via HelmRelease
- Uses postgres db