
### Objective

To create a  android application with below features.

### Feature

1. Create login and register pages
2. OAuth login from Google
3. converting speech to text and then text to speech.(Hardware used:mic)

### Steps

1. create appId for google login and enable it so that OAuth login can be used using google.
3. create login and signup pages.
3. Using apis convert speech to text and from text to speech. User can click on any of the features and use. 

## Screenshots With Explanations

### welcome page
User can either register or signin directly if already registered. User can also signIn directly using Google login.

The user can enter the details and signup.

![](https://github.com/gani938/LAB3/blob/master/documentation/Login.PNG)

### Code snippet for firebase
![](https://github.com/gani938/LAB3/blob/master/documentation/code_login.PNG)

Or the user can login using google credentials

![](https://github.com/gani938/LAB3/blob/master/documentation/email.JPG)

![](https://github.com/gani938/LAB3/blob/master/documentation/pwd.JPG)


If the user is already logged in using goolge, it will show like this during login

![](https://github.com/gani938/LAB3/blob/master/documentation/google%20signin.JPG)


### Home Page

Once the user is logged in, he/she will enter into the below page

![](https://github.com/gani938/LAB3/blob/master/documentation/speechAndText.JPG)

The user can press the mic icon and start speaking. The api will convert into text and display.
Similarly, the user can also enter text in the input text area and the text can be converted to speech on clicking the "say" button.

