## docker起動
```
$ sudo docker run -it centos /bin/bash
```

## 必須パケッケージインストール
```
$ yum -y install git gcc make zlib-devel bzip2 bzip2-devel readline-devel sqlite sqlite-devel openssl-devel
```

## pyenvインストール
```
$ git clone https://github.com/yyuu/pyenv.git ~/.pyenv

$ echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
$ echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
$ echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bash_profile
$ exec "$SHELL"
```

## pythonインストール
```
$ pyenv install 3.6.4
$ pyenv global 3.6.4
$ pyenv local 3.6.4
```

## pyenv-virtualenvインストール
```
$ git clone https://github.com/yyuu/pyenv-virtualenv.git ~/.pyenv/plugins/pyenv-virtualenv

$ echo "$(pyenv virtualenv-init -)" >> ~/.bash_profile
$ exec "$SHELL"
```

## virtualenv環境設定
```
$ pyenv virtualenv 3.6.4 dev_3.6.4
$ pyenv activate dev_3.6.4
```

## Dockerfileの場合
- 注意：PATH は ENV で指定する

```
FROM centos:latest

USER root

RUN yum -y install git gcc make zlib-devel bzip2 bzip2-devel readline-devel sqlite sqlite-devel openssl-devel
RUN git clone https://github.com/yyuu/pyenv.git ~/.pyenv

ENV PYENV_ROOT /root/.pyenv
ENV PATH $PYENV_ROOT/bin:$PATH

RUN echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
RUN echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
RUN echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bash_profile
RUN exec "$SHELL" && source ~/.bash_profile
RUN pyenv install 3.6.4 && pyenv global 3.6.4 && pyenv local 3.6.4

RUN git clone https://github.com/yyuu/pyenv-virtualenv.git ~/.pyenv/plugins/pyenv-virtualenv
RUN echo "$(pyenv virtualenv-init -)" >> ~/.bash_profile
RUN exec "$SHELL" && source ~/.bash_profile

RUN pyenv virtualenv 3.6.4 dev_3.6.4
#RUN pyenv activate dev_3.6.4
```

## dockerイメージログイン
```
$ sudo docker ps -a
$ sudo docker run -it <image-id>
```