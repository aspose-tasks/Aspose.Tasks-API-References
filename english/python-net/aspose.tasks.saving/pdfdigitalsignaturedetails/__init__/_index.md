---
title: PdfDigitalSignatureDetails constructor
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.tasks.saving/pdfdigitalsignaturedetails/__init__/
---

<a id="member-__init__"></a>

## PdfDigitalSignatureDetails(certificate, reason, location, signature\_date, hash\_algorithm) {#member-__init__-e6e143b452fbdc618bcd}

Initializes a new instance of the [PdfDigitalSignatureDetails](/tasks/python-net/aspose.tasks.saving/pdfdigitalsignaturedetails/) class.

```python
def __init__(self, certificate: bytes | bytearray | None, reason: str, location: str, signature_date: datetime.datetime, hash_algorithm: aspose.tasks.saving.PdfDigitalSignatureHashAlgorithm) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`certificate`|`bytes \| bytearray \| None`|The System.Security.Cryptography.X509Certificates.X509Certificate2 instance to sign with.|
|`reason`|`str`|The reason of signing.|
|`location`|`str`|The location of signing.|
|`signature_date`|`datetime.datetime`|The date of signing.|
|`hash_algorithm`|[`aspose.tasks.saving.PdfDigitalSignatureHashAlgorithm`](/tasks/python-net/aspose.tasks.saving/pdfdigitalsignaturehashalgorithm/)|The hash algorithm of signing.|

## See Also

* module [aspose.tasks.saving](/tasks/python-net/aspose.tasks.saving/)
* class [PdfDigitalSignatureDetails](/tasks/python-net/aspose.tasks.saving/pdfdigitalsignaturedetails/)

