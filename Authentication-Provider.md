**Default Authentication** 
Add username and password in the application .properties file to authenticate Login form.

**Customize Authentication**
1. Provide our own Aunthentication Provider to convert unauthenticate object to Authentication obejct
2. To provide our own authentication, Need Separate Repository layer to communicate with Database layer.
3. Configure Database connection in Application. properties file.
4. In this repo, using DAO Authentication provider calling Database to fetch data.


![Screenshot 2025-06-04 084829](https://github.com/user-attachments/assets/7de35826-2556-4e1c-9d87-a4284cfa3fff)
