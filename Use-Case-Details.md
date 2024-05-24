### Title: Buy Tickets  

**Actor:** User/Travel Agency  

**Scenario:**  
1. User has to give his desired date, time and destination name.  
2. The system will show the available busses and tickets and price.  
3. After paying the ticket price user confirms his ticket.  
4. If the no seats is available then the system will show a page that will tell the user that no tickets are available.  

**Exception:**  
1. Too many server request is not controllable for the server.  
2. Too much user at a same time can cause server traffic.  
3. User input error.  

**Precondition:**  
1. Users can read and write English.  
2. Users have devices that support internet service.  
3. User has internet connection.  
4. Users are familiar with web browsing and can interact with website.  
5. User has to login or sign up(if he is new).  

**Post Condition:**  
1. Successful: User can get the result of available tickets and pay the ticket price.  
2. Unsuccessful: User can’t get the result and showing error message and may need to do input again.  
3. Stay in the same page.  

### Title: Book tickets  

**Actor:** User/Travel Agency  

**Scenario:**  
1. User has to give date, time and destination name.  
2. The system will show the available seat or tickets according user search request.  
3. User can book ticket by paying the half of the price.  
4. If no seats are available then the system will show a page containing a note that no seats are available.  

**Exception:**  
1. Too many server request is not controllable for the server.  
2. Too much user at a same time can cause server traffic.  
3. User input error.  

**Precondition:**  
1. Users can read and write English.  
2. Users have devices that support internet service.  
3. User has internet connection.  
4. Users are familiar with web browsing and can interact with website.  
5. User has to login or sign up(if he is new).  

**Post Condition:**  
1. Successful: User can get the result of available tickets and pay the half ticket price.  
2. Unsuccessful: User can’t get the result and showing error message and may need to do input again.  
3. Stay in the same page.  

### Title: Cancel Ticket  

**Actor:** User/Travel Agency  

**Scenario:**  
1. User has to go to his order list from profile page.  
2. User has to find out the pending order or booking that he want to cancel.  

**Exception:**  
1. Not showing the desired booking that user want to cancel in the order list.  
2. Cancel option is not working.  
3. Too much traffic load on server

**Precondition:**  
1. Users can read and write English.  
2. Users have devices that support internet service.  
3. User has internet connection.  
4. Users are familiar with web browsing and can interact with website.  
5. User has to login into the system.  

**Post Condition:**  
1. Successful: User canceled the ticket and got his money back within 15 hours.  
2. Unsuccessful: User can't cancel the ticket or after canceling didn't get his money back within 15 hours.  
3. Stay in the same page.  

### Title: Add Bus Service  

**Actor:** Bus Company  

**Scenario:**  
1. A bus company has to give the bus name, bus route, ticket price and bus information.  
2. The system will include that bus service into it's database.  

**Exception:**  
1. The system failed to include the bus service into it's database.  
2. Too many request at the same time cause server crash.  

**Precondition:**  
1. The bus company can read and write English.  
2. The bus company has devices that support internet service.  
3. The bus company has internet connection.  
4. The bus company is familiar with web browsing and can interact with website.  
5. The bus company has to register into to the system.  

**Post Condition:**
1. Successful: The request to add bus service has been execute completely. 
2. Unsuccessful: The request to add bus service has not been execute completely.  
3. Stay in the same page.  

### Title: Update Ticket Price  

**Actor:** Bus Company  

**Scenario:**  
1. The bus company has to input the desired bus service and bus route.  
2. The system will show the result according to the search criteria.  
3. The bus company has to input the new price of the tickets.  
4. The system will update the price of the tickets according to the user's search criteria.  

**Precondition:**  
1. The bus company can read and write English.  
2. The bus company has devices that support internet service.  
3. The bus company has internet connection.  
4. The bus company is familiar with web browsing and can interact with website.  
5. The bus company has to log into to the system.  

**Post Condition:**  
1. Successful: The request of updating the ticket price has been execute successfully.  
2. Unsuccessful: The request of updating the ticket price has not been execute successfully.  
3. Stay in the same page.  

### Title: Write Review  

**Actor:** User/Travel Agency  

**Scenario:**  
1. User has to go the review page from his profile.  
2. Input the bus service name.  
3. The system will show the bus service's review page.  

**Exception:**  
1. Too many traffic at the same time.  
2. Too much lengthy review.  

**Precondition:**  
1. Users can read and write English.  
2. Users have devices that support internet service.  
3. User has internet connection.  
4. Users are familiar with web browsing and can interact with website.  
5. User has to login into the system. 

**Post Condition:**  
1. Successful: user review request execute successfully.  
2. Unsuccessful: user review request execute unsuccessfully.  
3. Stay in the same page. 