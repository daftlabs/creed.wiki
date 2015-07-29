## Creating a server with Chef and ec2

```
knife ec2 server create
-i ~/.ssh/organization-validator.pem
-r "recipe[organization]"
--region us-east-1
-I ami-########
-x ubuntu
-G default
-N environment.web.1
-S organization-validator
-E environment
-f m3.medium
```