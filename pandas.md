DataFrame:

엑셀 스프레드시트나 SQL 테이블과 유사한 2차원 데이터 구조입니다.

행과 열은 구성되어 있으며, 각 열은 서로 다른 데이터 타입(숫자, 문자열, 블리언등)을 가질 수 있습니다.

각 행과 열에는 고유한 라벨이 합당될 수 있으며, 이를 인덱스(index)라고 합니다.

Series:

1차원 형태의 데이터 구조입니다 .

DataFrame의 각 열(column)은 Series 객체로 구성되어 있습니다.

Series에도 인뎃스가 있으며, 이를 통해 각각의 데이터에 접근할 수 있습니다.

Index:

DataFrame 및 Series 객체의 행 레이블을 나타냅니다. 각 행 또는 열에 대한 고유한 식별자 역할을 합니다.


```
import pandas as pd
# DataFrame 생성 및 데이터 추가
df = pd.DataFrame()
df["Name"]= ["John", "Jane", "Doe"],
df["Age"]= [28, 34, 29],
df["Driver"]= [True, False, True]


df
```



판다스의 핵십 구조체 중 하나는 Series 입니다. 이를 사용하여 다양한 데이터 연산을 수행할 수 있으며, 이는 일방적으로 빠르고 효율적인 벡터화 연산을 제공합니다.
```
import pandas as pd
data = pd.read_csv("../dataest/yfinance_appl.csv", index_col=0)

data.head(3)

data["open"] + data["close"]
```


통계 연산

mean, sum, min, max 등의 통계적 메서드를 사용하여 계산을 수행할 수 있습니다.

산술 연산 

Series 객체는 + - * / 등의 연산자를 사용하여 산술 연산을 수행할 수 있습니다. 이 때 인뎃스가 동일한 요소끼리 연산이 수행됩니다.



정렬

sort_values , sort_index  메서드를 사용하여 값 또는 인덱스 기준으로 정렬할 수 있습니다.



결측치 데이터 처리 

결측치는 데이터가 누락되거나 사용할 수 없음을 나타내며, 데이터 분석 과정에서 중요한 고려사항입니다.


