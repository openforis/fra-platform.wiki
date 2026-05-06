# Testing invitation and login

Roles with info:
NATIONAL_CORRESPONDENT, ALTERNATE_NATIONAL_CORRESPONDENT, COLLABORATOR

# Login page:
- Show normal login page
- If invitation_uuid exists, show login / register

We move the registration (repeat password) to the Login page from AcceptInvitation


# After signing in by log in / register
if invitation_uuid existed in login:
- Go to accept invitation page
- Reviewer or other without required more info:
  - You have been invited to x y z accept invitation
- If you need more info, fill info

# Test cases

### For roles requiring more info
#### National Correspondent, Alternate national correspondent, collaborator

Logged out existing user invited as National Correspondent:
- Open invitation link from email
- Log in
- Get redirected to accept-invitation page
- Fill info
- Accept invitation
- Redirect to country home

Logged in existing user invited as National Correspondent:
- Open invitation link from email
- Get redirected to accept-invitation page
- Fill info
- Accept invitation
- Redirect to country home

Logged in as non invited user, user invited as National Correspondent:
- Open invitation link from email
- Get redirected to last country page (default redirect)
- A red notification shows: "The invitation you are trying to access is linked to a different user.\nPlease log out if you want to access the invitation"

Logged out new user invited as National Correspondent:
- Open invitation link from email
- Register to the platform (login page).
- Get redirected to accept-invitation page
- Fill info
- Accept invitation
- Redirect to country home

### For roles without extra information
#### Regional focal point, Reviewer, Viewer

Logged out existing user invited as Regional Focal Point:
- Open invitation link from email
- Log in
- Get redirected to accept-invitation page
- Accept invitation
- Redirect to country home

Logged in existing user invited as Regional Focal Point:
- Open invitation link from email
- Get redirected to accept-invitation page
- Accept invitation
- Redirect to country home

Logged in as non invited user, user invited as Regional Focal Point:
- Open invitation link from email
- Get redirected to last country page (default redirect)
- A red notification shows: "The invitation you are trying to access is linked to a different user.\nPlease log out if you want to access the invitation"

Logged out new user invited as Regional Focal Point:
- Open invitation link from email
- Register to the platform (login page).
- Get redirected to accept-invitation page
- Accept invitation
- Redirect to country home


(Later special cases: e.g. new user without roles logged in and browsing platform)

# Future
Show a list of invitations in the dropdown where is user profile, admin, logout, etc