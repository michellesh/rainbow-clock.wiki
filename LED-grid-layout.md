Since this grid was originally a [16x16 pixel matrix](https://amzn.to/3DmqTY9) that was cut into three 5x16 pixel sub-grids, the sub-grids have different starting points and different arrangements of LEDs. The back of your grid should have a label indicating its LED arrangement, and if you need to call `flipVertical`.


Grid             |  Diagram
:-------------------------:|:-------------------------:
<img src="https://github.com/michellesh/rainbow-clock/assets/1425027/58f4c12a-3dbd-42c8-9b93-1beb5c2fb9c7" width="480"/>  |  <img src="https://github.com/michellesh/rainbow-clock/assets/1425027/457f4cc0-de3a-4b70-a68d-cc1d59cd3aab" width="480"/>


### When to call `flipVertical`

The LEDMatrix library expects the first pixel to be on the **TOP LEFT** (when you're looking at the pixels, not the back). If your sub-grid's first pixel starts on the bottom left, you need to call `flipVertical`. Below is a diagram of each sub-grid type's LED arrangement. 

### Subgrid type 1: call `flipVertical`

This sub-grid's first pixels is on the bottom left, so you need to call `flipVertical`

<p align="center">
  <img alt="subgrid_type1_diagram_back" src="https://github.com/michellesh/rainbow-clock/assets/1425027/330b12a8-387f-4ea1-8b12-376c180a2179" width="800" />
</p>



### Subgrid type 2: call `flipVertical`

This sub-grid's first pixels is on the bottom left, so you need to call `flipVertical`

<p align="center">
  <img alt="subgrid_type2_diagram" src="https://github.com/michellesh/rainbow-clock/assets/1425027/c97d3e24-1ffa-4496-bbd0-6e2fdabf85fc" width="800" />
</p>


### Subgrid type 3

This sub-grid's first pixels is on the top left, so you don't need to call `flipVertical`

<p align="center">
  <img alt="subgrid_type3_diagram" src="https://github.com/michellesh/rainbow-clock/assets/1425027/48573937-c8f3-47c1-a4d4-ba77ba9c238c" width="800" />
</p>