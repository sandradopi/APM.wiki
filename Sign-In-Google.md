* Primero configuramos el proyecto FindMyRhythm de la Consola API de Google, proporcionando el hash SHA-1 de nuestro certificado de firma.
* Luego obtuvimos el ID de cliente OAuth 2.0 que se creó para el servidor en la parte de credenciales en la Consola API que utilizaremos más adelante para el método `requestIdToken()`.
* En el método `onCreate` de la actividad `LoginActivity` configuramos Google Sign-In utilizando GoogleSignInOptions para solicitar los datos de usuario requeridos.
```Java
 GoogleSignInOptions gso = new GoogleSignInOptions.Builder(GoogleSignInOptions.DEFAULT_SIGN_IN)
                .requestIdToken(getString(R.string.default_web_client_id))
                .requestEmail()
                .build();
```
* Luego crearemos también en el método `onCreate` un `mGoogleSignInClient` con las opciones que se especificó.

```Java
  mGoogleSignInClient = GoogleSignIn.getClient(this, gso);
```