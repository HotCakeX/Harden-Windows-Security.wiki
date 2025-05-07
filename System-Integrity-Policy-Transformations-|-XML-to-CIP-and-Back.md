## Introduction

This document provides an exhaustive exploration of the processes involved in transforming a System Integrity Policy (SiPolicy, aka App Control Policy, aka WDAC policy) from an XML representation into a binary format with a `.cip` extension, and subsequently reversing that transformation to reconstruct the original XML from the binary data. The XML format serves as a human-readable structure for defining policies that dictate system security and integrity, typically within a Windows environment. In contrast, the binary format is a compact, machine-readable rendition optimized for enforcement by the operating system. Understanding these conversions is paramount for ensuring that policies are accurately interpreted, applied, and maintained across different states of representation.

The transformations involve intricate manipulations at the byte level, precise structuring of data, and conditional logic to accommodate various policy components. This analysis delves into each step of these processes, elucidating the rationale behind design choices and the mechanisms that preserve data integrity throughout the conversions.

> [!TIP]\
> Everything explained in this document is implemented in the [AppControl Manager](https://github.com/HotCakeX/Harden-Windows-Security/wiki/AppControl-Manager).
>
> [**Download it from the Microsoft Store**](https://apps.microsoft.com/detail/9PNG1JDDTGP8)

## XML to Binary Transformation

The conversion from XML to binary is a multi-faceted process that transforms a verbose, structured text format into a concise, serialized byte sequence. This section outlines the key stages involved, from interpreting the XML to finalizing the binary output.

### Reading and Interpreting the XML

The transformation begins by accessing the XML file through a file stream, which allows the raw text to be read sequentially. The XML content is then deserialized into an object model that mirrors the policy's hierarchical structure. This model captures all elements of the policy—such as extended key usages (EKUs), file rules, signers, and secure settings—while preserving their relationships and attributes. The deserialization process ensures that optional elements are recognized and handled appropriately, setting the stage for their binary representation.

### Structuring the Binary Output

The binary file is constructed using two distinct streams: a header stream and a body stream. The header stream establishes a fixed-structure preamble that provides metadata and navigation cues for the policy data. The body stream, conversely, is a dynamic container that accumulates the detailed policy content. This separation allows for flexibility in constructing the body while ensuring that the header can be finalized with accurate references to the body's size and content.

### Header Construction

The header is meticulously crafted to serve as the entry point for interpreting the binary file. It commences with a 32-bit unsigned integer, set to a fixed value of 8, acting as a magic number to identify the file format. Following this are two 16-byte globally unique identifiers (GUIDs):

- **Policy Type GUID**: Derived from a string identifier within the policy, this GUID categorizes the policy's purpose (e.g., code integrity).
- **Platform GUID**: Optionally derived from a platform identifier string, or set to a zero-filled sequence if unspecified, this GUID indicates the target platform.

Subsequent elements include:

- **Option Flags**: A 32-bit unsigned integer encoding configuration options that influence policy behavior.
- **Counts of Elements**: Five 32-bit unsigned integers tallying the occurrences of EKUs, file rules, signers, update policy signers, and CI signers, respectively.
- **Policy Version**: A string (e.g., "1.2.3.4") converted into a 64-bit unsigned integer by parsing its four segments into 16-bit values, then split into two 32-bit writes for storage.

A placeholder for the body size, initially set to zero, concludes the header, to be updated once the body is complete.

### Body Construction

The body encapsulates the policy's substantive content, serialized into a memory stream for flexibility. Each component is written with attention to data alignment, length prefixes, padding, and terminators. Below are the key subsections:

#### Extended Key Usages (EKUs)

EKUs define permissible uses for certificates within the policy. Each EKU is serialized with a 32-bit length prefix indicating the byte count of its base64-encoded value, followed by the UTF-16 encoded string, padded to the next 4-byte boundary with zeros, and terminated by a 32-bit zero. This structure ensures unambiguous delineation of each EKU.

#### File Rules

File rules dictate permissions for specific files, sorted by type (Deny: 0, Allow: 1, FileAttrib: 2) and properties for consistency. Each rule includes:

- **Type**: A 32-bit unsigned integer specifying the rule category.
- **File Name**: An optional string with a 32-bit length prefix, UTF-16 byte array, 4-byte padding, and a 32-bit zero terminator; a single 32-bit zero if absent.
- **Minimum Version**: A version string converted to a 64-bit integer, written as two 32-bit segments; defaults to a maximum value for Deny rules without specification.
- **Hash**: A length-prefixed byte array, padded to 4 bytes, representing the file's cryptographic hash.

#### Signers

Signers identify trusted entities, comprising certificate details and references to EKUs or file rules. Each signer includes a name string (formatted as above), arrays of indices referencing EKUs and file rules, and optional attributes like sign time, serialized with consistent padding and termination.

#### Update Policy Signers and CI Signers

These subsets of signers follow a similar structure, differentiated by their roles in policy updates or code integrity enforcement, with indices linking to the main signer collection.

#### Signing Scenarios

Signing scenarios define contexts for policy application, each with a 32-bit identifier, product code, and arrays of signer indices, serialized sequentially with padding.

#### HVCI Options

Hypervisor-protected Code Integrity (HVCI) options are encoded as 32-bit flags, influencing kernel-level enforcement, written directly to the stream.

#### Secure Settings

Secure settings are sorted by provider, key, and value name, each comprising:

- **Provider and Key**: UTF-16 strings with length prefixes, padding, and terminators.
- **Value**: A type indicator (e.g., Boolean, integer) followed by the value, padded appropriately.

#### Versioned Blocks

Additional data blocks, identified by a 32-bit version (e.g., 3 for V3), extend the policy with properties like maximum file versions or AppIDs, parsed and written conditionally based on their identifier.

### Finalizing the Binary File

The body's total size is calculated and written back to the header's size placeholder. The header and body streams are then concatenated into a final file stream, ensuring that the binary output is cohesive and ready for system use.

### Data Not Included In The CIP Binary File

* IDs such as SignerID, FileRule IDs and so on.
* FriendlyName attributes of the elements.
* Signer Name which is the common name of the certificate the TBS Hash of which is specified in the Signer element.

<br>

<img src="https://github.com/HotCakeX/Harden-Windows-Security/raw/main/images/Gifs/1pxRainbowLine.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

<br>

## Binary to XML Transformation

The reverse process reconstructs the XML from the binary format, requiring careful parsing and mapping of binary data back to a structured object model.

### Reading the Binary Data

The binary file is accessed via a file stream and read using a binary reader configured for Unicode (UTF-16) encoding. This setup ensures that string data is interpreted correctly as it is extracted from the byte sequence.

### Header Parsing

Header parsing mirrors its construction:

- **Magic Number**: A 32-bit unsigned integer verified as 8, confirming the file format.
- **GUIDs**: Two 16-byte sequences for policy type and platform.
- **Flags and Counts**: 32-bit integers for options and element tallies.
- **Version**: Two 32-bit integers combined into a 64-bit value, then formatted as a dotted string.

The body size is read to determine the extent of subsequent data.

### Body Parsing

The body is parsed to reconstruct policy elements, with each component read in sequence:

#### Extended Key Usages (EKUs)

EKUs are read by interpreting the length prefix, extracting the UTF-16 string, and skipping padding and terminators. An ID is generated by hashing the base64 value, prefixed with "ID_EKU_".

#### File Rules

File rules are parsed by reading the type, file name (if present), minimum version (combined from two 32-bit reads), and hash. IDs are generated by hashing a composite of these attributes, prefixed according to type (e.g., "ID_ALLOW_").

#### Signers

Signers are reconstructed from their name, EKU and file rule indices (mapped to IDs), and additional attributes, with arrays populated based on count prefixes.

#### Update Policy and CI Signers

These are parsed similarly, with indices linking to the signer array, ensuring referential integrity.

#### Signing Scenarios

Scenarios are read by identifier, product code, and signer indices, mapped to their respective IDs.

#### HVCI Options

Flags are read directly as 32-bit integers.

#### Secure Settings

Settings are parsed by provider, key, and value, with type-specific handling for the value data.

#### Versioned Blocks

Blocks are identified by their version number, and additional properties are assigned to corresponding elements (e.g., maximum versions to file rules).

### Serializing to XML

The reconstructed policy object is serialized to XML with a custom namespace, suppressing empty attributes and elements for clarity. References (e.g., signer to EKU) are resolved by replacing indices with generated IDs, ensuring the XML reflects the original structure accurately.

<br>
