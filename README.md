# Harvester-csi-driver-lvm

Harvester-CSI-Driver-LVM is derived from [metal-stack/csi-driver-lvm](https://github.com/metal-stack/csi-driver-lvm).

## Introduction

Harvester-CSI-Driver-LVM utilizes local storage to provide persistent storage for workloads (Usually VM workloads). It will make the VM unable to be migrated to other nodes, but it can provide better performance.

Before you use it, you should have the pre-established Volume Group (VG) on that node. The VG name will be specified in the StorageClass.

Use `volumeBindingMode: Immediate` for LVM StorageClasses. Each StorageClass
already pins a single node through `allowedTopologies`, so
`WaitForFirstConsumer` gains nothing, and it blocks Harvester flows that wait
for a PVC to bind before starting the VM, such as restoring a VM snapshot to
the existing VM ([harvester/harvester#10665](https://github.com/harvester/harvester/issues/10665)).

The Harvester-CSI-Driver-LVM provides the following features:
- OnDemand Creation of Logical Volume (LV).
- Support LVM type Striped and DM-Thin.
- Support for Raw Block Volume.
- Support Volume Expansion.
- Support Volume Snapshot.
- Support Volume Clone.

**NOTE**: The Snapshot/Clone feature only works on the same nodes. Clone works for different Volume Groups.

When the first `dm-thin` volume is provisioned in a volume group, the driver
creates a `<vg-name>-thinpool` thin pool using 90% of the free extents, a 512
KiB chunk size, 16 GiB of metadata, and an enabled volume-group metadata spare.
Existing thin pools are used as-is and are not modified by the driver.

Controller-side LVM work runs in short-lived helper pods. The chart limits
active helpers per node and volume group, including helpers retained after a
timed-out CSI request. Ordinary operations use a `3m` command timeout and a
`3m30s` helper pod deadline. Initial thin-pool creation uses a longer `15m`
command timeout and an `18m` helper pod deadline. The provisioner uses a `4m`
CSI timeout; slow dm-thin helpers are retained and reused by later retries.

## Installation ##

You can use Helm to install the Harvester-CSI-Driver-LVM by remote repo or local helm chart files.

1. Install the Harvester-CSI-Driver-LVM locally:

```
$ git clone https://github.com/harvester/csi-driver-lvm.git
$ cd csi-driver-lvm/deploy
$ helm install harvester-lvm-csi-driver charts/ -n harvester-system
```

2. Install the Harvester-CSI-Driver-LVM by remote repo:

```
$ helm repo add harvester https://charts.harvesterhci.io
$ helm install harvester/harvester-lvm-csi-driver -n harvester-system
```

After the installation, you can check the status of the following pods:
```
$ kubectl get pods -A |grep harvester-csi-driver-lvm
harvester-system                  harvester-csi-driver-lvm-controller-0                   4/4     Running     0               3h2m
harvester-system                  harvester-csi-driver-lvm-plugin-ctlgp                   3/3     Running     1 (14h ago)     14h
harvester-system                  harvester-csi-driver-lvm-plugin-qxxqs                   3/3     Running     1 (14h ago)     14h
harvester-system                  harvester-csi-driver-lvm-plugin-xktx2                   3/3     Running     0               14h
```

The CSI driver will be installed in the `harvester-system` namespace and provision to each node.

After installation, you can refer to the `examples` directory for some example CRDs for usage.

### Todo ###

* Implement the unittest
* Implement the webhook for the validation

### HowTo Build

```
$ make
```

The above command will execute the validation and build the target Image.
You can define your REPO and TAG with ENV `REPO` and `TAG`.
