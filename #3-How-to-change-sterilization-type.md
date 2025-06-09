## 💾 Serialization in Hotel.cs

The `Hotel` class is responsible for saving and loading hotel data. All serialization and deserialization happen directly inside this class using the `Newtonsoft.Json` library.

### 🔧 Methods for serialization:

#### `SaveToFile()`

Serializes the `Hotel` object into a formatted JSON string and writes it to `HotelData.json`:
```csharp
string hotelJson = JsonConvert.SerializeObject(this, Formatting.Indented);
File.WriteAllText(filePathHotel, hotelJson);
```

#### `LoadFromFile()`

Reads the JSON string from `HotelData.json` and deserializes it into a `Hotel` object:
```csharp
string hotelJson = File.ReadAllText(filePathHotel).Trim();
hotel = JsonConvert.DeserializeObject<Hotel>(hotelJson) ?? new Hotel();
```

#### `DeleteFileInfo()`

Clears or deletes the file:
```csharp
File.WriteAllText(filePathHotel, string.Empty); // or File.Delete(filePathHotel);
```

## 🧩 Changing the serialization format

You can easily replace JSON with another format. Below are examples for XML and Binary serialization.

### 📘 Example: XML Serialization

1. Add this at the top of your file:
```csharp
using System.Xml.Serialization;
```

2. Replace the `SaveToFile` method:
```csharp
    string filePath = Path.Combine("Files", "HotelData.xml");
    XmlSerializer serializer = new XmlSerializer(typeof(Hotel));
    using (FileStream fs = new FileStream(filePath, FileMode.Create))
    {
        serializer.Serialize(fs, this);
    }
```

3. Replace the `LoadFromFile` method:
```csharp
    string filePath = Path.Combine("Files", "HotelData.xml");
    if (File.Exists(filePath))
    {
        XmlSerializer serializer = new XmlSerializer(typeof(Hotel));
        using (FileStream fs = new FileStream(filePath, FileMode.Open))
        {
            return (Hotel)serializer.Deserialize(fs);
        }
    }
    return new Hotel();
```

### 💾 Example: Binary Serialization

1. Add at the top:

```csharp
using System.Runtime.Serialization.Formatters.Binary;
```

2. Replace `SaveToFile`:

```csharp
    string filePath = Path.Combine("Files", "HotelData.bin");
    BinaryFormatter formatter = new BinaryFormatter();
    using (FileStream fs = new FileStream(filePath, FileMode.Create))
    {
        formatter.Serialize(fs, this);
    }
```

3. Replace `LoadFromFile`:

```csharp
    string filePath = Path.Combine("Files", "HotelData.bin");
    if (File.Exists(filePath))
    {
        BinaryFormatter formatter = new BinaryFormatter();
        using (FileStream fs = new FileStream(filePath, FileMode.Open))
        {
            return (Hotel)formatter.Deserialize(fs);
        }
    }
    return new Hotel();
```

⚠️ Note: BinaryFormatter is obsolete and should be used only for learning purposes or in trusted environments.

📂 All serialized files are located in the `/Files` folder.
To change the path or filename, edit the corresponding `filePath` variables.


***
All these actions are performed in Hotel.cs