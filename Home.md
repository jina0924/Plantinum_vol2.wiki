**목차**

[TOC]

<div align="center">
  <img src="uploads/ded037a45db0fa177143b92dd057db04/logo.png" width="60%">
</div>

Welcome to Plantinum
---
[plantinum.co.kr](http://plantinum.co.kr)

**PLANTinum** 이란 **Plant**와 **Platinum**의 합성어입니다. 또한, **Plan**이라는 단어를 담고 계획적으로 식물을 관리하고 보살핀다는 의미를 나타냅니다. 본 프로젝트는 반려식물을 자동으로 케어해주고 나아가 웹을 통하여 반려식물을 거래할 수 있는  만드는 **IoT 플랫폼 서비스**를 제공합니다.
Plantinum은 크게 두 가지 서비스로 이루어져 있습니다.



## 1. IoT
![main_pic_4.0010c2f3](uploads/a1f79f2c1d126e417deb2a6ab290f935/main_pic_4.0010c2f3.jpg)
플랜티넘의 IoT 기기 Supool수풀입니다.
Supool의 이름은 **나무와 식물이 우거진 곳**이라는 뜻의 수풀에서 유래했습니다.

수풀에서는 센서를 통해 실시간으로 흙의 습도를 측정하여 자동으로 급수를 진행하며, LED 식물등으로 부족한 채광을 채워줍니다. 이 모든 작업은 터치스크린을 통해 모니터링 할 수 있습니다. 웹으로부터 식물 종류에 따른 원예 정보를 받아오는 것으로 급수량을 조절할 수 있습니다.

센서로부터 취합된 정보는 mySQL 테이블에 저장됩니다. 이 데이터를 통해 웹페이지와 연동되며 웹에서도 식물의 상태를 모니터링 할 수 있게 됩니다.

[상세 코드](https://lab.ssafy.com/s07-webmobile3-sub2/S07P12A109/-/tree/main/HW/Supool) /
[실행법](https://lab.ssafy.com/s07-webmobile3-sub2/S07P12A109/-/blob/main/exec/%EA%B3%B5%ED%86%B5PJT_%EC%84%9C%EC%9A%B81%EB%B0%98_A109_%ED%8F%AC%ED%8C%85%EB%A7%A4%EB%89%B4%EC%96%BC.pdf) /
[기술 스택](https://lab.ssafy.com/s07-webmobile3-sub2/S07P12A109/-/blob/main/Docs/STACK_EXPLANATION.md)


## 2. WEB

플랜티넘의 웹 서비스 [plantinum.co.kr](http://plantinum.co.kr)입니다.
웹은 크게 두 가지 서비스를 제공합니다.

![1](uploads/8bdf9f1c2e02fb45473b4ebd650ea63e/1.PNG)
**내 식물**
> 내 식물 페이지는 식물 모니터링 서비스입니다. 위 페이지에서는 키우고 있는 식물을 등록할 수 있으며 이에 따른 원예 정보를 제공합니다. 수풀과 연동 시 토양 수분량과 최근 관수 시간을 확인할 수 있습니다.

![2](uploads/e074f31d3430d18db4c3b8ef7cd8b283/2.PNG)
**잎팔이**
> 잎팔이는 식물 거래 서비스입니다. 사이트 내부에서 직접적인 금전이 오가는 대신, 판매자와 구매자가 사이트 내부의 채팅을 통해 약속을 잡고, 사이트 외부에서 거래가 이루어지는 형식입니다. 또한 지역에 따른 게시글 필터링 서비스를 지원하여 사용자의 편리함을 증진시켰습니다.
### (1) BE
[상세 코드](https://lab.ssafy.com/s07-webmobile3-sub2/S07P12A109/-/tree/main/BE) /
[실행법](https://lab.ssafy.com/s07-webmobile3-sub2/S07P12A109/-/blob/main/exec/%EA%B3%B5%ED%86%B5PJT_%EC%84%9C%EC%9A%B81%EB%B0%98_A109_%ED%8F%AC%ED%8C%85%EB%A7%A4%EB%89%B4%EC%96%BC.pdf) /
[기술 스택](https://lab.ssafy.com/s07-webmobile3-sub2/S07P12A109/-/blob/main/Docs/STACK_EXPLANATION.md)
### (2) FE
[상세 코드](https://lab.ssafy.com/s07-webmobile3-sub2/S07P12A109/-/tree/main/FE/plantinum) /
[실행법](https://lab.ssafy.com/s07-webmobile3-sub2/S07P12A109/-/blob/main/exec/%EA%B3%B5%ED%86%B5PJT_%EC%84%9C%EC%9A%B81%EB%B0%98_A109_%ED%8F%AC%ED%8C%85%EB%A7%A4%EB%89%B4%EC%96%BC.pdf) /
[기술 스택](https://lab.ssafy.com/s07-webmobile3-sub2/S07P12A109/-/blob/main/Docs/STACK_EXPLANATION.md)


## 3. Convention
- **[GIT Convention](https://lab.ssafy.com/s07-webmobile3-sub2/S07P12A109/-/wikis/GIT-Commit-Convention)**
- **[GIT Branch Convention](https://lab.ssafy.com/s07-webmobile3-sub2/S07P12A109/-/wikis/GIT-Branch-Convention)**
- **[JIRA Convention](https://lab.ssafy.com/s07-webmobile3-sub2/S07P12A109/-/wikis/JIRA-Convention)**
- **[FE Style Convention](https://lab.ssafy.com/s07-webmobile3-sub2/S07P12A109/-/wikis/FE-Style-Convention)**


## 4. To do List
- **[To Do List](https://lab.ssafy.com/s07-webmobile3-sub2/S07P12A109/-/wikis/To-do-list)**

## 5. Trouble shooting
- **[trouble shooting](https://lab.ssafy.com/s07-webmobile3-sub2/S07P12A109/-/wikis/Trouble-shooting)**