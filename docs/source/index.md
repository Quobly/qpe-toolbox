# Welcome to QPE Toolbox's documentation!

```{include} ../../README.md
:start-after: <!-- intro-start -->
:end-before: <!-- intro-end -->
```

```{figure} _static/qpe-toolbox_pipeline.png
:name: fig:toolbox_global_view
:width: 100%
:align: center
The `qpe-toolbox` pipeline.
```

## Package Modules
::::{grid} 4
:::{grid-item-card} {doc}`circuit <autoapi/qpe_toolbox/circuit/index>`
Creation and manipulation of `quimb` circuits.
:::

:::{grid-item-card} {doc}`hamiltonian <autoapi/qpe_toolbox/hamiltonian/index>`
class for defining Hamiltonians and interface with `pyscf` for chemistry.
:::

:::{grid-item-card} {doc}`estimation <autoapi/qpe_toolbox/estimation/index>`
perform different flavors of Quantum Phase Estimation.

:::

:::{grid-item-card} {doc}`tensor <autoapi/qpe_toolbox/tensor/index>`
manipulation of Matrix Product Operators (MPO) and Matrix Product States (MPS).

:::
::::

## Contents

```{toctree}
:maxdepth: 1
:caption: Guides

Installation Guide <customapi/installation/index>

Basic Workflow <customapi/workflow/index>

Tutorials <customapi/tutorials/index>
```

```{toctree}
:maxdepth: 1
:caption: Development
Changelog <changelog>

GitHub Repository <https://github.com/Quobly/qpe-toolbox>

API Reference <autoapi/index>
```
