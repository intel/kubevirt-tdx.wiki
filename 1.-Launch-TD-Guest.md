## Activate TDX feature gate

By default KubeVirt is not support TD Guest, it's not mature enough to be enabled by default.

This feature needs to be activated in kubevirt CRD manually.

```
kubectl edit kubevirt -n kubevirt
```

```yaml
    ...
    spec:
      configuration:
        developerConfiguration:
          featureGates:
            - WorkloadEncryptionTDX
```

## Running a TDX Guest 

**Note:** The provided pre-built image is only for validation TDX functionality.

* Custom Ephemeral Storage: [ContainerDisk](https://kubevirt.io/user-guide/virtual_machines/disks_and_volumes/#containerdisk)
* Custom Persistent Volume: [Containerized Data Importer](https://kubevirt.io/user-guide/operations/containerized_data_importer/)

```bash
kubectl create -f vmi-ubuntu-td.yaml
```

After deployment, the status of VMI could be check by `kubectl`

```bash
kubectl get vmi
```

```console
NAME            AGE   PHASE     IP              NODENAME       READY                                                                                                    
vmi-ubuntu-td   36s   Running   172.10.13.190   css-spr-prc1   True 
```

When the status of vmi changes to **True**, it's time to login. 

The account/password for the template ubuntu image is root/123456.

- virtctl
```bash
# console mode
./virtctl console vmi-ubuntu-td

# ssh mode
./virtctl ssh root@vmi-ubuntu-td
```

## Check if tdx enabled

Run the following command in the TD guest.
```bash
dmesg | grep -i tdx
```
If the dmesg not contains such message, means TDX is not enabled.
```console
[    0.000000] tdx: Guest detected
```