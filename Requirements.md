# **_Requirements_**

## Habits  

### UC 01.01  
#### US 01.01.01  
As a participant, I want to add a new type of habit, giving it a brief title, reason, and date to start.

**Use Case Name** Add a new habit
* **Participating Actors:** Owner
* **Goal:** Add a new habit to the system.  
* **Trigger:** Owner selects the Add Habit button.
* **Precondition:** Owner knows the title, reason and date to start.   
* **Postcondition:** A new habit is added to the system.
* **Basic Flow:**  
 1 - Owner navigates to the Habit list.    
 2 - Owner selects the Add Habit button.    
 3 - Owner enters title, reason and date to start fields.    
 4 - Owner selects the Save Habit button.    
 5 - System verifies the fields are filled in.     
 6 - System adds the new habit to its list of existing habits.      
* **Exceptions:**  
 5 - If some or all fields are not filled in, the system informs the user to complete the required fields.  
 6 - If there is no server connection, a local copy is stored. When a server connection is restablished, the local copy is uploaded.    

### UC 01.02
#### US 01.02.01  
As a participant, I want a habit to have a plan for what days of the week it should regularly occur.

**Use Case Name** Set days of the week
* **Participating Actors:** Owner
* **Goal:** Add specific days to a habit
* **Trigger:** Owner selects edit button on Habit.
* **Precondition:** Owner knows the days of habit 
* **Postcondition:** A new plan is added to the specific days of the week
* **Basic Flow:**  
1 - Owner navigates to the Habit list.      
2 - Owner selects a specific habit.      
3 - Owner selects edit button.    
4 - Owner selects days of the week.    
5 - System saves specific days to habit.    
6 - System returns user to Habit list.     
* **Exceptions:**   
5 - If there is no server connection, a local copy is stored. When a server connection is restablished, the local copy is uploaded. 

### UC 01.03
#### US 01.03.01  
As a participant, I want to view a given habit and its details.

**Use Case Name** View details of a Habit
* **Participating Actors:** Owner
* **Goal:** Display details of a specific Habit
* **Trigger:** Owner selects a specific Habit from Habit List
* **Precondition:** Owner knows which Habit they want to look at
* **Postcondition:** Details of the Habit are shown
* **Basic Flow:**  
1 - Owner navigates to the Habit list.    
2 - Owner selects a specific habit.    
3 - System shows details of the habit.    

### UC 01.04
#### US 01.04.01  
As a participant, I want to edit the details of a habit of mine.

**Use Case Name** Edit details of a habit
* **Participating Actors:** Owner
* **Goal:** Edit details of a specific habit
* **Trigger:** Owner selects edit button on Habit.
* **Precondition:** Owner knows the details of habits they wish to change. 
* **Postcondition:** Details of the Habit are changed.
* **Basic Flow:**  
1 - Owner navigates to the Habit list.      
2 - Owner selects a specific habit.      
3 - Owner selects edit button.    
4 - Owner enters fields they wish to edit.    
5 - System verifies the fields are filled in.    
6 - System saves edited details to existing habit.    
7 - System returns user to Habit list.    
* **Exceptions:**   
5 - If some or all fields are not filled in, the system informs the user to complete the required fields.  
6 - If there is no server connection, a local copy is stored. When a server connection is restablished, the local copy is uploaded. 

### UC 01.05
#### US 01.05.01  
As a participant, I want to delete a habit of mine.

**Use Case Name** Delete a Habit
* **Participating Actors:** Owner
* **Goal:** Delete a specific Habit from the system.
* **Trigger:** Owner selects the Delete Habit button.
* **Precondition:** Owner knows which Habit they wish to delete.
* **Postcondition:** The Habit is deleted from the System.
* **Basic Flow:**  
 1 - Owner navigates to the Habit list.    
 2 - Owner selects the Habit they wish to delete.    
 3 - Owner selects the Delete Habit button.    
 4 - System deletes habit from Habit List.    
* **Exceptions:**  
 4 - If there is no server connection, a local copy is stored. When a server connection is restablished, the local copy is uploaded.

### UC 01.06
#### US 01.06.01  
As a participant, I want a habit title to be no more than 20 characters and habit reason to be no more than 30 characters.

**Use Case Name** Habit Title Restriction
* **Participating Actors:** Owner
* **Goal:** Restrict User from entering a habit title of max 20 characters and entering a reason of max 30 characters 
* **Trigger:** Owner selects Add Habit button or Edit Habit button
* **Precondition:** Owner knows title and reason of Habit   
* **Postcondition:** Title and Reason character count is restricted    
* **Basic Flow:**  
 1 - Owner navigates to the Habit list.    
 2 - Owner selects a Habit or Add Habit button.    
 3 - If an existing Habit is selected, Owner selects Edit button.    
 4 - Owner enters Habit name and reason.    
 5 - Name and Reason fields character count is restricted.    

