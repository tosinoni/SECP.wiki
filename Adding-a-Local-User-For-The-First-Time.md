## To Wipe and Recreate Database Tables
1. Go to SECP.yml and add this line after hibernate.dialect: hibernate.hbm2ddl.auto: create
2. Rerun SECP server


## Steps
1. Go to the AdminResource.java class
2. Remove **RolesAllowed** annotation
3. Scroll down to the **register** endpoint
4. Remove **@Auth** from the method parameter
5. Rerun your SECP server
6. Go to [Postman](https://www.getpostman.com/)
7. Create a POST request to: localhost:8080/SECP/admin/register

**Sample Input:**

`{
	"userName" : "moe2",
	"password" : "Test123!",
	"firstName" : "Mohamed",
	"lastName" : "Dahrouj",
	"email" : "dahrouj.m@gmail.com"
}`

**Optional: (Creating an Admin)**

8. Go to your local SECP DB and open the `users` table
9. Change the login role of the user to ADMIN