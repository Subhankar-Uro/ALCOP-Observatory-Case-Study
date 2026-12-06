# ALCOP Compiler Observatory

I built a Windows desktop workstation for inspecting compiler transformations and tracing measured GPU results back to their evidence. Its purpose is to make a compiler experiment auditable from input and schedule to device measurement and recorded output. The original ALCOP method and TVM artifact are upstream research by Huang et al. and the artifact contributors.

## What the workstation does

- The **compiler microscope** inspects before/after intermediate representation and generated code. It preserves a pass’s completed, skipped or failed state.
- The **comparison theatre** pairs a control and transformed run with shared input provenance. It distinguishes an active job from replay of saved evidence.
- The **dependency and pipeline views** explain resource staging using extracted compiler facts and schematic guidance. They do not measure hardware overlap.
- The **experiment lab** supervises bounded GPU work, numerical verification and evidence archival. Journal and export records keep outcomes attached to run artifacts.

~~~mermaid
flowchart LR
  A[Desktop experiment view] --> B[Job supervision]
  B --> C[Pinned compiler and GPU runner]
  C --> D[Compiler journal]
  C --> E[Timing and numerical checks]
  D --> F[Comparison and evidence archive]
  E --> F
~~~

## Evidence and boundary

The private acceptance records cover a packaged Windows launch, actual WSL/GPU execution, persisted compiler journal and numerical comparison. The reviewed local Blackwell Port is a smaller companion artifact with a distinct harness and benchmark campaign. This proposed case study contains text and an illustrative architecture only. The full desktop implementation, industrial assumptions, detailed tuning logic and historical artifacts remain private.

A practical use is reviewing a suspected compiler optimization or explaining a regression with a traceable chain of evidence. Validation on a separately provisioned supported host would help distinguish portability from local integration success. No claim is made of automatic tuning optimality, physical overlap measurement or results across GPUs.

## Attribution and usage

Original materials by Soumya Subhankar Ranasingh are provided for portfolio inspection and technical discussion. Existing third-party terms apply to their respective materials. See the [copyright and usage notice](COPYRIGHT.md) for permissions and contact details.
