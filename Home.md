Hey!This is miki.I'm Very Happy to told you AMH can use Free SSL now.This Help can help you to install the SSL on your Website.
(Notice,Only For Chinese.)
# # # 正常安装(英文)
在shell中输入以下指令:

`````wget https://github.com/mikifuns/LetsencryptForAMH/raw/master/ssl.sh`````

`````chmod +x ssl.sh`````

`````./ssl.sh `````

然后跟随指引完成安装.
# # # 正常安装(中文)

`````wget https://github.com/mikifuns/LetsencryptForAMH/raw/master/sslCN.sh`````

`````chmod +x sslCN.sh`````

`````./sslCN.sh `````

然后跟随指引完成安装.
# # # 高级安装(中文)
# # __**********注意!这种安装方式需要您手动配置计划任务!!**********__

`````wget https://github.com/mikifuns/LetsencryptForAMH/raw/master/sslCNnocron.sh`````

`````chmod +x sslCNnocron.sh`````

`````./sslCNnocron.sh `````
然后跟随指引完成安装.
# # 完成安装后,请务必手动添加计划任务:
`````crontab -e`````
然后按Ins键,选择新一行输入 `````0 0 1 * * /root/***/***/***.sh`````(安装结束后屏幕会有提示)
然后按Esc键,输入`````:wq`````来保存.这样就结束了
# # # 如有问题,请联系我:mikifuns@mikifuns.com QQ2306285095(仅限休息时间)
# # # Donate US 捐助我们!!!
![捐助我们Alipay](https://owncloudmiki.b0.upaiyun.com/alipay.png "Donate Us Alipay")Donate Us Alipay
![捐助我们Weixin](https://owncloudmiki.b0.upaiyun.com/weixin.png "Donate Us Weixin")Donate Us Weixin
# # # **PayPal  https://paypal.me/mikifuns ** 
