# Pneumatically actuated shape-morphing grids assembled from multistable tubes

_Supplementary simulations and movies for a discrete strategy that programs rods, surfaces, and adaptable grippers using pneumatically actuated multistable tube units._

[![GitHub stars](https://img.shields.io/github/stars/Jeff97/Morphing-pneumatic-tube?style=social)](https://github.com/Jeff97/Morphing-pneumatic-tube/stargazers)
[![License](https://img.shields.io/github/license/Jeff97/Morphing-pneumatic-tube?color=blue)](LICENSE)
[![Status](https://img.shields.io/badge/status-companion%20manuscript-6f42c1)](#-manuscript)

---

## 📋 Overview

This repository provides companion files for the manuscript _A shape-morphing strategy for pneumatically actuated grid structures assembled from multistable tubes_ by Zuodong Wang, Jiong Wang, Junjie Lan, and Zhanfeng Li.

![Graphical abstract of pneumatically actuated grids assembled from multistable tubes](Abstract.jpg)
_Figure 1: From prescribed target geometry to tube elongations and reversible pneumatic shape morphing._

The workflow converts geometric targets into prescribed elongations for multistable tube units. The supplied examples span planar and spatial curves, planar and spatial surfaces, and adaptable gripping structures.

## 📚 Repository map

| Path | Contents |
| --- | --- |
| [`ABAQUSFiles/2d-curve`](ABAQUSFiles/2d-curve/) | Planar curve examples |
| [`ABAQUSFiles/2d-surface`](ABAQUSFiles/2d-surface/) | Planar surface examples |
| [`ABAQUSFiles/3d-curve`](ABAQUSFiles/3d-curve/) | Spatial curve examples |
| [`ABAQUSFiles/3d-surface`](ABAQUSFiles/3d-surface/) | Spatial surface examples |
| [`3D-6-6-6.cae`](3D-6-6-6.cae) | Abaqus/CAE model database |
| [`SI-Movie1.mp4`](SI-Movie1.mp4) | Shape-morphing examples for rods and plates |
| [`SI-Movie2.mp4`](SI-Movie2.mp4) | Adaptable-gripper demonstrations |

## 📊 Simulation overview

![Finite-element models and simulated configurations for curve and surface targets](Simulation.jpg)
_Figure 2: Representative Abaqus models and simulated morphing configurations._

The case directories contain the Abaqus inputs and supporting files used for the corresponding geometric class. The movies provide the clearest first look at the reversible morphing sequences.

## 🔧 Quick start

### Prerequisites

- Abaqus/Standard or Abaqus/CAE
- Familiarity with nonlinear finite-element models and the supplied boundary/loading definitions

### Explore a case

```bash
git clone https://github.com/Jeff97/Morphing-pneumatic-tube.git
cd Morphing-pneumatic-tube/ABAQUSFiles
```

Choose one of the four geometric categories, inspect the included Abaqus input/model files, and submit the selected model using the job settings stored with that case. No universal command is asserted because file organization and analysis settings vary across examples.

> ⚠️ **Note:** Review units, material parameters, constraints, contact definitions, and pneumatic loading before adapting a model to a new tube or grid design.

## 🔗 Supplementary movies

- [SI Movie 1 — shape morphing of rods and plates](SI-Movie1.mp4)
- [SI Movie 2 — adaptable grippers](SI-Movie2.mp4)

GitHub may require the raw-file view for large videos.

## ✍️ Manuscript

The companion manuscript is currently identified as:

> Z. Wang, J. Wang, J. Lan, and Z. Li, “A shape-morphing strategy for pneumatically actuated grid structures assembled from multistable tubes,” manuscript.

No DOI, journal, acceptance, or formal publication status is claimed here. Update this section once a citable publication record is available.

```bibtex
@unpublished{WangMorphingMultistableTubes,
  title  = {A shape-morphing strategy for pneumatically actuated grid structures assembled from multistable tubes},
  author = {Wang, Zuodong and Wang, Jiong and Lan, Junjie and Li, Zhanfeng},
  note   = {Manuscript and supplementary files}
}
```

If these files support your work, consider starring the repository and citing the manuscript or its future published version.

## 🔐 License

The source code and documentation are available under the [Apache License 2.0](LICENSE). Manuscript text, published or submitted figures, video content, trademarks, and third-party material may be subject to separate terms.
