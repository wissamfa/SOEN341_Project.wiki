## Use Cases
Use Case | Case ID | Actor | Description | Pre-Condition
-- | -- | -- | -- | --
Sign up | 001 | Any user | Any user should be able to create his private account | The user should have access to the application with internet connection
Log in | 002 | Signed up users | All account holders should be able to log in to their accounts | The user should be signed up to the app
Check timeline | 003 | Logged in users | All logged in users should be able to view their timelines and see the new posts | The user should be logged in with a valid username and password
Check profile | 004 | Logged in users | Any logged in user should be able to see his personal data | The user should be logged in with a valid username and password
Upload picture | 005 | Logged in users | Any logged in user should be able to upload and post a picture on his profile | The user should be logged in with a valid username and password and have access to photos library
Like/unlike a picture | 006 | Logged in users | Any logged in user should be able to like or unlike a posted picture | The user should be logged in with a valid username and password and have posted pictures in his timeline or liked a picture previously 
Comment/delete comment on a picture | 007 | Logged in users | Any logged in user should be able to   comment on a picture | The user should be logged in with a valid username and password and should have pictures to comment on
Follow/unfollow other account | 008 | Logged in users | Any logged in user should be able to request following other account (Pending approval) | The user should be logged in with a valid username and password
Accept/decline follow requests | 009 | Logged in users | Any logged in user should be allowed to accept or decline a follow request | The user should be logged in with a valid username and password and have follow requests from anther account
Block other account | 0010 | Logged in users | Any logged in user should be able to block other account and cancel any interaction between both accounts without the approval of the other account | The user should be logged in with a valid username and password and have a desired account to block
Receive notification | 011 | Logged in user | Any logged in user should be able to receive notifications once a change occurs in his profile | The user should be logged in with a valid username and password and have activities in his profile
Search for accounts | 012 | Logged in user | Any logged in user should be able to search for other accounts using their username | The user should be logged in with a valid username and password and should know the username of the searched profile
Sign out | 013 | Logged in users | Any logged in account should be able to sign out | The user should be logged in with a valid username and password

