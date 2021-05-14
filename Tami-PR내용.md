## 📌 질문1 
#### 리뷰받고 싶은 코드
`deploy` 브랜치- 
[Stadium.jsx](https://github.com/min27604/baseball/blob/deploy/FE/react-baseball/src/components/playScreen/Stadium.jsx) [LogList.js](https://github.com/min27604/baseball/blob/deploy/FE/react-baseball/src/components/playScreen/LogList.jsx) 

#### 어려움을 느꼇던 상태관리에 대한 질문
**Component내 PITCH 버튼을 눌렀을 때 변경한 상태를 다른 Component에서 사용하기가 어려웠습니다**
이미 리렌더링이 되버린 후에 버튼을 누른 상황(playPitch)이 진행해버려서  
LogList에서 log출력 시 전상태가 로딩되었습니다. (useEffect로 작성한 상태만 다른 component로 전달이 됨 )  

구조 설계 자체가 아예 잘못되었는지, 또 어떤 구조로 개선이 가능할 지 궁금합니다.

***


### 느꼇던 점 
처음 기획했던 의도와 다르게 기능구현이 되지 않자 **코드의 효율성**이나 **모듈화**등을 고려하지 않은 채 반복이 많은 코드를 작성하게 아쉽고, 또 타자가 PITCH할 때마다 BE API 에 fetch요청을 하고 싶었는데 그 부분을 못해서 아쉬웠습니다. 그래도 프로젝트를 진행하면서 중간중간 기록물들을 착실히 남겼고 또 서로 격려하며 했기때문에 뿌듯하고 행복했던 2주였습니다🥰 