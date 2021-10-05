# capistrano
- 官方網址 https://capistranorb.com/
- GitHub https://github.com/capistrano/capistrano

## 功能
- 主要依賴SSH連線
- 支援版控功能比如git, svn
- 強大的轉換功能，部屬腳本不需要放在目的端
- 支援 Multiple stages，可自行定義不同環境比如 qa, staging, production
- 可以平行處理
- 可以執行rollback
- 可以依照不同需求區分 Server roles 來執行不同的事務

## 使用注意事項
- 必需使用 Key-based SSH
- Capistrano deploy 使用 non-priviledge SSH user 如果需要 sudo 需要自行處理
- Sell 目前最好是 POSIX 規範的 比如 Bash, Sh tcsh, csh等

## 設定檔案結構
-  可以藉由 cap install 生成
-  也可生成多個stage cap install STAGES=local,sandbox,qa,production
```txt
# 

├── Capfile
├── config
│   ├── deploy
│   │   ├── production.rb
│   │   └── staging.rb
│   └── deploy.rb
└── lib
    └── capistrano
            └── tasks
```

## 佈署目的端結構
```txt
# set :deploy_to, '/var/www/my_app_name'

├── current -> /var/www/my_app_name/releases/20150120114500/
├── releases
│   ├── 20150080072500
│   ├── 20150090083000
│   ├── 20150100093500
│   ├── 20150110104000
│   └── 20150120114500
├── repo
│   └── <VCS related data>
├── revisions.log
└── shared
    └── <linked_files and linked_dirs>
```

## 變數
```ruby
# 設定變數
set :my_name, 'william'

# 讀取變數
fetch :my_name
# => "william"
fetch(:my_name, 'default')

## 陣列類型變數附加
append :linked_dirs, ".bundle", "tmp"

# 刪除變數
remove :my_name

# Capistran 可用變數
:application # application名稱
:deploy_to # application 要被佈署到遠端server的路徑
:scm # 版控系統預設是 git,也支援svn
:repo_url # 版控系統網址
:branch # 分支
:linked_dirs # 佈署時會被連結到發布目錄中
:linked_files # 佈署時會被連結到發布目錄
```

## Before / After Hooks
```ruby
# call an existing task
before :starting, :ensure_user

after :finishing, :notify


# or define in block
namespace :deploy do
  before :starting, :ensure_user do
    #
  end

  after :finishing, :notify do
    #
  end
end
```

## Capfile (基本設定檔主要引用一些內建模組與plugin)
```
# Load DSL and set up stages
require "capistrano/setup"

# Include default deployment tasks
require "capistrano/deploy"
require "capistrano/scm/git"
install_plugin Capistrano::SCM::Git
Dir.glob("lib/capistrano/tasks/*.rake").each { |r| import r }
```

## deploy.rb (global configuration, 放置變數與要做的事情)
- 可以定義變數，比如基本的應用程式名稱、repo rul, ......
- 可以定義要做的事務(tasks)，建議放在namespace區塊內(Block)
- namespace 區塊與 task 範例如下
```ruby
namespace :deploy do
  task :init do
    on roles(:web) do
      execute "cd #{release_path} && chmod +x init &&  php init --env=Production --overwrite=n"
    end
    on roles(:cron) do
      execute "if [ -f /etc/supervisord.conf ]; then supervisorctl reread && supervisorctl update &&  supervisorctl restart all ; fi"
    end
  end

```

```ruby
namespace :notify do
  task :finishnotify do
        sh "curl -X POST -H 'Content-Type: application/json' -d '{\"chat_id\": \"xxxxx\", \"text\": \"[deploy:] xxxxx/back deploy success\"}' https://api.telegram.org/botxxxxxxxx/sendMessage"
  end
end
```

## stages(不同環境的Configuration)
```ruby
# deploy/staging.rb
role :web, %w{deployman@192.168.50.217}

  set :ssh_options, {
    keys: %w(~/.ssh/deployman_id_rsa),
    forward_agent: false,
    auth_methods: %w(publickey)
  }
```

## cap 指令語法
```shell
cap <stages like uat, production> <action like deploy>:<application name>

# deploy to production
cap production deploy

# rollback
cap production deploy:rollback

cap production deploy:rollback ROLLBACK_RELEASE=20160614133327
```