# Technical Features

This game is my attempt at creating a clone of the procedural terrain generation system in Minecraft in the Unity Engine.

## Core

At the core, all behavior of the terrain generation is condensed into a single behavior script: _ChunkLoader_. It is responsible for managing the dynamic loading/destruction of _Chunks_ editing of terrain.

## Structure

Each ChunkLoader script will automatically load _Chunks_ on start or on a load-chunk-trigger. Each _Chunk_ contains 8 _RenderChunks_ -- the base class responsible for editing voxels, dynamically generating meshes, and creating procedural terrain. Finally, each _RenderChunk_ has a 16x16x16 array of _Voxels_, the core unit of data storage for the block abstraction.

If you have a hard time following that here's a little schematic.
