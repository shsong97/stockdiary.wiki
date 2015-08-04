# 주식정보 알림
코스피, 코스닥 종목을 DB에 저장한다.
종목별 조회는 네이버에서 제공하는 정보로 조회하고,
종목별 PER, PBR 정보를 연도별로 저장하여 우량종목을 발굴한다.

## Git command
    $ git add .
    $ git commit -am "comment"
    $ git push origin master
    $ git push heroku master

## Heroku DB Migration

`$ heroku run python manage.py migrate`