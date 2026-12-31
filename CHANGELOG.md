# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [1.5.2](https://github.com/tonylea/ansible-role-k3s/compare/v1.5.1...v1.5.2) (2026-12-31)

### Bug Fixes

* stop a dry run skipping package tasks on a node without python3-apt ([816e9a3](https://github.com/tonylea/ansible-role-k3s/commit/816e9a34af1a63284f684d1c93cfa5cc7f0c076e))

## [1.5.1](https://github.com/tonylea/ansible-role-k3s/compare/v1.5.0...v1.5.1) (2026-12-31)

### Bug Fixes

* let a dry run finish on a node the real run hasn't built yet ([035c1cb](https://github.com/tonylea/ansible-role-k3s/commit/035c1cbd444e5fd4b2a8dd0312bb892da9d935cf))
* let a dry run skip apt where python3-apt isn't installed yet ([f401840](https://github.com/tonylea/ansible-role-k3s/commit/f401840822f9c11fcb8050fe47864ad78c522248))
* let a dry run skip firewall and bridge settings a fresh node lacks ([2650ae8](https://github.com/tonylea/ansible-role-k3s/commit/2650ae83b428b3b468333e1cd2f14d06de431b9f))
* refresh the package lists before every install, and name the dry-run state for what it is ([385ec4e](https://github.com/tonylea/ansible-role-k3s/commit/385ec4eb77b57463ac8a6ca173b4c29171ed3bbe))
* refresh the package lists in a dry run so a fresh host can find its packages ([73b2d32](https://github.com/tonylea/ansible-role-k3s/commit/73b2d32f676105f00d7bce952543e1a9d4ea2372))

### Documentation

* describe the dry run before converge in the testing section ([398ff92](https://github.com/tonylea/ansible-role-k3s/commit/398ff9248989f7bfb3e61bda4f1a2cc2daf0e3d5))
* say that every run refreshes apt's package lists, not only a dry run ([201d2ce](https://github.com/tonylea/ansible-role-k3s/commit/201d2ced8c822231f7cbbc6046633efe9e320043))

## [1.5.0](https://github.com/tonylea/ansible-role-k3s/compare/v1.4.2...v1.5.0) (2026-12-31)

### Features

* put k3s's data on a separate device when k3s_data_device is set ([4650a71](https://github.com/tonylea/ansible-role-k3s/commit/4650a71c1527907ae6bf07712ab78c390a764585))
* refuse to mount the data device over another device's k3s install ([3f3e7a2](https://github.com/tonylea/ansible-role-k3s/commit/3f3e7a2a8421de7e7b4de83b29e5d1400bd39480))
* share the kubelet and pod log bind mounts so the kubelet sees mounts made under them ([fef7050](https://github.com/tonylea/ansible-role-k3s/commit/fef7050f0e9a0906f9aa42f38337e4d2b7a16df7))

## [1.4.2](https://github.com/tonylea/ansible-role-k3s/compare/v1.4.1...v1.4.2) (2026-12-14)

### Bug Fixes

* retry ufw when its capability check races another ruleset change ([a4bde15](https://github.com/tonylea/ansible-role-k3s/commit/a4bde1577d8138053274115435cc706acf330a8f))

## [1.4.1](https://github.com/tonylea/ansible-role-k3s/compare/v1.4.0...v1.4.1) (2026-12-13)

### Bug Fixes

* run the read-only tasks in check mode so a dry run completes ([42f032a](https://github.com/tonylea/ansible-role-k3s/commit/42f032a51b86f7cf4f93f299f313b900b53a1b01))

## [1.4.0](https://github.com/tonylea/ansible-role-k3s/compare/v1.3.0...v1.4.0) (2026-11-12)

### Features

* register the node with labels from k3s_node_labels ([f010a41](https://github.com/tonylea/ansible-role-k3s/commit/f010a416dae895912806a54bf6b065eea0f949e8))

## [1.3.0](https://github.com/tonylea/ansible-role-k3s/compare/v1.2.0...v1.3.0) (2026-11-11)

### Features

* allow node-exporter and MetalLB speaker metrics from the nodes ([ba44791](https://github.com/tonylea/ansible-role-k3s/commit/ba44791ff349b1520e28eb4cc959c27e6ac17530))

## [1.2.0](https://github.com/tonylea/ansible-role-k3s/compare/v1.1.0...v1.2.0) (2026-11-10)

### Features

* install k3s on nodes with swap on ([d07f754](https://github.com/tonylea/ansible-role-k3s/commit/d07f754ce22c2ed1064555b0065e591f3621570a))

## [1.1.0](https://github.com/tonylea/ansible-role-k3s/compare/v1.0.0...v1.1.0) (2026-11-09)

### Features

* allow MetalLB's memberlist between the cluster's nodes ([735efdd](https://github.com/tonylea/ansible-role-k3s/commit/735efdde3077198e336876ae69233980ee8d5c43))

### Documentation

* add a contributing guide ([4f28edd](https://github.com/tonylea/ansible-role-k3s/commit/4f28edd3c3acfbea6a8afd2359492c00513b38ab))
* put each sentence of the README on its own line ([d1aafcc](https://github.com/tonylea/ansible-role-k3s/commit/d1aafcce8cee3b21d3b247db4c85970aa4d03445))

## 1.0.0 (2026-11-08)

### Features

* add extra names, such as a DNS alias, to the API certificate ([36207f9](https://github.com/tonylea/ansible-role-k3s/commit/36207f9d9219d49eb48ac5665e7f5915c0721d13))
* install a pinned k3s server or agent, with its config and firewall rules ([87c6fd4](https://github.com/tonylea/ansible-role-k3s/commit/87c6fd4c82aa15b0d9b2a641e11054dfbead080a))
* install iptables and conntrack, which k3s uses from the host ([5fd9505](https://github.com/tonylea/ansible-role-k3s/commit/5fd9505c889274e54f7725e84edb0e2c7240dc6f))
* label agents as workers so kubectl shows their role ([e667f84](https://github.com/tonylea/ansible-role-k3s/commit/e667f84c409fae0b506f69a7b6d290457146948a))
* taint the server so only workloads that tolerate it run there ([2325477](https://github.com/tonylea/ansible-role-k3s/commit/23254779eb8dd617f1dbc8e581b166b0bd5d88d0))
* wait for the Kubernetes API, and for each agent to join, before moving on ([0bebbbd](https://github.com/tonylea/ansible-role-k3s/commit/0bebbbd7f21bc2d3d3a161f7bc3e6a78db1e686f))

### Bug Fixes

* append the cgroup parameters in the same order every time ([002435b](https://github.com/tonylea/ansible-role-k3s/commit/002435b31e8d042f6e6fce126c8779b6ea3a5ca0))
* keep the cgroup parameters on the kernel command line's one line ([379848d](https://github.com/tonylea/ansible-role-k3s/commit/379848d7ce1a04789dd0406536b74160b9feeaa0))
* only delegate reading the join token on agents ([b86445f](https://github.com/tonylea/ansible-role-k3s/commit/b86445f60a519ecaa147dbe038d1b58783b5a9b7))
* point the saved kubeconfig at the server, not the machine running Ansible ([057e511](https://github.com/tonylea/ansible-role-k3s/commit/057e5110965b75fbd2eb3f44f94bcfe9d1d33149))
* read the agent's labels as JSON so the worker label is only set once ([4f6623d](https://github.com/tonylea/ansible-role-k3s/commit/4f6623db824b6dafb462bb810c842f1a8caf54b0))
