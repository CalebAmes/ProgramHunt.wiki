## Site Visitor

### As an unauthorized user...

1. I want to browse the site, so I can enjoy the site content.
2. I want the registration process to be relatively quick via a simple form, so I can access my account information.

Questions

- Will the user enter a username and email address to signup?
  - User will enter a username and email address to signup
- Will we confirm their password during signup?
  - User will be asked to verify a password
- What happens if the user with the username or email already exists?
  - User will be given a message to choose other credentials
- What happens if the user enters the wrong password confirmation?
  - User will be given a message to reenter the password
- What routes should we use for create user?
  - User will login via `/login` route
- Where should the user be redirected after user account creation?
  - User will be redirected to `/profile`

Acceptance Criteria

- Given that I'm a logged-out user and
  - When I'm on the /login route
  - Then there will be a login form with an email and password field and a "Login" button to submit the form.
- When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
  - Then at the top of the form, I will see a red message `Invalid Login, please try again`
- When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
  - Then at the top of the form, I will see a red message `Invalid Login, please try again`
- When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
  - Then I will be redirected to the homepage at the '/' route.
- Given that I am a logged-in user
  - When I refresh the homepage at the '/' route
  - Then I will still be logged in
- Given that I am a logged-out user
  - When I refresh the homepage at the '/' route
  - Then I will be redirected to the `/` homepage route

## Registered User

### As a registered user...

1. I want the sign in process to be brief, so I can get logged in quickly.
2. I want the ability to comment on posts, so I can share my opinion.
3. I want to be able to showcase products, so other users can view and evaluate them.

- Will the user enter a username or an email address to login?
  - User will login via email and password
  - Bonus: Users will have the option to login via username
- What routes should we use for login?
  - User will login via `/login` route
- Where should the user be redirected after login?
  - User will be redirected to the `/homepage`
- What happens if the user doesn't exist yet?
  - Display a message informing user
- What happens if the user enters the wrong password?
  - Display a message informing user
- Should logging in use session-based or token-based authentication?
  - We will use session-based authentication
- How will the user upload products to showcase?
  - User will access create showcase form via create button

## Logout

### As a logged in user...

1. I want to logout via a button, so I can protect my account information.

- Will the user be able to logout quickly?
  - User can logout via a button
- Where should the user be redirected after login?
  - User will be redirected to the `/homepage`

## Demo User

### As a first-time user who just wants to demo Program Hunt...

1. I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access Program Hunt without having to go through the trouble of creating a new account.

- Will a demo user have access to the entire site and all features?
  - Demo will have full access as a logged in registered user
