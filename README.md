# QFT noise dashboard

An interactive view of the noise simulations in [block-swap](https://github.com/charliehsjan08/block-swap): the fidelity of an 8-qubit QFT split over two chips, against error rate, dynamical-decoupling (DD) ratio and AQFT approximation degree.

## Open it

Download `index.html` and open it in a browser. All data is inside the file; only Plotly is loaded from the web, so you need an internet connection.

```bash
git clone https://github.com/charliehsjan08/qft-noise-dashboard.git
cd qft-noise-dashboard
python -m http.server 8000      # then open http://localhost:8000
```

## Use it

| Tab | Shows |
|---|---|
| **3D Slice View** | a fidelity heatmap, sliced along one axis. Click an empty area, then use ← and → to move the slice. |
| **2D Projection (Single Architecture)** | where the fidelity crosses a threshold, for every slice at once |
| **2D Projection (Dual Arch Comparison)** | the same for both routings: solid is Block SWAP, dashed is pure Telegate |

Choose the error type (1Q gate, 2Q gate, SPAM, decoherence, or all combined) in the controls of each tab.

## Read this before comparing the two routings

The Block SWAP data here comes from an earlier version that models cross-chip gates as direct local gates, so its fidelity is too optimistic. The Telegate data includes EPR pairs, mid-circuit measurement and feed-forward. The two are not a fair comparison. For one with full gate teleportation in both routings and a sweep over EPR fidelity, see [block-swap](https://github.com/charliehsjan08/block-swap).

By Cheng-Yen Hsieh, internship project, summer 2026.
