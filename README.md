# VM networking on OpenShift Virtualization with OVN-Kubernetes

This repository holds nine guides on choosing and building networks for virtual machines in OpenShift Virtualization on IBM Cloud VPC, with 30 example manifests and the record of the tests that were run on them. The guides cover the network types (Layer 2, Layer 3 and localnet, as a UDN or a CUDN), IP address management, connecting a VM to a VPC subnet, restricting traffic, reaching VMs from outside, comparing traffic behaviour, and troubleshooting.

This is not an IBM product. It is not supported by IBM or by Red Hat.

## Status

The guides and manifests are complete for the networks they describe. The manifests were tested on one lab cluster: a three-node OpenShift 4.20 cluster with OpenShift Virtualization 4.20 on IBM Cloud VPC bare metal servers. The test record shows which manifests were run and which were not. A manifest with no recorded result is untested. Behaviour may differ on other OpenShift versions.

## What is here

- `docs/guides/`: the nine guides, starting at `docs/guides/README.md`, and their diagrams as draw.io SVG files.
- `examples/`: 30 manifests, one for each pattern. Each file starts with a header that says what it builds, how to apply it and what was recorded.
- `vm_test.md` and `vm_test_results.csv`: the test record.

## Requirements

- An OpenShift 4.20 cluster with OpenShift Virtualization, and `oc` signed in as a cluster administrator.
- For the VPC examples: an IBM Cloud VPC with bare metal workers, the IBM Cloud CLI with the VPC plug-in, and the NMState operator.
- Some examples also need the MetalLB operator, the Migration Toolkit for Virtualization or `virtctl`. The header of each manifest names what it needs.

## Use

Read the guides in order, or start from `docs/guides/09-find-the-manifest-for-each-example.md` to find the manifest for a pattern. Replace the placeholders in a manifest's header and body (names such as `example-vpc`, `example-node-0.example.internal` and the `10.68.101.0/24` subnet are examples), then apply it:

```
oc apply -f examples/21-localnet-vpc-dhcp.yaml
```

The cloud-init passwords in the manifests (`testpass123`) are dummy values for short-lived test VMs. Change them before you use a manifest for anything else.

## Read online

The guides are published as web pages at https://www.commsology.com/guides/ovn-networking/

## Contributions

This repository is published from a private source repository, and each publish replaces its files. Pull requests and issues are not accepted here. To contact the author, use the contact details on <https://www.commsology.com>.

## Licence

Apache License 2.0. See `LICENSE`.
