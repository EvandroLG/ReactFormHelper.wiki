Validators are generic functions to help you make validations in the form fields.

## Validators
- `isEmailValid(value: string): boolean`
Checks if value has a valid e-mail format.

- `isConfirmValid(value: string, confirmValue: string): boolean`
Compares two values and returns true if they have the same value.

- `isPasswordValid(value: string): boolean`
Verify if password has a valid format. This is valid when the string is at least 6 characters long and contains at least one number, one lowercase letter and one uppercase letter, e.g '1abcdE'.

- `isBlank(value: string): boolean`
Returns true if the value is blank.