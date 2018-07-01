          **NOTA: El desarrollo de la aplicación todavia está en proceso, código incompleto.**

# Desarrollo e implementación de una aplicación de autenticación de usuarios centralizada con Node.js

Sistema de autenticación de usuarios SSO unica para diferentes dominios a través del protocolo OAuth2.0.

## Índice de contenidos

- [Características](#características)
- [Prerequisitos](#prerequisitos)
- [Rutas](#rutas)
- [Ejemplo](#ejemplo)
- [Configuracion de la aplicación](#configuración-de-la-aplicación)
- [Estructura](#estructura)
- [Packages](#packages)
- [Soporte](#soporte)
- [Licencia](#licencia)

# Características

- Registro de aplicaciones cliente.
- Registro de usuarios.
- **Autenticación Local** usando el correo y la contraseña.
- **Autenticación OAuth 2.0.** via Facebook y Google.
- Reestablecimiento de la contraseña del usuario.
- Notificaciónes Flash.
- Estructura del proyecto MVC.
- Bootstrap.

# Prerequisitos

- [MongoDB ~v 3.4.3](https://www.mongodb.org/downloads)
- [Node.js ~v 8.10.0](http://nodejs.org)
- [Nginx ~v 1.10.3](http://nodejs.org)
- [Visual Studio Code](https://code.visualstudio.com/) o editor de código similar


# Rutas

 Rutas GET servidor de autenticación:
 - /login
 - /logout
 - /account
 - /signup
 - /Facebook
 - /forgot
 - /auth/oauth2/authorize
 - /api/userinfo
 - /resourcesignup
 - /api/protectedresources
 - /api/clientinfo
 - /clientsignup

 Rutas POST servidor de autenticación:
 - /login
 - /signup
 - /forgot
 - /auth/oauth2/authorize/decision
 - /auth/oauth2/token
 - /clientsignup

# Ejemplo
No está operativa las 24 horas al día, lo siento.

- Aplicación Cliente de Prueba: (www.testdomain1.bid)
- Aplicación Servidor de Autenticación: (www.ssoauthentication.bid)



# Configuración de la aplicación

## Configuración de la cuenta de correo para la recuperación de contraseñas

1) Crear una aplicación en la api de la cuenta de correo a añadir.
- Acceder a https://console.developers.google.com y en biblioteca habilitamos "Gmail API".
- Crear credenciales de "IDs de cliente de OAuth 2.0" y en el campo "URIs de redirección autorizados" añadir "https://developers.google.com/oauthplayground".
- Acceder a https://developers.google.com/oauthplayground y en el menú derecho seleccionar "Use your own OAuth2.0 credentials y añadir el "OAuth Client Id" y el "OAuth Client Secret".
- En el menú izquierdo añadir "https://mail.google.com/" en el campo del step 1 y seleccionar autorize api.
- Compiamos el accessToken y el refreshToken en la configuración del correo.

2) Modificar el apartado support del fichero /config/config.js substituyendo los [campos] por los valores proporcionados por la aplicación de la api de la cuenta de correo.
```
support: {
        'user': '[correo electrónico]', //ejemplo: 'correo.soporte@soporte.com'
        'pass': '[contraseña cuenta correo]', //ejemplo: 'abcalksjd'
        'clientId': '[identificación de la aplicación api del correo]', //ejemplo: 'cli50235.apps.googleusercontent.com'
        'clientSecret': '[contraseña de la aplicación api del correo]', //ejemplo: 'eiZDtY9gYQ-BlX08THPTMPoh9'
        'refreshToken': '[token de refresco de la aplicación api del correo]', //ejemplo: 'ajhftioew039509qvz' 
        'accessToken': '[token de acceso de la aplicación api del correo]', //ejemplo: 'j30925'23fñk'
        'redirectUri': '[uri de redirección de la aplicación api del correo]' //ejemplo: 'https://dev.google.com/oauth'
    },
```

##  Configuración de las estrategias sociales en Passport

Antes de usar las estrategias sociales del package PassportJS para identificarte a través de Facebook y Google debes registrar una aplicación en dichas redes sociales. Si todavía no lo has hecho, las nuevas aplicaciones pueden ser creadas en los paneles de [Facebook for Developers](https://developers.facebook.com/) y  [Google Developers](https://developers.google.com/). Tus aplicaciones te proporcionarán una id de cliente (Client id) y un secreto (client secret). Te proporcionarán:

<ul>
<li>Una id de cliente (clientID)</li>
<li>Un secreto (clientSecret).</li>
<li>Una ruta callback que recive el token de acceso (callbackURL).</li>
</ul>

10) Se deben substituir los parámetros correspondientes en el fichero de configuración config.js situado en /config/.

```
    'facebook': {
        'clientID': 'write here your facebook application client id',
        'clientSecret': 'write here your facebook application client secret',
        'callbackURL': 'write here your facebook application callback url'
    },
    'google':{
            'clientID': 'write here your google application client id',
	    'clientSecret': 'write here your google application client secret',
	    'callbackURL': 'write here your google application callback url'
    }
```

##  Añadir la base de datos

1) Crear una base de datos en Mlab o en local

2) Añadir la url de la base de datos en el apartado db del fichero config.js localizado en /config.
```
    db: {
        'url': '[url de la base de datos]' //ejemplo :'mongodb://[nombreusuario]:[contraseña]@ds1236.mlab.com:3925/db'
    },
```

##  Modificar el puerto en el que se ejecuta la aplicación 

1) Añadir el puerto en el apartado port del fichero config.js localizado en /config.
```
    port: {
        'number': '[numero]' //ejemplo: '4865',
    },
```

##  Test de la aplicación 

1) Descargarse el proyecto y situarse en la carpeta del proyecto
2) Descargar los packages npm
```
        $ sudo npm install
```

3) Iniciar servidor Nginx
```
        $ systemctl service start nginx
```

4) Iniciar la aplicación

```
        $ sudo node app.js
```

# Estructura



# Packages


| Package                         | Descripción                                                           |
| ------------------------------- | --------------------------------------------------------------------- |
| async                           | Librería que permite flujos de control asíncronos.                    |
| crypto                          | Librería para aplicar un hash y un salt a las contraseñas.            |
| connect-mongo                   | Almacenaje de las sesiones MongoDB para el Framework Express.         |
| express                         | Framework web para Node.js web framework.                             |
| body-parser                     | Middleware de Express 4 obtener datos de los métodos HTTP.            |
| express-session                 | Express 4 middleware.                                                 |
| morgan                          | Express 4 middleware.                                                 |
| compression                     | Express 4 middleware.                                                 |
| errorhandler                    | Express 4 middleware.                                                 |
| serve-favicon                   | Express 4 middleware offering favicon serving and caching.            |
| express-flash                   | Provides flash messages for Express.                                  |
| express-status-monitor          | Reports real-time server metrics for Express.                         |
| express-validator               | Easy form validation for Express.                                     |
| fbgraph                         | Facebook Graph API library.                                           |
| github                          | GitHub API library.                                                   |
| pug (jade)                      | Template engine for Express.                                          |
| lastfm                          | Last.fm API library.                                                  |
| instagram-node                  | Instagram API library.                                                |
| lob                             | Lob API library                                                       |
| lusca                           | CSRF middleware.                                                      |
| mongoose                        | MongoDB ODM.                                                          |
| node-foursquare                 | Foursquare API library.                                               |
| node-linkedin                   | LinkedIn API library.                                                 |
| node-sass-middleware            | Sass middleware compiler.                                                 |
| nodemailer                      | Node.js library for sending emails.                                   |
| passport                        | Simple and elegant authentication library for node.js                 |
| passport-facebook               | Sign-in with Facebook plugin.                                         |
| passport-github                 | Sign-in with GitHub plugin.                                           |
| passport-google-oauth           | Sign-in with Google plugin.                                           |
| passport-twitter                | Sign-in with Twitter plugin.                                          |
| passport-instagram              | Sign-in with Instagram plugin.                                        |
| passport-local                  | Sign-in with Username and Password plugin.                            |
| passport-linkedin-oauth2        | Sign-in with LinkedIn plugin.                                         |
| passport-oauth                  | Allows you to set up your own OAuth 1.0a and OAuth 2.0 strategies.    |
| paypal-rest-sdk                 | PayPal APIs library.                                                  |
| request                         | Simplified HTTP request library.                                      |
| stripe                          | Offical Stripe API library.                                           |
| tumblr.js                       | Tumblr API library.                                                   |
| twilio                          | Twilio API library.                                                   |
| twit                            | Twitter API library.                                                  |
| lodash                          | Handy JavaScript utlities library.                                    |
| validator                       | Used in conjunction with express-validator in **controllers/api.js**. |
| mocha                           | Test framework.                                                       |
| chai                            | BDD/TDD assertion library.                                            |
| supertest                       | HTTP assertion library.                                               |


# Licencia


Copyright (c) 2017 Antonia Retamal
