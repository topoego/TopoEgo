# Topology-Aware 4D Gaussian Splatting for Egocentric Videos

**3DV 2027**

[Leonardo Vanni](https://leonardovanni.com/)<sup>1</sup>,
[Stefano Gasperini](https://www.cs.cit.tum.de/camp/members/stefano-gasperini/)<sup>2</sup>,
[Federico Tombari](https://federicotombari.github.io/)<sup>2,3</sup>,
[Chiara Plizzari](https://chiaraplizz.github.io/)<sup>1</sup>

<sup>1</sup>Bocconi University &nbsp; <sup>2</sup>Technical University of Munich &nbsp; <sup>3</sup>Google

[![arXiv](https://img.shields.io/badge/arXiv-2611.16012-b31b1b.svg)](https://arxiv.org/abs/2611.16012)
[![Project Page](https://img.shields.io/badge/Project-Page-blue.svg)](https://topoego.github.io)
[![Benchmark](https://img.shields.io/badge/Benchmark-Hugging%20Face-yellow.svg)](https://huggingface.co/datasets/LeonardoVanni/TopoEgo-Benchmark)

![Topo-4DGS reconstructs an object through a topological change](https://topoego.github.io/static/images/teaser.png)

## Overview

Everyday interactions such as cutting, assembling, opening and closing change the topology of an object. One piece becomes several, separate parts join, and hidden interiors become visible. Existing 4D Gaussian Splatting methods deform a fixed representation, so they show severe artifacts exactly at these moments.

This project studies the problem in monocular egocentric video.

- **TopoEgo** is a real-world benchmark curated from EPIC-KITCHENS and Ego4D. It contains 24 sequences with 36 dynamic objects and 34 annotated topological events in four families: fission, fusion, open and close.
- **Topo-4DGS** is a topology-aware reconstruction method. It represents each object as rigid parts whose motion branches at the event, and it updates the surface that the event creates, exposes or conceals.

Results and videos are on the [project page](https://topoego.github.io).

## Benchmark

The TopoEgo benchmark is on [Hugging Face](https://huggingface.co/datasets/LeonardoVanni/TopoEgo-Benchmark). It holds the annotations, masks and camera poses of the 24 clips, and a script that rebuilds the frames from the official EPIC-KITCHENS and Ego4D videos.

## TODO

The code will be released here.

- [x] Paper on arXiv
- [x] Project page
- [x] [TopoEgo benchmark](https://huggingface.co/datasets/LeonardoVanni/TopoEgo-Benchmark) with annotations and the script that rebuilds each clip from the official EPIC-KITCHENS and Ego4D releases
- [ ] Topo-4DGS code for training and rendering

## Citation

```bibtex
@misc{vanni2026topologyaware4dgaussiansplatting,
      title={Topology-Aware 4D Gaussian Splatting for Egocentric Videos},
      author={Leonardo Vanni and Stefano Gasperini and Federico Tombari and Chiara Plizzari},
      year={2026},
      eprint={2611.16012},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2611.16012},
}
```
