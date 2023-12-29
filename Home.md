# Password Fields

This plugin contains:

* [One-Time Password](https://github.com/kinnara-digital-studio/kecak-plugins-password-fields/wiki#one-time-password)
* [One-Time Password Binder](https://github.com/kinnara-digital-studio/kecak-plugins-password-fields/wiki#one-time-password-binder)
* [One-Time Password Validator](https://github.com/kinnara-digital-studio/kecak-plugins-password-fields/wiki#one-time-password-validator)
* [JWT One-Time Password Binder](https://github.com/kinnara-digital-studio/kecak-plugins-password-fields/wiki#jwt-one-time-password-binder)
* [JWT One-Time Password Validator](https://github.com/kinnara-digital-studio/kecak-plugins-password-fields/wiki#jwt-one-time-password-validator)
* [One-Time Password Hash Variable](https://github.com/kinnara-digital-studio/kecak-plugins-password-fields/wiki#one-time-password-hash-variable)

## One-Time Password

### Plugin Type
* Form Element

### Overview
Generate random password and send the password through email, SMS, or messengers.

![image](https://github.com/kinnara-digital-studio/kecak-plugins-password-fields/assets/5206195/0bc495e2-7440-400d-be64-f7807f47ca06)


### Plugin Properties
* _ID_ - Field ID, mandatory
* _Label_ - Field label, element's name
* _Token Load Binder_ - Load Binder Plugin responsible to generate password
* _Ignore Nonce Validation_ -
* _Validator_ - Validator Plugin to validate generated password
* _Size_ - Element's width
* _Generate Token Button Label_ - Generate button's label
* _Message On Token Generation Success_ - Message when password generation is successful
* _Debug_ - Show more message in console logs
* _Workflow Variable_ - Store value in workflow variable
* _Notification Tool_ - Tool Plugin to send generated password

### Setup Properties
1. 

## One-Time Password Binder

### Plugin Type
* Form Load Binder

## One-Time Password Validator

### Plugin Type
* Element Validator

## JWT One-Time Password Binder

### Plugin Type
* Form Load Binder

## JWT One-Time Password Validator

### Plugin Type
* Element Validator



## One-Time Password Hash Variable

![image](https://github.com/kinnara-digital-studio/kecak-plugins-password-fields/assets/5206195/85240ea6-0850-4c94-b60f-08da903c9bd9)

### Plugin Type
* Hash Variable

### Usage
`#oneTimePassword#`

### Version History
*  **1.0.0**
   * Initial creation
