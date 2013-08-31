SUMMARY
 1. Diana TODOs
 2. HELP text compares (premium feature: add admin text)

 7. (premium feature) No "Select Volunteer to request for" menu and bar in "PCMO - Place a Request".    
    
 4. 2 "Reports" buttons not working

 3. "Request Manager"/"Responded"/"Fulfilled" table/page is wrong.
 5. No "Response Page" ("Filfillment Method" title) for admin/etc.
 6. "Request History" table/Title is wrong for pcmo/etc.

######################################################################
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

  * "Mobile - Forgot password"
    * "Forgot Password", <instructions>, Email, PCVID, Cancel
       button, Submit button  
-1- TODO: Diane?: new cancel button for "Mobile - Forgot password"?

  * Mobile "Success" dialog
    * "Success!", <instructions>

  * "Desktop Sign In" ("#/users/sign_in")
    * Logo, PCMED link, "Sign In", Email, Password, "Sign In" button,
      "Forgot Password" link

  * "Desktop Forgot password"
    * Logo, PCMED link, "Forgot Password", <instructions>, Email,
      PCVID, Submit button  
-1- TODO: Diane?: no cancel on "Desktop Forgot password"?

  * Desktop "Success" dialog
    * Logo, PCMED link, "Success!", <instructions>

  * General
    * Icon (flag, "Peace Corps", "Medical Supplies", {country})
    * Gear **(NOTE: Not on SignIn Page)**
      * Request Supply (goes to "Request Form" below; not)
        -- FYI: "Request Supply not as admin or PCMO.
      * Request History (goes to "Request History" below)
      * Change Password (Edit User: "#/users/edit")
        * "Change Password", Gear, Email, "Current Password",
            "New Password", "Confirm Password", Update button
      * Help (shows table of orders: "#/help")
        * <help text>
-2- TODO: Compare help text with app.
      * Sign Out (was "Log out")

......................................................................
ADMIN
......................................................................

  * "Admin - Home"
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request,
      Reports), Gear
    * "Add User" subtitle, FirstName, LastName, Address/location,
      Country menu, PhoneNumber, EmailAddress, PCVID,
      AssignRole, Add button
    * "Edit Account" subtitle, "Select Volunteer to edit", bar,
      FirstName, LastName, Address/location, Country menu, 
      EmailAddress, PCVID, AssignedRole, "Assign PCMO", Edit button
    -- FYI: Assume missing "Assign PCMO" field is covered by
       "Select Volunteer to edit".
  
  * "Admin - Request Manager" (part 1)
    * Icon, 4 tabs(Admin HomeRequest Manager, Place a Request,
      Reports), Gear
    * "Request Manager" title
    * "Select Country" menu
-3- TODO: Missing "Select Country" for "Admin - Request Manager"
    * FYI: Must select a country before you get the tables (part 2).

  * "Admin - Request Manager" (part 2)
    * "Past Due Requests" subtitle", table: (PCVID, First Name,
      Last Name, Supply, Unit, Quantity, Location, Request)
    * "Pending Requests" subtitle", table: (PCVID, First Name,
      Last Name, Supply, Unit, Quantity, Location, Request)
    * "Response Tracker" subtitle", table: (PCVID, First Name,
      Last Name, Supply, Unit, Quantity, Location, Request,
      Response, Fulfilled, Received)
-3- TODO: Wrong columns in "Admin - Request Manager"

  * "Admin - Reports"
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request,
      Reports), Gear, "Reports" title,
    * "Click the report button to download a .csv file"
    * 6 buttons (Supply Requests, Fulfillment History, Request
      History, Recently Added Users, Recently Edited Users,
      PCMO Response Times)
-4- TODO: "reports" branch: [Supply Requests, PCMO Response Times]
    buttons do not bring up file dialog in "Admin - Reports". TODO

  * "Admin - Place a Request"
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request,
      Reports), Gear
    * "Place a Request" title, "Select Volunteer to request for" menu
    * bar, "Select Supply" dropdown (list)
    * Location
    * Units /* NOTE: app has "Units"; Simulation has "Unit" */
    * Quantity
    * "Special instructions area" textbox
    * Submit button

  * "Admin - Help"
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request,
      Reports), Gear
    * "Help" Title, "NEED SPECIAL HELP TEXT"
-2- TODO: NEED SPECIAL HELP TEXT for admin

  * "Admin - Change Password"
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request,
      Reports), Gear
    * "Change Password" title, email@email.com, "Current Password",
      "New Password", "Confirm Password", Update button

  * "Admin - Request History"
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request,
      Reports), Gear
    * "Request History" title, "Current Month" menu, 
        table(First Name, Last Name, PCVID, Supply, Unit, Quantity,
        Location, Requested, Response, Fulfilled)

