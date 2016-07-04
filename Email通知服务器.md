### Email通知服务器

###Overview
  Email通知服务器用于发送报警，统计信息，比如CPU, Memory, 磁盘等资源使用率过高，磁盘故障，网络故障，程序崩溃等。网络上开源Email SMTP服务器很多，没必要重复造轮子， google Linux开源Email SMTP Open Source，有Sendmail, Haraka等。相比较而言，Haraka配管理较为简单，暂定Haraka作为Email通知服务器。

### 搭建Haraka服务器
#### 安装 Haraka
 `npm install -g Haraka`
#### 初始化（实例化）Haraka
 `haraka -i /path/Haraka`
#### 配置Haraka
1. 修改监听IP:port

  编辑config/smtp.ini，
 >listen=[::0]:25
2. 添加用户

 `echo "auth/flat_file" >> config/plugins`
  修改auth_flat_file.ini 

 >
  [core] <br>
  methods=LOGIN <br>
  [users] <br>
  matt=matt
 
#### 启动Haraka
 `haraka -c /path/Haraka`
#### 测试Haraka
    import smtplib
    from email.mime.text import MIMEText

    def send_mail(from_addr, to_addr_list, subject, content):
        msg = MIMEText(content, _subtype="plain", _charset="utf-8")
        msg["Subject"] = subject
        msg["From"] = from_addr
        msg["To"] = ';'.join(to_addr_list)

    srv = smtplib.SMTP()
    srv.set_debuglevel(1)
    srv.connect("192.168.1.205")
    srv.login("matt", "matt")
    srv.sendmail(from_addr, to_addr_list, msg.as_string())
    srv.quit()
    
if __name__ == '__main__':
    send_mail("yy_meng@people2000.net", ["mengyy_linux@163.com"], "Test", "Test Email and Noreply.")
### Reference
* https://github.com/haraka/Haraka

