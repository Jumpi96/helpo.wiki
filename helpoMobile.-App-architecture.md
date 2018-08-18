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

## Using Redux
Redux is developed in a way a bit more complex than our previous versions. In my opinion, the best way to use it is this one:
- Use actions like our previous version. Example, *App/Redux/actions/auth.js*. Do not change the functions.
- The previous actions dispatches different types that are received by the reducers. Our reducers must be deleted from the project after copying them in a structure similar to *App/Redux/AuthRedux.js*. This is a different approach to define reducers. It is a bit more complex but once you get it the code is clearer.
- *Note: the boilerplate's Redux components use also Redux Saga, another technology that we can use but it is not needed. It adds a bit more complexity to all of this so I prefer to avoid it.*

## Editing design
Our project uses native-base approach to define styles. It's a great approach: you define a theme and put a StyleProvider component at the top of our app and after that any change in the theme produces a change in every component of the system.
- **To change styles:** mainly go to *native-base-theme/variables/material.js* and change values from there.