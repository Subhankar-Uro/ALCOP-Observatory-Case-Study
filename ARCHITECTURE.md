# Workstation flow and evidence boundaries

~~~mermaid
flowchart TD
    A["Windows desktop and experiment views"] --> B["Bounded job supervision"]
    B --> C["Pinned TVM / CUDA runner"]
    C --> D["Compiler pass journal and captured code"]
    C --> E["Resource observations and device samples"]
    C --> F["Numerical reference check"]
    D --> G["Inspectable comparison and evidence archive"]
    E --> G
    F --> G
    G --> H["Recorded replay without launching CUDA"]
~~~

The Observatory separates the description of an optimization, its emitted artifacts, the GPU measurement, and the result of numerical verification. The microscope reads saved compiler artifacts for the selected stage. The journal distinguishes completed, skipped and failed steps. The pipeline and dependency views illustrate where the program moves data and where ordering matters. They are not GPU profiler traces, measured overlap or a general dependency analysis for arbitrary programs.

The lab surfaces matched configurations and resource checks. A computed residency bound is distinct from observed occupancy. The archive retains previous outcomes without executing the GPU on replay. Differences in the academic workstation capture and the separate Blackwell Port benchmark have different harness contexts.

## Verifying the case study

Open the six captures individually so the view text remains legible. Compare their exported hashes against the manifest. Cropping and opaque masks were applied to original native or academic evidence; color, state, geometry of visible UI, timestamps in the capture record and measured values outside the masks have not been recreated. No source pixels are embedded behind the masking layers of the exported PNG. The source assets are retained in the original workspace. Rebuilding or distributing the full runtime requires separate approval. The narrower Blackwell Port uses its own isolated build guide, independent of the desktop application.

For a future portability check, repeat a matched experiment under a separately provisioned supported CUDA/host environment and verify that artifacts, run states and output checks stay tied to the same configuration.
