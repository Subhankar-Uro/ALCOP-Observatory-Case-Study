# ALCOP Compiler Observatory

**A Windows workstation that connects a compiler pass to the code, GPU result and evidence it produced.**

A faster kernel is difficult to trust if the input, transform, emitted code and measured result cannot be traced together. I designed and built the Observatory to make that chain inspectable. It supervises bounded GPU experiments and lets a reviewer move from a paired run to its compiler journal, numerical checks and preserved evidence.

![Startup overview of the native Observatory with a workload selector and comparison panels](evidence/01-workstation.png)

## See the workstation

| View | What the real capture shows |
| --- | --- |
| [Comparison Theater](evidence/02-comparison.png) | Adapted control and transformed schedules with matched input, timing views and a numerical check. These are captured Observatory results from a separate academic run. |
| [Compiler Microscope](evidence/03-microscope.png) | View controls for the captured before/after intermediate representation and generated code. The source pane is outside the published crop. |
| [Pipeline and dependency explorer](evidence/04-pipeline-and-dependencies.png) | A guided data-flow view from device operands to staged buffers, fragments and output. The dependency edges are a schematic explanation. |
| [Experiment Lab](evidence/05-experiment-lab.png) | Controls for paired experiments and a table for samples, resource admission and reference checks. Selected internal configuration and result values are masked. |
| [Evidence archive](evidence/06-evidence-archive.png) | Recorded-run retrieval and host/status labels. IDs, timestamps and selected metadata are masked. |

[Architecture, GPU validation and evidence boundaries](ARCHITECTURE.md) · [Capture provenance](evidence/CAPTURE-PROVENANCE.json)

## An engineering challenge

Reusing temporary storage changes which consumers can still depend on it. I investigated a synchronization issue in the workstation’s GPU flow and added correctness, admission and evidence checks around the revised implementation. The case study describes the risk at the storage-lifetime boundary. The generated-code detail, correction implementation and private job contracts stay withheld. The comparison UI labels saved evidence separately from a live run.

## Purpose, scope and follow-up

The packaged Windows/WSL workstation was exercised with real GPU work and recorded compiler and numerical results. This case study is a documentation release candidate; it has no executable workstation or private dataset. A developer can use the workflow to explain a regression, compare two verified compiler configurations or review why a result failed admission. It makes no claim of general correctness, measured hardware overlap, cross-device performance or production readiness. A next experiment would qualify independent replay and supported-host repeats before expanding the workload or comparing more devices.

**Contribution and attribution.** I was the sole developer of my original workstation implementation, including the Blackwell adaptation and supervision, compiler-journal and evidence tooling. The original ALCOP design is by Huang et al. and the compiler infrastructure is based on the TVM artifact and its contributors. See [Copyright and usage](COPYRIGHT.md). [Upstream ALCOP artifact](https://github.com/hgyhungry/alcop-artifact/tree/40be26152834b826db95f6906e5d3a930b980a56)
