The list below includes planned features for individual modules (**bold** for higher priority features).

Documentation & Testing
-----

- **API Documentation**
- **Example code**
- **Unit tests**
- **Performance tests**
- **Render tests**

mol-io
-----

- Support for additional formats
  - **CCP4 reader**
  - Binary trajectory formats (gromacs 1st?)
- Automatic derivation of "good" encoding for BinaryCIF for given data.
- Explore other BCIF containers other than MsgPack? E.g. netcdf3
- Improved & integrate BinaryCIF column classifier from apps/cif2bcif

mol-data
-----

- Investigate editable Table structure (hard-ish because of immutability).

mol-model
-----

- **Better secondary structure support (currently only reading from mmCIF)**
  - Have build-in detection? Ask Adam. Also standard DSSP implementation.
- **Support queries from mol-script(QL) spec**
  - **Add operator that selects n-th highest occupancy conformation.**
- **Custom properties/annotations.**
- **Finish mmCIF exporter (include additional categories & custom properties).**
- Generate full unit cell of crystal structures
- Improve link/bond support (non-covalent interactions, etc.)
- How to correctly handle _entity_poly_seq.hetero?
- Loading of sequences from different sources
- Support for loading trajectories “on demand”
- Segmentation for volume data.
- Interpolation of coordinate data/frames
- Investigate Structure editing.
- Basic sequence alignment algos.
- Structure superposition.
- Connected components
- Investigate creating schema of Structure & Model classes for serialization.
  - Modify CIF schema to support instancing & separate hierarchy from the data.
  - Have residues/chain/model instances
- Handle alternate locations/configurations (all, prevalent, first, A, B, C, ...)

mol-app
-----

- **Tree representation of app state**
  - Immutable tree with transform definitions.
  - Mutable state tree that is synchronized with the transform tree.
- **Components**
  - State tree
  - Views for different transforms.
  - Sequence view
  - ...
- **Event system & behavior API (binding events to actions)**
- Investigate using preact instead of React (~7x smaller: 3.3K vs 45K)
- **UI Components & Builder for controlling parameters of transforms**

mol-math
-----

- **Efficient “Integer Graph” data structure (for bonds inside units)**
- **Efficient “Component Integer Graph” (for bonds between units)**
- Add delaunay triangulation and convex hulls
- Add weighted delaunay

mol-geo
-----

- **Add support for more standard representations (cartoon, ball+stick).**
- **Cartoon variants (e.g. border tubes, different cross sections, direction arrows, flat sheets, smoothing)**
- **QuickSurf/Gaussian molecular surface**
- **Distance restraints (from IHM, cross-link & computed)**
- **Non-unit geometries, e.g. inter unit bonds**
- HyperBalls
- Bendix
- Carbohydrate symbols
- DNA/RNA bases
- Cyclic backbones
- 3D Labels
- Sausage tubes/overlay translucent traces (e.g. nmr and dynamic data)
- Theming (colors, sizes)
- Color schemes: lighting/darking, different color tables for elements/residue names
- Signature/default Mol* color style?
- General coloring based on (custom) properties
- Custom geometries (primitives, polygons)

mol-gl
-----

- **handle context loosing**
- **near/far clipping and fog**
- **have any object pickable (to select, highlight, identify)**
- **interpolated images (e.g. slices from volumes)**
- tiling of WebGL canvas to render multiple scenes side by side
- imposter shaders
- ambient occlusion (screen space and via 3D texture)
- investigate rendering of primitive geometry using instancing (i.e. ‘double’ instancing in conjunction with object transformations)
- arbitrary clipping planes, spherical clipping
- direct volume rendering
- investigate WebGL2

mol-script
-----

- **Modify structure queries to better support dynamic "element properties".**
  - Basically have a symbol ``structure.element.property :: PropertyName[A] -> A``
- **Add symbols for commands to support scene/representation creation.**
- **Add symbols for Entity selection.** (or do this in mol-app?)
- **Finish LISP-like parser and "macro" support.**
- **Have a 2nd "language/environment", that compiles to "baseline" mol-script.**
- Interpretation of PyMol scripts

mol-viewer
-----

- Camera (perspective, orthographic, stereo)
- Camera controls API
- Animation (API, value interpolation)
- HTML labels

ModelServer
-----

- **Add support for additional queries.**
- **Annotations (custom properties)**
- **Support BinaryCIF as input.**
- **Pre-process mode, custom category definitions (e.g. include/transform chem comp dict categories).**
- Support for generic queries.
- Trajectory support (sampling etc.)

VolumeServer
-----

- Add support for other than MAP/CCP4 formats.
- Move IO related stuff to mol-io

