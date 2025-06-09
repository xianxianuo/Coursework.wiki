This file is responsible for launching the program and checking for hotel data before opening the main form.

### 🔄 Main Logic:

1. The program checks for the presence of the `HotelData.json` file in the `Files` folder.
2. If the file exists but is empty — the `fAddHotel` form opens.
3. If the file contains data — a copy is saved as `HotelDataCopy.json`, and the `fLogin` form is launched.
4. If the original file is missing — the program attempts to restore from `HotelDataCopy.json`.
5. If neither file exists — an error message is shown.

### 📂 Startup code snippet:

```csharp
string folderPath = Path.Combine(projectDirectory, "Files");
string filePath = Path.Combine(folderPath, "HotelData.json");
string filePath2 = Path.Combine(folderPath, "HotelDataCopy.json");

string content = File.ReadAllText(filePath);
string content2 = File.ReadAllText(filePath2);

if (File.Exists(filePath))
{
    if (string.IsNullOrWhiteSpace(content))
    {
        MessageBox.Show("Hotel data not found!", "File checking", MessageBoxButtons.OK);
        Application.Run(new fAddHotel());
    }
    else
    {
        File.Copy(filePath, filePath2, true);
        Application.Run(new fLogin());
    }
}
```

### 🧩 How to change the startup form
To change the initial form (e.g., to replace it with fMain):

```csharp
Application.Run(new fLogin()); // змінити на:
Application.Run(new fMain());
```

### 📝 How to change the file check or file path
Change the filename or path:

```csharp
string folderPath = Path.Combine(projectDirectory, "Data");
string filePath = Path.Combine(folderPath, "NewHotelData.json");
```
Disable JSON content check:

```csharp
// if (string.IsNullOrWhiteSpace(content))
// {
//     MessageBox.Show("Hotel data not found!", "File checking", MessageBoxButtons.OK);
//     Application.Run(new fAddHotel());
// }
```
***
_All these actions are performed in Program.cs._