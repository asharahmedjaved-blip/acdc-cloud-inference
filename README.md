# Can cloud inference keep up with a 30 FPS camera?

**Junchao Guo and Ashar Javed** · Automated and Connected Driving Challenges, Topic 11 · ika, RWTH Aachen University · September 2026

[Open the research notebook](report.ipynb) · [Interactive results](https://asharahmedjaved-blip.github.io/acdc.html)

![Client and server architecture](architecture.webp)

We compared six semantic segmentation pipelines under two network conditions. We recorded per-frame latency and throughput separately because a pipeline can process multiple frames concurrently.

| Measurement | Result |
|---|---:|
| Unrestricted gRPC median round trip | 48.9 ms |
| Best end-to-end 95th percentile | <60 ms |
| Best reported gRPC output | 29.8 FPS |
| TensorFlow / Triton median backend time | 92.0 / 21.8 ms |

![Latency by configuration](latency.png)

Only the three unified configurations isolate transport choice. They use the same JPEG quality and Triton backend. Prototype comparisons change several components. The results describe controlled playback and do not establish road performance or model accuracy.

## Explore the evidence

Open `report.ipynb` directly on GitHub to see the saved plots. To run the summary calculations and redisplay the figures, download the repository, open the notebook in Jupyter with a Python 3 kernel and run all cells from this folder.

This public edition preserves selected original findings and plots. It omits university account configuration, the distributed benchmark runner and raw recordings. The calculations use reported values. Running the notebook does not launch a new benchmark.
