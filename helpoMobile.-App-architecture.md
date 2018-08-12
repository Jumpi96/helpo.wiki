# helpo-mobile
### Based in [Ignite](https://github.com/infinitered/ignite)

### Navegation structure
- The app navigation is defined in *App/Navigation/NavigationDrawer.js*. Every route must be imported defined here in this form. The selected name for each route should be the one of the file.
- The app drawer content is defined in another file *App/Container/DrawerContent.js*. In that file we define three items group: one for not logged users, one for "Voluntarios" and one for "Organizaciones. If you add a new Screen, you should add it manually to one or more of the groups. The *name* value should contain the string that you want to show to the user. Example:
```
{
  'key': 'LaunchScreen',
  'routeName': 'LaunchScreen',
  'name': 'Home'
}
```