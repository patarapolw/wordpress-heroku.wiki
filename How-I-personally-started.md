I forked <https://github.com/PhilippHeuer/wordpress-heroku> according to <https://dev.to/aryaziai/complete-guide-to-hosting-wordpress-on-heroku-with-ssl-certification-4f2l>.

Also, `composer` (a PHP package manager) has to be globally installed.

<https://getcomposer.org/doc/00-intro.md#globally>

Then, make a new branch, that you would edit the theme.

```sh
heroku create -a <YOUR_APP_NAME>
heroku addons:create jawsdb-maria
heroku config:get JAWSDB_MARIA_URL # and copy to CUSTOM_DB_URL

# Then, edit the posts with
php wp-cli.phar server --host=0.0.0.0 --port=80 --path=web
```

## Deployment

```sh
source .env
heroku config:set \
    AUTH_KEY=$AUTH_KEY \
    SECURE_AUTH_KEY=$SECURE_AUTH_KEY \
    LOGGED_IN_KEY=$LOGGED_IN_KEY \
    NONCE_KEY=$NONCE_KEY \
    AUTH_SALT=$AUTH_SALT \
    SECURE_AUTH_SALT=$SECURE_AUTH_SALT \
    LOGGED_IN_SALT=$LOGGED_IN_SALT \
    NONCE_SALT=$NONCE_SALT
```

## Deploy / Update

Now you can deploy your project to heroku (or when you update your application):

```sh
git push heroku <YOUR_BRANCH_NAME>:master
```