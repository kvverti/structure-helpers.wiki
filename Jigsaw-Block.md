# Jigsaw Block

## Child Junction Type

Structure Helpers adds an additional property to jigsaw blocks: whether the jigsaw junction defined by the block is a _normal_ or a _child_ junction.

Normally, jigsaw blocks in structures only connect to other structure pool elements when the destination element does not intersect with the existing structure. This means that jigsaw blocks can only appear on the edges of structure pool elements, and that structure pool elements cannot be placed inside other elements.

However, the _child_ junction type added by Structure Helpers does not have this restriction. The destination element of a child junction may freely intersect with the existing structure, overwriting any of the structure that it intersects. As well, jigsaw blocks with child junction type may be placed anywhere within a structure pool element. This makes the child junction type useful for making flush entryways, as in the vanilla stronghold, and decorative pieces for rooms that have the same shape.

### Using Child Junctions

To use a child junction type, set the button in the jigsaw block GUI.

![The child junction type button highlighted within the jigsaw block GUI](https://raw.githubusercontent.com/kvverti/structure-helpers/gh-pages/wiki/jigsaw_child_junction.png)

### How Child Junctions Work

When the structure pool generation algorithm comes across a child junction, it does not process it immediately. Instead, the algorithm does a single pass through _all_ previously generated elements at the end of structure element placement and expands each child junction it finds. While it is expanding the child junctions, the checks for structure self-intersection are disabled.

If an element placed from a child junction intersects with previously placed structure, the child element will overwrite the overlapping part of the structure. This is important to keep in mind, as structure processors defined on child junction elements will be run after the normal structure is already fully generated.