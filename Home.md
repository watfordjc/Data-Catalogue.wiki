# Cataloguing Data

Data-Catalogue needs a record of design choices, both for the design stage and the implementation change. This wiki, in combination with other sources such as my gemlog and some of my GitHub projects/repositories, should eventually provide enough information.

The aim is to have a catalogue system that knows everywhere a piece of data is, physically.

Data-Catalogue is part of the [**Data Backups and Archiving GitHub Project**](https://github.com/users/watfordjc/projects/2).

If a file is a 75 GiB ISO on a hard disk, and is split into 75 1 GiB files on tape, the catalogue should not only be able to point at the particular hard disk and the particular tape, but should be able to say which blocks on the disk and tape make up the file.

As an ISO file is static, it should also be possible to search the catalogue for a file contained within the ISO and be pointed at which sectors within the ISO contain the file directory listing and the file bytes, as well as everywhere the ISO file itself is located.

In order to realise such a system this project will need to create a system that can (a) identify everything where data can be stored, and (b) index and categorise every piece of stored data.

This project is going to have an initial focus on (a) - uniquely identify every piece of physical storage media, and then drill down into the media and gather any necessary metadata (such as partition table identifiers, partition identifiers, and volume labels).

It will then move on to (b) - choosing/creating a suitable cataloguing file format or schema, deciding what metadata should be included in the catalogue, deciding how to curate different categories of data and how that should be indexed in the catalogue, and deciding how best to index files and track changes to those files.

This project will be the end-goal of my data organisation efforts. Every music recording, every livestream, every photo, every e-mail, every Tweet, this very page, all indexed, cross-referenced, and catalogued.

Perhaps the simplest categorisation to start off with is (1) *who* created the data, and (2) whether the data is static, dynamic, or transient.
* Did I create the data or did someone else?
* Is it a derivative work or am I a contributor?
* How long should temporary transient data be allowed to exist before it is required to be catalogued and/or redefined as static/dynamic data?
* If a document gets printed or e-mailed, that exact revision of the document is static even if the document itself can be further changed.

The problem with identifying the uniquely identifying the storage media first: I am going to have a list of unique identifiers with metadata linked to them, but an undefined method of storing that data.

## Identifying Storage

This is being worked on in [issue #1: Assign OID arcs for data media OIDs](https://github.com/watfordjc/Data-Catalogue/issues/1).

There are several ways to identify storage devices, but a globally unique identifier is needed for each drive that remains static even if the drive is reformatted. Data-Catalogue will use OIDs as unique identifiers for drives.

For HDDs, SSDs, and NVMe drives, this will be the drive's World Wide Name (WWN) converted to an OID. Due to issues with UAS/UASP implementations masking WWN and other information, USB disk drives will use the WWN when possible.

For USB drives, this will probably be a version 5 UUID (namespace not yet defined) converted to an OID. The name parameter will probably be a concatenation of the Vendor ID (VID), Product ID (PID), and Serial Number (SERNO). I am not sure if revision number (REV?) should be included - further research needed.

For MMC drives such as SD cards, this will probably be the 16-byte (128-bit) Card Identification (CID) converted to an OID.

For LTO tapes, this will probably be a version 5 UUID (namespace not yet defined) converted to an OID. The name parameter will probably be the cartridge manufacturer (LTO-CM attribute 0x0400, 8 ASCII characters, space-padded) and the cartridge serial number (LTO-CM attribute 0x0401, 32 ASCII characters, space padded). 

For optical media (CDs, DVDs, BDs), more research is needed. Pressed discs may have unique identifiers physically on the disc, but it is unlikely these are machine readable.

No OID arcs will be allocated for any of the above uses until I have defined the exact method for converting an identifier into an OID. An OID arc for automatic OID assignment for 8-byte (64-bit) WWNs will likely be allocated first.

## Identifying Partition Tables

A partition table may be found on some partitioned devices such as disk drives. 

GPT-style partition tables will use the GUID Partition Table UUID (PTUUID).

MBR-style partition tables will use the MBR Signature.

Rare-style partition tables (APM, BSD, PC98, VTOC8, etc.) will not be supported

Unknown-style partition tables (unformatted disks, raw disks, encrypted disks) will need a way to be identified.