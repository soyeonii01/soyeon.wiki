




1. 대구광역시의 공공시설 (초,중,고등학교 및 대학교 등) 의 분포에 대해 알아보고자 하였으며, 어디에 학교 및 시설들이 분포해있는지 알아본 후 대구 지하철 노선이 포함된 지도에 표시하고자 하였습니다.

우선 국가공간정보포털 사이트에 들어가 대구광역시 행정구역시군구_경계 쉐이프 파일을 다운 받았습니다.

![hw1-3](https://github.com/soyeonii01/soyeon/assets/144294278/dec6c207-5660-48ca-9fb4-9aec8763b94a)


2. QGIS에 SHP 파일 불러온 후 불러온 파일의 좌표계가 제대로 설정 되어있는지 확인 후 그렇지 않다면, OPENSTREETMAP과 일치하도록 좌표계를 수정해줍니다.

![hw1-1](https://github.com/soyeonii01/soyeon/assets/144294278/9e693e60-5f32-4a08-9399-9868ad05b55a)


![hw1-2](https://github.com/soyeonii01/soyeon/assets/144294278/ffc24bc3-523c-4413-8f13-efd8beb2e723)3


3. 필요한 자료인 공공시설 자료를 다운 받았습니다.

![hw1-4](https://github.com/soyeonii01/soyeon/assets/144294278/dc067b11-51f6-40b8-9f6f-5d46ab38528f)


전국의 자료이기 때문에 대구 위치의 자료만 따로 추출하여서 사용하였습니다.

![hw1-5](https://github.com/soyeonii01/soyeon/assets/144294278/40445480-8ced-4864-ac31-3ddaf3e68c74)


![hw1-7](https://github.com/soyeonii01/soyeon/assets/144294278/486a5bb5-48ae-4c80-922e-2661b15e06b9)

위치로 추출을 통해서 대구 위치의 공공시설만 확인 할 수 있습니다.

4. 테이블 자료 확인

![hw1-8](https://github.com/soyeonii01/soyeon/assets/144294278/b4ba52d6-3526-482c-95d3-fadd5c6fe2b2)

대구에는 유치원, 초등학교, 중학교, 고등학교, 대학교 및 병원, 놀이시설이 총 689개의 시설이 있었습니다.

![hw1-9](https://github.com/soyeonii01/soyeon/assets/144294278/0ac13e4e-79d8-43e4-9ada-ce0d051e4bee)

고등학교 수를 따로 확인 해보니 총 73개의 고등학교가 있었습니다.

5. 대구 지하철 노선이 포함된 지도 다운

![hw1-10](https://github.com/soyeonii01/soyeon/assets/144294278/6c97d03f-6045-49a5-8322-551ee87a77f3)

구글에 검색하여 캡쳐하여 사용하였습니다.

6. 지도를 지오레퍼런스에 불러오기

![hw1-11](https://github.com/soyeonii01/soyeon/assets/144294278/1e243ffc-4e42-4943-a5a0-2f4a50dc70e6)

계명대학교, 영대병원, 경화여고, 대건중고등학교, 경북대학교 등 GCP를 10개 설정하였습니다.

7. 실행 후 OPENSTREETMAP과 비교

![hw1-12](https://github.com/soyeonii01/soyeon/assets/144294278/4f30ec0b-710c-4d20-b7b7-57738b0805f7)

![1-13](https://github.com/soyeonii01/soyeon/assets/144294278/8bd52610-f689-4e62-ab5c-16bda72b6270)

투명도를 조절하여 실제지도와 비교해본 결과 멀리서 보면 별 차이가 없었지만 확대해서 보면 약간의 차이가 있는 것을 확인 할 수 있었습니다. 지하철 노선도가 포함된 지도를 사용하여서 그런지 지난번 실습보단 차이가 확연하게 줄어든 것 같았습니다.
