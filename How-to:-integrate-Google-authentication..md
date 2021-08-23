### This page contains the steps we need to follow to have a “Google sign-in“ in our “Book-a-desk” internal, open-source project we are gonna use to book seats in our offices once they are opened.

# Instructions

Get the client ID and client secret associated to Broadsign OAuth 2.0 client created in Google Developer Console from IT.

## On the front-end:

[Google's documentation on the subject](https://developers.google.com/identity/gsi/web/guides/display-button)

[Using the credentials in the UI](https://developers.google.com/identity/gsi/web/guides/handle-credential-responses-js-functions)

## On the backend:

[Verifying the user id token](https://developers.google.com/identity/gsi/web/guides/verify-google-id-token)

# Old Instructions

The following is from the old method of using Google Authentication

## On the front-end:

Include Google Platform Library with: 
`<script src="https://apis.google.com/js/platform.js" async defer></script>`


Specify Broadsign client ID (that we got from IT) with the meta element called google-signin-client_id:

`<meta name="google-signin-client_id" content="YOUR_CLIENT_ID.apps.googleusercontent.com">`


Add the button. We can use the default automatically rendered that already exists, but we can modify it in the future:

`<div class="g-signin2" data-onsuccess="onSignIn"></div>`

We can get the information from who’s sign-in in, so if we use the getBasicProfile() method we can retrieve it:
```
  function onSignIn(googleUser){
    var profile = googleUser.getBasicProfile();
    console.log('ID: ' + profile.getId()); // Do not send to your backend! Use an ID token instead.
    console.log('Name: ' + profile.getName());
    console.log('Image URL: ' + profile.getImageUrl());
    console.log('Email: ' + profile.getEmail()); // This is null if the 'email' scope is not present.
  }
```

We won’t send the user ID to the back-end with this getId() method. Instead, we are going to use the id_token detailed later in this doc. This, because there’s a risk of impersonation of user if a modified client application sends arbitrary user IDs as an attack to our server.

This is optional, but we can implement the sign out a user without signing off Google. We just need to add in the onClick event of a link, the next code:
```
<a href="#" onclick="signOut();">Sign out</a>```
   <script>
     function signOut() {
       var auth2 = gapi.auth2.getAuthInstance();
       auth2.signOut().then(function () {
         console.log('User signed out.');
       });
     }
   </script>
```

Send the ID token to the server. First we need to get the id_token and then send it via an HTTPS POST request:

```
function onSignIn(googleUser) {
   var id_token = googleUser.getAuthResponse().id_token;
   ...
 }
```

```var xhr = new XMLHttpRequest();
xhr.open('POST', 'https://yourbackend.example.com/tokensignin');
xhr.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded');
xhr.onload = function() {
  console.log('Signed in as: ' + xhr.responseText);
};
xhr.send('idtoken=' + id_token);
```
 

## On the back-end:

 a. Once we have the id_token we need to verify its integrity. There is a criteria we should meet in order to say a token is valid, and for the production environment we are going to use the Google API Client Library for .NET.

b. If we want, we can use tokeninfo endpoint that does most of the validation of the token. This allow us to test other things in our app and not worry about the token, but this is not suitable for production. To achieve this, we just make a call and pass the id_token: 
```https://oauth2.googleapis.com/tokeninfo?id_token=XYZ123```

 If the token is valid we get a HTTP 200 response. 

 
**_“tokeninfo” endpoint should not be used to validate token in production._**


c. After token validation if the user already exists in DB, we create a session, if the user didn’t exist, we add it and then create the session.


## Future work
We can implement cross-platform sign-in.

## Related articles
[Integrate Google sign-in.](https://developers.google.com/identity/sign-in/web/sign-in)
[Get profile information.](https://developers.google.com/identity/sign-in/web/people)
[Authenticate with the backend server.](https://developers.google.com/identity/sign-in/web/backend-auth)
[Google API Client Library DOTNET.](https://developers.google.com/api-client-library/dotnet/get_started)