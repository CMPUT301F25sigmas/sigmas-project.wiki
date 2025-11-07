


# **Organiser flow**

For the UI we have mostly stuck very close to the UI mockup from Project part 2. In this Wiki page we will show the functioning UI layouts we have made for this project part, and show their flow.

Making our way from the sign-in page with simple functionality to check and notify if username/passwords mismatch we land at the dashboard UI (For now we have separated our users into Entrants and Organisers). Current functionality for an organiser is to create an event (with poster) and generate a QR code. Once created the event shows up on his screen as a card. Tapping on it should take you to the manage event UI where he can view the waitlist (Lottery and map functionality not implemented for this part). 

Notify button is redundant. Organiser has to tap on notification center from where he can tap on any of his current events to send out a customised notification to either "Chosen Entrants", "Cancellees" or "Waitees". within the notification center the organiser can tap on the purple notification button to see all notifications he has sent out (filtering not apllied yet).

Lastly, by tapping on the profile icon we arrive on a basic edit profile UI.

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



# **Entrant Flow**


Now if the user's credentials were saved as an entrant his application shall differ. On the side navigation rail there are three different functions. A search icon, a QR scanner(not implemented for this part) and notification history. The search page has no search functionality in this part and will simply display all of the events currently logged. 

Tapping on the event card takes the entrant to an event detail page where he can leave the waitlist, opt out of notifications (current implementation is a snackbar alert) so the user does not recieve notifications, but he can still tap on notification history and check any notifications sent to him. This way the user has silenced notifications but still has a way to check and keep himself informed. There is also an edit profile page much the same as organiser


<img width="167" height="372" alt="Screenshot_20251107_045813" src="https://github.com/user-attachments/assets/7c5053df-d047-48ce-a30b-a814ab93c288" />
<img width="167" height="372" alt="Screenshot_20251107_045913" src="https://github.com/user-attachments/assets/86a9abe8-21b6-42fb-a7fd-2b5ece440dba" />
<img width="167 height="372" alt="Screenshot_20251106_230353_AtlasEvents" src="https://github.com/user-attachments/assets/c342cb3b-f28f-4d43-a91b-1039358301e3" />


<img width="167" height="372" alt="Screenshot_20251107_050118" src="https://github.com/user-attachments/assets/e364c334-5258-4cfc-858e-acdddafcb965" />
<img width="167" height="372" alt="Screenshot_20251107_050136" src="https://github.com/user-attachments/assets/0152aff6-90d7-4ad7-8842-5eb07213a17e" />
<img width="167" height="372" alt="Screenshot_20251107_050203" src="https://github.com/user-attachments/assets/085bb3b1-3b6a-4bf6-a054-851a7c4b03f3" />
<img width="167" height="372" alt="Screenshot_20251107_050214" src="https://github.com/user-attachments/assets/ae2f5981-343d-4caa-894d-654039b59d12" />

# **Entrant Storyboard**
![Slice 1 (5)](https://github.com/user-attachments/assets/2e8556d0-881b-44ce-8f5a-ba819fd65370)

# **Admin Flow**

Now for project part 3 we did not select any user stories directly related to admin. However since we decided to pick up all of the notification user stories, we needed an admin interface for US 03.08.01. Hence a very simple copy-paste of organiser dashboard. The only functionality here is the notifications button to take us to a page where the admin can view all notifications log. At this time we have not added any filter options, and simply display all notifications from the firebase sub-collection.

<img width="167" height="372" alt="Screenshot_20251106_231220_AtlasEvents" src="https://github.com/user-attachments/assets/755114b7-9d7d-414c-8e46-f632a7dfb68a" />
<img width="167 height="372" alt="Screenshot_20251106_231030_AtlasEvents" src="https://github.com/user-attachments/assets/2fbd1076-5ba7-4e0b-9dfd-9fc4d7b9cfc2" />
<img width="167" height="372" alt="Screenshot_20251106_230353_AtlasEvents" src="https://github.com/user-attachments/assets/4fe3ed40-165d-41d5-8da2-fed1c2380370" />

# **Admin Storyboard**


![Slice 1 (6)](https://github.com/user-attachments/assets/1db35b8c-aabe-401c-b154-76ffcf2ff4a3)



