# Untrivial Routes
There are 2 sets of routes.

The first is client routes, which are based in Remix. They can be server-side rendered or just like a SPA.

Second is REST API routes, serving data to clients.

## Client Routes
| Path | Description | Contains |
| ---- | ---- | ---- |
| / | Home page | (noauth) GM/Player CTA, Features, plans; (auth redir -> /dashboard) |
| /dashboard | User Dashboard | Stuff | 
| /user/[id] | User profile page | Avatar, username |
| /user/[id]/edit | 'Edit user profile' form | field for each property, save & cancel buttons |

## Server Routes
rightUser() is authenticated as userId in path
| Path | Verb | Description | Auth |
| ---- | ---- | ---- | ---- |
| /api/user | GET | Get list of users | Admin |
| /api/user | POST | Create new user | CSRF |
| /api/user/[id] | GET | User data. username, email, password hash | rightUser() |
| /api/user/[id] | Patch | Update user info | rightUser() |