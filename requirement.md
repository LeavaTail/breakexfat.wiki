# Requirement

## What is breakexfat

The utilities to break exFAT filesystem image that is given by argument.

## Functional Requirement

* Output any broken exFAT filesystem Image
* User can see the difference between before and after

## Non-function Requirement

* User need to input 'Y' before break image

## Broken image

Summarize broken image based on [exFAT file system sprcification](https://docs.microsoft.com/en-us/windows/win32/fileio/exfat-specification)

### Main and Backup Boot Sector Structure

| SNo | Field | Value | Remarks |
|----:|:------|:------|:--------|
|   1 |JumpBoot| Any (except `EBh` `76h` `90h`) |
|   2 |FileSystemName| Any (except `EXFAT   `) |
|   3 |MustBeZero| Any (except all zero) |
|   4 |PartitionOffset| Wrong madia-relative offset of the partition |
|   5 |VolumeLength| less than `pow(2, 20)/pow(2, BytePerSectorShift)` |
|   6 |VolumeLength| more than `pow(2, 64) - 1` |
|   7 |FatOffset| less than `24` |
|   8 |FatOffset| more than `ClusterHeapOffset - (FatLength * NumberOfFats)` |
|   9 |FatLength| less than `(ClusterCound + 2) * 2 / pow(2, BytePerSectorShift)` |
|  10 |FatLength| more than `(ClusterHeapOffset - FatOffset)` |
|  11 |ClusterHeapOffset| less than `(FatOffset + FatLength * NumberOfFats)` |
|  12 |ClusterHeapOffset| more than `pow(2, 32 - 1)` |
|  13 |ClusterHeapOffset| more than `VolumeLength - (ClustCount * pow(2, SectorsPerClusterShift))` |
|  14 |ClusterCount| more than `(VolumeLength - ClusterHeapOffset) / pow(2, SectorPerClusterShift)` | rounded down to the nearest integer |
|  15 |ClusterCount| more than `pow(2, 32) - 11` |
|  16 |FirstClusterOfRootDirectory| less than `2` |
|  17 |FirstClusterOfRootDirectory| more than `ClusterCount + 1` |


