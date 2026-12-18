



导入AK和SK,然后查看当前用户信息

![](images/03e48d3167f491f4065a8d6a8ec77899edca72ec.png)





```bash
aws lambda list-functions --profile second --region us-east-1
```

发现 新的AK和SK在环境变量

![](images/1d013718e1812810a09c1fa87e2479580f238106.png)

```bash
"LAMBDA_MANAGER_AK": "AKIA" "SL4Q6WQEZ52KTKQD",
                    "LAMBDA_MANAGER_SK": "yNHd634klI0AZ" "Onawi29jnc7mER7mmpS" "+KPe/PUt"
```



横向

```bash
aws ec2 describe-instances --profile lateral --region us-east-1
```


