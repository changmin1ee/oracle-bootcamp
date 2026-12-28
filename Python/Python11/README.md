# Python11 - 데이터프레임 합치기

## 배운 것
- merge: 공통된 컬럼을 기준으로 데이터프레임을 합친다. SQL의 JOIN과 비슷하다
- how='inner': 양쪽에 모두 있는 데이터만 남긴다(기본값)
- how='left' / how='right': 왼쪽 / 오른쪽 데이터프레임의 행은 모두 남기고, 짝이 없는 칸은 NaN이 된다
- how='outer': 양쪽의 행을 모두 남긴다
- concat: 축을 따라 이어 붙인다. axis=0은 위아래(기본값), axis=1은 좌우
- pd.read_csv(경로): CSV 파일을 읽어 데이터프레임을 만든다. names로 컬럼 이름을 정할 수 있다
- drop_duplicates(subset='컬럼'): 그 컬럼의 값이 중복되는 행을 제거한다
- pd.to_datetime(): 문자열을 날짜/시간 타입으로 바꾼다
- 파생변수: df['year'] = 1880처럼 새 컬럼을 추가한다
- 실습 1: 미세먼지 데이터(NO2, PM25)를 concat으로 합치고 측정소 정보를 merge해서 도시별 변화를 선 그래프로 그리기
- 실습 2: 1880~2025년 미국 신생아 파일 146개를 for문으로 읽어 하나로 합치고, 연도별, 성별 신생아 수를 선 그래프로 그리기

## 헷갈렸던 것
- concat을 하면 원래 인덱스가 그대로 남아 0, 1, 2가 반복된다. ignore_index=True를 쓰면 0부터 새로 매긴다
- drop_duplicates는 원본을 바꾸지 않는다. 결과를 stations_df_clean에 저장했으면 확인도 stations_df_clean으로 한다
- groupby 결과에서는 year가 인덱스가 된다. reset_index()를 쓰면 다시 컬럼이 된다
- info()에서 데이터 타입이 object로 나오면 문자열이라고 보면 된다
