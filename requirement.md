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
|----:|:------|------:|:--------|
|   1 |JumpBoot| Any (except `EBh` `76h` `90h`) |
|   2 |FileSystemName| Any (except `EXFAT   `) |
|   3 |MustBeZero| Any (except all zero) |
|   4 |PartitionOffset| Wrong madia-relative offset of the partition |