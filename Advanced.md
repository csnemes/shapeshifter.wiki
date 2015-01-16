# Advanced Topics

## Location of custom deserializers
There are two possibilities to place custom deserializers.  
You can put them in the same class, this way you have all your conversion methods next to the class they work on.

    [DataContract]
    [ShapeshifterRoot]
    public class MyClass
    {
        [DataMember]
        public int Id { get; set; }
        ...

        [Deserializer("MyClass", 5453422)]
        private static object TransformFromVersionOne(IShapeshifterReader reader)
        { ...  }
    }

Shapeshifter will automatically detect these methods.   
The other option is to create separate classes for each version change, grouping together changes from a specific version.

    public class TransformFromVersionOne
    {
        [Deserializer("MyClass", 5453422)]
        private static object TransformMyClass(IShapeshifterReader reader)
        { ...  }

        [Deserializer("OtherClass", 6534234)]
        private static object TransformOtherClass(IShapeshifterReader reader)
        { ...  }
    }

When you choose this option you must tell Shapeshifter the location of the conversion methods by specifying them as well-known types.

    new ShapeshifterSerializer<MyClass>(new [] {typeof(TransformFromVersionOne)})

##Creating custom serializers
Usually it's better to let shapeshifter create the serializer for you based on attributes used, but there are some scenarios when it can be helpful to create custom serializers.

###Serialize a class without a DataContract attribute
If for some reason you cannot apply **[DataContract]** attribute on a class you are still to serialize it with the help of custom serializers. Custom serializers are static methods with a specific signature and the **[Serializer]** attribute applied on them.

    [Serializer(typeof(MyClass))]
    public static void Serializer(IShapeshifterWriter writer, MyClass itemToSerialize)
    {
        writer.Write("Value", itemToSerialize.Value);
    }
  
The serializer will call this method for each MyClass instance and pass over an IShapeshifterWriter. You must use the writer to serialize the class.

When only type specified for the **Serializer** attribute without a version number the serializer will always call the given method. If a version number is specified it will only be invoked for the specific version of the class to be serialized (This should be very exceptional.).

The same approach also applies for the deserialization. The deserializer method gets a readed and must return the deserialized instance. Here specifying the version makes more sense as multiple versions can exist on the storage. When specifying what to deserialize you either use the type or the name of the class.

    [Deserializer(typeof(NonDataContractClass), 2)]
    private static NonDataContractClass DeserializerVersion2(IShapeshifterReader reader)
    {
        var val = reader.Read<int>("Value");
        return new NonDataContractClass() { Value = val.ToString() };
    }

    [Deserializer("NonDataContractClass", 1)]
    private static NonDataContractClass DeserializerVersion1(IShapeshifterReader reader)
    {
        var val = reader.Read<string>("Value");
        return new NonDataContractClass() { Value = val };
    }

###Serialize a tree of classes having a common ancestor without specifying serializer for each class separately
It might happen that you have a complex type hierarchy where you have a root type with all the serializable fields and a lot of child types where the difference is only behaviour. (Imagine a scenario where for type safety reasons we have a StringValueTypeBase type which wraps just a string value and a lot of child types like CustomerId, OrderId, CustomerName.) In such case you must handle the serialization and deserialization for each type separately. When it is done automatically it is not a problem. However if for some reason the root type is not serializable (missing DataContract attribute, etc.) you must create a custom serializer for each type separately. This is where the ForAllDescendants property of the **[Serializer]** and **[Deserializer]** attributes come in handy. When specified on one of these attributes the serializer will call the custom serializer/deserializer method for all descendants of the type specified.



###Serialize a tree of classes having a common generic ancestor without specifying serializer for each class separately
 
