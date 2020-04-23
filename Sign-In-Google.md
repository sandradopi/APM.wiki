* Primero configuramos el proyecto FindMyRhythm de la Consola API de Google, proporcionando el hash SHA-1 de nuestro certificado de firma.
* Luego obtuvimos el ID de cliente OAuth 2.0 que se creó para el servidor en la parte de credenciales en la Consola API que utilizaremos más adelante para el método `requestIdToken()`.
* En el método `onCreate` de la actividad `LoginActivity` configuramos Google Sign-In utilizando GoogleSignInOptions para solicitar los datos de usuario requeridos.
```Java
 GoogleSignInOptions gso = new GoogleSignInOptions.Builder(GoogleSignInOptions.DEFAULT_SIGN_IN)
                .requestIdToken(getString(R.string.default_web_client_id))
                .requestEmail()
                .build();
```
* Luego crearemos también en el método `onCreate` un `mGoogleSignInClient` con las opciones que se especificó y la inicialización de la instancia de Firebase.

```Java
mGoogleSignInClient = GoogleSignIn.getClient(this, gso);
mAuth = FirebaseAuth.getInstance();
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
* En el momento que el usuario pulse sobre el botón se activará el siguiente método:
```Java
 private void googleSignIn() {
        Intent signInIntent = mGoogleSignInClient.getSignInIntent();
        startActivityForResult(signInIntent, RC_SIGN_IN);
    }
```
* Después de que el usuario inicie sesión, se va a obtener un GoogleSignInAccount:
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
* Después de iniciar sesión correctamente se muestra la IU autenticada:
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