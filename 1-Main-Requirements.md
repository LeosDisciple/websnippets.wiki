# Functional requirements
The framework provides two interfaces:
1. An API for applications
2. A browser interface for users
## CRUD operations (machine-to-machine API)
| Operation  | Purpose  | HTTP Method | Parameters | Return |
|------------|------------|------------|------------|------------|
| Create | Upload new file | POST | New file | Status, 4 URLs (Master, Read, Update, Delete) |
| Read | Read existing file | GET | Read URL | Status, file |
| Update | Update existing file | PUT | Update URL, new file | Status |
| Delete | Delete existing file | DELETE | Delete URL | Status |
| Master | All URLs of file | GET | Master URL | Status, 4 URLs (Master, Read, Update, Delete) |
