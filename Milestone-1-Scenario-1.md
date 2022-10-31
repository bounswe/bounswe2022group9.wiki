# Scenario 1

## Persona

Burak Ferit Aktan

* 22 years old, student
* Loves sharing arts

## Summary

Burak Ferit Aktan makes invalid signup trials and system rejects his trial. Then user signs up with valid credentials. 

### Unsuccessful Signup Trial 1:
> username: burak_ferit
>
> email: aktan.burakfa@gmail.com
>
> password: 1234

Result: Error, password should be at least 8 character

### Unsuccessful Signup Trial 2:
> username: burak_ferit
>
> email: aktan.burakfa@gmail.com
>
> password: 1234567A

Result: Error, password should contain at least one lower case letter

Unsuccessful Signup Trial 3:
> username: b
>
> email: aktan.burakfa@gmail.com
>
> password: 1234567A

Result: Error, username should be at least 5 character

Unsuccessful Signup Trial 3:
> username: burak_ferit
>
> email: i have no email
>
> password: 1234567A

Result: Error, email is invalid

Successfull Signup Trial:
> username: burak_ferit
>
> email: aktan.burakfa@gmail.com
>
> password: 1234567Aa

Result: Signup Succesful, Redirects to Login Page