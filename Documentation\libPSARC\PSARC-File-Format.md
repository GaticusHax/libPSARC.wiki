## Overview
PSARC is an archive format for storing file assets used in Playstation games.  
It is a binary file format with big-endian byte ordering.  

The format consists of a header, an array of file descriptors, an array of chunk sizes
and an array of data chunks.  

The first file in the archive is always a manifest. It is a text file listing the directory
path for each file in the archive, one per line, not including the manifest itself.  

Each file asset within the archive is stored in one or more data chunks.  
Depending on the compression method, data chunks are compressed, unless the raw file
fits into a single chunk or the size of the raw file is less than the compressed size.  

The default compression type is zlib (deflate).  
lzma and no compression are also supported.  

The format also supports encryption but is currently undocumented here.

| Offset | Size   | Type   | Name            |
|--------|--------|--------|-----------------|
| 0x0000 | 0x0020 | struct | Header          |
| 0x0020 |***s1***| array  | FileDescriptors |
|***o2***|***s2***| array  | ChunkSizes      |
|***o3***| To EOF | byte[] | ChunkData       |

`s1 = Header.FileDescriptorSize * Header.FileCount`  
`o2 = sizeof(Header) + s1`  
`s2 = Header.DataOffset - o2`  
`o3 = Header.DataOffset`  

## Header
| Offset | Size   | Type   | Name               |
|--------|--------|--------|--------------------|
| 0x0000 | 0x0004 | char[] | Magic              |
| 0x0004 | 0x0004 | uint32 | Version            |
| 0x0008 | 0x0004 | char[] | CompressionType    |
| 0x000C | 0x0004 | uint32 | DataOffset         |
| 0x0010 | 0x0004 | uint32 | FileDescriptorSize |
| 0x0014 | 0x0004 | uint32 | FileCount          |
| 0x0018 | 0x0004 | uint32 | MaxChunkSize       |
| 0x001C | 0x0004 | uint32 | Flags              |

Total size = 32 (0x20) bytes.  

**Magic**:  
  Always "PSAR".  

**Version**:  
  High short is the Major version number.  
  Low short is the Minor version number.  

**CompressionType**:  
  Defines the compression type used for all files in the archive.  
  For optimization, some data chunks may not be compressed regardless of the archive compression type.  
  0x0000 = no compression used.  
  "zlib" = use zlib (deflate) compression. _default_  
  "lzma" = lzma compression.  

**DataOffset**:  
  The byte position of the first data chunk relative to the start of the file.  

**FileDescriptorSize**:  
  The size of each entry in the FileDescriptors array.  

**FileCount**:  
  The number of files stored in the archive.  

**MaxChunkSize**:  
  Each uncompressed data chunk is less than or equal to MaxChunkSize.  
  MaxChunkSize also determines the byte-width of the integers stored in the ChunkSizes array.  

**Flags**:  
  bit 1 (0x01): Case-Insensitive Paths
  bit 2 (0x02): Absolute Paths
  bit 3 (0x04): Encrypted (rijndael)
  ???

## FileDescriptor Entry
Each entry in the FileDescriptors array is a structure containing the information needed
to locate and extract all the chunks for a file.

The size of each entry is explicitly defined in FileDescriptorSize, which could suggest
that the FileDescriptor structure may vary, either with custom data or different PSARC format versions.  

The default structure (observed in format v1.4 used by No Mans Sky) is described here.  

| Offset | Size   | Type   | Name
|--------|--------|--------|------------
| 0x0000 | 0x0010 | byte[] | PathDigest
| 0x0010 | 0x0004 | uint32 | ChunkIndex
| 0x0014 | 0x0005 |*uint40*| FileSize
| 0x0019 | 0x0005 |*uint40*| DataOffset

The total size is 30 (0x1E) bytes.  

**PathDigest**:  
  A 16-byte MD5 hash computed from the file path that is stored in the manifest.
  The hash for the manifest entry is all 0's.  

**ChunkIndex**:  
  The file's first chunk index into the ChunkSizes array.  
  The number of chunks for a file can be derived from `ceil(FileSize / MaxChunkSize)`.  

**FileSize**:  
  The size in bytes of the uncompressed file.  
  *Note* this field is 5 bytes (uint40).*  

**DataOffset**:  
  The byte position of the file's first data chunk relative to the start of the file.  
  *Note this field is 5 bytes (uint40).*  

## FileDescriptors Array

## ChunkSizes Array

## Data Chunks

## Listing the Contents of an Archive

## Extracting an Archive

## Creating an Archive