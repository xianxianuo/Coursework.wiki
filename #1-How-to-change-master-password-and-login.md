To log in as a manager, use the default credentials:

- **Username:** `master`  
- **Password:** `master`

These credentials can be changed in the `fLogin.cs` file, around line 60:

```csharp
if (login == "master" && password == "master")
{
    this.Hide();
    fAdmin admin = new fAdmin(true); // Admin mode
    admin.ShowDialog();
    return;
}
```

To add more such users, use the separator:

```csharp
if (login == "master" && password == "master" ||
    login == "master2" && password == "master2")
```
