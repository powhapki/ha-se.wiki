## User Pass 활성화

<pre>
vagrant@vault:~$ vault auth enable userpass
Success! Enabled userpass auth method at: userpass/
vagrant@vault:~$ vault auth list
Path         Type        Accessor                  Description
----         ----        --------                  -----------
token/       token       auth_token_14c42341       token based credentials
userpass/    userpass    auth_userpass_5ca567a5    n/a
vagrant@vault:~$ vault auth help userpass/
Usage: vault login -method=userpass [CONFIG K=V...]

  The userpass auth method allows users to authenticate using Vault's
  internal user database.

  If MFA is enabled, a "method" and/or "passcode" may be required depending on
  the MFA method. To check which MFA is in use, run:

      $ vault read auth/<mount>/mfa_config

  Authenticate as "sally":

      $ vault login -method=userpass username=sally
      Password (will be hidden):

  Authenticate as "bob":

      $ vault login -method=userpass username=bob password=password

Configuration:

  method=<string>
      MFA method.

  passcode=<string>
      MFA OTP/passcode.

  password=<string>
      Password to use for authentication. If not provided, the CLI will prompt
      for this on stdin.

  username=<string>
      Username to use for authentication.
vagrant@vault:~$ 
</pre>

### Namespace에 사용자 추가하기
<pre>
vagrant@vault:~$ vault write auth/userpass/users/u001 password="welcome1!" namespace=SE
Success! Data written to: auth/userpass/users/u001
</pre>