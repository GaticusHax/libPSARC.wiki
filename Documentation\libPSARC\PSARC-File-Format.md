## Table of Contents

 - **[Overview](#overview)**  
 - **[Header](#header)**  
 - **[FileDescriptor Entry](#fdentry)**  
 - **[FileDescriptors Array](#fdlist)**  
 - **[ChunkSizes Array](#cslist)**  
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
| o0 = 0x0000  | _[s0](#s0)_   | struct | [Header](#header)          | <a name="s0" /> _s0_ = _sizeof([Header](#header))
| o1 = o0 + s0 | _[s1](#s1)_   | array  | [FileDescriptors](#fdlist) | <a name="s1" /> _s1_ = _[Header.FileDescriptorSize](#header-fds) * [Header.FileCount](#header-fc)_  
| o2 = o1 + s1 | s2 = o3 - o2  | array  | [ChunkSizes](#cslist)      |
| _[o3](#o3)_  | s3 = EOF - o3 | byte[] | [ChunkData](#data-chunks)  | <a name="o3" /> _o3_ = _[Header.DataOffset](#header-do)_


## Header
Total size = 32 (0x20) bytes  

<table><thead><td><b>Offset</b></td><td><b>Size</b></td><td><b>Type</b></td><td><b>Name</b></td><td><b>Description</b></td></thead><tbody>
 <tr><td><a name="header-magic">  0x0000</td><td>0x004</td><td>char[]</td><td><b>Magic</b></a></td><td>
  Always "PSAR".
 </td></tr>
 <tr><td><a name="header-version">0x0004</td><td>0x004</td><td>uint32</td><td><b>Version</b></a></td><td>
  High short is Major, Low short is Minor version.
 </td></tr>
 <tr><td><a name="header-ct">     0x0008</td><td>0x004</td><td>char[]</td><td><b>CompressionType</b></a></td><td><p>
Defines the compression type used for all files.<br/>
<i>For optimization, some chunks may not be compressed regardless of this setting.</i><br/>
  </p><table><thead><td><b>Type Value</b></td><td><b>Description</b></td></thead><tbody>
   <tr><td><b>0x0000</b></td><td>no compression used.</td></tr>
   <tr><td><b>"zlib"</b></td><td>use zlib (deflate) compression. <b><i>default</i></b></td></tr>
   <tr><td><b>"lzma"</b></td><td>lzma compression.</td></tr>
  </tbody></table>
 </td></tr>
 <tr><td><a name="header-do">     0x000C</td><td>0x004</td><td>uint32</td><td><b>DataOffset</b></a></td><td>
  The byte position of the first data chunk relative to the start of the file.  
 </td></tr>
 <tr><td><a name="header-fdsize"> 0x0010</td><td>0x004</td><td>uint32</td><td><b>FileDescriptorSize</b></a></td><td>
  The size of each entry in the <a href="#fdlist">FileDescriptors</a> array.
 </td></tr>
 <tr><td><a name="header-fc">     0x0014</td><td>0x004</td><td>uint32</td><td><b>FileCount</b></a></td><td>
  The number of files stored in the archive.
 </td></tr>
 <tr><td><a name="header-mcs">    0x0018</td><td>0x004</td><td>uint32</td><td><b>MaxChunkSize</b></a></td><td>
  Each uncompressed data chunk is less than or equal to MaxChunkSize.<br/>
  Also determines byte-width of integers stored in <a href="#cslist">ChunkSizes</a>.
 </td></tr>
 <tr><td><a name="header-flags">  0x001C</td><td>0x004</td><td>uint32</td><td><b>Flags</b></a></td><td>
  <table><tbody>
   <tr><td>bit 0 (0x01)</td><td>Case-Insensitive Paths</td></tr>
   <tr><td>bit 1 (0x02)</td><td>Absolute Paths        </td></tr>
   <tr><td>bit 2 (0x04)</td><td>Encrypted (rijndael)  </td></tr>
   <tr><td>bit 3 to 7  </td><td>unused/unknown        </td></tr>
  </tbody></table>
 </td></tr>
</tbody></table>


## <a name="fdlist"/>FileDescriptors Array
_see also: [FileDescriptor Entry](#fdentry)_  

## <a name="fdentry"/>FileDescriptor Entry
_see also: [FileDescriptors Array](#fdlist)_  

Each entry in the [FileDescriptors](#fdlist) array is a structure containing the information needed
to locate and extract all the chunks for a file.

The size of each entry is explicitly defined in [Header.FileDescriptorSize](#header-fds), which could suggest
that the FileDescriptor structure may vary, either with custom data or different PSARC format versions.  

The default structure (observed in format v1.4 used by No Mans Sky) is described here.  

Total size = 30 (0x1E) bytes  

<table><thead><td><b>Offset</b></td><td><b>Size</b></td><td><b>Type</b></td><td><b>Name</b></td><td><b>Description</b></td></thead><tbody>
  <tr><td><a name="fd-pd"/> 0x0000</td><td>0x0010</td><td>byte[]</td><td><b>PathDigest<b/></td><td>
   A 16-byte MD5 hash computed from the file path that is stored in the manifest.<br/>
   The hash for the manifest entry is all 0's.<br/>
  </td></tr>
  <tr><td><a name="fd-ci"/> 0x0010</td><td>0x0004</td><td>uint32</td><td><b>ChunkIndex<b/></td><td>
   The file's first chunk index into the <a href="#cslist">ChunkSizes</a> array.<br/>
   The number of chunks for a file can be derived with<br/><br/>
   ChunkCount = ceil( <a href="#fd-fs">FileSize</a> / <a href="#header-mcs">Header.MaxChunkSize</a> ).<br/>
  </td></tr>
  <tr><td><a name="fd-fs"/> 0x0014</td><td>0x0005</td><td>uint40</td><td><b>FileSize  <b/></td><td>
   The size in bytes of the uncompressed file.<br/>
   <i><b>Note</b> this field is 5 bytes (uint40).</i><br/>
  </td></tr>
  <tr><td><a name="fd-do"/> 0x0019</td><td>0x0005</td><td>uint40</td><td><b>DataOffset<b/></td><td>
   The byte position of the file's first data chunk relative to the start of the file.<br/>
   <i><b>Note</b> this field is 5 bytes (uint40).</i><br/>
  </td></tr>
</tbody></table>


## ChunkSizes Array

## Data Chunks

## Listing the Contents of an Archive

## Extracting an Archive

## Creating an Archive