-5- TODO: "master" does not have "Admin - Response Page".
  * "Admin - Response Page"
    * Icon, 4 tabs(Admin Home, Request Manager, Place a Request,
      Reports), Gear
    * table (TBD)
-5- TODO: No column titles (no change).
    * "Fulfillment Method" title, 4 radiobuttons (Delivery, PickUp,
      Purchase & Reimburse, Special Instructions
    * "Edit Default SMS", <textbox>, "160 Characters",
       "Send Response" button

-5- TODO: "master" does not have "Admin - Fulfilled Order Page".
  * "Admin - Fulfilled Order"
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

......................................................................
PCMO
......................................................................

  * "PCMO - Request Manager"
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear
-3- TODO: No title and wrong columns in PCMO - Request Manager.
    * "Request Manager" title
      * "Past Due Requests" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Unit, Quantity, Location, Request)
      * "Pending Requests" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Unit, Quantity, Location, Request)
      * "Response Tracker" subtitle", table: (PCVID, First Name,
        Last Name, Supply, Unit, Quantity, Location, Request,
        Response, Fulfilled, Received)

  * "PCMO - Request History"
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear      
    * "Request History" title, "Current Month" dropdown menu, table(
       First Name, Last Name, PCVID, Supply, Unit, Quantity, Location,
       Requested, Fulfilled, Received)       
-6- TODO: No title and wrong columns in "PCMO - Request History".

  * "PCMO - Reports"
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear
    * "Reports" title, "Click the report button to download a .csv
      file"
    * 3 buttons (Supply Requests, Fulfillment History, Request
      History)

  * "PCMO - Place a Request"
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear
    * "Place a Request" title, "Select Volunteer to request for" menu
    * bar 
-7- TODO: No "Select Volunteer to request for" menu and bar in
    "PCMO - Place a Request".
    * "Select Supply" dropdown (list)
    * Location
    * Units /* NOTE: app has "Units"; Simulation has "Unit" */
    * Quantity
    * "Special instructions area"
    * Submit button

  * "PCMO - Help"
    * Icon, 3 tabs(Request Manager, Place a Request, Reports),
      Gear
    * text
-2- TODO: Compare help text with App.

  * "PCMO - Change Password"
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear
    * "Change Password" title, email@email.com, "Current Password",
            "New Password", "Confirm Password", Update button

-5- TODO: "master" does not have "PCMO - Response Page".
  * "PCMO - Response Page"
    * Icon, 3 tabs(Request Manager, Place a Request, Reports), Gear,
      table (TBD)
-5- TODO: No column titles (no change) on Response page.
    * "Fulfillment Method" title, 4 radiobuttons (Delivery, PickUp,
       Purchase & Reimburse, Special Instructions)
    * "Edit Default SMS", <textbox>, "160 Characters",
      "Send Response" button

-3- TODO: "master" does not have "PCMO - Responded" page
  * "PCMO - Responded" (really "Request Manager")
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

......................................................................
PCV
......................................................................

  * "PCV - Request Form" (was: New Order ("#/orders/new"))
    * "Request Form" title, Gear
    * First Name
    * Last Name
    * PCV ID
    * "Select Supply" dropdown (list)
    * Location
    * Quantity (drop "Dosage" and "Unit")
    * Units /* NOTE: app has "Units"; Simulation has "Unit" */
    * "Special instructions area"
    * Submit button

  * "Success!" dialog (after "PCV Request Form")
    * Success title, Gear, <instructions>, "Order Another Supply"
      button, "Log Out" button 

----------------------------------------------------------------------
STOPHERE
---------------------------------------------------------------------- 
EXTRA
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

  * "PCV - Request History" (probably mobile) (8/28/2013:GONE)
    * "Request History" title, Gear, table(Supply, Dose, QTY,
      Request, Response)
    -- TODO: Diane?: "Dose" instead of "Unit"on Request History?

======================================================================
FIXED

 xx. FIXED (8/31/2013)
    -- TODO: Wrong Title "Request Form" - should be "Place a Request" for Admin
    -- TODO: Wrong title "Request Form" instead of "Place a Request"
       in simulation for "PCMO - Place a Request".
    -- TODO: Add bar before "Select Supply" for Place a Request for Admin
    -- TODO: Quantity is before Units in app but after in simulation .
    -- TODO: No title and wrong buttons in "Admin/PCMO - Reports".
EOF

