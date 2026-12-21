---
title: MeteredTokenSession
linktitle: MeteredTokenSession
second_title: Aspose.Words for Java
description: Customer-specific credentials and in-memory token never writes to disk in Java.
type: docs
weight: 474
url: /java/com.aspose.words/meteredtokensession/
---

**Inheritance:**
java.lang.Object
```
public class MeteredTokenSession
```

Customer-specific credentials and in-memory token; never writes to disk.
## Constructors

| Constructor | Description |
| --- | --- |
| [MeteredTokenSession(String publicKey, String privateKey, String suppliedToken)](#MeteredTokenSession-java.lang.String-java.lang.String-java.lang.String) | Initializes a new instance of this class. |
## Methods

| Method | Description |
| --- | --- |
| [beforeSend(HttpURLConnection request, OutputStream stream)](#beforeSend-java.net.HttpURLConnection-java.io.OutputStream) |  |
| [getAccessToken()](#getAccessToken) |  |
| [invalidate()](#invalidate) |  |
| [isOffline()](#isOffline) |  |
| [isUnavailable(Exception e)](#isUnavailable-java.lang.Exception) |  |
| [isValid()](#isValid) |  |
| [processResponse(HttpURLConnection response, String result, String error)](#processResponse-java.net.HttpURLConnection-java.lang.String-java.lang.String) |  |
| [processUrl(String url)](#processUrl-java.lang.String) |  |
### MeteredTokenSession(String publicKey, String privateKey, String suppliedToken) {#MeteredTokenSession-java.lang.String-java.lang.String-java.lang.String}
```
public MeteredTokenSession(String publicKey, String privateKey, String suppliedToken)
```


Initializes a new instance of this class.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| publicKey | java.lang.String |  |
| privateKey | java.lang.String |  |
| suppliedToken | java.lang.String |  |

### beforeSend(HttpURLConnection request, OutputStream stream) {#beforeSend-java.net.HttpURLConnection-java.io.OutputStream}
```
public synchronized void beforeSend(HttpURLConnection request, OutputStream stream)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| request | java.net.HttpURLConnection |  |
| stream | java.io.OutputStream |  |

### getAccessToken() {#getAccessToken}
```
public synchronized String getAccessToken()
```




**Returns:**
java.lang.String
### invalidate() {#invalidate}
```
public synchronized void invalidate()
```




### isOffline() {#isOffline}
```
public synchronized boolean isOffline()
```




**Returns:**
boolean
### isUnavailable(Exception e) {#isUnavailable-java.lang.Exception}
```
public static boolean isUnavailable(Exception e)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| e | java.lang.Exception |  |

**Returns:**
boolean
### isValid() {#isValid}
```
public boolean isValid()
```




**Returns:**
boolean
### processResponse(HttpURLConnection response, String result, String error) {#processResponse-java.net.HttpURLConnection-java.lang.String-java.lang.String}
```
public void processResponse(HttpURLConnection response, String result, String error)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| response | java.net.HttpURLConnection |  |
| result | java.lang.String |  |
| error | java.lang.String |  |

### processUrl(String url) {#processUrl-java.lang.String}
```
public String processUrl(String url)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| url | java.lang.String |  |

**Returns:**
java.lang.String
