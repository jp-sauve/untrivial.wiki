# Untrivial Routes
There are 2 sets of routes.

The first is client routes, which are based in Remix. They can be server-side rendered or just like a SPA.

Second is REST API routes, serving data to clients.

## Remix Routes
| Path | Description | Contains |
| ---- | ---- | ---- |
| / | Home page | (noauth) GM/Player CTA, Features, plans; (auth redir -> /dashboard) |
| /register | GET | Registration form, redir to /welcome on submit | None |
| /welcome | GET | Welcome screen | Authenticated && !firstLogin |
| /join | GET | Form to join game by short code, redir to /game/[gameId]
| /dashboard | User Dashboard | <isGM && GMLaunchCTA >, <CreateGameCTA> | Authenticated
| /user/[id] | User profile page | Avatar, username |
| /user/[id]/edit | 'Edit user profile' form | field for each property, save & cancel buttons |

## Server Routes
rightUser() is authenticated as userId in path
| Path | Verb | Description | Auth |
| ---- | ---- | ---- | ---- |



| Path | Verb | Description | Auth |
| ---- | ---- | ---- | ---- |
| /api/user | GET | Get list of users | Admin |
| /api/user | POST | Create new user | CSRF |
| /api/user/[id] | GET | User data. username, email, password hash | rightUser() |
| /api/user/[id] | Patch | Update user info | rightUser() |