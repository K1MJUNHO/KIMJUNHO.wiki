1. shp 가져오기

국가공간정보포털에 들어가서 행정구역시군구_경계 중 부산의 파일을 다운받는다.
![assign](https://github.com/K1MJUNHO/KIMJUNHO/assets/144139943/e927bf10-42d8-48f6-8781-7bd4ee969145)

기본맵은 openstreet map 을 사용했고 shp 파일을 불러와 적용시킨다.
![2023-10-12 (11)](https://github.com/K1MJUNHO/KIMJUNHO/assets/144139943/fba33fc8-1b08-4a45-b8e5-d755dd0cf4bc)


2. spread sheet 파일 가져오기

공공데이터포털에 접속하여 부산 집단급식소 현황 파일을 csv 확장자 파일로 다운받는다.
![2023-10-12 (5)](https://github.com/K1MJUNHO/KIMJUNHO/assets/144139943/e0b22263-ce24-47af-a9da-ad670e769d2c)

3. [레이어 추가-구분자로 분리된 텍스트 레이어 추가]에서 다운받은 csv파일을 가져온 후 x필드: 경도 Y필드: 위도로 설정한 후 적용한다.


![2023-10-12 (6)](https://github.com/K1MJUNHO/KIMJUNHO/assets/144139943/d33a6641-7695-4dc6-a63d-53a2ba9e0050)

![2023-10-12 (8)](https://github.com/K1MJUNHO/KIMJUNHO/assets/144139943/a5ca11bc-29ed-41f9-88e0-da80b8e08919)

4.[레이어-지리참조자]를 들어가 다음과 같이 GCP를 10개이상 만든다.
![2023-10-12 (9)](https://github.com/K1MJUNHO/KIMJUNHO/assets/144139943/8b127f78-1282-4044-86ca-eb7e30d3682c)

5. 이후 지리참조자를 실행시키면 다음과 같은 결과가 나온다.
![2023-10-12 (10)](https://github.com/K1MJUNHO/KIMJUNHO/assets/144139943/022d2dd2-7c1e-4e41-b225-5672f491e4f8)

세밀한 지오레퍼런싱은 되지 않았는데, 이는 정밀하게 표시된 openstreet의 지도와 간략히 나타낸 행정구역도의 모양 차이, 직접 좌표를 찍으면서 생긴 미세한 차이들로 인해 오차가 발생했기 때문이라고 생각한다.
