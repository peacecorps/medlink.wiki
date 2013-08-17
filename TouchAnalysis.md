METLINK/TOUCH ANALYSIS
======================

  * Simulation Start
    * "Enter Mobile Simulation", text
      * "Mobile Sign In" (below)
        * "mobile - Forgot password" (below)
    * "Enter Desktop Simulation", text
      * "Sign In Form"

  * "Mobile Sign In" ("#/users/sign_in")
    * Logo, PCMED link, "Sign In", Email, Password, "Sign In" button,
      "Forgot Password" link

  * "mobile - Forgot password"
    * "Forgot Password", <instructions>, Email, PCVID, Cancel
       button, Submit button  
    -- TODO: Diane?: new cancel button

  * Mobile "Success" dialog
    * "Success!", <instructions>

  * "Desktop Sign In" ("#/users/sign_in")
    * Logo, PCMED link, "Sign In", Email, Password, "Sign In" button,
      "Forgot Password" link

  * "Desktop Forgot password"
    * "Forgot Password", <instructions>, Email, PCVID, Submit button  
    -- TODO: Diane?: no cancel?

  * Desktop "Success" dialog
    * Logo, PCMED link, "Success!", <instructions>

  * "PCV - Request Form" (was: New Order ("#/orders/new"))
    * "Request" title, Gear
    * First Name
    * Last Name
    * PCV ID
    * "Select Supply" dropdown (list)
    * Location
    * Quantity (drop "Dosage" and "Unit")
    * (NEW) Units
    * "Special instructions area"
    * Submit button

  * "Success!" dialog (after "PCV Request Form")
    * Success title, Gear, <instructions>, "Order Another Supply"
      button, "Log Out" button 

  * General
    * Icon (flag, "Peace Corps", "Medical Supplies", {country})
    * Gear **(NOTE: Not on SignIn Page)**
      * Request Supply (goes to "Request Form" below)
      * Request History (goes to "PCV Request History" below)
      * Change Password (Edit User: "#/users/edit")
        * "Change Password", Gear, Email, "Current Password",
            "New Password", "Confirm Password", Update button
      * Help (shows table of orders: "#/help")
        * How to order personal medical supplies
          * Send an SMS
          * Fill Out a Web Form
