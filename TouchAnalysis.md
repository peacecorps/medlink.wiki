METLINK/TOUCH ANALYSIS
======================

  * Simulation Start
    * "Mobile Sign In" simulation
      * "Sign In Form"
        * "mobile - Forgot password"
    * "Desktop Sign In" simulation
      * "Sign In Form"

  * desktop - SignIn Form  ("#/users/sign_in")
    * Logo, PCMED link, "Sign In", Email, Password, "Sign In" button, "Forgot Password"

  * mobile - SignIn Form  ("#/users/sign_in")
    * Logo, PCMED link, "Sign In", Email, Password, "Sign In" button, "Forgot Password"

  * "mobile - Forgot password"
    * "Forgot Password", <instructions>, Email, PCVID, Submit button  

  * PCV - Request Form (was: New Order ("#/orders/new"))
    * "Request" title, Gear
    * First Name
    * Last Name
    * PCV ID
    * (CHANGED) "Select Supply" dropdown (list)
    * (NEW) Location
    * Quantity (drop "Dosage" and "Unit")
**AL> MUST ADD DOSAGE BACK.**
    * (NEW) "Special instructions area"
    * (DROP) "Special requests for location or dosage"
    * (DROP) "Add a new supply request" button (duplicates the entry form)
    * Submit button

  * General
    * Icon (flag, "Peace Corps", "Medical Supplies", {country})
    * Gear **(NOTE: Not on SignIn Page)**
      * (NEW) Request Supply
      * (NEW) Request History
      * Change Password (Edit User: "#/users/edit")
        * "Change Password", Gear, Email, "Current Password",
            "New Password", "Confirm Password", Update button
        * Removed phone and city.
      * Help (shows table of orders: "#/help")
        * How to order personal medical supplies
          * Send an SMS
          * Fill Out a Web Form
      * Sign Out (was "Log out")

  * **(GONE)** SignUp Form
    * "Sign Up"
    * "First Name", "Last Name", "Email", "PCV ID", "Phone Number",
        "City", Country (menu), Password, "Password Confirmation"

  * PCV - Request History
    * "Request History" title, Gear, table(Supply, Dose, QTY, Request, Response)
**AL> Missing ICON in simulation**

  * PCMO - Request Manager
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear
    * "Request Manager" title
      * "Past Due Requests" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Dosage, Quantity, Location, Request)
      * "Pending Requests" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Dosage, Quantity, Location, Request)
      * "Response Tracker" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Dosage, Quantity, Location, Request)

  * PCV - Request History
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear, Current Month"
    * "Request History" title, table(First Name, Last Name, PCVID, Supply,
        Dosage, Quantity, Location, Requested, Fulfilled, Received)
**AL> Fix "Recived"**

  * PCMO - Reports
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear, Current Month"
    * "Reports" title, "Click the report button to download a .csv file"
    * 3 buttons (Supply Requests, Fulfillment History, Request History)

  * PCMO - Place a Request
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear, Current Month"
    * "Place a Request" title, "Select Volunteer to request for" menu
    * "Select Supply" dropdown (list)
    * (NEW) Location
    * Dosage
    * Quantity
    * (NEW) "Special instructions area"
    * Submit button

  * PCMO - Response Page
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear, Current Month"
    * table (TBD)
*8AL> No column values**
    * "Fulfillment Method" title, 4 radiobuttons (Delivery, PickUp,
      Purchase & Reimburse, Special Instructions
    * "Edit Default SMS", <textbox>, "Send Response" button

  * PCMO - Responded
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear, Current Month"
    * "Request Manager" title
      * "Past Due Requests" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Dosage, Quantity, Location, Request)
      * "Pending Requests" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Dosage, Quantity, Location, Request)
      * "Response Tracker" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Dosage, Quantity, Location, Request)

  * PCMO - Help
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear, Current Month"
    * text

  * PCMO - Change Password
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear
    * "Change Password" title, Email, "Current Password",
            "New Password", "Confirm Password", Update button

  * Admin - Home
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request, Reports), Gear
    * "Add User" subtitle, FirstName, LastName, Address/location,
      Country menu, PCVID, AssignRole, Add button
    * "Edit Account" subtitle, "Select Volunteer to edit", FirstName,
      LastName, Address/location, Country menu, PCVID, AssignRole, 
      "Assign PCMO", Edit button

  * Admin - Request Manager
    * Icon, 4 tabs(Admin HomeRequest Manager, Place a Request, Reports), Gear
    * "Request Manager" title
    * "Select Country" menu
    * "Past Due Requests" subtitle", table: (PCVID, First Name,
      Last Name, Supply, Dosage, Quantity, Location, Request)
    * "Pending Requests" subtitle", table: (PCVID, First Name,
      Last Name, Supply, Dosage, Quantity, Location, Request)
    * "Response Tracker" subtitle", table: (PCVID, First Name,
      Last Name, Supply, Dosage, Quantity, Location, Request)

  * Admin - Reports
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request, Reports), Gear
    * "Reports" title, "Click the report button to download a .csv file"
    * 6 buttons (Supply Requests, Fulfillment History, Request History,
      Recently Added Users, )Recently Edited Users, PCMO Response Times)

  * Admin - Place a Request
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request, Reports), Gear
    * "Place a Request" title, "Select Volunteer to request for" menu
    * "Select Supply" dropdown (list)
    * (NEW) Location
    * Dosage
    * Quantity
    * (NEW) "Special instructions area"
    * Submit button

  * Admin - Response Page
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request, Reports), Gear
    * table (TBD)
**AL> No column values**
    * "Fulfillment Method" title, 4 radiobuttons (Delivery, PickUp,
      Purchase & Reimburse, Special Instructions
    * "Edit Default SMS", <textbox>, "Send Response" button

  * Admin - Fulfilled Order
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request, Reports), Gear
    * "Request Manager" title
      * "Past Due Requests" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Dosage, Quantity, Location, Request)
      * "Pending Requests" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Dosage, Quantity, Location, Request)
      * "Response Tracker" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Dosage, Quantity, Location, Request,
        Response, Fulfilled, Received)
**AL> Fix "Recived"**

  * Admin - Help
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request, Reports), Gear
    * text (TBD)

  * Admin - Change Password
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request, Reports), Gear
    * "Change Password" title, Email, "Current Password",
            "New Password", "Confirm Password", Update button

  * Admin - Request History
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request, Reports), Gear
    * "Request History" title, "Current Month" menu, 
        table(First Name, Last Name, PCVID, Supply,
        Dosage, Quantity, Location, Requested, Fulfilled)

---------------------------------------------------------------------- 
EXTRA
  * "I received a confirmation that my request was received - now what happens?"
  * I received an error - what do I do?
  * Errors due to incorrect typing.
  * Duplicate Requests for Same Medication
  * Network Connectivity

  * Orders Page ("#/orders") (when you log in)
    * 4 columns (Requester, Request Date, Location, Requested Supplies)
    * "Order" button (new orders)
    * Download button
  * CSV File
    * 10 columns (ID, Placed, Last updated, First name, Last name, Email, Phone, Item, Amount, Fulfilled?

  * Inside table lines ("#/orders/{digit}")
    * "Back to all Orders" button
    * Order From: Name "PCV ID"
    * {city}, {country}
    * {number}    {name}    {quantity, like 30mg} {special instructions}
    * "Order Action:"
    * 4 radio buttons: "Delivered to PCV", "PCV Purchase", "Delivered to Hub", "Special Instructions"
    * Message box (160 chars)
    * Send button
