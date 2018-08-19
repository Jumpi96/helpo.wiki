To run Helpo first you have to do this steps:
## Using PgAdmin to access PostgreSQL DB
+ Insert to the Database, in table users_imagen the value of the default user image, with the following query:

  + `INSERT INTO users_imagen VALUES (1, True, 'https://i.imgur.com/cXItNWF.png')`

+ Insert to the Database, in table users_appvalues the following values:
  + `INSERT INTO users_appvalues VALUES ('imgurLastRefresh', '0')`
  + `INSERT INTO users_appvalues VALUES ('imgurRefreshToken', 'REFRESH_TOKEN')`
  + `INSERT INTO users_appvalues VALUES ('imgurAccessToken', 'ACCESS_TOKEN')`

(REFRESH_TOKEN and ACCESS_TOKEN should be the values that are in "credenciales" file)

