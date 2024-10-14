Welcome to the mxs_sudden_attack_mobile wiki!
# LTB File Format Specification for Sudden Attack Models

This document outlines the known structure of the LithTech Binary (LTB) file format used for 3D models in the mobile game Sudden Attack. The specification is based on reverse-engineering efforts and may not cover all aspects of the format.

## Overview

The LTB file format contains 3D model data, including geometry, bones, weights, and other related information. The file is organized into several structures:

- **ltb_file**: Represents the entire LTB file.
- **ltb_mesh**: Contains mesh data and Level of Detail (LOD) information.
- **ltb_geo**: Stores geometry data for a mesh, including vertices and faces.
- **ltb_node**: Represents bones in the model's skeleton hierarchy.
- **ltb_vert**: Contains vertex data such as positions, normals, weights, etc.
- **ltb_unk032**: An unknown structure (purpose not fully understood).
- **ltb_unk061**: Represents bone palette or mesh table entries.

## Structures

### `ltb_file` Structure

| Position (bytes) | Data Type | Size (bytes) | Variable Name | Description                                  |
|------------------|-----------|--------------|---------------|----------------------------------------------|
| 0                | uint16    | 2            | unk001        | Unknown                                      |
| 2                | uint16    | 2            | unk002        | Unknown                                      |
| 4                | uint32    | 4            | unk003        | Unknown                                      |
| 8                | uint32    | 4            | unk004        | Unknown                                      |
| 12               | uint32    | 4            | unk005        | Unknown                                      |
| 16               | uint32    | 4            | unk006        | Unknown                                      |
| 20               | uint32    | 4            | unk007        | Unknown                                      |
| 24               | uint32    | 4            | unk008        | Unknown                                      |
| 28               | uint32    | 4            | unk009        | Unknown                                      |
| 32               | uint32    | 4            | node_count    | Number of nodes (bones)                      |
| 36               | uint32    | 4            | mesh_count    | Number of meshes                             |
| 40               | uint32    | 4            | unk012        | Unknown                                      |
| 44               | uint32    | 4            | total_face_count | Total number of faces in all meshes       |
| 48               | uint32    | 4            | unk014        | Unknown                                      |
| 52               | uint32    | 4            | unk015        | Unknown                                      |
| 56               | uint32    | 4            | total_lod_count | Total number of LOD levels in all meshes  |
| 60               | uint32    | 4            | unk017        | Unknown                                      |
| 64               | uint32    | 4            | unk018        | Unknown                                      |
| 68               | uint32    | 4            | unk019        | Unknown                                      |
| 72               | uint32    | 4            | unk020        | Unknown                                      |
| 76               | uint32    | 4            | unk021        | Unknown                                      |
| 80               | uint32    | 4            | unk022        | Unknown                                      |
| 84               | uint16    | 2            | unk057        | Length of string `unk058`                    |
| 86               | char[]    | unk057       | unk058        | Unknown string                               |
| 86 + unk057      | float     | 4            | unk023        | Unknown                                      |
| 90 + unk057      | uint32    | 4            | unk024        | Number of matrices (?)                       |
| ...              | float[16][] | unk024 * 64 | unk025        | Array of 4x4 matrices (?)                    |
| ...              | uint16    | 2            | unk026        | Unknown                                      |
| ...              | uint16    | 2            | unk027        | Unknown                                      |
| ...              | -         | -            | meshs         | Array of `ltb_mesh` structures               |
| ...              | -         | -            | nodes         | Array of `ltb_node` structures               |

### `ltb_mesh` Structure

| Position (relative)    | Data Type | Size (bytes)     | Variable Name      | Description                                    |
|------------------------|-----------|------------------|--------------------|------------------------------------------------|
| 0                      | uint16    | 2                | mesh_name_length   | Length of the mesh name                        |
| 2                      | char[]    | mesh_name_length | mesh_name          | Name of the mesh                               |
| 2 + mesh_name_length   | uint32    | 4                | lod_count          | Number of LOD levels                           |
| ...                    | float[]   | lod_count * 4    | unk031             | Unknown float array (possibly LOD distances)   |
| ...                    | uint32    | 4                | unk036             | Unknown                                        |
| ...                    | uint32    | 4                | unk037             | Unknown                                        |
| ...                    | -         | -                | lods               | Array of `ltb_geo` structures for each LOD     |

### `ltb_geo` Structure

| Position (relative)    | Data Type | Size (bytes)     | Variable Name  | Description                                    |
|------------------------|-----------|------------------|----------------|------------------------------------------------|
| 0                      | uint32    | 4                | unk038         | Unknown                                        |
| 4                      | uint32    | 4                | unk039         | Unknown                                        |
| 8                      | uint32    | 4                | unk041         | Unknown                                        |
| 12                     | uint32    | 4                | unk042         | Unknown                                        |
| 16                     | uint32    | 4                | unk043         | Unknown                                        |
| 20                     | uint32    | 4                | unk044         | Unknown                                        |
| 24                     | uint8     | 1                | unk045         | Unknown                                        |
| 25                     | uint32    | 4                | unk046         | Unknown                                        |
| 29                     | uint32    | 4                | unk047         | Offset to small table (relative to current pos)|
| 33                     | uint32    | 4                | vertex_count   | Number of vertices                             |
| 37                     | uint32    | 4                | face_count     | Number of faces                                |
| 41                     | uint32    | 4                | unk050         | Vertex format (?)                              |
| 45                     | uint8     | 1                | unk040         | Number of elements in `unk051`                 |
| 46                     | uint8[]   | unk040           | unk051         | Unknown byte array                             |
| 46 + unk040            | uint16    | 2                | unk052         | Unknown                                        |
| 48 + unk040            | uint16    | 2                | unk053         | Unknown                                        |
| 50 + unk040            | uint16    | 2                | unk054         | Unknown                                        |
| 52 + unk040            | uint32    | 4                | unk055         | Unknown                                        |
| 56 + unk040            | uint32    | 4                | unk056         | Unknown                                        |
| 60 + unk040            | uint32    | 4                | unk057         | Unknown                                        |
| ...                    | -         | -                | Vertex Data    | Vertex data (positions, normals, etc.)         |
| ...                    | -         | -                | Face Data      | Face indices                                   |
| ...                    | -         | -                | unk060         | Number of entries in `unk061`                  |
| ...                    | -         | -                | unk061         | Array of `ltb_unk061` structures               |
| ...                    | -         | -                | unk062         | Unknown                                        |
| ...                    | -         | -                | unk063         | Unknown array                                  |

