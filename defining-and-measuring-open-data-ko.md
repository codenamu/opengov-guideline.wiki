# 열린 데이터 정의 및 평가하기

Translated by @mozodev from the original source:

- Transparency International Georgia
- Authors: Etienne Baqué Derek Dohler
- Date: 28th of April 2014 1

크게 세 부분으로 이루어져있다.

1. 오픈 데이터 가이드라인
2. 오픈 데이터 사용성 지표
3. 데이터셋 평가

## 오픈 데이터 가이드라인

### 1. 완결성

집합 또는 파생 수치를 생성하는데 사용한 아카이브할 수 있는 비디지털 및 디지털 데이터를 포함해서 특정 공용 데이터셋을 구성하는 모든 데이터를 공개해야 한다.

- 여러 해에 걸쳐있는 데이터셋의 경우 종이 기반의 자료 아카이브를 디지털화하는 것은 어려운 작업이다. 이상적으로 이러한 데이터는 제한된 자원이기는 하지만 사용할 수 있어야 한다. 핵심은 앞으로 디지털 형식으로 효율적으로 공공 데이터셋을 만들고 공개할 수 있는 시스템을 만드는 작업이어야 한다. 가능하다면 아카이브할 수 있는 비디지털 데이터가 추가되도 디지털화될 수 있게 새로운 디지털 시스템을 디자인해야 한다.
- 집합과 파생 수치는 그 데이터를 만드는데 사용한 원천 데이터와 가공하는 방법에 대한 설명과 함께 공개해야 한다. 예를 들어, 인플레이션 수치는 인플레이션을 측정하는 데 사용되는 상품의 바구니의 가격을 포함해야한다.

### 2. primary (주요? 원시?, 초기?)

데이터는 원본으로부터 수집하고 수집하는 정밀도 수준과 함께 공개해야 한다.

- 데이터는 항상 수집하는 당시부터 사용할 수 있는 형식이지 않을 수 있다. (예를 들어 센서 데이터) 이 경우 후가공 작업을 수행해야 한다. 그러나 이 가공 작업은 원본 수집 방식의 최대 기능과 정밀도를 반영하는 형식의 데이터를 만들어내야 한다. 데이터가 손실되면 안된다.

### 3. 시의성

데이터는 그 가치를 극대화하게 위해 최대한 신속하게 일반에 공개해야 한다.

- 모든 종류의 데이터에 적합한 시간은 없지만 대부분의 경우, 잘 설계된 시스템은 데이터를 실시간이나 거의 그에 준하게 공개할 수 있을 것이다. 그러므로 정보는 가능한 신속하게 공개해야 한다.
- RSS 피드, 날짜별로 조회할 수 있는 검색 기능 및 정기적인 스냅샷이 있는 아카이브 등의 방식을 통해 더 큰 데이터셋 안에서도 변경 사항을 찾기 쉬워야 한다. 성공적인 웹사이트는 아마도 이러한 기술의 조합을 사용할 것이다.

### 4. 접근성

데이터는 가능한 가장 폭넓은 범위의 목적으로 가능한 많은 사용자들이 사용할 수 있어야 한다.

- 데이터는 디지털로 공유하기 쉬워야 한다. 공개된 모든 페이지와 문서에는 유일하며 쉽게 부여받은 URI를 할당해야 하며, 쉽게 이메일이나 소셜 웹사이트에서 배포할 수 있어야 한다. 쿠키, 플래시, AJAX/AHAH 같은 웹 개발 기술은 데이터 위치를 모호하게 하거나 직접 링크를 공유하기 어렵게 하는데 사용하면 안된다.
- URI는 사람이 읽을 수 있는 형식이어야 한다.
예를 들어 "www.domain.gov.ge/data.php?lang=GEO&searchcode=15&searchstr=10,11,2009&type=4 &min=01A"이 아니라
"www.domain.gov.ge/data/ministry/justice/complaints/2009/10/11/complaint.html"

### 5. 기계 판독성

데이터는 자동화 처리를 할 수 있는 형식과 구조로 저장한다.

