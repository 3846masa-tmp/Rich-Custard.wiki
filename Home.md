Welcome to the Rich-Custard wiki!
=================================

## 構想
- SSHポート(22)だけ開ける [-p 22]
- 秘密鍵は自動生成できるようにする
  - 無論，用意した鍵も使えるように
- HTTP,HTTPS(80,443)はnginxでプロキシする
- nginxはPerlを咬ませられるので，それでプロキシ先を選定させる
  - [Module ngx_http_perl_module](http://nginx.org/en/docs/http/ngx_http_perl_module.html)
- サブドメイン管理 {container_name}.example.com でアクセスする

## メモ
- DockerAPIをつかう
  - [Docker Remote API - Docker Documentation](https://docs.docker.com/reference/api/docker_remote_api/)
  - ちなみにnginxでは unix socketがつかえるので，メインコンテナからはそれでアクセス
    - [Module ngx_http_upstream_module](http://nginx.org/en/docs/http/ngx_http_upstream_module.html)
    - ``docker run -it -v /var/run/docker.sock:/var/run/docker.sock dockerfile/ubuntu``
    - ``$ chmod 666 /var/run/docker.sock # nginxからアクセスできるように``
    - 外部から容易にアクセスできないような対策が必要