### UC 01.07
#### US 01.07.01  
As a participant, I want to see what habits I need to do today.

**Use Case Name** View Today's Habits
* **Participating Actors:** Owner
* **Goal:** List Habits that need to be done for the current day. 
* **Trigger:** Owner selects Today Tab.
* **Precondition:** There exists Habits for current day. 
* **Postcondition:** Habits are shown.
* **Basic Flow:**  
 1 - Owner navigates to the Today Tab.    
 2 - Habits are shown that need to be comepleted.   

### UC 01.08
#### US 01.08.01  
As a participant, I want for each habit type, a visual and statistical habit status indicator to show how closely I am following its plan.

**Use Case Name** Representation of Habit Status
* **Participating Actors:** Owner
* **Goal:** View how close User is following Habit Plan.
* **Trigger:** Owner selects a specific Habit.
* **Precondition:** Owner knows which Habit they wish to view.
* **Postcondition:** Percentage and visual representation is shown.
* **Basic Flow:**  
 1 - Owner navigates a specific Habit.    
 2 - System shows statistical representation of plan.    
 3 - System changes the colour of the statistical representation according to percentage amount.    

## Habit Events

### UC 02.01
#### US 02.01.01, 02.02.01, 02.03.01, 02.07.01    
As a participant, I want to add a habit event to my habit history when I have done a habit as planned.     
As a participant, I want a habit event to have an optional comment of no more than 20 characters.    
As a participant, I want a habit event to have an optional photograph to record what happened.    
As a system administrator, I want the storage for each photographic image to be under 65536 bytes.    

**Use Case Name** Add new habit event    
* **Participating Actors:** Owner    
* **Goal:** Owner wants to add a new habit event to their habit history    
* **Trigger:** Owner selects the add habit event button    
* **Precondition:** Habit history tab is selected.     
* **Postcondition:** New habit event saved on server.    
* **Basic Flow:**  
 1 - Owner selects the add habit event button    
 2 - System displays create habit event prompt.    
 3 - Owner enters habit event details.     
 4 - Owner selects done button.     
 5 - System saves habit event locally.    
 6 - System rerenders the habit event list.    
 7 - System posts new habit event to server.    
* **Exceptions:**    
 4 - Owner can instead cancel the operation, the habit event should be discarded.    
 7 - If the server cannot be reached, synchronization should be postponed until connection restablished.    
* **Extensions:**    
 3 - Owner can enter an optional comment.    
 3 - Owner can include an optional photograph.    
* **Constraints:**    
 3 - Comment must be shorter than 20 characters.    
 3 - Photograph must be less than 65536 bytes. 
* **Include:**    
 Precondition - Select habit history tab.    

### UC 02.02
#### US 02.04.01  
As a participant, I want to view a given habit event and all its available details.

**Use Case Name** View habit event details    
* **Participating Actors:** Owner    
* **Goal:** Owner wants to view all information about a habit event.     
* **Trigger:** Owner selects a habit event.     
* **Precondition:** Habit event exists and habit history tab is selected.    
* **Postcondition:** Habit event information is displayed.    
* **Basic Flow:**  
 1 - Owner selects a habit event.    
 2 - System displays habit event details.    
* **Include:**    
 Precondition -Select habit history tab.    

### UC 02.03
#### US 02.05.01, 02.06.01      
As a participant, I want to edit the details of a habit event of mine.    
As a participant, I want to delete a habit event of mine.      

**Use Case Name** Edit habit event    
* **Participating Actors:** Owner    
* **Goal:** Owner wants to add a comment to a habit history event.    
* **Trigger:** Owner selects a habit event.    
* **Precondition:** Habit event exists and habit history tab is selected.    
* **Postcondition:** Modified habit event saved on server.    
* **Basic Flow:**  
 1 - Owner selects a habit event.    
 2 - System displays habit event details.    
 3 - Owner modifies the habit event.    
 4 - Owner selects done button.    
 5 - System hides the habit event details.    
 6 - System saves changes locally.    
 7 - System posts habit event cahnges to server.    
* **Exceptions:**    
 4 - Owner can instead cancel the modifications, changes to the habit event should be discarded.    
 7 - If the server cannot be reached, synchronization should be postponed until connection restablished.    
* **Extensions:**    
 3 - Owner can enter an optional comment.    
 3 - Owner can include an optional photograph.     
 3 - Owner can select the delete button to delete the habit event, a prompt should be shown to confirm the delete.    
