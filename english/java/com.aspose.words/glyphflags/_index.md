---
title: GlyphFlags
linktitle: GlyphFlags
second_title: Aspose.Words for Java
description: Glyph flags in Java.
type: docs
weight: 364
url: /java/com.aspose.words/glyphflags/
---

**Inheritance:**
java.lang.Object
```
public class GlyphFlags
```

Glyph flags.
## Fields

| Field | Description |
| --- | --- |
| [SAFE_TO_INSERT_TATWEEL](#SAFE-TO-INSERT-TATWEEL) | In scripts that use elongation (Arabic, Mongolian, Syriac, etc.), this flag signifies that it is safe to insert a U+0640 TATWEEL character before this cluster for elongation. |
| [UNSAFE_TO_BREAK](#UNSAFE-TO-BREAK) | Indicates that if input text is broken at the beginning of the cluster this glyph is part of, then both sides need to be re-shaped, as the result might be different. |
| [UNSAFE_TO_CONCAT](#UNSAFE-TO-CONCAT) | Indicates that if input text is changed on one side of the beginning of the cluster this glyph is part of, then the shaping results for the other side might change. |
| [length](#length) |  |
## Methods

| Method | Description |
| --- | --- |
| [fromName(String glyphFlagsName)](#fromName-java.lang.String) |  |
| [fromNames(Set glyphFlagsNames)](#fromNames-java.util.Set) |  |
| [getName(byte glyphFlags)](#getName-byte) |  |
| [getNames(byte glyphFlags)](#getNames-byte) |  |
| [getValues()](#getValues) |  |
| [toString(byte glyphFlags)](#toString-byte) |  |
| [toStringSet(byte attr)](#toStringSet-byte) |  |
### SAFE_TO_INSERT_TATWEEL {#SAFE-TO-INSERT-TATWEEL}
```
public static byte SAFE_TO_INSERT_TATWEEL
```


In scripts that use elongation (Arabic, Mongolian, Syriac, etc.), this flag signifies that it is safe to insert a U+0640 TATWEEL character before this cluster for elongation. This flag does not determine the script-specific elongation places, but only when it is safe to do the elongation without interrupting text shaping.

### UNSAFE_TO_BREAK {#UNSAFE-TO-BREAK}
```
public static byte UNSAFE_TO_BREAK
```


Indicates that if input text is broken at the beginning of the cluster this glyph is part of, then both sides need to be re-shaped, as the result might be different.

### UNSAFE_TO_CONCAT {#UNSAFE-TO-CONCAT}
```
public static byte UNSAFE_TO_CONCAT
```


Indicates that if input text is changed on one side of the beginning of the cluster this glyph is part of, then the shaping results for the other side might change.

### length {#length}
```
public static int length
```


### fromName(String glyphFlagsName) {#fromName-java.lang.String}
```
public static byte fromName(String glyphFlagsName)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| glyphFlagsName | java.lang.String |  |

**Returns:**
byte
### fromNames(Set glyphFlagsNames) {#fromNames-java.util.Set}
```
public static byte fromNames(Set glyphFlagsNames)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| glyphFlagsNames | java.util.Set |  |

**Returns:**
byte
### getName(byte glyphFlags) {#getName-byte}
```
public static String getName(byte glyphFlags)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| glyphFlags | byte |  |

**Returns:**
java.lang.String
### getNames(byte glyphFlags) {#getNames-byte}
```
public static Set getNames(byte glyphFlags)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| glyphFlags | byte |  |

**Returns:**
java.util.Set
### getValues() {#getValues}
```
public static byte[] getValues()
```




**Returns:**
byte[]
### toString(byte glyphFlags) {#toString-byte}
```
public static String toString(byte glyphFlags)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| glyphFlags | byte |  |

**Returns:**
java.lang.String
### toStringSet(byte attr) {#toStringSet-byte}
```
public static String toStringSet(byte attr)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| attr | byte |  |

**Returns:**
java.lang.String
