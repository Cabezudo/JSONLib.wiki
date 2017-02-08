These items will be released in future versions of JSONLib.

We would like to hear your opinion and ideas! To discuss this and other items, please check the issues list.

## JSONLib (1.0.0)

### Coverage
The best coverage we can reach.

### JSON string to Java Bean.
Now you need to do this manually. But the idea is have some method. You have a bean with properties. We want to create a Java Bean with the values for the JSON string. If the value is in the JSON string but isn't in the Bean nothing happen. If the property is in the bean but isn't in the JSON string we have two options: if the property is annotated like ``@Required`` a conversion exception is throw; if the property is not annotated nothing happen.

### JSON string to POJO.
Now you need to do this manually. But the idea is have some method. You have a POJO with properties, constructors and setters. We want to create a Java object using the values of the JSON string. If the POJO has a constructor the creator must use it to create the object. In order to protect the internal state, then use the setters to set the values of properties.