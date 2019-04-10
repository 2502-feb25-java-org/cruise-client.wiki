# HTML
## IDs:
* `Login_card` for the whole card
* `Login_card_body` for the 'body'
* `username_label` label for username
* `username_input` input field for username
* `user_err_msg` error message
* `pwd_label` label for password
* `pwd_input` input field for pwd
* `pwd_err_msg` error msg for pwd
* `remb_label` lbl for remember me
* `remb_box` remember box
* `login_btn` login box

# .TS
## Variables
### Strings
* `username `2-way data bound to user input
* `userErrMsg`: Holds message for username error, changes from empty to a message
* `pwdErrMsg`: Holds message for password error, changes from empty to a message
* `loginErrMsg` Msg for login err;
* `rememberBox`: Holds the value of remember me checkbox

### Methods
* `ngOnInit()` loads `LocalStorage.username` if `LocalStorage.rememberMe`
* `validUsername()` validates username input using `[(ngModel)]`, changes `uErrorMessage`
* `validPassword()` validates username input using `[(ngModel)]`, changes `pErrorMessage`
* `remember()' stores values in local storage if `rememberMe` is true
* `login()` todo: add logic for logging in a user
* `submit()` combines validation(), remember(), and login()