- 기계 판독성은 사람 판독성을 대체해서는 안된다. 두 개의 형식 모두 제공해야 한다.(예를 들어 발표에 대한 원고는 녹취와 함께 제공해야 한다.)
- 데이터는 스캔한 이미지의 형태로만 사용할 수 있으면 안된다. 스캔한 이미지는 봉인이나 서명을 포함하고 있는 특정 문서를 보여주는 최고의 방법이지만 항상 문서의 다른 내용들은 기계가 판독할 수 있는 형식을 함께 제공해야 한다.
- 데이터는 AcadNusx나 LitNusx 같은 비유니코드용 폰트로 저장하면 안된다.
- 데이터는 CSV, JSON, XML 등 쉽게 처리할 수 있는 형식으로 제공해야 한다.
- 항상 데이터의 모든 필드의 의미에 대해 잘 설명하는 문서를 작성하고 이 문서는 데이터와 함께 제공해야 한다.

### 6. 비전매특허

데이터는 데이터를 처리할 수 있는 컴퓨터 프로그램을 항상 사용할 수 있도록 어떤 기관이나 주체가 독점적으로 제어할 수 없는 열린 형식으로 사용할 수 있어야 한다.

- 열린 형식은 어떠한 국가에서도 지적 재산권에 종속되지 않으며, 그 양식 구조를 정의하는 문서도 누구나 사용할 수 있다. HTML, XML 이 열린 형식의 예이다.
- 단순한 형식과 수많은 프로그램이 지원하는 형식을 우선시해야 한다. 예를 들어 XML, JSON 같은 형식은 PDF, OOXML(MS 오피스 .docx, .pptx, .xlsx 형식으로 알려져 있다)보다 우선시해야 한다.


### 7. 자유로운 사용

복제권이나 상표권 같은 지적 재산권 보호는 잠재적인 사용자나 데이터 사용을 제한하는데 사용하지 않는다.

- 데이터는 상업적 활용을 포함한 모든 형식의 사용 방식에 대해 제한없이 자유로와야 한다. 
- 법이 정부 공공 데이터가 자유롭게 사용할 수 있다고 명시해도, 공개되는 모든 데이터 항목에 이 효력에 대한 고지를 포함시켜야 한다.

### 8. 검토가능

데이터를 공개하는 모든 공공기관이나 사적 기관은 데이터에 대한 질문과 불만에 응답하는 사람을 지정해야 한다. 그리고 이 사람의 연락처 정보를 데이터에 포함시켜야 한다.

### 9. 탐색가능

데이터는 데이터를 찾는 사름들에 의해 발견될 수 있어야 한다. 데이터는 적절한 데이터 카탈로그안에 포함되야 하며 데이터 웹사이트는 검색엔진이 접근할 수 있어야 한다.
- 이상적으로 모든 정부 기관은 사용자들이 신속하게 그 웹사이트에서 어떤 기관이 공개한 데이터를 찾을 수 있도록 각자의 데이터를 온라인에 표시하는 일원화된 방식을 체택해야 한다.
- 기관은 정부 데이터 포털 웹사이트의 목록이 정확하고 최신 상태임을 보장해야 한다.
- 기관은 포괄적인 사이트맵을 생성하고 모든 대형 검색 엔진에 제공해야 한다.

### 10. 영구성

데이터도 나이기 들기 때문에 위의 조건을 충족시킬 수 있는 방식으로 아카이브해야 한다.

이 가이드라인은 선라이트 재단, 엑세스-인포 유럽, openGovData.org가 공개한 가이드라인을 개작했다. 이 문서와 콘텐츠는 크리에이티브 커먼즈 라이선스로 자유롭게 재사용, 수정, 재배포할 수 있다. 이 가이드라인에 대한 삭제 혹은 수정은 Transparency International Georgia나 Transparency International이 아닌 각각의 저작자의 작업임을 명시해야 한다.


## 열린 데이터 사용성 지표

조지아 열린 데이터 사용성 지표는 Open Data BC가 개발한 열린 데이터 사용성 지표(ODUI)를 기반으로 Transparency International Georgia가 수정했다.
원본 ODUI는 "열림"보다 "사용성"에 더 중점을 두었다. 우리는 정부기관이 공개한 데이터셋의 질을 평가하고, 보상 과정을 수립하며 앞으로 오픈 데이터의 질울 향상시키려는 노력을 장려하는 원래 목표를 유지하면서, 중점을 투명성으로 옮기기 위해 원본 ODUI에 지표를 추가했다.
우리는 또한 조지아 상황에 적용하는데 필수적이라고 느낀 부분에 대한 가점 방식을 수정하고 명확하게 했다.

