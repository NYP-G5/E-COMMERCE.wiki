Login (Lisa/Ramadhan)
Users can login if they have already registered for a G-Five account or willing to login using social media method such as FB. Otherwise, they need to register a G-Five account or can continue as guest account.

A One-Time-Password code will be sent to the user’s email or mobile phone upon entering the correct username and password.

Security Features (Note : Expand on the Security features and provide more description. Include system flow diagram if need to)
Hide password as the user types
Password: 5 conditions (Validation Check)
8-Char
1 uppercase letter
1 lowercase letter
1 number
1 special character 
Recover password (Forgot Password)
User requires to enter captcha if first login attempt was unsuccessful, consecutively
Limited number of login attempts before account is locked
Will be unlocked after a certain duration
Multi-Factor authentication method
Insert Username+Password
OTP code expiry (Requires new OTP if time limit exceeded)
Captcha(When first attempt unsuccessful)
Notify User via email when their account was logged from an irregular login location
Mouse cursor with the virtual keyboard to login (to prevent keylogger)
(OPTIONAL!) Additional Functions
Login - Facial Recognition
Login – QR Code
Login - Fingerprint.

Auto Logout (Ramadhan)
Security Features
Account will be auto-logged out automatically when detects that the user is on idle for a long period of time.

Forgot Password (Chia Ming Ying)
A function for users who have difficulties in logging in their account.

User who has forgotten their password will need to provide either their Username or Email in the ‘Forgot Password’ page.After one of the latter details has been provided, and the form has been submitted, if input was valid, user is redirected to a page that asks a OTP. User has to enter the OTP within 1min before he has to repeat the whole process again.

Security Features
Account will be auto-logged out automatically when detects that the user is on idle for a long period of time.

Register Account (Ramadhan)
Users can register for a free G-Five account. There are two instances of this page. To register for an Admin account, a user has to log into his account that has administrator rights. An anonymous user will be registering for a regular account.

After successful account registration, the system will auto-login the newly created user account and redirect the user to a mandatory ‘Security Questions’ page. However, for flexibility, there will be a ‘skip for now’ hyperlink at the page if the user is not ready to fill in the security questions. But the message will keep prompting the user to fill in the security questions everytime when the user logs in.
    
    	Security Features
Registration of user requires the use of captcha, verification of HP via OTP, verification of email.
Dynamic Password Strength Meter (ONLY ‘FULL GREEN’ OR ‘STRONG’ PASSWORD WILL BE ACCEPTED!)
		
At least 8 characters
Include at least a symbol & a number
Case-sensitive 
1 uppercase letter
1 lowercase letter
1 number
1 special character
Validate user input
Vital:
Email
Mobile No.
All others fields as well...
Mandatory Security Questions
To aid in case of forgot password

Admin Users: Manage G-Five Accounts (Ramadhan)
Admin Users can access this page to view all registered accounts on G-Five. This page will retrieve all accounts details from the database. Admin Users will be able to manage accounts. Hence, they will be able to perform tasks such as creation, updates, deletions, etc on any accounts. Admin Users can also use the search, filter and/or sort accounts functionalities provided.
    
    	Security Features
Page is only accessible by an Admin-Type account.

Regular Users: Manage Account (Ramadhan)
Regular/Registered Users can access this page to view their account details on G-Five. This page will retrieve only their account details from the database. Regular/Registered Users will be able to manage their accounts. Hence, they will be able to perform tasks such as creation(e.g. Add new item for sale), updates(e.g. Update particulars), deletions(e.g. Delete account), etc.
    
    	Security Features
Page is only accessible by the owner account.
Same page but will show details differently based on the logged-in account
Update particulars
Change Password
Change Email

Order History (Person 2)
Admin and Free Users can use this functionality on G-Five. This function will allows the users to view their past orders or transactions.
    
    	Security Features
Fetch OrderHistory data from database 

Account Activities (Ramadhan)
Admin and Free Users can use this functionality on G-Five. This function will allows the users to view the activities on their account.

Users will also be able to view Recently-Used-Device information:
Date?
Time?
PC/Mobile?
Web Browser?
Location?
    
    	Security Features
Auditing

