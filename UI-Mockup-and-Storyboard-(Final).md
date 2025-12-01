
###  This Wiki page displays the UI layouts for Atlas Events. 
----------------------------

# **Organiser UI Notes**

We start from the sign-in page, you can enter your credentials or click sign-up and create an account as either an entrant or organiser (For now we have separated our users into Entrants and Organisers) there is simple functionality to check and notify if username/passwords mismatch. Successful log-in takes us to the main dashboard. 

The side navigation rail on the organiser's dashboard has buttons linking to the create event UI (has functionality to generate a QR code and upload a poster). Once created the event shows up on the dashboard as a title card with a small edit button. Tapping on the title card takes you to the manage event UI page with functioning a waitlist (Lottery, show map and notify are placeholders).

**Note** We have decided to handle all organiser notifications through the notification center UI. Lottery and Map User Stories not picked for this part

Tapping on the edit button takes the user back to the create event UI so that he can modify any event details

The notification center displays all events run by the organiser. Tapping on a title card opens the compose notification UI, here a custom notification can be sent to "Wait-listed Entrants", "Chosen Entrants" and "Cancelled Entrants". The purple notification historu button displays all notifications the user has sent(No filters).

Lastly, by tapping on the profile icon we arrive on a basic edit profile UI.

# **Organiser flow**

<img width="167" height="372" alt="Signin" src="https://github.com/user-attachments/assets/2d4adad1-c87b-4b5a-b42b-45efaa723793" />
<img width="167" height="372" alt="Screenshot 2025-11-07 035027" src="https://github.com/user-attachments/assets/bfb6106f-3d7c-43fe-bd98-0a3373fa8653" />
<img width="167" height="372" alt="Screenshot_20251107_043604" src="https://github.com/user-attachments/assets/661356d3-ff73-4d1e-9788-0f00aac00115" />
<img width="167" height="372" alt="Screenshot_20251107_044101" src="https://github.com/user-attachments/assets/4d7bbc54-ea4d-46e7-88d9-ecdbf797985e" />
<img width="167" height="372" alt="Screenshot_20251107_044354" src="https://github.com/user-attachments/assets/e4d29ad9-e55e-482d-a7b5-8a694c54f574" />
<img width="167" height="372" alt="Screenshot_20251107_044237" src="https://github.com/user-attachments/assets/22b228be-362e-4573-874b-92e99d3868b6" />
<img width="167" height="372" alt="Screenshot_20251107_044305" src="https://github.com/user-attachments/assets/793af849-d5ef-423a-bc59-5c5b29e7150f" />
<img width="167" height="372" alt="Screenshot_20251107_044312" src="https://github.com/user-attachments/assets/c6ac0592-159e-4a8c-914a-a445e8cdfaa2" />
<img width="167" height="372" alt="Screenshot_20251107_044319" src="https://github.com/user-attachments/assets/fd1e2b78-0368-45a0-9f2c-c33e948ccdd7" />
<img width="167" height="372" alt="Screenshot_20251107_044340" src="https://github.com/user-attachments/assets/e8a8dab5-f1bc-4bb2-bd79-7d16a2697f82" />
<img width="167" height="372" alt="Screenshot_20251107_044354" src="https://github.com/user-attachments/assets/e4d29ad9-e55e-482d-a7b5-8a694c54f574" />
<img width="167" height="372" alt="Screenshot_20251107_045549" src="https://github.com/user-attachments/assets/c66ec020-4f85-4909-a5de-0a78a5a764d8" />


# **Organiser Storyboard**
![Slice 1 (4)](https://github.com/user-attachments/assets/a776543f-9cab-460a-baab-3a966307f9ae)

### [Figma link](https://www.figma.com/design/RHM7ZRqh6uYWaxZME1ahVF/UI-mockup---Storyboard-sequences?node-id=660-4095)
-----------------------------------


# **Entrant UI Notes**


When a user signs in they are brought to the entrant dashboard. The entrant's dashboard side navigation rail has different functions. A search icon, a QR scanner and notification history and invites. The search page shows all events that are available to sign up for. Search functionality allows the users to search for titles or key terms.

Tapping on the event card takes the entrant to an event detail page where he can leave the waitlist or opt out of notifications. There is also an edit profile page.

<img width="167" height="372" alt="image" src="https://github.com/user-attachments/assets/95570123-c6d8-4896-9710-a3664a1053c4" />
<img width="167" height="372" alt="image" src="https://github.com/user-attachments/assets/c32b569e-bf24-4bca-bd78-f5537335ffaf" />
<img width="167" height="372" alt="image" src="https://github.com/user-attachments/assets/f6584d09-5ca7-4011-9c2d-87cc8a0e0e23" />
<img width="167" height="372" alt="image" src="https://github.com/user-attachments/assets/7dfabfcd-6a6c-4235-a1b6-e41ccbf82cf1" />
<img width="167" height="372" alt="image" src="https://github.com/user-attachments/assets/8d558791-220e-428a-a18a-07317a45e1b7" />
<img width="167" height="372" alt="image" src="https://github.com/user-attachments/assets/b00025f4-cd8f-4cfe-92dc-9cc755b88f23" />
<img width="167" height="372" alt="image" src="https://github.com/user-attachments/assets/3e68007a-c486-4d79-a0b1-1e36400179ff" />
<img width="167" height="372" alt="image" src="https://github.com/user-attachments/assets/cb0487f1-975d-4b34-9926-cfbc9b50de65" />



1-936&t=eMf4bwRFjNAftnrC-1)


# **Entrant Storyboard**
-----------------------------------------------
<img width="2899" height="4826" alt="UI mockup   Storyboard sequences" src="https://github.com/user-attachments/assets/b3e38bf0-8da8-4ed8-a554-bebcd9b3e7e1" />


### [Figma Link](https://www.figma.com/design/RHM7ZRqh6uYWaxZME1ahVF/UI-mockup---Storyboard-sequences?node-id=74

# **Admin UI Notes**

Now for project part 3 we did not select any user stories directly related to admin. However since we decided to pick up all of the notification user stories, we needed an admin interface for US 03.08.01. Hence a very simple copy-paste of organiser dashboard. The only functionality here is the notifications button to take us to a page where the admin can view all notifications log. At this time we have not added any filter options, and simply display all notifications from the firebase collection.

<img width="167" height="372" alt="Screenshot_20251106_231220_AtlasEvents" src="https://github.com/user-attachments/assets/755114b7-9d7d-414c-8e46-f632a7dfb68a" />
<img width="167 height="372" alt="Screenshot_20251106_231030_AtlasEvents" src="https://github.com/user-attachments/assets/2fbd1076-5ba7-4e0b-9dfd-9fc4d7b9cfc2" />
<img width="167" height="372" alt="Screenshot_20251106_230353_AtlasEvents" src="https://github.com/user-attachments/assets/4fe3ed40-165d-41d5-8da2-fed1c2380370" />

# **Admin Storyboard**


![Slice 1 (6)](https://github.com/user-attachments/assets/1db35b8c-aabe-401c-b154-76ffcf2ff4a3)

### [Figma Link](https://www.figma.com/design/RHM7ZRqh6uYWaxZME1ahVF/UI-mockup---Storyboard-sequences?node-id=664-5175)
-----------------------------------------

[CLICK HERE TO SEE THE FIRST UI MOCKUP AND STORYBOARD](https://github.com/CMPUT301F25sigmas/sigmas-project/wiki/UI-Mockup-and-Storyboard)



