## General
### Who started this project?
JSONLib was created as part of Sofía platform and was started by Esteban Cabezudo.

### Who works on this project?
Cobertura is currently developed by
* Esteban cabezudo

with help from other supporters of open source development. 

### Can I help?
Yes! Just check out the most recent code from our [Git repository](https://github.com/cabezudo/JSONLib) and start hacking. Some ideas on how to contribute are detailed on [this page](https://github.com/cabezudo/JSONLib/wiki/How-to-contribute)

### Who should I contact with questions?
I don't have mailing list yet. Please come back the next week. I promise.

### Why should I use JSONLib instead of one of the other JSONLib?
I like to think JSONLib is very flexible. But, you tell me. Please.

### What do I need to use JSONLib?
JSONLib should work on any platform with with Java 7 or newer. Nothing more.

## Usage
Please. See the index.es.html for use. I'm going to put the english version here in a couple of weeks.
Try first with a:

```java
JSONObject jsonObject = new JSONObject();
jsonObject.add(new JSONPair("name", "Esteban"));
jsonObject.add(new JSONPair("lastName", "Cabezudo"));
jsonObject.add(new JSONPair("height", 1.84));

String jsonStringObject = jsonObject.toJSON();
System.out.println(jsonStringObject);```