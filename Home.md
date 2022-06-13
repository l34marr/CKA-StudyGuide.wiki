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