* **Constraints:**    
 3 - Comment must be shorter than 20 characters.    
 3 - Photograph must be less than 65536 bytes.     
* **Include:**    
 Precondition -Select habit history tab.    
 2 - View habit event details.    

## Profile

### UC 03.01    
#### US 03.01.01  
As a participant, I want to be uniquely identifiable.

**Use Case Name** Create unique identifier
* **Participating Actors:** Owner  
* **Goal:** Owner can be uniquely identified from other users.    
* **Trigger:** Owner opens the app for the first time.    
* **Precondition:** Owner has not opened the app before.    
* **Postcondition:** Owner has a unique identifier.    
* **Basic Flow:**  
 1 - Owner opens the app.    
 2 - System has no saved identifier.    
 3 - System asks Owner to enter an identifier.    
 4 - System verifies that the identifier is not in use by another user.    
 5 - System records identifier remotely and locally.    
 6 - System brings Owner to the Today tab.    
* **Exceptions:**  
 4 - If no internet connection is possible, the system asks that the user create their identifier when a connection is possible.    
 4 - If the identifier is already in use, system asks the user to enter a new identifier.    

## Habit History    

### UC 04.01
#### US 04.01.01  
As a participant, I want to view as a list my habit history, sorted in reverse chronological order (most recent coming first).

**Use Case Name** Select habit history tab    
* **Participating Actors:** Owner    
* **Goal:** Owner wants to view their habit history    
* **Trigger:** Owner selects the Habit History tab.    
* **Precondition:** The Habit History tab selector is visible.    
* **Postcondition:** Habit history displayed in a list.    
* **Basic Flow:**  
 1 - Owner selects to the habit history tab.    
 2 - System retrieves Owner's habit history data.    
 3 - System formats the data into a list.    
 4 - System sorts the list in reverse chronological order.    
 5 - System renders the list on the screen.   
* **Exceptions:**  
 2 - If the Owner's habit history is uninitialized, such as for a new user, a new instance should be created for them.    
 2 - If the server cannot be reached, local habit history should be retrived.    

### UC 04.02
#### US 04.02.01, 04.03.01  
As a participant, I want to filter my habit history list to show only a particular type of habit.    
As a participant, I want to filter my habit history list to show only habit events whose comment text contains a given word.    

**Use Case Name** Filter habit history    
* **Participating Actors:** Owner    
* **Goal:** Owner wants to filter the habit history list.    
* **Trigger:** Owner selects filter button.    
* **Precondition:** Habit history tab is selected.    
* **Postcondition:** Filtered habit history list displayed.    
* **Basic Flow:**  
 1 - Owner selects the filter button.    
 2 - Owner enters filters.    
 3 - Owner presses done.    
 4 - System retrieves the filtered list.    
 5 - System displays the list on the screen.    
* **Exceptions:**  
 4 - If the Owner's habit history is uninitialized, such as for a new user, a new instance should be created for them.    
 4 - If the server cannot be reached, local habit history should be retrived and filtered.    
* **Extensions:**    
 2 - Owner can filter by habit event type    
 2 - Owner can filter by comment text.         
* **Includes:**  
 Precondition - Select habit history tab    

## Habit Following and Sharing  

### UC 05.01
#### US 05.01.01  
As a participant, I want to ask another participant to follow the statuses of all their habits, and follow for each of their habits, its most recent event.

**Use Case Name** Send a friend request.
* **Participating Actors:** Owner, Friend
* **Goal:** Request a friendship of another user.  
* **Trigger:** Owner selects the Add Friend button.    
* **Precondition:** Owner knows the identifier of the friend.    
* **Postcondition:** The friend has received the request.
* **Basic Flow:**  
 1 - Owner navigates to the Social tab.    
 2 - Owner selects the Add Friend button.    
 3 - Owner enters the friend's identifier.    
 4 - System verifies that the identifier is an existing user.    
 5 - System sends a friend request to the friend.     
 6 - System notifies the Owner that the request has been sent.    
* **Exceptions:**  
 4 - If no internet connection is possible, the system notifies that this feature is unavailable and to try again later.    
 4 - If no user exists with the given identifier, the system notifies the user, and prompts for a new identifier.    

### UC 05.02
#### US 05.02.01  
As a participant, I want to grant another participant permission to follow the statuses of all my habits, and follow for each of my habits, its most recent event.

