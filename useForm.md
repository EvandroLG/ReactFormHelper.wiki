An easy-to-use React hook for making simple to build forms in React.

## Quickstart
```js
import React from 'react';
import PropTypes from 'prop-types';
import {
  useForm,
  isEmailValid,
  isPasswordValid,
} from '@evandrolg/react-form-helper';

import { FormGroup, Label, SubmitButton, Input, FieldError } from './Form';

const validation = ({ email, username, password }) => {
  return {
    ...(!isEmailValid(email) && { email: 'E-mail is not valid' }),
    ...(!username && { username: 'Username is required' }),
    ...(!isPasswordValid(password) && { password: 'Password is not valid' }),
  };
};

const submit = (data) => {
  console.log(data);
};

const Signup = () => {
  const [getInputValue, handleChange, handleSubmit, isValid, errors] = useForm(
    validation,
    submit,
  );

  return (
    <form onSubmit={handleSubmit}>
      <FormGroup>
        <Label htmlFor="email">*E-mail</Label>
        <Input
          type="text"
          id="email"
          value={getInputValue('email')}
          onChange={handleChange}
        />
        {errors.email && <FieldError>{errors.email}</FieldError>}
      </FormGroup>

      <FormGroup>
        <Label htmlFor="username">*Username</Label>
        <Input
          type="text"
          id="username"
          value={getInputValue('username')}
          onChange={handleChange}
        />
        {errors.username && <FieldError>{errors.username}</FieldError>}
      </FormGroup>

      <FormGroup>
        <Label htmlFor="password">*Password</Label>
        <Input
          type="password"
          id="password"
          value={getInputValue('password')}
          onChange={handleChange}
        />
        {errors.password && <FieldError>{errors.password}</FieldError>}
      </FormGroup>

      <SubmitButton value="Sign up" disabled={!isValid} />
    </form>
  );
};
```

## Options
- `validation(values: object): object`
It receives by parameter an object containing the current value of each field. This callback should return an object with an error message for each field that is invalid, such as the example above.

- `submit(values: object): void`
This function will only be executed if there's no errors. It receives an object with the current values of every field.

## Returns
- `getInputValue(value: string): string`
This function takes the field id and returns the current value of this field.

- `handleChange(e: Event): void`
It should be passed on `change` event of each field. The hook uses that to save the current field value in its state.

- `handleSubmit(e: Event): void`
This function should be passed to the form `submit` event. When the submit event is triggered, the function will execute the `submit` function passed by parameter.

- `errors: object`
Object containing form errors

- `values: object`
Object containing current values of each field

