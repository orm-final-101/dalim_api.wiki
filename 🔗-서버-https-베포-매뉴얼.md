# 1. 서버 세팅
## 1-1. settings.py에서 WSGI 설정 되어있는지 확인
```python
'''
WSGI_APPLICATION = 'config.wsgi.application' # {본인 프로젝트이름}.wsgi.application
'''
```

## 1-2. Lightsail에서 인스턴스 생성
![image](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FeFPIMZ%2FbtsGXtsePoJ%2FWvfmpbF94ITJ8m2rqCqbK1%2Fimg.png)
본 프로젝트 배포에선 월5$ 1GB짜리로 생성

## 1-3. ssh를 사용하여 연결 - git clone
```bash
git clone https://github.com/orm-final-101/dalim_api
cd dalim_api # pwq치면 /home/ubuntu/dalim_api

sudo apt-get update
sudo apt install python3-pip
sudo apt install python3.10-venv # 3.10버전일 경우 우분투 기준현재 기본3.10

python3 -m venv venv # venv라는 가상환경 생성
source venv/bin/activate # 가상환경 적용

pip install -r requirements.txt # requirements 설치
```

## 1-4. env파일 생성
```bash
vim /home/ubuntu/dalim_api/.env

# .env 내용 아래와 같이작성
# 키와 값 사이 띄어쓰기X, 따옴표 생략 가능
SECRET_KEY="123..." # 로컬에서 쓰던 env 값 참조
DEBUG="False"

'''
[해당 내용 작성 시 필요한 vim 단축키]
화살표키 : 이동
i : insert mode
esc : insert mode에서 나가기
:wq : 저장 후 나가기
:q : 저장하지 않고 나가기
'''
```

## 1-5. Gunicorn 셋팅 및 실행
```bash
pip install gunicorn # 구니콘 설치

cd /home/ubuntu/dalim_api

gunicorn --bind unix:/tmp/gunicorn.sock config.wsgi:application

'''
[2023-11-28 11:56:09 +0900] [52669] [INFO] Starting gunicorn 21.2.0
[2023-11-28 11:56:09 +0900] [52669] [INFO] Listening at: unix:/tmp/gunicorn.sock (52669)
[2023-11-28 11:56:09 +0900] [52669] [INFO] Using worker: sync
[2023-11-28 11:56:09 +0900] [52670] [INFO] Booting worker with pid: 52670
'''
```

## 1-5. 우분투에 Gunicorn 서비스 등록
```bash
sudo vim /etc/systemd/system/site.service # 편집기 실행


### [site.service] 아래와 같이 작성
[Unit]
Description=gunicorn daemon
After=network.target

[Service]
User=ubuntu # 유저이름 확인
Group=ubuntu
WorkingDirectory=/home/ubuntu/dalim_api # 프로젝트 루트 디렉터리
EnvironmentFile=/home/ubuntu/dalim_api/.env # 환경변수 파일
ExecStart=/home/ubuntu/dalim_api/venv/bin/gunicorn \ #가상환경에 설치된 gunicorn
        --workers 2 \ #워커 갯수
        --bind unix:/tmp/gunicorn.sock \ # WSGI실행 명령
        config.wsgi:application # WSGI(Django) 애플리케이션

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl start site # 서비스 실행
sudo systemctl status site # 실행확인
```
![gunicorn 정상 실행](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FblHenR%2FbtsGWuyRcp3%2F8IcltWSo1mgvQKEWCkq0Ck%2Fimg.png)
Gugicorn 정상 실행 화면

```bash
sudo systemctl enable site # 서버가 재실행 될 때 Gunicorn 서비스 자동 실행
sudo systemctl restart site # 서비스 재실행 명령
```

## 1-6. Nginx 셋팅
```bash
sudo apt install nginx # nginx 설치 안되었을 경우 설치

sudo vim /etc/nginx/nginx.conf

### [nginx.conf]
user ubuntu; # user 값을 ubuntu로 변경
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;
...
```

```bash
sudo vim /etc/nginx/sites-enabled/default # nginx 설정파일 편집 실행

### case1. http 연결인 경우 80포트에 server listen
server{
	listen 80;
	root /var/www/html;
	server_name dalim.duckdns.org; # 도메인 주소 없으면 IPV4 주소

	location / { # 클라이언트에서 오는 / 으로 시작되는 모든 요청을 gunicorn과 연결
			include proxy_params;
			proxy_pass http://unix:/tmp/gunicorn.sock;
	}
  
	location /static/ { # 정적파일 처리
             alias /home/ubuntu/dalim_api/staticfiles/;
	}
}


### case2. https 연결인 경우 80포트는 https로 던져줌, 443포트에 ssl 인증서 연결
### https 연결을 위한 인증서, 도메인 발급은 다음 챕터에서 설명
server {
	listen 80;
        server_name dalim.duckdns.org; 
        return 301 https://$server_name$request_uri;
}   

server { 
        # SSL configuration
        listen 443 ssl;
        ssl_certificate /etc/letsencrypt/live/dalim.duckdns.org/fullchain.pem;
	ssl_certificate_key /etc/letsencrypt/live/dalim.duckdns.org/privkey.pem;
		
        include /etc/letsencrypt/options-ssl-nginx.conf;
		ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
		
        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name dalim.duckdns.org;

        location / {
	        include proxy_params;
    	    proxy_pass http://unix:/tmp/gunicorn.sock;
        }

        location /static/ {
	        alias /home/ubuntu/dalim_api/staticfiles/;
        }
}
```

