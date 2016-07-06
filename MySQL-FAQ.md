### MySQL FAQ

MySQL如何创建用户？  

>
`CREATE USER 'test'@'%' IDENTIFIED BY 'test';`

如何使能MySQL远程访问？

>
`grant all privileges on *.* to 'test'@'%' identified by 'test' with grant option;`  
`flush privileges;`

MySQL外键？

> 
`TODO`