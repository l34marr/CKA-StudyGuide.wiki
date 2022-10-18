# Certification
```
CKA 與 CKAD 的差異我個人認為前者屬於平台管理者取向，CKAD 則是 RD (使用者) 取向。
CKA 多了介紹講解整個平台的零組件分別在做什麼 (API server, Controller Manager, scheduler, etcd, kubelet, 快被淘汰的 kube-proxy)，考試範圍也包含茶包射手 (troubleshooting)、透過 kubeadm 去對 cluster 做升級、etcd backup/restore 等，兩張共同涵蓋 K8s resource 的運用。
總之這兩張證照都還蠻推薦大家考的，不管你是 RD team 負責商業邏輯程式開發或者 Infra team 面向公司開發同仁負責維運，如同[3]小飛機大帥哥說的 #下一個基本能力就是kubectl的使用了
---
另外在[1]今年六月份的時候考照環境從原本的 PSI ExamsLocal 更改成 PSI bridge，考生現在必須下載官方提供的 secure browser 配置也從本來的純 terminal 改成[2]整個 Linux VDI 圖形化虛擬桌面，應試者只能透過裡面的瀏覽器查閱官方 docs
缺點: 神好用的自備 bookmark 不能用啦！ (考前幾天才意識到，差點哭 XD)
優點 (補償): 題目現在會有該題所需的 docs 連結，點一下就能在瀏覽器開啟，也能隨意多開分頁了～
[1] Linux Foundation Proctoring Platform – Migrating to PSI Bridge
https://training.linuxfoundation.org/bridge-migration-2021/
[2] VDI 試用這邊請: https://killercoda.com/.../cks-cka-ckad-remote-desktop
[3] 20221016 要如何直面到 Kubernetes 所帶來的技術能力影響 https://speakerdeck.com/.../20221016-yao-ru-he-zhi-mian...
---
學習的資源:
[1] Udemy 線上課程 (全英文，附贈 kodecloud 練習 lab，大推！) https://www.udemy.com/.../certified-kubernetes.../
[2] 邱牛的中文課程 (個人沒買，不是考照取向) https://hiskio.com/k8scamp
[3] 鐵人賽 - 其實我真的沒想過在美國上班也被拉來參加30天分享那些年我怎麼理解 kubernetes 的運作 https://ithelp.ithome.com.tw/users/20120317/ironman/2442
[4] 平時前輩大大的 blog，雖然對單純考照來說可能沒有太大幫助，不過學 K8s 又不是只為了考照
```

# Kubernetes

[Deployment Strategy](https://youtu.be/AK0f6-aumQk?t=2885)

# GitLab
```
Running handlers:
There was an error running gitlab-ctl reconfigure:

ruby_block[authorize Grafana with GitLab] (monitoring::grafana line 101) had an error: Mixlib::ShellOut::CommandTimeout: Command timed out after 600s:
Command exceeded allowed execution time, process terminated
---- Begin output of /opt/gitlab/bin/gitlab-rails runner -e production 'app = Doorkeeper::Application.where(redirect_uri: "http://dev-gitlab/-/grafana/login/gitlab", name: "GitLab Grafana").first_or_create;puts app.uid.concat(" ").concat(app.secret);' ----
STDOUT:
STDERR:
---- End output of /opt/gitlab/bin/gitlab-rails runner -e production 'app = Doorkeeper::Application.where(redirect_uri: "http://dev-gitlab/-/grafana/login/gitlab", name: "GitLab Grafana").first_or_create;puts app.uid.concat(" ").concat(app.secret);' ----
Ran /opt/gitlab/bin/gitlab-rails runner -e production 'app = Doorkeeper::Application.where(redirect_uri: "http://dev-gitlab/-/grafana/login/gitlab", name: "GitLab Grafana").first_or_create;puts app.uid.concat(" ").concat(app.secret);' returned
```
```
letsencrypt_certificate[dev-gitlab...tw] (letsencrypt::http_authorization line 6) had an error: RuntimeError: acme_certificate[staging] (/opt/gitlab/embedded/cookbooks/cache/cookbooks/letsencrypt/resources/certificate.rb line 41) had an error: RuntimeError: ruby_block[create certificate for dev-gitlab...tw] (/opt/gitlab/embedded/cookbooks/cache/cookbooks/acme/resources/certificate.rb line 108) had an error: RuntimeError: [dev-gitlab...tw] Validation failed, unable to request certificate, Errors: [{url: https://acme-staging-v02.api.letsencrypt.org/acme/chall-v3/2160936038/wXimjw, status: invalid, error: {"type"=>"urn:ietf:params:acme:error:dns", "detail"=>"no valid A records found for dev-gitlab...tw; no valid AAAA records found for dev-gitlab...tw", "status"=>400}} ]
```
```
==> /var/log/gitlab/gitaly/current <==
{"error":"rpc error: code = DeadlineExceeded desc = context deadline exceeded","level":"warning","msg":"gitaly"

==> /var/log/gitlab/gitlab-workhorse/current <==
{"correlation id":"01G0DS47C9Y2CN","duration_ms":11891,"error":"badgateway: failed to receive response ext canceled","level":"error","method":"GET","msg":"","time":"2202-04-12T02:20:15Z","uri":"/help"}
```
# Jenkins

error: No such DSL method 'post'

[node vs pipeline](https://stackoverflow.com/questions/39549215/what-is-the-difference-between-a-node-stage-and-step-in-jenkins-pipelines)

```
stage("Checkout") {
  checkout scm
}

stage("Build") {
  node('linux') {
    sh "make"
  }
  node('windows') {
    bat "whatever"
  }
}

stage("Upload") {
  ...
```

```
    stage('Send Email') {
      emailext to : "marr@gmail.com",
      subject: "Jenkins Build ${currentBuild.currentResult}: Job ${env.JOB_NAME}",
      recipientProviders: [[$class: 'DevelopersRecipientProvider'], [$class: 'RequesterRecipientProvider']],
      body: "build ${env.BUILD_NUMBER}\n More info at: ${env.BUILD_URL}"
    }
```
```
sh "ls -la ${pwd()}"
```
```
## jenkins/mailnotify.sh
#!/usr/bin/env sh

echo $PWD
export DOCKER_CERT_PATH=$PWD
echo $DOCKER_CERT_PATH

## Jenkins Build Log
[Pipeline] stage
[Pipeline] { (Send Email)
[Pipeline] sh
+ ./jenkins/mailnotify.sh
/var/lib/jenkins/workspace/express-guestbook
/var/lib/jenkins/workspace/express-guestbook
```
# WebApp
https://github.com/jelenajjo/express-guestbook/blob/master/app.js
```
### what diff does IPv6 make?
$ lsof -i :3000
COMMAND    PID USER   FD   TYPE  DEVICE SIZE/OFF NODE NAME
node    178536 root   21u  IPv6 8796060      0t0  TCP *:hbci (LISTEN)
node    178536 root   23u  IPv6 8800616      0t0  TCP dev-jenkins...tw:hbci->_gateway:63702 (ESTABLISHED)
```
[what diff does Dockerfile USER make?](https://www.cloudsigma.com/how-to-deploy-a-node-js-express-js-app-with-docker-on-ubuntu-20-04/)