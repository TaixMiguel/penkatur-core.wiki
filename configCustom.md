# PenKaTur custom configuration

## PenKaTur properties

In this section, we will focus on the custom configuration of PenKaTur through a list of all the attributes that can be configured.

| **Propertie** | **Description** | **Type** | **Default value** |
|---------------|-----------------|----------|-------------------|
| **penkatur.auth.signup.enabled** | The attribute controls whether user registration is enabled in PenKaTur | _Boolean_ | true |
| **penkatur.profiles.user.security.monthsPasswordExpiration** | The attribute determines the number of months after which user passwords expire in  PenKaTur's security profile. A value of 0 indicates that the expiration  is undefined | _Integer_ | 0 |
| **penkatur.security.jwt.cookieExpiration** | The attribute specifies the expiration time for the JWT (JSON Web Token) cookie in PenKaTur's security settings | _Integer_ | 1800 |
| **penkatur.security.jwt.cookieName** | The attribute specifies the name of the JWT (JSON Web Token) cookie in PenKaTur's security settings | _String_ | penkatur-jwt |
| **penkatur.security.jwt.cookieRefreshExpiration** | The attribute defines the expiration time for the refresh cookie associated with JWT (JSON Web Token) in PenKaTur's security settings | Integer | 86400 |
| **penkatur.security.jwt.cookieRefreshName** | The attribute specifies the name of the refresh cookie associated with JWT (JSON Web Token) in PenKaTur's security settings | _String_ | penkatur-jwt-refresh |
| **penkatur.security.jwt.secret** | The attribute specifies the secret key used for JWT (JSON Web Token) encryption and decryption in PenKaTur's security settings | _String_ | ***** |