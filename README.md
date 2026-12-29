# spot-multi-vm

Three Linux VMs on one network, and a reference for spots with several VMs: every field of
[`spot.yaml`](spot.yaml) is explained there.

| VM | CPUs | Memory | Address ends in |
|---|---|---|---|
| `node1` | 2 | 2 GiB | `.10` |
| `node2` | 1 | 1 GiB | `.11` |
| `node3` | 1 | 1 GiB | `.12` |

They reach each other and the internet, and nothing else at home.

```bash
wheels spot start multi-vm                     # a session called multi-vm-00
wheels spot status multi-vm-00                 # the addresses of the VMs
wheels spot shell multi-vm-00                  # into node1; sudo works
wheels spot shell multi-vm-00 --vm node2       # into another one
wheels spot pause multi-vm-00                  # frees the memory; start brings it back
wheels spot destroy multi-vm-00
```

Between the VMs, use the addresses that `status` shows.

To make a spot of your own, copy `spot.yaml` into a folder called `spot-<name>`, change
`metadata.name` to that name, and check it with `wheels spot check ./spot-<name>`. See
[wheels](https://github.com/wheels-labs/wheels) for how to set it up.
