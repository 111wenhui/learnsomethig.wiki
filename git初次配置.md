在第一次用git提交得时候，可能会报
“0 file committed, 1 file failed to commit: 添加日志 Author identity unknown *** Please tell me who you are. Run git config --global user.email "you@example.com" git config --global user.name "Your Name" to set your account's default identity. Omit --global to set the identity only in this repository. empty ident name (for
) not allowed”
这样的问题，这说明我们需要配置git的相关用户和邮箱，这个账号可以是不存在的，但是需要符合格式要求。
首先，可以使用 git --version 来看下你是否安装了git，当然得安装
如果安装了，命令行中执行如下命令。
    git config --global user.name "Your name"
    git config --global user.email "you@example.com"
然后执行如下命令，查看看配
    git config --list 