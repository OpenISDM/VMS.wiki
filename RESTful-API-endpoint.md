**This is a DRAFT**

## API versioning

* Prefix URI: `/api/v1.0/`

## Endpoint on v1.0
### Volunteers account

#### Register a new account

| Endpoint | Action | Description |
|--------|------|-----------|
| `/register` | POST | Create a new volunteer account |

##### Results
To be continued.

#### Login and logout

| Endpoint | Action | Description |
|--------|------|-----------|
| `/auth` | POST | Volunteer logs in the system |
| `/auth/[SESSION_ID]` | DELETE | Volunteer logs out the system |

##### Results
To be continued.

### Authentication

| Endpoint | Action | Description |
|--------|------|-----------|
| `/users/me` | GET | Authenticate volunteer and get volunteer information |

##### Results
To be continued.

### Verify email address

| Endpoint | Action | Description |
|--------|------|-----------|
| `/email_verification/[EMAIL_ADDRESS]` | POST | Resend a verification email |
| `/email_verification/[EMAIL_ADDRESS]/[VERIFICATION_TOKEN]` | GET | Verify volunteer's email |

##### Results
To be continued.