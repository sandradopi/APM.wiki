### Introducción
Para poder acceder a nuestra aplicación, se podrá realizar mediante un acceso a través de Google o mediante Facebook, a continuación se va a explicar como se ha realizado la autenticación del proyecto haciendo uso de Firebase como sistema de almacenamiento.
### Google
* Primero configuramos el proyecto FindMyRhythm de la Consola API de Google, proporcionando el hash SHA-1 de nuestro certificado de firma.
* Luego obtuvimos el ID de cliente OAuth 2.0 que se creó para el servidor en la parte de credenciales en la Consola API que utilizaremos más adelante para el método `requestIdToken()`.
* En el método `onCreate` de la actividad `LoginActivity` configuramos Google Sign-In utilizando GoogleSignInOptions para solicitar los datos de usuario requeridos.
```Java
 GoogleSignInOptions gso = new GoogleSignInOptions.Builder(GoogleSignInOptions.DEFAULT_SIGN_IN)
                .requestIdToken(getString(R.string.default_web_client_id))
                .requestEmail()
                .build();
```
* Luego crearemos también en el método `onCreate` un `mGoogleSignInClient` con las opciones que se especificó:
```Java
mGoogleSignInClient = GoogleSignIn.getClient(this, gso);
```
* Agregaremos el botón de inicio de sesión de google.
```Java
 <com.google.android.gms.common.SignInButton
                android:id="@+id/sign_in_button"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_gravity="center"
                android:layout_marginTop="5dp"
                android:background="#00AFBFD0"
                android:orientation="vertical"
                android:layout_marginStart="20dp"
                android:layout_marginEnd="20dp"/>
```
* En el momento que el usuario pulse sobre el botón se activará el siguiente método que llamará a `onActivityResult` para obtener el `GoogleSignInAccount`:
```Java
 private void googleSignIn() {
        Intent signInIntent = mGoogleSignInClient.getSignInIntent();
        startActivityForResult(signInIntent, RC_SIGN_IN);
    }
```
 ```Java
    @Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        mCallbackManager.onActivityResult(requestCode, resultCode, data);
        if (requestCode == RC_SIGN_IN) {
            Task<GoogleSignInAccount> task = GoogleSignIn.getSignedInAccountFromIntent(data);
            try {
                GoogleSignInAccount account = task.getResult(ApiException.class);
                firebaseAuthWithGoogle(account);
            } catch (ApiException e) {
                Log.w(TAG, "Google sign in failed", e);
            }
        }
    }

```
### Facebook
* Para usar el SDK del inicio de sesión con Facebook establecemos como dependencia en Maven la siguiente línea:
 ```Java
 implementation 'com.facebook.android:facebook-login:[5,6)' 
```
* Editaremos los recursos y el manifiesto añadiendo las siguientes líneas a `strings.xml` y `AndroidManifest.xml`:
 ```Java
    <string name="facebook_app_id">134346024586492</string>
```
 ```Java   
<uses-permission android:name="android.permission.INTERNET" />
```
 ```Java   
 <meta-data
            android:name="com.facebook.sdk.ApplicationId"
            android:value="@string/facebook_app_id" />
```
### Actualización de la IU
Después de iniciar sesión correctamente se muestra la IU autenticada:
 ```Java
 private void firebaseAuthWithGoogle(GoogleSignInAccount acct) {
        AuthCredential credential = GoogleAuthProvider.getCredential(acct.getIdToken(), null);
        mAuth.signInWithCredential(credential)
                .addOnCompleteListener(this, new OnCompleteListener<AuthResult>() {
                    @Override
                    public void onComplete(@NonNull Task<AuthResult> task) {
                        if (task.isSuccessful()) {
                            FirebaseUser user = mAuth.getCurrentUser();
                            updateUI(user);
                        } else {
                            Log.w(TAG, "signInWithCredential:failure", task.getException());
                            Toast.makeText(LoginActivity.this, "Authentication Failed.", Toast.LENGTH_SHORT).show();
                            updateUI(null);
                        }
                    }
                });
    }

```
 ```Java
private void updateUI(FirebaseUser currentUser) {
        if (currentUser != null) {
            IOFiles.downloadProfilePicture(currentUser, getApplicationContext());
            new CheckUserTask().execute(currentUser);
        }
    }
```
Se ha creado la tarea asíncrona `CheckUserTask`, que se va a encargar de cargar la información necesaria dependiendo de quién inicie sesión:
1. Si es un usuario nuevo, la página que se le mostrará es la de crear una cuenta nueva `GreetingsActivity`.
2. Si es la de un usuario, se llamará al método asíncrono `RecoverUserTask` para recuperar los eventos a los que está apuntado y todos sus datos personales para crear el JSON que se está utilizando para almacenamiento local y reducir al mínimo las llamadas a la BD. Se le mostrará la página `UserProfileActivity`.
3. Si es la de un organizador, se llamará al método asíncrono `RecoverOrganizerTask` para recuperar los eventos creados por él y todos sus datos personales para crear el JSON que se está utilizando para almacenamiento local y reducir al mínimo las llamadas a la BD. Se le mostrará la página `OrganizerProfileActivity`.