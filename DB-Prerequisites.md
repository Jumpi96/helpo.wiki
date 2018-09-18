_**This s#%@ is deprecated man!! Thanks Gon for your awesome [PR #204](https://github.com/Jumpi96/helpo/pull/204)**_

To run Helpo first you have to do this steps:
## Using PgAdmin to access PostgreSQL DB
+ Insert to the Database, in table users_imagen the value of the default user image, with the following query:

  + `INSERT INTO users_imagen VALUES (1, True, 'https://i.imgur.com/cXItNWF.png')`

+ Insert to the Database, in table users_appvalues the following values:
  + `INSERT INTO users_appvalues VALUES ('imgurLastRefresh', '0')`
  + `INSERT INTO users_appvalues VALUES ('imgurRefreshToken', 'REFRESH_TOKEN')`
  + `INSERT INTO users_appvalues VALUES ('imgurAccessToken', 'ACCESS_TOKEN')`

(REFRESH_TOKEN and ACCESS_TOKEN should be the values that are in "credenciales" file)

## Using Django Admin
Now, you can also insert the values to users_appvalues through the Django Admin panel.

+ For this, first create a django superuser 
`python manage.py createsuperuser`

+ Then in your browser go to `localhost:8000/admin`, log in with the user you created and you can find
the users_appvalues table, where you can enter the values more easily.

