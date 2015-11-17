# 프로젝트 생성하기

## Webida IDE 프로젝트 생성

Webida IDE를 사용해서 개발을 진행하기 위해서는 먼저 프로젝트를 생성해야 합니다. Workspace 안에 존재하는 일반 디렉토리와 달리 프로젝트 디렉토리에는 실행을 위한 설정 파일들이 존재합니다. 즉, Webida IDE의 실행 기능을 이용하려면 Webida IDE 프로젝트 안에서 개발을 진행해야 합니다.

프로젝트를 생성하기 위해 다음 두 가지 방법을 사용할 수 있습니다.

1. Project Wizard를 이용한 생성
2. IDE의 프로젝트 설정 기능을 이용한 생성

Project Wizard를 이용한 방법은 제공되는 템플릿 중에서 용도에 맞는 것을 골라 프로젝트를 생성하는 방법입니다. 프로젝트 설정 기능을 이용한 방법은 프로젝트가 아닌 일반 디렉토리를 Webida IDE 프로젝트로 변환하는 방법입니다.

### Project Wizard를 이용한 프로젝트 생성

![image](https://cloud.githubusercontent.com/assets/3524235/11212081/de749a90-8d76-11e5-8c2a-b2a430f98fee.png)

그림 3. Project Wizard 실행 화면

* Webida IDE로부터 Project Wizard를 실행합니다. 실행하는 두 가지 방법은 다음과 같습니다.

> 최상위 메뉴 -> Project -> Project Wizard

> Alt + N 단축키 이용

* Project Wizard에서 원하는 템플릿을 선택하고 Enter 키 혹은 Create 버튼을 누릅니다.
* 프로젝트가 정상적으로 생성되는 경우, 프로젝트 생성이 성공했다는 메시지를 볼 수 있습니다.

프로젝트가 정상 생성되면, Webida IDE의 Workspace View에서 새 프로젝트에 해당하는 디렉토리가 생긴 것을 확인 할 수 있습니다. 또한, 곧바로 Run 명령을 이용해서 실행해 볼 수 있습니다.

### 프로젝트 설정 기능을 이용한 생성

이미 존재하는 일반 디렉토리에 프로젝트 설정 파일을 추가하여 프로젝트로 변환하는 방법입니다.

다음 몇 가지 방법 중 하나를 통해 workspace에 일반 디렉토리와 파일들이 존재할 수 있습니다.

> IDE의 New File, New Directory 명령들을 사용해서 디렉토리와 파일들을 새로 만듬

> git clone 명령으로 외부 repository에서 가져옴

> Upload Files 명령이나 drag & drop으로 개발자의 PC에서 가져옴

이렇게 존재하는 일반 디렉토리와 파일들에 대해서는 Webida IDE의 실행 기능을 사용할 수 없습니다. 이 기능을 사용하기 위해서는 다음과 같은 과정을 거쳐 Webida IDE 프로젝트로 만들어 주어야 합니다.

* Run configuration 다이얼로그를 연다.

> IDE의 최상위 메뉴 -> Project -> Run with -> dir-name: Run configurations
> Workspace View의 컨텍스트 메뉴 ->  Run with -> dir-name: Run configurations

![image](https://cloud.githubusercontent.com/assets/3524235/11212412/f9923f7e-8d78-11e5-8b4f-5d949c36f9e3.png)

그림 4. 최상위 메뉴를 이용한 Run configurations

![image](https://cloud.githubusercontent.com/assets/3524235/11212417/047a6d9e-8d79-11e5-8fd6-b246b0679a1f.png)

그림 5. 컨텍스트 메뉴를 이용한 Run configurations

* 필요한 설정 내용을 입력한다. (TO WRITE)

설정을 정상적으로 수행하였다면, 해당 프로젝트를 Run 명령으로 실행해 볼 수 있습니다.

현재 IDE 구현 상, 프로젝트는 항상 workspace 바로 아래 레벨에 존재해야 하므로, 그 보다 하위 레벨에 존재하는 디렉토리는 프로젝트로 변환할 수 없다는 점을 주의하시기 바랍니다.