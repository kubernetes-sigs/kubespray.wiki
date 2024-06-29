# Kubespray CI cluster 
## Intro
The CI cluster is sponsored by [CNCF](https://cncf.io), [Equinix](https://equinix.com) and [elastx](https://elastx.se).

The kubernetes cluster is hosted on Equinix bare-metal [equinix](https://auth.equinix.com/), previously known as Packet. 

## Accessing the cluster
#### Join the github.com/kubespray
Request an invite to the [github.com/kubespray](https://github.com/kubespray) organization and its [kubespray](https://github.com/orgs/kubespray/teams/kubespray) or [kubespray-ci-admin](https://github.com/orgs/kubespray/teams/kubespray-ci-admin) teams. 
#### Kubectl/Kubernetes API token 
The cluster is configured with OIDC and the roles are mapped to GitHub teams.
 
Tokens can be requested via: https://k8s-auth.kubespray.com

Follow the k8s-auth instructions to configure Kubectl

## Managing cluster applications
[WIP]
