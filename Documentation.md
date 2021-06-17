**Welcome to the security-assignment-4 wiki!**

In this project a Login feature is added that makes it possible to get authorised with Github.

**Instructions:**

1. Go to Github and click in the right top corner and go to settings.
2. Scroll down to "developer settings"
3. Click "OAuth Apps" and add a new OAuth app.
4. Here you can create your CLIENT_ID and CLIENT_SECRET token.

Add the following in your .env file:
- GITHUB_CLIENT_ID=
- GITHUB_CLIENT_SECRET=
- GITHUB_REDIRECT_URI="http://yourApplicationURL/login/github/callback"

5. Add the ID and SECRET that Github just generated for you.

6. Go to you application in your IDE, open "config/services.php" and add the following:

'github' => [
        'client_id' => env('GITHUB_CLIENT_ID'),
        'client_secret' => env('GITHUB_CLIENT_SECRET'),
        'redirect' => env('GITHUB_REDIRECT_URI')
    ],

7. Install "Socialite" -> https://laravel.com/docs/8.x/socialite

8. Go to your usertable migrations and add "$table->string('provider_id')->nullable();"

9. Go to your LoginController and add the following 2 functions:

 public function redirectToGithub()
    {
        return Socialite::driver('github')->redirect();
    }

    public function handleGithubCallback()
    {
        $githubUser = Socialite::driver('github')->user();

        //Create a new user in our database
        $user = User::where('provider_id', $githubUser->getId())->first();

        if (! $user) {
            $user = User::create([
                'email' => $githubUser->getEmail(),
                'name' => $githubUser->getNickname(),
                'provider_id' => $githubUser->getId(),
            ]);
        }

10. Go to "routes/web.php" and add the following lines:

Route::get('login/github', [LoginController::class, 'redirectToGithub']);
Route::get('login/github/callback', [LoginController::class, 'handleGithubCallback']);

11. Now go to your login.blade.php and add a button with "href="login/github".

12. You might want to run "php artisan config:clear" and "php artisan cache:clear" before you try.

**Tips**

- make sure the information on Github OAuth corresponds with the information in your .env file.
- you might want to revoke the Usertokens before use.
