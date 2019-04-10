## Variables in .ts
### Strings
* `username `2-way data bound to user input
* `uErrorMessage`: Holds message for username error, changes from empty to a message
* `pErrorMessage`: Holds message for password error, changes from empty to a message
* `rememberBox`: Holds the value of remember me checkbox

### Methods
* `ngOnInit()` loads `LocalStorage.username` if `LocalStorage.rememberMe`
* `validUsername()` validates username input using `[(ngModel)]`, changes `uErrorMessage`
* `validPassword()` validates username input using `[(ngModel)]`, changes `pErrorMessage`
* `remember()' stores values in local storage if `rememberMe` is true
* `login()` todo: add logic for logging in a user
* `submit()` combines validation(), remember(), and login()