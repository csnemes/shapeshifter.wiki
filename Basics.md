## Serialize and Deserialize objects

Define your serializable object graph using **DataContract** and **DataMember** attributes.

    [DataContract]
    [Shapeshifter]
    public class Customer
    {
        [DataMember]
        public string Name {get; set;}
    }

Mark your root classes with **Shapeshifter** attribute. You only need to mark those classes that you feed into the serializer directly. Classes which are part of the serialization hierarchy required to have the **DataContract** attribute only.

Create a Shapeshifter serializer and use the Serialize and Deserialize method.

    public void Example(Customer customer)
    {
        var serializer = new Shapeshifter<Customer>();
        var storedFormat = serializer.Serialize(customer);
        // ....
        var deserializedCustomer = serializer.Deserialize(storedFormat);
    }