### 지표 적용하기

지표는 세 단계로 적용된다.
첫 번째 단계는, 사용자가 평가할 데이터를 선택하고 주의깊게 정의해야 한다. 이렇게 하는데 완벽하게 객관적인 방법은 없지만 이 단계에서는 아래 요소들을 고려해야하고 데이터셋 선택과 정의도 정당화되어야 한다.

- 공공 활용: 이 지표는 정부 기관이 수집한 데이터가 종종 과소비와 관련된 외부효과가 적거나 거의 없는 공공의 이익이라는 믿음에 기초한다. 다시 말하자면 정부가 생산을 담당하고 데이터에 대한 접근에 어떠한 제약도 없을 때 그러한 데이터에 대한 최적의 생산과 소비 레벨을 달성된다는 것이다. 상업적, 정치/공공 책임, 반부패, 시민 참여, 문화나 다른 이유로 높은 공공의 이해관계가 있는 데이터셋을 우선적으로 선택해야 한다.

- Proactive collection: This index is designed to target data sets which are already being collected proactively by government entities, either as part of an established routine or procedure, or in an ad-hoc manner. If an important data set is not being collected, other advocacy tools should be used to support the collection and publishing of this data, and it can then be assessed using this index.

- Countervailing considerations: Not all data is appropriate for the type of publication envisaged by this index, which is designed to encourage the broad dissemination and usage of the data. Some data may contain, for example, private personal information. Data sets should be selected for which such countervailing considerations are minimal, nonexistent, or clearly outweighed by the public utility of the data.

- Advocacy value: This index is primarily designed to measure the quality of data which is already being collected and for which some steps to publish the data in an open way have already been taken. Therefore, the greatest advocacy value of the index will be achieved when it is applied to such data sets. Applying the index to data sets which are entirely unavailable or not being collected at all will have limited utility; in most cases, such data sets will receive extremely low scores which will have limited advocacy value. Other advocacy tools should be used to push for expanded collection and disclosure of such data; once initial successes have been achieved, the newly published data sets can be assessed using this index.

- Practical application: This index is designed to apply to the publication of data in practice. The fact that agencies are often not legally required to comply with the definition of usability envisaged by this index should not present a barrier to applying this index to the data sets which they do publish. The goal of this index is to improve open data usability; the results from this index can be used to push for reformation of laws and regulations that are identified as shortcomings. 


In the second stage the user assigns a value to each of the listed aspects of usability; each aspect may be composed of one or more components, which are summed to determine the final score (out of 100) for each aspect.

In the third stage, an weighting algorithm is applied to calculate a score out of 100 which can then be used to display the score visually.

The following section explains the aspects of usability that will be assessed.

1. Cost

In this section the cost of obtaining the data is assessed. Data provided for free receives the highest score. Nonetheless, if data is not offered for free, lower costs are better because they reduce barriers to using the data.
Data sets for which the cost to “access” the data are actually the costs associated with collecting the data may not be good candidates for inclusion into this index (e.g. paying to perform lab tests on food).

Scoring note: The cost should be calculated as the cost necessary for one individual to maintain access to an up-to-date version of the data set for one year. Because different data sets are updated with differing frequencies, ranging from microseconds to months, it is up to the researcher to determine how often a data set must be accessed in order to stay up-to-date. This determination should be supported.

Component 1 (weight: 1.0)

score | price | description
----- | ----- | ------------
100 | Free | The data is provided for no charge |
75	| Under GEL 25 | The data is provided for a fee less than GEL 25 per year |
50	| Under GEL 250 | The data is provided for a fee of GEL 25 or more but less than GEL 250 per year |
25	| Under GEL 2500 | The data is provided for a fee of GEL 250 or more but less than GEL 2500 per year |
0	| GEL 2500 or more | The data is provided for a fee of GEL 2500 or more per year |