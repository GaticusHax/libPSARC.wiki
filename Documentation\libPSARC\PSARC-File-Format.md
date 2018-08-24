## Table of Contents

 - **[Overview](#overview)**  
 - **[Header](#header)**  
 - **[FileDescriptor Entry](#filedescriptor-entry)**  
 - **[FileDescriptors Array](#filedescriptors-array)**  
 - **[ChunkSizes Array](#chunksizes-array)**  
 - **[Data Chunks](#data-chunks)**  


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

| Offset    | Size      | Type   | Name
|--------------|---------------|--------|-----------------
| o0 = 0x0000  | _[s0](#s0)_   | struct | [Header](header)
| o1 = o0 + s0 | _[s1](#s1)_   | array  | [FileDescriptors](#filedescriptors-array)
| o2 = o1 + s1 | s2 = o3 - o2  | array  | [ChunkSizes](#chunksizes-array)
| _[o3](#o3)_  | s3 = EOF - o3 | byte[] | [ChunkData](#data-chunks)

| **_legend_**:          |                                               |  
|------------------------|-----------------------------------------------|  
| <a name="s0" /> _s0_ = | _sizeof([Header](#header))_  
| <a name="s1" /> _s1_ = | _[Header.FileDescriptorSize](#header-filedescriptorsize) * [Header.FileCount](#header-filecount)_  
| <a name="o3" /> _o3_ = | _[Header.DataOffset](#header-dataoffset)_  


## Header
| Offset | Size   | Type   | Name              
|--------|--------|--------|-------------------
| 0x0000 | 0x0004 | char[] | [Magic](#header-magic)
| 0x0004 | 0x0004 | uint32 | [Version](#header-version)
| 0x0008 | 0x0004 | char[] | [CompressionType](#header-compressiontype)
| 0x000C | 0x0004 | uint32 | [DataOffset](#header-dataoffset)
| 0x0010 | 0x0004 | uint32 | [FileDescriptorSize](#header-filedescriptorsize)
| 0x0014 | 0x0004 | uint32 | [FileCount](#header-filecount)
| 0x0018 | 0x0004 | uint32 | [MaxChunkSize](#header-maxchunksize)
| 0x001C | 0x0004 | uint32 | [Flags](#header-flags)

Total size = 32 (0x20) bytes.  

| Name | Description |  
|------|-------------|  
| <a name="header-magic"/>              Magic              | Always "PSAR".  
| <a name="header-version"/>            Version            | High short is Major, Low short is Minor version.  
| <a name="header-compressiontype"/>    CompressionType    | Defines the compression type used for all files.  
|                                                          | _For optimization, some chunks may not be compressed regardless of this setting.  
|                                                          | 0x0000 = no compression used.  
|                                                          | "zlib" = use zlib (deflate) compression. _default_  
|                                                          | "lzma" = lzma compression.  
| <a name="header-dataoffset"/>         DataOffset         | The byte position of the first data chunk relative to the start of the file.  
| <a name="header-filedescriptorsize"/> FileDescriptorSize | The size of each entry in the [FileDescriptors](#filedescriptors-array) array.  
| <a name="header-filecount"/>          FileCount          | The number of files stored in the archive.  
| <a name="header-maxchunksize"/>       MaxChunkSize       | Each uncompressed data chunk is less than or equal to MaxChunkSize.  
|                                                          | Also determines byte-width of integers stored in [ChunkSizes](#chunksizes-array).  
| <a name="header-flags"/>              Flags              | bit 1 (0x01): Case-Insensitive Paths  
|                                                          | bit 2 (0x02): Absolute Paths  
|                                                          | bit 3 (0x04): Encrypted (rijndael)  
|                                                          | ???  

## FileDescriptors Array
_see also: [FileDescriptor Entry](#filedescriptor-entry)_  

## FileDescriptor Entry
_see also: [FileDescriptors Array](#filedescriptors-array)_  

Each entry in the [FileDescriptors](#filedescriptors-array) array is a structure containing the information needed
to locate and extract all the chunks for a file.

The size of each entry is explicitly defined in [Header.FileDescriptorSize](#headerfiledescriptorsize), which could suggest
that the FileDescriptor structure may vary, either with custom data or different PSARC format versions.  

The default structure (observed in format v1.4 used by No Mans Sky) is described here.  

| Offset | Size   | Type   | Name
|--------|--------|--------|------------
| 0x0000 | 0x0010 | byte[] | [PathDigest](#filedescriptorpathdigest)
| 0x0010 | 0x0004 | uint32 | [ChunkIndex](#filedescriptorchunkindex)
| 0x0014 | 0x0005 |*uint40*| [FileSize](#filedescriptorfilesize)
| 0x0019 | 0x0005 |*uint40*| [DataOffset](#filedescriptordataoffset)

The total size is 30 (0x1E) bytes.  

#### FileDescriptor.PathDigest:  
  A 16-byte MD5 hash computed from the file path that is stored in the manifest.
  The hash for the manifest entry is all 0's.  

#### FileDescriptor.ChunkIndex:  
  The file's first chunk index into the [ChunkSizes](#chunksizes-array) array.  
  The number of chunks for a file can be derived with  
  - ceil([FileSize](#filedescriptorfilesize) / [Header.MaxChunkSize](#headermaxchunksize).  

#### FileDescriptor.FileSize:  
  The size in bytes of the uncompressed file.  
  *Note* this field is 5 bytes (uint40).*  

#### FileDescriptor.DataOffset:  
  The byte position of the file's first data chunk relative to the start of the file.  
  *Note this field is 5 bytes (uint40).*  

## ChunkSizes Array

## Data Chunks

## Listing the Contents of an Archive

## Extracting an Archive

## Creating an Archive