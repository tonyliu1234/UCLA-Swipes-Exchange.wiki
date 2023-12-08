# User Manual

## Welcome to UCLA-Swipes-Exchange!

In our app, you are free to exchange your UCLA swipes at the best prices! Now let's start with the basic things you should know.

## Install and Deploy

Exciting news! You don't need to worry about anything regarding installing or deploying the app! We have already deployed our application online! If you want to try the app on your local server, please follow these instructions:

1. **Clone the Repo**

    ```
    git clone https://github.com/Markliniubility/UCLA-Swipes-Exchange.git
    ```

2. **Install the necessary tools**
    
    python, pip, node.js, mongodb.
3. **Run the backend server**
    ```
    cd backend 
    python app.py
    ```
4. **Run the react app**
    ```
    cd frontend
    npm install
    npm start
    ```
5. **Enjoy the app on local!**

## Using Docker for Development

For developers looking to set up a consistent and isolated development environment, our project supports containerization using Docker. This approach is particularly beneficial for ensuring that all developers work within the same environment, avoiding the "it works on my machine" problem.

### Docker Development Container

We have provided the necessary configuration files in the `./devcontainer` folder. This includes:

- `devcontainer.json`: Configures the development container environment.
- `Dockerfile`: Specifies the setup of the Docker container, starting from a base Ubuntu image and including the necessary dependencies and extensions for development.

By using these configurations, you can quickly spin up a Docker container tailored for full-stack development of our project.

### Getting Started with Docker

To use Docker for your development environment:

1. Ensure you have Docker installed on your machine.
2. Navigate to the `./devcontainer` folder in our repository.
3. Use the `Dockerfile` and `devcontainer.json` to build and run your Docker container.

This setup will provide you with a development environment that mirrors our recommended settings, helping you get up and running with the project quickly.

# Features

## Sign In and Sign Up

When you access the application through the link, you will be first led to the login page:

![Sign In Page](https://github.com/Markliniubility/UCLA-Swipes-Exchange/blob/readme/readmeSrc/SIGNIN.png)

If you already have registered an account, enter your registered email and password and click on the SIGN IN button to direct yourself to the home page.

If you do not have a registered account, click on the `Don't have an account? Sign Up` link to register an account.

![Sign Up Page](https://github.com/Markliniubility/UCLA-Swipes-Exchange/blob/readme/readmeSrc/SIGNUP.png)

Enter your relevant information, click on the `SIGN UP` button, which will lead you to the sign-in page. Then you can sign in with your new account!

## Home Page

Signing in to your account, you will be first led to the home page.

![Home Page](https://github.com/Markliniubility/UCLA-Swipes-Exchange/blob/readme/readmeSrc/HOME.png)

There are various contents on the home page:

1. First, we have the user profile button on the top right. When you click on that button, you will be led to the user profile page.
2. Below, we have the options to create bid and ask. When you click on them, you will be led to the particular web page for creating those orders. You can see that we have some suggested prices for you to make orders, which are based on the current best price for bid and ask.
3. Below the order creation part, we can see there is a statistic graph recording the exchanges history data. We have the price for the last sell, average dealing price, and the rate of price change. We can also see the prices as in time series.
4. At the bottom of the home page, we have three buttons: VIEW ASKS, VIEW BIDS, and VIEW SALES. When clicking on VIEW ASKS, we can see the list of current unmatched available asks, same for VIEW BIDS and VIEW SALES.

    ![VIEW BIDS](https://github.com/Markliniubility/UCLA-Swipes-Exchange/blob/readme/readmeSrc/VIEW_BIDS.png)
    ![VIEW ASKS](https://github.com/Markliniubility/UCLA-Swipes-Exchange/blob/readme/readmeSrc/VIEW_ASKS.png)
    ![VIEW BIDS](https://github.com/Markliniubility/UCLA-Swipes-Exchange/blob/readme/readmeSrc/VIEW_SALES.png)

## User Profile

When we click on the round icon on the top right corner of the home page, we are led to the user profile page.

![User Profile Page](https://github.com/Markliniubility/UCLA-Swipes-Exchange/blob/readme/readmeSrc/USER_PROFILE.png)

In this page, we can see we have user information on the right, and on the left there is a navigation sidebar.

1. Profile button will lead us to the profile web page itself.
2. Home button will lead us to the home page.
3. Buying button will lead us to the page showing all of our BIDS:

    ![Buying Records Page](https://github.com/Markliniubility/UCLA-Swipes-Exchange/blob/readme/readmeSrc/BUYING.png)

4. Selling button will lead us to the page showing all of our ASKS:

    ![Selling Records Page](https://github.com/Markliniubility/UCLA-Swipes-Exchange/blob/readme/readmeSrc/SELLING.png)

5. Edit profile will allow us to edit our profile:

    ![Edit Profile Page](https://github.com/Markliniubility/UCLA-Swipes-Exchange/blob/readme/readmeSrc/EDIT.png)

    When finishing editing, click on submit to save the changes.

6. Notification button will lead you to the page showing all of the notifications sent when there is a match between your order and others':

    ![Notification Page](https://github.com/Markliniubility/UCLA-Swipes-Exchange/blob/readme/readmeSrc/NOTIFICA.png)

    Check in the notification, you can see the contact information of the other side users, and then you can communicate directly to have the deal done!

7. Logout button will lead you to log out securely of the application.

## Order Creation

Now go back to the home page. When we click on `PLACE BID` or `BUY For $xx`, we are led to the BID creation page:

![BID Creation Page](https://github.com/Markliniubility/UCLA-Swipes-Exchange/blob/readme/readmeSrc/BID_CREATION.png)

You can directly enter your expected price value to the input box, while we also suggest you with various prices you can input, indicating a good, better, and instant price for making the bid based on the historical data of deals and current available ASKS.

When you click on the PLACE BID button on the BID creation box, you will be shown a pop-up window indicating you have created the order successfully.

![Successful Create Order Pop Up](https://github.com/Markliniubility/UCLA-Swipes-Exchange/blob/readme/readmeSrc/BID_CREATE_SUC.png)

The same thing for Selling. When we click on `SELL FOR $xx` or `ASK FOR MORE`, we are led to the ASK creation page:

![ASK Creation Page](https://github.com/Markliniubility/UCLA-Swipes-Exchange/blob/readme/readmeSrc/ASK_CREATION.png)

You can directly enter your expected price value to the input box, while we also suggest you with various prices you can input, indicating the current best price for making the ask based on the current available BIDS.

When you click on the SUBMIT button on the ASK creation box, you will be shown a pop-up window indicating you have created the order successfully.

That's it! Now enjoy your exchange journey with just a click!