-- AL: Compare text with app.
      * Sign Out (was "Log out")

  * "PCV - Request History" (probably mobile)
    * "Request History" title, Gear, table(Supply, Dose, QTY,
      Request, Response)
    -- TODO: Diane?: "Dose"?

  * "PCMO - Request Manager"
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear
    * "Request Manager" title
      * "Past Due Requests" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Unit, Quantity, Location, Request)
      * "Pending Requests" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Unit, Quantity, Location, Request)
      * "Response Tracker" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Unit, Quantity, Location, Request)

  * PCV - Request History
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear      
    * "Request History" title, Current Month, table(First Name, 
        Last Name, PCVID, Supply, Unit, Quantity, Location, Requested,
        Fulfilled, Received)

  * PCMO - Reports
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear
    * "Reports" title, "Click the report button to download a .csv
      file"
    * 3 buttons (Supply Requests, Fulfillment History, Request
      History)

  * PCMO - Place a Request
    * Icon, 3 tabs(Request Manager, Place a Request, Reports),
      Gear
    * "Place a Request" title, "Select Volunteer to request for" menu
    * "Select Supply" dropdown (list)
    * Location
    * Units
    * Quantity
    * "Special instructions area"
    * Submit button

  * PCMO - Response Page
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear,
      table (TBD)
    -- TODO: No column titles (no change).
    * "Fulfillment Method" title, 4 radiobuttons (Delivery, PickUp,
      Purchase & Reimburse, Special Instructions
    * "Edit Default SMS", <textbox>, "160 Characters",
      "Send Response" button

  * PCMO - Responded
    * Icon, 3 tabs(Request Manager, Place a Request, Reports),
      Gear, Current Month"
    * "Request Manager" title
      * "Past Due Requests" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Unit, Quantity, Location, Request)
      * "Pending Requests" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Unit, Quantity, Location, Request)
      * "Response Tracker" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Unit, Quantity, Location, Request,
        Response, Fulfilled, Received)

  * PCMO - Help
    * Icon, 3 tabs(Request Manager, Place a Request, Reports),
      Gear
    * text
    -- AL: Compare text with App.

  * PCMO - Change Password
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear
    * "Change Password" title, email@email.com, "Current Password",
            "New Password", "Confirm Password", Update button

  * Admin - Home
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request,
      Reports), Gear
    * "Add User" subtitle, FirstName, LastName, Address/location,
      Country menu, (NEW) PhoneNumber, (NEW) EmailAddress, PCVID,
      AssignRole, Add button
    * "Edit Account" subtitle, "Select Volunteer to edit", FirstName,
      LastName, Address/location, Country menu, (NEW) EmailAddress,
      PCVID, AssignedRole, "Assign PCMO", Edit button
 
  * Admin - Request Manager (part 1)
    * Icon, 4 tabs(Admin HomeRequest Manager, Place a Request,
      Reports), Gear
    * "Request Manager" title
    * "Select Country" menu
    -- AL: Must select a country before you get the tables.

  * Admin - Request Manager (part 2)
    * "Past Due Requests" subtitle", table: (PCVID, First Name,
      Last Name, Supply, Unit, Quantity, Location, Request)
    * "Pending Requests" subtitle", table: (PCVID, First Name,
      Last Name, Supply, Unit, Quantity, Location, Request)
    * "Response Tracker" subtitle", table: (PCVID, First Name,
      Last Name, Supply, Unit, Quantity, Location, Request,
      Response, Fulfilled, Received)
    -- AL: Changed "Dosage" to "Unit" (3 times)

  * Admin - Reports
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request,
      Reports), Gear, "Reports" title,
    * "Click the report button to download a .csv file"
    * 6 buttons (Supply Requests, Fulfillment History, Request
      History, Recently Added Users, Recently Edited Users,
      PCMO Response Times)

  * Admin - Place a Request
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request,
      Reports), Gear
    * "Place a Request" title, "Select Volunteer to request for" menu
    * "Select Supply" dropdown (list)
    * Location
    * Units
    * Quantity
    * "Special instructions area" textbox
    * Submit button
    -- AL: Changed "Dosage" to "Unit"

  * Admin - Response Page
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request,
      Reports), Gear
    * table (TBD)
    -- AL: No column titles (no change).
    * "Fulfillment Method" title, 4 radiobuttons (Delivery, PickUp,
      Purchase & Reimburse, Special Instructions
    * "Edit Default SMS", <textbox>, "160 Characters",
       "Send Response" button

  * Admin - Fulfilled Order
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request,
      Reports), Gear
    * "Request Manager" title
      * "Past Due Requests" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Unit, Quantity, Location, Request)
      * "Pending Requests" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Unit, Quantity, Location, Request)
      * "Response Tracker" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Unit, Quantity, Location, Request,
        Response, Fulfilled, Received)
    -- AL: Changed "Dosage" to "Unit" (3 times).

  * Admin - Help
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request,
      Reports), Gear
    * "Help" Title, "NEED SPECIAL HELP TEXT"

  * Admin - Change Password
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request,
      Reports), Gear
    * "Change Password" title, email@email.com, "Current Password",
            "New Password", "Confirm Password", Update button

  * Admin - Request History
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request,
      Reports), Gear
    * "Request History" title, "Current Month" menu, 
        table(First Name, Last Name, PCVID, Supply,
        Unit, Quantity, Location, Requested, Response, Fulfilled)
    -- AL: Changed "Dosage" to "Unit"
    -- AL: Add "Response" column if mssing

---------------------------------------------------------------------- 
EXTRA
  * (GONE) Orders Page ("#/orders") (when you log in)
    * 4 columns (Requester, Request Date, Location, Requested Supplies)
    * "Order" button (new orders)
    * Download button
  * CSV File
    * 10 columns (ID, Placed, Last updated, First name, Last name,
      Email, Phone, Item, Amount, Fulfilled?

  * "I received a confirmation that my request was received - now
      what happens?"
  * I received an error - what do I do?
  * Errors due to incorrect typing.
  * Duplicate Requests for Same Medication
  * Network Connectivity
  * (GONE)"Sign Up"
    * "First Name", "Last Name", "Email", "PCV ID", "Phone Number",
        "City", Country (menu), Password, "Password Confirmation"
EOF

