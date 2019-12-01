# Getting Started
To get started with the project you must open the project on an IDE of your preference.
Recommended :
[Visual Studio Code](https://code.visualstudio.com/)

To install all the project dependencies, using the Command Prompt locate to the project file path and use the following command.

`npm install`

# Deployment

To run the project again using the command in the projects location use the following command.

`npm start`

This will open the localhost:3000 on your default browser.

To establish a connection to the MongoDB server you must run the following command in the IDE terminal.

`cd ..BackEnd/server,js`

To run the server : 

`node server.js`

# Start
* When the Web Page is deployed a Registration page will open allowing the user to create and account and saving their Username and Password to a database. 

# Market 
* The market page displays the Top 100 currencies on the market. The API used is from coinlore and the data updates every 10 seconds. 

# Create a Purchase
* When creating a purchase you must enter a value between 0-1, decimals are allowed and a BTC address is required.

# Withdraw
* Withdrawing a purchase displays a list of the current purchases that have been posted and pulled from the server. 

# Update A User
* The 'User' tab in the navbar will locate you to this option. You can only change the password and BTC address of a user.

