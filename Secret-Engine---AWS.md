# AWS Secret Engine

***
## AWS Secret Engine 활성화
<pre>
vagrant@vault:~$ vault secrets enable -path=aws -namespace=SE/ aws
Success! Enabled the aws secrets engine at: aws/
</pre>

## AWS Secret Engine 구성
<pre>
vagrant@vault:~$ vault write -namespace=SE/ aws/config/root \
> access_key=AAVCKEKEEMEMEME \
> secret_key=xxxerrrrrrrllkjklsdfljksfdfsdjlk \
> region=ap-northeast-2
Success! Data written to: aws/config/root
</pre>