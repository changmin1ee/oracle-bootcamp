# Python09 - 데이터프레임(pandas)

## 배운 것
- 데이터프레임: 행(row)과 열(column)이 있는 표 모양의 데이터 타입. 데이터베이스의 테이블과 비슷하다
- 만들기: pd.DataFrame(data=딕셔너리). 키는 열 이름, 값(리스트)은 그 열의 데이터가 된다
- 속성: shape(행 개수, 열 개수), size(행 x 열), columns(열 이름), index(행 레이블)
- 열 1개 선택: df['city'] 또는 df.city / 열 2개 이상 선택: df[['city', 'pop']]
- 행 선택: df[조건식]. ex) df[df.year == 2026]
- 조건 여러 개: and, or, not 대신 &, |, ~를 쓰고, 조건마다 괄호로 묶는다. ex) df[(df.city == '서울') & (df.year == 2026)]
- 탐색: info()는 데이터프레임 정보, describe()는 숫자 열의 기술 통계량
- 카테고리 열: unique()는 중복 없는 값, value_counts()는 개수, value_counts(normalize=True)는 비율
- 조건 + 집계: tips[tips.sex == 'Male'].total_bill.mean()처럼 행을 고르고, 열을 고르고, 계산한다
- groupby: 그룹별로 집계한다. ex) tips.groupby(by='day', observed=True).total_bill.mean()
- pivot_table: groupby와 비슷하지만 결과의 행(index)과 열(columns)을 원하는 모양으로 만든다. aggfunc의 기본값은 평균

## 헷갈렸던 것
- shape는 (행, 열) 순서다. 6행 3열이면 (6, 3)
- 행 번호(인덱스)는 0부터 시작한다
- 열을 2개 이상 고를 때는 대괄호가 두 겹이다. df['pop', 'city']는 에러
- 점과 대괄호를 같이 쓰지 않는다. tips.['size']가 아니라 tips['size']
- pop, size처럼 데이터프레임의 함수나 속성 이름과 같은 열은 점으로 고를 수 없어서 df['pop']처럼 쓴다
