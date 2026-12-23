---
title: ProjectServerCredentials constructor
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.tasks/projectservercredentials/__init__/
---

<a id="member-__init__"></a>

## ProjectServerCredentials(site\_url, auth\_token) {#member-__init__-e58fd853ffe684355fa0}

Initializes a new instance of the [ProjectServerCredentials](/tasks/python-net/aspose.tasks/projectservercredentials/) class using URL of SharePoint site and valid SPOIDCRL authorization token for SharePoint's PWA (Project Web Access) site.

```python
def __init__(self, site_url: str, auth_token: str, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`site_url`|`str`|The URL of PWA (Project Web Access) API of Project Online.|
|`auth_token`|`str`|The authorization token (SPOIDCRL) for SharePoint's PWA (Project Web Access) site.|

### Remarks

Use this constructor to connect to ProjectOnline when you already have AuthToken for your SharePoint Online site.

## ProjectServerCredentials(site\_url, user\_name, password) {#member-__init__-564059ac0cc68766dab2}

Initializes a new instance of the [ProjectServerCredentials](/tasks/python-net/aspose.tasks/projectservercredentials/) class using URL of SharePoint site, user name and password.

```python
def __init__(self, site_url: str, user_name: str, password: str, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`site_url`|`str`|The URL of PWA (Project Web Access) API of Project Online.|
|`user_name`|`str`|The user name for the SharePoint site.|
|`password`|`str`|The password for the SharePoint site.|

### Remarks

Use this constructor to connect to ProjectOnline. Please note that legacy authentication should be enabled in your Azure portal and Office 365 Admin center.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [ProjectServerCredentials](/tasks/python-net/aspose.tasks/projectservercredentials/)

