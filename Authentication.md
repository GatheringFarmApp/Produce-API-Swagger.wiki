Produce API uses basic authentication to protect certain endpoints from unauthorized use. Users are divided into two categories for the purposes of authentication: **Standard** and **Administrator**. **Administrators** have unrestricted access to all endpoints. **Standard** users have access to the following endpoints:
* **GET** '/produce'
* **GET** '/produce/:id'