# .env Files

We are **NOT** putting sensitive information here

Replace the _x_ with **you know what**

## Mobile

* Go to our "safe" folder and download `google-services.json`

* Cd to (open a terminal) your downloads folder and run:

```bash
cp google-services.json <YOUR_HELPO_PATH!!!>/helpo/helpo-mobile/android/app/
```

* Please, don't push this file to our repo

## Web

### Local or Docker

```
REACT_APP_API_URL=http://localhost:8000/
REACT_APP_FACADE_URL=http://localhost:3000/
```

### Staging

```
REACT_APP_API_URL=http://ec2-xx-xxx-xxx-x.us-west-2.compute.amazonaws.com:8080/
REACT_APP_FACADE_URL=http://ec2-xx-xxx-xxx-x.us-west-2.compute.amazonaws.com/
```

### Production

```
REACT_APP_API_URL=https://helpo.com.ar:8443/
REACT_APP_FACADE_URL=https://helpo.com.ar/
```

## Facade

### Local or Docker

```
REACT_APP_URL=http://localhost:3001
```

### Staging

```
REACT_APP_URL=http://ec2-xx-xxx-xxx-x.us-west-2.compute.amazonaws.com/app
```

### Production
```
REACT_APP_URL=https://app.helpo.com.ar/
```
## API
### Local
```
DJANGO_SETTINGS_MODULE=helpo.settings.local
URL_CLIENT=http://localhost:3001
SECRET_KEY=x
ZOHO_ACCOUNT_ID=x
ZOHO_AUTH_TOKEN=x
ONESIGNAL_REST_API_KEY=x
IMGUR_CLIENT_ID={imgur: client-id}
IMGUR_CLIENT_SECRET={imgur: client-secret}
IMGUR_REFRESH_TOKEN=x
IMGUR_ACCESS_TOKEN=x
DB_HOSTNAME=db
```
### Docker
```
DJANGO_SETTINGS_MODULE=helpo.settings.docker
URL_CLIENT=http://localhost:3001
SECRET_KEY=x
ZOHO_ACCOUNT_ID=x
ZOHO_AUTH_TOKEN=x
ONESIGNAL_REST_API_KEY=x
IMGUR_CLIENT_ID={imgur: client-id}
IMGUR_CLIENT_SECRET={imgur: client-secret}
IMGUR_REFRESH_TOKEN=x
IMGUR_ACCESS_TOKEN=x
DB_HOSTNAME=db
```
### Production
```
DJANGO_SETTINGS_MODULE=helpo.settings.production
URL_CLIENT=https://app.helpo.com.ar
SECRET_KEY=x
ALLOWED_HOSTS=.helpo.com.ar
ZOHO_ACCOUNT_ID=x
ZOHO_AUTH_TOKEN=x
ONESIGNAL_REST_API_KEY=x
IMGUR_CLIENT_ID={imgurProd: client-id}
IMGUR_CLIENT_SECRET={imgurProd: client-secret}
IMGUR_REFRESH_TOKEN=x
IMGUR_ACCESS_TOKEN=x
DB_HOSTNAME=x
DB_NAME=x
DB_USER=x
DB_PASSWORD=x
AWS_ACCESS_KEY_ID=x
AWS_SECRET_ACCESS_KEY=x
```
### Production with local base
```
DJANGO_SETTINGS_MODULE=helpo.settings.production_local_base
URL_CLIENT=https://app.helpo.com.ar
SECRET_KEY=x
ALLOWED_HOSTS=.helpo.com.ar
ZOHO_ACCOUNT_ID=x
ZOHO_AUTH_TOKEN=x
ONESIGNAL_REST_API_KEY=x
IMGUR_CLIENT_ID=x
IMGUR_CLIENT_SECRET=x
IMGUR_REFRESH_TOKEN=x
IMGUR_ACCESS_TOKEN=x
DB_HOSTNAME=db
AWS_ACCESS_KEY_ID=x
AWS_SECRET_ACCESS_KEY=x
```