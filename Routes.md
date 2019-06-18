## Register
click Register link -> `GET /auth/register` -> register view

click Register button -> `POST /auth/register` -> VerifyRegistration service -> `POST <API_URL>/auth/register` -> (API send email with confirmation link) -> redirect to `/`

## Confirm registration and create password
click link in email -> `GET /auth/register/<token>` -> register_confirm view

click Submit button -> `POST /account/<token>` -> CreateAccount service -> `POST <API_URL>/accounts/` -> (API create account in database) -> redirect to `/auth/login`

## Login
click Login link (or redirected) -> `GET /auth/login` -> login view

click Login button -> `POST /auth/login` -> AuthenticateAccount service -> `POST <API_URL>/auth/authenticate` -> (API authenticate account) -> redirect to `/pdfs`

## Login with GitHub
click GitHub Sign-in button -> `GET <GH_OAUTH_URL>?client_id=<GH_CLIENT_ID>&scope=<GH_SCOPE>` -> (GitHub authenticate account) -> `GET /auth/sso_callback` -> AuthorizeGithubAccount service -> `POST <API_URL>/auth/sso` -> (API authorize account) -> redirect to `/pdfs`

## Add Collaborator
click Add button in modal -> `POST /pdfs/<pdf_id>/collaborators` with param `add` -> AddCollaborator service -> `PUT <API_URL>/pdfs/<pdf_id>/collaborators` -> (API add collaborator to pdf) -> redirect to `/pdfs`

## Remove Collaborator
click X button -> `POST /pdfs/<pdf_id>/collaborators` with param `remove` -> RemoveCollaborator service -> `DELETE <API_URL>/pdfs/<pdf_id>/collaborators` -> (API remove collaborator from pdf) -> redirect to `/pdfs`