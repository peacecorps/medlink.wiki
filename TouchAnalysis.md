METLINK/TOUCH ANALYSIS
======================

  * General
    * Icon (flag, "Peace Corps", "Medical Supplies", {country})
    * Gear **(NOTE: Not on SignIn Page)**
      * Settings (Edit User: "#/users/edit")
        * "Email", "Phone Number", City, "Current Password", "New Password", "Password Confirmation" 
      * Help (shows table of orders: "#/help")
        * How to order personal medical supplies
          * Send an SMS
          * Fill Out a Web Form
        * "I received a confirmation that my request was received - now what happens?"
          * Pick Up
          * Delivery
          * Purchase
        * I received an error - what do I do?
          * Errors due to incorrect typing.
          * Duplicate Requests for Same Medication
          * Network Connectivity
      * Logout
  * SignIn Form  ("#/users/sign_in")
    * "Sign in", Email, Password, "Sign in", "Sign up"
  * SignUp Form
    * "Sign Up"
    * "First Name", "Last Name", "Email", "PCV ID", "Phone Number", "City", Country (menu), Password, "Password Confirmation"
  * Orders Page ("#/orders") (when you log in)
    * 4 columns (Requester, Request Date, Location, Requested Supplies)
    * "Order" button (new orders)
    * Download button
  * CSV File
    * 10 columns (ID, Placed, Last updated, First name, Last name, Email, Phone, Item, Amount, Fulfilled?

  * New Order ("#/orders/new")
    * First Name
    * Last Name
    * PCV ID
    * "Select Medical Supply" dropdown (list)
    * Fields: Dosage, Unit, Quantity
    * "Special requests for location or dosage"
    * "Add a new supply request" button (duplicates the entry form)
    * Submit button
  * Inside table lines ("#/orders/{digit}")
    * "Back to all Orders" button
    * Order From: Name "PCV ID"
    * {city}, {country}
    * {number}    {name}    {quantity, like 30mg} {special instructions}
    * "Order Action:"
    * 4 radio buttons: "Delivered to PCV", "PCV Purchase", "Delivered to Hub", "Special Instructions"
    * Message box (160 chars)
    * Send button