**Use Case Name** Accept a friend request.
* **Participating Actors:** Owner, Friend
* **Goal:** Accept a friend request that has been sent.
* **Trigger:** Owner opens the app.    
* **Precondition:** Another user has sent a friend request to Owner.    
* **Postcondition:** A friendship is established between Owner and friend.
* **Basic Flow:**  
 1 - Owner opens the app.    
 2 - System displays the friend request with friend's identifier.    
 3 - Owner selects Accept.    
 4 - System records friendship for both users.    
* **Exceptions:**  
 3 - If Owner selects Cancel, the system removes the prompt and does not record anything.    

### UC 05.03
#### US 05.03.01  
As a participant, I want to view as a list the habit statuses of the participants I am granted to follow, ordered by participant identifier then habit title.

**Use Case Name** View friends' events.
* **Participating Actors:** Owner
* **Goal:** See a list of habit statuses for friends.
* **Trigger:** Owner navigates to Social tab.    
* **Precondition:** Another user has sent a friend request to Owner.    
* **Postcondition:** Owner is able to view Habit Events of friends.
* **Basic Flow:**  
 1 - System displays list of friends.    
 2 - Owner selects a friend.    
 3 - System expands list to show Habit Events for the selected user, the most recent Event of each Habit.        
* **Exceptions:**  
 Pre - If Owner has no friends, system displays a suitable message (instead of an empty list).    

## Geolocation and Maps  

### UC 06.01
#### US 06.01.01  
As a participant, I want to optionally attach my current location to a habit event.

**Use Case Name** Add a location to a habit event.    
* **Participating Actors:** Owner    
* **Goal:** Add a location to a habit event.    
* **Trigger:** Owner completes US 02.01.01    
* **Precondition:** Owner adds a habit to the Habit Event list. (US 02.01.01)    
* **Postcondition:** A new habit event with a location is added to the system.    
* **Basic Flow:**  
 1 - Owner selects the save button on a new Habit Event they are creating.    
 2 - System prompts owner if they would like to add their current location to the habit.    
 3 - Owner selects Yes.    
 4 - System adds the current location to the habit event.    
* **Exceptions:**  
 4 - If the current location could not be established, system informs owner, and owner selects try again, or cancel.

### UC 06.02
#### US 06.02.01  
As a participant, I want to see a map of the habit events (that have locations) from my filtered habit history list.

**Use Case Name** View map of Habit Events    
* **Participating Actors:** Owner    
* **Goal:** View map of locations of Habit Events.    
* **Trigger:** Owner selects the View Map button.    
* **Precondition:** Owner is on the Habit History page.
* **Postcondition:** Owner is on the map page with indicators for their Habit Events.
* **Basic Flow:**  
 1 - Owner selects the View Map button.    
 2 - System displays map and marks locations of the owner's Habit Events.    

### UC 06.03
#### US 06.03.01  
As a participant, I want to see a map of the recent habit events (that have locations) from participants I am following.

**Use Case Name** Show locations of followed users.    
* **Participating Actors:** Owner    
* **Goal:** View locations of followed participants on map.    
* **Trigger:** Owner selects View Friends checkbox.    
* **Precondition:** Owner is on the map page.    
* **Postcondition:** Map page displays indicators for locations of followed participants.    
* **Basic Flow:**    
 1 - Owner selects View Friends checkbox.    
 2 - System displays indicators for locations of followed participants on the map page.    

### UC 06.04
#### US 06.04.01  
As a participant, I want to highlight habit events of mine or by participants I am following that are within 5 km of my current location.

**Use Case Name** Highlight nearby Habit Events    
* **Participating Actors:** Owner    
* **Goal:** Highlight Habit Events within 5 km of current location.    
* **Trigger:** Owner selects Nearby checkbox.    
* **Precondition:** Owner is on the map page.    
* **Postcondition:** Map page removes indicators for habit events further than 5 km away.    
* **Basic Flow:**  
 1 - Owner selects Nearby checkbox.    
 2 - System displays only indicators for Habit Events within 5 km from the current location.    

## Offline Behavior  

### UC 07.01
#### US 07.01.01  
As a participant, I want to add, edit, or delete a habit event while offline, and have any of these changes synchronized once I get connectivity.

**Use Case Name** Update after being offline
* **Participating Actors:** Owner
* **Goal:** Synchronize local changes after restoring connection.  
* **Trigger:** Owner adds, edits, or deletes a habit.  
* **Precondition:** Owner knows the title, reason and date to start.   
* **Postcondition:** The local changes are synchronized to the server.
* **Basic Flow:**  
 1 - Owner adds, edits, or deletes a habit.    
 2 - System can not push changes to server.    
 3 - System stores the changes locally in a file.    
 4 - When connectivity is restored, system pushes the changes to the server.    
