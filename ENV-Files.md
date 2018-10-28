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
`REACT_APP_API_URL=http://localhost:8000/`
### Production
`REACT_APP_API_URL=https://helpo.com.ar:8443/`
## API
### Local
```
DJANGO_SETTINGS=helpo.settings.local
URL_CLIENT=http://localhost:3000
SECRET_KEY=x
ZOHO_ACCOUNT_ID=x
ZOHO_AUTH_TOKEN=x
ONESIGNAL_REST_API_KEY=x
IMGUR_CLIENT_ID={imgur: client-id}
IMGUR_CLIENT_SECRET={imgur: client-secret}
IMGUR_REFRESH_TOKEN=x
IMGUR_ACCESS_TOKEN=x
DB_HOSTNAME=db
ML_API=http://localhost:5000/
```
### Docker
```
DJANGO_SETTINGS=helpo.settings.docker
URL_CLIENT=http://localhost:3000
SECRET_KEY=x
ZOHO_ACCOUNT_ID=x
ZOHO_AUTH_TOKEN=x
ONESIGNAL_REST_API_KEY=x
IMGUR_CLIENT_ID={imgur: client-id}
IMGUR_CLIENT_SECRET={imgur: client-secret}
IMGUR_REFRESH_TOKEN=x
IMGUR_ACCESS_TOKEN=x
DB_HOSTNAME=db
ML_API=http://ml:5000/
```
### Production
```
DJANGO_SETTINGS=helpo.settings.production
URL_CLIENT=https://www.helpo.com.ar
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
ML_API=https://887xvtgfb9.execute-api.us-west-2.amazonaws.com/production/
```
### Production with local base
```
DJANGO_SETTINGS=helpo.settings.production_local_base
URL_CLIENT=https://www.helpo.com.ar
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
ML_API=https://887xvtgfb9.execute-api.us-west-2.amazonaws.com/production/
```

## ML
### Local or Docker
```
AWS_ACCESS_KEY_ID=x
AWS_SECRET_ACCESS_KEY=x
ENV=DEV
```

### Production
```
AWS_ACCESS_KEY_ID=x
AWS_SECRET_ACCESS_KEY=x
```