Add to Cart (Person 2)
Admin, Free and Guest Users can use this functionality on G-Five. This function will add the desired product into his virtual cart.
    
    	Security Features
Function is accessible to the all account types

Profile (Person 2)
Admin, Free and Guest Users can use this functionality on G-Five. This function allows all users to view their profile.
    
    	Security Features
Function is accessible to all account types

Alert Notifications (Person 2)
Admin and Free Users can get and use this functionality on G-Five. This function sends notifications to warn the users the status of their account:
    
    	Security Features
Send alert notification
When login is suspicious
Account was logged from an unusual location
Account has just changed password
Account was logged from an unusual device

Chatroom (Person 2)
Admin, Free and Guest Users can use this feature on G-Five. This feature allows all users of G-Five to communicate with the G5 Community, as well as a ‘send private message’ option for those who wish to communicate in private.
    
    	Security Features
Public Chat
Encrypted
Different privilege for different account types
Admin
Has a G5 crown image
Can post message
Can edit message
Can delete any other users comments
Regular
If logged via FB, has FB logo
If logged as G-Five user, has G5 Member image
Can post message
Cannot edit message
Can delete ONLY his own comments
Guest
Has anonymous image
Can post message
Cannot edit message
Can delete ONLY his own comments
Private Message (PM)
Encrypted

Payment (Person 2)
Admin, Free and Guest Users can use this feature when they are proceeding to pay for their products on G-Five. 

Payments that will be accepted are such as:
Paypal
Nets
Mastercard/Visa
    
Refunds of payments is also possible.

    	Security Features
Safe transaction
Payment details are safe from ‘eavedroppers’
Encrypted connection when making payment

Access Control (All)
To control user accounts’ privileges or permissions. Access control for the accounts which have the privileges of performing certain tasks that is used for the user’s or admin needs.(Following the ‘Least Privilege’ guideline or only give to users the permissions that they require)

       	Security Features
Restrict access to protected URLs to only authorized users
Implement least privilege, restrict users to only the functionality, data and system information that is required to perform their tasks
Different account types have different privilege
Example
Admin
Most powerful account
Can do any tasks
Example
Create Admin account
Retrieve all accounts from database
Update any accounts desired from database
Delete any accounts desired from database
All Create, Retrieve, Update and Delete Operations
Regular/Standard/Free Account
Limited privilege account
Can do normal tasks as a regular user
Example
Buy products
Sell products
Chat
Comment
etc
Does have CRUD Operations too but limited (e.g. Create new item listing, Update item listing, Delete item listing, etc)
Guest/Anonymous
Very Limited privileged
Can do little tasks as guest
Example
View website
Buy products

Error Handling/Logging (All/Ramadhan)
This function helps the account to check for if there is an error or any invalid input or an attempt to brute-force the access to the password or the account of a customer.

     	Security Features
Implement generic error messages and use custom error pages
Log all input validation failures
Log all authentication attempts, especially failures
Log all account activities
Ensure that all method/function calls will return a value that have proper error handling and return value check. (e.g. Try catch method).
Error messages are scrubbed so that no sensitive information is revealed to the attackers.

Data protection (Person 5)
This will store all the important data that is needed for the safety of the users that are using this website to login to their account. It can secure the data from unwanted hackers from entering the server to take/steal data from the customers like SQL injection.

     	Security Features
Encrypt highly sensitive stored information, like authentication verification data, even on the server side.
Salted password hashing must be implemented (Salted password can prevent same password on same hash value instead of using normal hashing.)
The data is provided with the high security with a firewall  
The security data may have OTP password to go into the data center/cloud
The data center may check the login if the user is a robot or human

Secure websites (Person 5)
This functions can helps to protect and secure our websites by preventing bad people who continuously work around the clock to hack our customers informations.

 Security Features
Use frame busting technique to prevent clickjacking.
White list the request URL (This can prevent the bad data from being entered directly into the website).




(Nur Ramadhan Bin Jumali)
(CHIA MING YING)
(Kang Chang Long)
(Umar)
(Lisa)

Other features (KIV)
Login - Facial Recognition
Login - QR Code
Login - Fingerprint.
Chatroom page (Communication Security)
Public room
Private room/Private Message(This requires encryption/hashing)
Mouse cursor with the virtual keyboard to login (prevent keylogger)
