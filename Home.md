Welcome to the kubevirt-tdx wiki!

**_This wiki focuses on the specific usage change of TDX. The operations that are not mentioned in this wiki, please follow the [Kubevirt Official Doc](https://kubevirt.io/user-guide/operations/installation/)_**

# Overview

**KubeVirt** is a virtual machine management add-on for Kubernetes. The aim is to provide a common ground for virtualization solutions on top of Kubernetes.

**KubeVirt-TDX** is based on Kubevirt and add the new feature to support Intel TDX.

<img width="800" alt="image" src="https://github.com/intel/kubevirt-tdx/assets/90233733/3f0dc373-3bb0-4a5b-83b6-d2817d1b74b7">


## Build
Currently, KubeVirt-TDX doesn't provide any pre-built container images of KubeVirt component. Please set up your own Linux TDX repo, and then run `make rpm-deps` to generate corresponding dependencies.

## Current limitations

- TDVMs do not support live-migration.
- TDVMs cannot be rebooted from within using `reboot`, `shutdown -r now`, etc. A reboot must be done by shutting down the VM and starting it again.