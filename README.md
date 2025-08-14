# Manage Kubernetes Operators

Operator Lifecycle Manager (OLM): The operator hub provides
GUI which is called as OperatorHub.

Some operators install by default to the `openshift-operators` namespace.

## Install operators using cli

Install and update operators using OLM APIs

### Steps

    - locate the operator to install
    - decide the update channel (fast, stable), varies as per the operator
    - decide the installation mode (make it available for all namespaces or specific)
    - decide to install on existing or new namespace
    - manual or automatic updates
    - Create an operator group
    - Create namespace
    - Create the operator subscription
    - Review and test the operator installation

#### First find the available channels

```shell

  oc get packagemanifest file-integrity-operator -n openshift-marketplace -o json | jq .status.channels[].name
  "4.7"
  "release-0.1"
  "stable"
  "v1"
```

#### Install modes

```shell

  # find the install mode e.g. for stable channel
  oc get packagemanifest file-integrity-operator -n openshift-marketplace -o json | jq .status.channels[2].currentCSVDesc.installModes
  [
    {
      "supported": true,
      "type": "OwnNamespace"
    },
    {
      "supported": true,
      "type": "SingleNamespace"
    },
    {
      "supported": false,
      "type": "MultiNamespace"
    },
    {
      "supported": true,
      "type": "AllNamespaces"
    }
  ]

```

#### Description and links

```shell

  oc get packagemanifest file-integrity-operator -n openshift-marketplace -o json | jq .status.channels[2].currentCSVDesc.description
  # An operator that manages file integrity checks on nodes

  # Get the links
  oc get packagemanifest file-integrity-operator -n openshift-marketplace -o json | jq .status.channels[2].currentCSVDesc.links
  [
    {
      "name": "File Integrity Operator upstream repo",
      "url": "https://github.com/openshift/file-integrity-operator"
    },
    {
      "name": "File Integrity Operator documentation",
      "url": "https://docs.openshift.com/container-platform/latest/security/file_integrity_operator/file-integrity-operator-understanding.html"
    }
  ]

```

### Subscription Manifest

The following fields are required for the Subscription manifest (oc explain subscription)

- Channel (you find it using `oc get packagemanifests.packages.operators.coreos.com lvms-operator -n openshift-marketplace -o json | jq .status.channels[].name`)
- Name (you find it using `oc get packagemanifests.packages.operators.coreos.com lvms-operator -n openshift-marketplace -o json | jq .metadata.name`)
- Source Namespace (you find it using `oc get packagemanifests.packages.operators.coreos.com lvms-operator -n openshift-marketplace -o json | jq .status.catalogSourceNamespace`)
- Source Catalog (you find it using `oc get packagemanifests.packages.operators.coreos.com lvms-operator -n openshift-marketplace -o json | jq .status.catalogSource`)

## Installation steps

Execute the following manifest using oc create

- first: create namespace (`oc create --save-config -f fileintegrity_namespace.yaml`)
- second: create operator group (`oc create --save-config -f fileintegrity_namespace.yaml`)
- third: create subscription (`oc create --save-config -f fileintegrity_subscription.yaml`)
- fourth: check the resource is created using oc describe <nameOfTheOperator> e.g. `oc describe operator file-integrity-operator`
- fifth: check the install plan using the following command, approve it.

```shell

  oc get installplans install-5c5db -o json | jq .spec
  oc patch installplans.operators.coreos.com install-5c5db --type merge  --patch-file patch_file.yaml

```

## File Integrity Operator

Lets play with the file integrity operator.
We need to find what custom resources are available for this operator

`oc get csv file-integrity-operator.v1.3.6 -o json | jq .spec.customresourcedefinitions`

```json

  {
    "owned": [
      {
        "description": "FileIntegrity is the Schema for the fileintegrities API",
        "displayName": "File Integrity",
        "kind": "FileIntegrity",
        "name": "fileintegrities.fileintegrity.openshift.io",
        "version": "v1alpha1"
      },
      {
        "description": "FileIntegrityNodeStatus defines the status of a specific node",
        "kind": "FileIntegrityNodeStatus",
        "name": "fileintegritynodestatuses.fileintegrity.openshift.io",
        "version": "v1alpha1"
      }
    ]
  }
```

create worker-fileintegrity.yaml file and execute it is using oc create
then check if the deployment was successful.

```shell
  oc get fileintegrities.fileintegrity.openshift.io

  NAME                   AGE
  worker-fileintegrity   3m6s

  # check the status
  > oc get fileintegrities.fileintegrity.openshift.io worker-fileintegrity -o json | jq .status
  {
    "phase": "Active"
  }
```

Check if the last scan was successful

```shell

> oc get fileintegritynodestatuses.fileintegrity.openshift.io
NAME                       NODE   STATUS
worker-fileintegrity-crc   crc    Succeeded

# In the output above, it represents against which node (under NODE column) this scan
# was ran

> oc get fileintegritynodestatuses.fileintegrity.openshift.io worker-fileintegrity-crc  -o json | jq .results
[
  {
    "condition": "Succeeded",
    "lastProbeTime": "2025-08-14T12:12:23Z"
  }
]

```

### Lets modify

Now lets modify one of the file on the node

```shell

  oc debug node/crc
  echo '# file integrity check' >> host/etc/resolv.conf

  # so we modified something on the node, lets check what was modified, run
  oc get fileintegritynodestatuses.fileintegrity.openshift.io worker-fileintegrity-crc -o json | jq .results

  [
    {
      "condition": "Succeeded",
      "lastProbeTime": "2025-08-14T13:59:59Z" # when did it last worked
    },
    {
      "condition": "Failed",
      "filesChanged": 1,
      "lastProbeTime": "2025-08-14T14:03:46Z",
      "resultConfigMapName": "aide-worker-fileintegrity-crc-failed", # this is cm, where you get all details
      "resultConfigMapNamespace": "openshift-file-integrity"
    }
  ]
  oc describe cm aide-worker-fileintegrity-crc-failed
```

### Why did the File integrity failed?

To find which files are tracked by FileIntegrity operator using

oc describe cm/worker-fileintegrity or oc extract cm/worker-fileintegrity --keys=aide.conf
then in the aide.conf file you can see which files/paths are tracked

```shell
oc get events --field-selector reason=NodeIntegrityStatus
LAST SEEN   TYPE      REASON                OBJECT                               MESSAGE
4h38m       Normal    NodeIntegrityStatus   fileintegrity/worker-fileintegrity   no changes to node crc
169m        Normal    NodeIntegrityStatus   fileintegrity/worker-fileintegrity   no changes to node crc
155m        Warning   NodeIntegrityStatus   fileintegrity/worker-fileintegrity   node crc has changed! a:0,c:1,r:0 log:openshift-file-integrity/aide-worker-fileintegrity-crc-failed
79m         Normal    NodeIntegrityStatus   fileintegrity/worker-fileintegrity   no changes to node crc
54m         Warning   NodeIntegrityStatus   fileintegrity/worker-fileintegrity   node crc has changed! a:0,c:1,r:0 log:openshift-file-integrity/aide-worker-fileintegrity-crc-failed
```

## Reference

[understanding-file-integrity-operator](https://docs.redhat.com/en/documentation/openshift_container_platform/4.10/html/security_and_compliance/file-integrity-operator#understanding-file-integrity-operator)
