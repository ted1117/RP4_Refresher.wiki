# 개요
**리디페이퍼 4**는 리디에서 제작한 전자책 단말기로 국내에서 판매 중인 크레마, sam, 루나(마스) 등 여타 기기와 달리 리디 앱만 이용할 수 있는 전용기입니다.  
하지만 가만히 있을 사용자들이 아닌지라 리디페이퍼 4가 안드로이드를 탑재한 것을 이용해 루팅해서 탈옥에 성공했습니다.  
> **루팅**  
[Perillamint 님의 탈옥 툴](https://github.com/perillamint/RP4JailbreakKit)  
[하늘목장 님의 탈옥 도구](https://github.com/sky-ranch/RP400JB_Helper)  

탈옥 덕분에 리디뿐만 아니라 yes24, 알라딘, 교보문고 등 다른 전자책 서비스도 이용할 수 있게 됐으나 화면 새로고침은 리디 앱에서만 가능했습니다.  
화면 새로고침을 리디 外 다른 앱에서도 이용할 수 있게 하는 앱, **리페4 새로고침**을 제작했습니다.  

---
# 설치
[본 레포지토리의 release](https://github.com/ted1117/RP4_Refresher/releases)에서 app-release.apk를 내려받아 설치합니다.

---
# 사용법
## 자동 새로고침
1. **리페4 새로고침**을 엽니다.  
<img src="https://github.com/ted1117/RP4_Refresher/assets/24566481/decc0499-b58e-47ff-97a1-2a30e8b33d37" width="350">  


2. 접근성과 사용 기록 액세스에 권한을 부여합니다.
>**접근성**  
다른 앱에서도 물리키 입력을 인식  
**사용 기록 액세스**   
현재 구동 중인 앱을 인식
<img src="https://github.com/ted1117/RP4_Refresher/assets/24566481/5eed2628-1575-4dcc-bf02-7ce3cf7ad693" width="350">  
<img src="https://github.com/ted1117/RP4_Refresher/assets/24566481/6d099a24-0a23-419a-a072-dea600bcca16" width="350">  

3. 새로고침할 페이지 수를 입력하고 '입력' 버튼을 누릅니다.  
<img src="https://github.com/ted1117/RP4_Refresher/assets/24566481/314b92e7-d1fa-4d45-bf15-bdf9e4afe4d1" width="350">  

## 수동 새로고침
### Xposed edge
1. 먼저 Lsposed에서 Xposed edge를 활성화합니다.
1. `Keys` 체크박스를 체크하고 `Keys` 화면에 들어갑니다.
1. 아래 `Add keys`를 탭하고 할당하고 싶은 물리키를 누른 뒤 확인을 누릅니다.
1. 체크박스에 체크한 다음, `Click`, `Double click`, `Long press` 중 원하는 동작 방식을 선택합니다.
1. `Select action`에서 `Activity`를 찾아 선택합니다.
1. 리페4 새로고침을 찾아서 한 번 탭한 뒤 `RefreshScreen`을 선택합니다.

### Key Mapper
1. 메인 화면에서 하단 중앙 + 아이콘을 터치합니다.
1. Record `trigger`를 누른 뒤 할당하고 싶은 물리키를 한 번 누릅니다.
1. 아래 `Short press`, `Long press`, `Double press` 중 하나를 선택하고 상단 `Actions` 탭으로 넘어갑니다.
1. `Add action`을 누르고 `Send intent`를 선택합니다.
1. 상단 `Description for Key Mapper` 칸에 아무거나 입력합니다.
1. 하단 `Choose activity`를 누른 뒤 리페4 새로고침 `com.hidsquid.refreshpaper.RefreshScreen`을 선택합니다.
1. 우측 하단 체크 아이콘을 누른 뒤 저장을 계속합니다.


<details>
<summary>asdf</summary>

접근성은 다른 앱에서도 물리키 입력인 인식하기 위해, 사용 기록 액세스는 현재 구동 중인 앱을 인식하기 위함입니다.
</details>

