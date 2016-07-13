## User
Name     | Type     | Key    | Required   | Memo
---------| -------- | ------ | ---------- | ----
user_seq | bigint | PK | Y |
email | varchar(100) | | Y |
user_name | varchar(50) | | Y |
password | varchar(50) | | N | 자체 인증인 경우에만 설정
profile_img_url | varchar(200) | | N |
bio | text | | N | 본인 소개 글
id_provider | varchar(10) | | Y | 인증 정보 제공자 ('facebook' \| 'google+' \| 'twitter')
register_date | datetime | | Y | 기본값: NOW()
update_date | datetime | | Y | 기본값: NOW()

