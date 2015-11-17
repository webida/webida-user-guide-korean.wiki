# Desktop 앱

Desktop 앱의 주된 역할은 일반 PC 운영체제의 바탕화면의 역할과 비슷합니다 - 웹이다에 배포되어 있는 각종 앱들을 구동할 수 있는 아이콘들이 Desktop 앱에 위치하게 됩니다. 현재는 웹이다 개발팀이 제공하는 세 개의 아이콘들이 붙박이로 고정되어 있지만, 사용자가 원하는 앱 아이콘들을 추가 또는 삭제하는 기능을 추가할 예정입니다. 웹이다에 배포된 여러 앱들 중에 개인이 필요로 하는 앱들을 골라서 Desktop에 아이콘으로 올려놓고, 이 아이콘을 통해 앱을 구동할 수 있도록 할 것입니다.

현재 Desktop 앱에서 제공하는 기능은 다음과 같습니다.

* 작업공간으로의 단축경로 제공: 작업공간 목록 위젯.
  * 작업공간과 각 작업공간에 속한 프로젝트 목록을 보여줌
  * DevCenter를 거치지 않고 해당 작업공간을 IDE로 열 수 있음
* 다음 세 개의 아이콘이 위치함:
  * DevCenter 앱: 작업공간 관리, 각종 통계 등 개발에 관련된 전반적인 상황 보기와 설정 (DevCenter 참조)
  * Wikida 앱: 문서화 앱. 현재, 쓰기 권한은 웹이다 개발팀에 있고 일반 사용자는 읽기 권한만 있음
  * 사용자 계정 및 프로필 설정

![image](https://cloud.githubusercontent.com/assets/3524235/11210308/aa149306-8d6a-11e5-88a8-6b1d469103d1.png)

그림 1 - Desktop 앱

# 사용자 프로필 및 계정 설정

Desktop에서 Settings 아이콘을 클릭하여 사용자 프로필과 계정 관련 설정을 변경할 수 있습니다. 설정창은 두 개의 탭 - Profile과 Account - 을 가지고 있으며 각 탭에서 설정할 수 있는 내용은 다음과 같습니다.

* Profile 탭
  * Email address: 가입할 때 등록한 사용자의 email 주소 (변경불가)
  * Nickname: 사용자 별명
  * URL: 사용자 홈페이지 주소
  * Company: 사용자 회사
  * Location: 사용자 위치
  * Gravatar email: 사용자 Gravatar email 주소. Gravatar(Globally Recognized Avatar)에 관해서는 http://ko.gravatar.com/ 참조
* Account 탭
  * 암호 변경
  * 계정 삭제

![image](https://cloud.githubusercontent.com/assets/3524235/11210345/eb80b572-8d6a-11e5-81e6-f52ffcc0ce1b.png)

그림 2 - 설정창