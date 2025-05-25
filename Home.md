# User Guide for Hotel Administration System

This section describes the sequence of actions a user follows while working with the hotel administration application: initial setup, subsequent launches, and core actions involving the client database.

## a) First Launch

On the first launch of the application, if no hotel data exists, a window for creating a new hotel will open automatically. The user is required to enter:
1) Hotel name  
2) Address  
3) Number of rooms  
4) Number of employees  

After confirming the data, the user enters the "Finalize Setup" form. A list of room numbers will be generated automatically and can be edited (e.g., renumbering if needed). For each room, the user must:
* Select a type (which automatically sets the number of beds)  
* Specify the price per night  

After setting up the room list, clicking “Next” opens the employee setup form. All employee IDs and passwords are generated randomly. The user only needs to enter the employees' names.  

Finally, clicking “Finish Setup” saves the hotel data, and the system opens the main menu with Manager-level access rights, granting full access to all features.

---

## b) Subsequent Launches

On future launches, the application opens with the login page. The user must enter their login and password. Based on the credentials, the system grants appropriate access (e.g., Manager, Employee).  

After successful login, the main menu is shown with the following available actions:
1) Add new entry  
2) Edit records  
3) Search client  
4) View hotel information  

---

## c) Adding a Client

When selecting “Add Client”, the user is presented with a form to enter the following information:
1) First name  
2) Last name  
3) Phone number  
4) Select a room from the available list  
5) Choose check-in and check-out dates via a calendar  

After completing all fields, clicking “Add Client” adds the record. The form closes automatically, and the user returns to the main menu.

---

## d) Editing Clients

Selecting “Edit Clients” opens a table view with all client data. Users can:
1) Edit any field  
2) Add or delete rows using:
   - Keyboard shortcuts:
     - Ctrl + A — add a row  
     - Ctrl + X — delete selected row  
   - Buttons on the ToolStrip  
   - MenuStrip → "Edit" → "Add/Delete"  
   - Context menu (right-click)  
3) Sort clients by category via:
   - ComboBox on ToolStrip  
   - MenuStrip → "Edit" → "Sort by" → *choose category*  
4) Show/hide the ToolStrip via MenuStrip → "Window" → "Show/Hide ToolStrip"  
5) Open other tables or files via MenuStrip → "File" → "Open As"  
6) Save changes:
   - To the same or different file via MenuStrip → "File" → "Save As"  
   - To default path via ToolStrip button, context menu, or Ctrl + S  

This functionality ensures the system is flexible, convenient, and efficient for hotel administration tasks.

---

## e) Searching for a Client

Choosing “Search Client” opens a search form. The user must:
1) Select a search criterion via radio buttons:
   - Phone number  
   - First name  
   - Last name  
2) Enter the search term  
3) Click “Search”  

If a match is found, the result appears in the table below. The user can edit the data directly. Upon closing the form, if any changes were made, a confirmation dialog appears: “Save changes?”  

If no results are found, a message appears: “No such record found.”

---

## f) Viewing & Editing Hotel Information

When choosing “Hotel Information”, a window displays the following:
1) Hotel name  
2) Address  
3) Client info  
4) Employee info  

If the user has Manager rights:
- They can edit the name and address directly  
- "Edit" buttons are available for both client and employee sections, opening their respective editable tables  

---

## g) Editing Rooms

If the user with Manager rights accesses the edit menu, the File menu includes an “Open → Rooms” option. This opens a table where the user can:
1) Change room type  
2) Edit number of beds  
3) Update price per night  
4) Rename room number  

All functions for sorting, saving, editing, and hiding panels are the same as in the “Edit Clients” section.

---

## h) Editing Employees

With Manager rights, selecting File → Open → Employees opens the employee table. The user can:
1) Edit names  
2) View and change IDs and passwords  
3) Add new employees or delete existing ones  

All additional functionality (sorting, saving, hiding panels) works the same way as in the “Edit Clients” section.