### `ltb_node` Structure

| Position (relative)      | Data Type | Size (bytes)       | Variable Name     | Description                           |
|--------------------------|-----------|--------------------|-------------------|---------------------------------------|
| 0                        | uint16    | 2                  | node_name_length  | Length of the node name               |
| 2                        | char[]    | node_name_length   | node_name         | Name of the node (bone)               |
| 2 + node_name_length     | uint8     | 1                  | index             | Index of the node                     |
| 3 + node_name_length     | uint8     | 1                  | unk091            | Unknown                               |
| 4 + node_name_length     | uint8     | 1                  | unk092            | Unknown                               |
| 5 + node_name_length     | float[4][4]| 64                | matrix            | 4x4 transformation matrix             |
| 69 + node_name_length    | uint32    | 4                  | childCount        | Number of child nodes                 |
| ...                      | -         | -                  | children          | Array of child indices (not stored here)|

### `ltb_vert` Structure

This structure represents per-vertex data collected during parsing.

| Field      | Data Type | Description                                    |
|------------|-----------|------------------------------------------------|
| position   | float[3]  | Vertex position                                |
| normal     | float[3]  | Vertex normal                                  |
| weights    | float[4]  | Bone weights                                   |
| boneids    | uint8[4]  | Bone indices                                   |
| texcoord   | float[2]  | Texture coordinates                            |
| binormal   | float[3]  | Vertex binormal (optional, depends on stride)  |
| tangent    | float[3]  | Vertex tangent (optional, depends on stride)   |

### `ltb_unk061` Structure

| Position (relative) | Data Type | Size (bytes) | Variable Name | Description                                        |
|---------------------|-----------|--------------|---------------|----------------------------------------------------|
| 0                   | uint16    | 2            | vert_pos      | Starting vertex position                           |
| 2                   | uint16    | 2            | vert_count    | Number of vertices                                 |
| 4                   | uint8     | 1            | unk072        | Bone index 1                                       |
| 5                   | uint8     | 1            | unk073        | Bone index 2                                       |
| 6                   | uint8     | 1            | unk074        | Bone index 3                                       |
| 7                   | uint8     | 1            | unk075        | Bone index 4                                       |
| 8                   | uint32    | 4            | face_count    | Number of faces (possibly 3 times the actual count)|

### `ltb_unk032` Structure

An unknown structure of 112 bytes.

| Position (relative) | Data Type | Size (bytes) | Variable Name | Description     |
|---------------------|-----------|--------------|---------------|-----------------|
| 0                   | uint16    | 2            | name_length   | Length of the name |
| 2                   | char[]    | name_length  | name          | Name string     |
| ...                 | uint32    | 4            | unk100        | Unknown         |
| ...                 | float     | 4            | unk101        | Unknown         |
| ...                 | ...       | ...          | ...           | ...             |
| ...                 | float     | 4            | unk127        | Unknown         |

## Model Reading Process

The importer reads the LTB file and reconstructs the model using the following steps:

1. **Header Parsing**: Reads the main header in `ltb_file` to determine counts and offsets.
2. **Mesh Data Parsing**:
   - For each mesh (`ltb_mesh`), it reads LOD information and geometry data (`ltb_geo`).
   - Parses vertex data based on the vertex stride, which varies depending on the data present (positions, normals, weights, etc.).
3. **Geometry Reconstruction**:
   - Creates mesh objects in 3ds Max.
   - Applies vertex positions, normals, and texture coordinates.
4. **Bone Structure Parsing**:
   - Reads nodes (`ltb_node`) representing bones.
   - Constructs the bone hierarchy based on parent-child relationships.
5. **Skinning**:
   - Assigns bone weights to vertices using the bone palette data in `ltb_unk061`.
   - Applies skin modifiers to the meshes.
6. **Finalization**:
   - Optionally applies normals if the user selects this option.
   - Renames bones to match standard naming conventions.

## Notes

- **Vertex Stride**: The size of each vertex entry varies and is calculated during parsing. It depends on the presence of normals, weights, tangents, and binormals.
- **Unknown Fields**: Several fields are labeled as `unkXXX` due to their unknown purpose.
- **Bone Palette**: The `ltb_unk061` structure appears to define which bones influence a range of vertices.
- **Data Endianness**: All data is assumed to be in little-endian format unless otherwise specified.

## Known Issues

- **Incomplete Specification**: The LTB format is not fully understood, and this specification may not cover all possible data structures within the files.
- **Unsupported Features**: Certain features present in some LTB files may not be supported by the importer due to unknown data structures.
