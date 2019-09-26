#

***

## Secret 만들기
<pre>
vagrant@vault:~$ vault kv put -ns=SE secret/hello foo=world
Error making API request.

URL: GET http://127.0.0.1:8200/v1/sys/internal/ui/mounts/secret/hello
Code: 403. Errors:

* preflight capability check returned 403, please ensure client's policies grant access to path "secret/hello/"
vagrant@vault:~$ vault secrets list -ns=SE
Path          Type            Accessor                 Description
----          ----            --------                 -----------
aws/          aws             aws_55b4b02d             n/a
cubbyhole/    ns_cubbyhole    ns_cubbyhole_bfa7fa52    per-token private secret storage
identity/     ns_identity     ns_identity_d044f59a     identity store
sys/          ns_system       ns_system_1f29e004       system endpoints used for control, policy and debugging
vagrant@vault:~$ vault secrets enable -ns=SE kv
Success! Enabled the kv secrets engine at: kv/
vagrant@vault:~$ vault secrets list -ns=SE
Path          Type            Accessor                 Description
----          ----            --------                 -----------
aws/          aws             aws_55b4b02d             n/a
cubbyhole/    ns_cubbyhole    ns_cubbyhole_bfa7fa52    per-token private secret storage
identity/     ns_identity     ns_identity_d044f59a     identity store
kv/           kv              kv_c4b7c219              n/a
sys/          ns_system       ns_system_1f29e004       system endpoints used for control, policy and debugging
vagrant@vault:~$ vault secrets enable -ns=SE -path=secret/ kv
Success! Enabled the kv secrets engine at: secret/
vagrant@vault:~$ vault kv put -ns=SE/ secret/hello foo=world
Success! Data written to: secret/hello
</pre>


##
<pre>

</pre>