## 1-7. nginx 재시작
```bash
sudo nginx -t # nginx 설정 파일에 문제 없는지 확인
sudo service nginx restart # nginx 재시작

systemctl status nginx # nginx 상태 확인
```

## 1-8. 배포 성공 확인 후
![lightsail네트워크탭](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FRpUEv%2FbtsGY2ptxvX%2FHDxMmVRL47JxUSSVICiKE1%2Fimg.png)
https적용했을 경우 lightsail의 네트워크 탭에서 443 포트 열어줄 것


```bash
python3 manage.py collectstatic # 정적파일 collect

'''
만약 디렉토리 이슈 발생 시 settings.py에 STATIC_ROOT 추가
STATIC_URL = 'static/'
STATIC_ROOT = BASE_DIR / "staticfiles"
'''


python3 manage.py makemigrations
python3 manage.py migrate
```

# 2. ssl인증서, 무료도메인 발급
## 2-1. ssl 인증서 발급
```bash
sudo apt-get install python3-certbot-nginx # certbot 설치

sudo certbot certonly --nginx -d dalim.duckdns.org # 도메인은 자기 프로젝트에 맞게 수정

ls /etc/letsencrypt/live/dalim.duckdns.org # 인증서 발급 확인할 수 있는 디렉토리
```

## 2-2. 무료 도메인 발급
https://www.duckdns.org/
duckdns.org의 서브도메인 형대로 무료 도메인을 발급해준다.

깃헙 등 편한 방법으로 로그인 후 current ip 부분에 퍼블릭 IPv4를 입력하면 연결된다.
현재 ES 깃헙 로그인으로 http://dalim.duckdns.org/ 도메인 발급, 연결되어 있음

# 3. Github Actions ci/cd 연결
## 3-1. 프로젝트 루트 디렉토리에 .github/workflows/main.yml 파일 생성
![디렉토리설명이미지](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FQUYGl%2FbtsGVNlrSfZ%2Fdo0Sn8NNuzILSZxz1CZlS1%2Fimg.png)

```python
### [main.yml]

name: Django CI/CD

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: 체크아웃 레포지토리
        uses: actions/checkout@v3

      - name: 파이썬 설정
        uses: actions/setup-python@v3
        with:
          python-version: '3.11'

      - name: 의존성 설치
        run: |
          pip install --upgrade pip
          pip install -r requirements.txt
          
      - name: 서버 배포
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          script: |
            set -e
            cd /home/ubuntu/dalim_api
            git pull origin main
            
            echo "DJANGO_SECRET_KEY=\"${{ secrets.SECRET_KEY }}\"" > .env
            echo "DJANGO_DEBUG='${{ secrets.DEBUG }}'" >> .env
            '''
            # settings.py 아래와 같이 작성되어 있음. 본인 프로젝트에 맞게 적용 필요함.
            SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY')
            DEBUG = os.environ.get('DJANGO_DEBUG')
            '''
            
            source venv/bin/activate

            pip install -r requirements.txt
            cd /home/ubuntu/dalim_api # 본인 프로젝트에 맞게 적용 필요
            
            python3 manage.py collectstatic --noinput
            sudo systemctl restart site.service
```

## 3-2. 해당 repo의 settings에서 Actions secrets and variables 등록

![Actions secrets and variables](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbbWpQ4%2FbtsGVejzec2%2FXSDHjX1kkn0LXNlpkOR6I1%2Fimg.png)
![lightsail콘솔](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FWjiCs%2FbtsGXy8rmOh%2FBl7Zt5G90VUP6eMkGy6yB1%2Fimg.png)

- DEBUG : True/False
- SECRET_KEY : 장고의 SECRET_KEY
- SERVER_HOST : lightsail의 퍼블릭 IPv4
- SERVER_USER : 인스턴스 사용자 이름 (ubuntu)
- SERVER_SSH_KEY : ssh키 다운받은 pem키 내용 복붙 (-----BEGIN RSA PRIVATE KEY-----...-----END RSA PRIVATE KEY-----)

## 3-3. 해당 repo의 actions 탭에서 액션 확인
![배포성공](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FdsTbiX%2FbtsGVJDlQm5%2FKtA3Li5aTZDjA1FVVsMWt1%2Fimg.png)

배포 되지 않을 경우 로그 확인해서 원인 찾아가며 수정.