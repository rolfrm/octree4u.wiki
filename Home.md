### Isometric Sparse Voxel Octree Rendering

The current version, supports generating an octree in to ways.
- By specifying the child node of each node and adding payload.
- By creating an iterator and 'painting' the nodes.

It renders the thing, by iterating 'render'-depth first, this is a simple technique, for rendering the most distant voxel first, it does not use any depth buffering as the order of all voxels are known.

![](https://raw.githubusercontent.com/wiki/rolfrm/octree4u/isov.png)

### Entity Tracking
The octree has two basic types of content, tiles and entities. Tiles has a fixed position, while entities can move around. An entity does not have to move in full steps, so when it moves over a voxel boundary, it has to be assigned to the new boundary. If this causes the entity to be sharing a voxel with another entity, then that voxel could be subdivided to be able to continue to render things in the right order.

To start with, a node should be maximally one node away from its containing. preferably less. However, this is not enough. Rendering issues still happen in some common edge cases:

[logo](rendering_overlap.png)

To fix this the nodes that overlap multiple cells needs to be rendered for each cell it collides with - but only the part that can be seen. So the rendering system needs to be modified to support rendering a section of a voxel.