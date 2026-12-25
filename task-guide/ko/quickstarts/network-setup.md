# 네트워크 설정과 인스턴스 생성

이번 학습 모듈에서는 NHN Cloud에서 Linux 기반 웹 서버를 생성하고 원격 접속해 구동하는 방법을 다룹니다. NHN Cloud는 사용자 친화적인 인터페이스와 다양한 클라우드 리소스를 제공해 누구나 쉽게 안정적이고 효율적인 IT 환경을 구축할 수 있도록 지원합니다.

![네트워크 설정과 인스턴스 생성 학습 모듈 정보](images/network-setup-module-info.png)

## 학습 목표

이번 학습 모듈에서 배울 내용은 다음과 같습니다.

- **인스턴스 생성**
    - Ubuntu 서버를 기반으로 한 Linux 인스턴스 생성
    - 기본적인 서버 환경 구축
    - 인스턴스 타입, 키페어 설정, 보안 그룹 및 네트워크 설정을 포함한 세부 구성
- **네트워크 설정**
    - VPC, 서브넷, 라우팅 테이블 설정
- **SSH 원격 접속**
    - 생성한 인스턴스에 SSH로 원격 접속
- **웹 서버 설치 및 실행**
    - 웹 서버 설치 및 구동

![MyVPC의 MySubnet에 Linux 인스턴스를 생성하고 플로팅 IP와 보안 그룹으로 SSH 접속하는 최종 구성도](images/network-setup-architecture.png)

## 시작하기 전에

NHN Cloud를 시작하려면 다음 사항을 준비해야 합니다.

- **표준 인터넷 브라우저**
    - Google Chrome, Microsoft Edge, Firefox, Safari 등의 최신 버전 브라우저가 설치되어 있어야 합니다.
    - 브라우저 설정에서 JavaScript 및 쿠키가 활성화되어 있어야 합니다.
- **인터넷 연결 환경**
    - 안정적인 인터넷 연결이 필요하며, 권장 대역폭은 5Mbps 이상입니다.
    - HTTPS로 안전하게 통신할 수 있어야 합니다.
- **회원 계정**
    - 결제 수단을 등록한 NHN Cloud 계정이 있어야 합니다.
    - NHN Cloud 홈페이지에 로그인해야 합니다.

> [!NOTE]
> 이 학습 모듈은 [3. IAM 계정과 거버넌스 설정](iam-accounts.md)을 마친 상태에서 시작합니다.

## 인스턴스 생성을 위한 준비

{% stepper %}

{% step %}
### 기본 인프라 서비스 활성화하기

인스턴스를 만들려면 먼저 프로젝트에서 Instance 서비스를 활성화해야 합니다.

1. NHN Cloud 콘솔에 접속한 후 상단의 조직 선택기에서 `MyORG`, 프로젝트 선택기에서 `MyPRJ`, 리전 아이콘에서 `KR2` 한국(평촌) 리전을 선택하세요.
2. 왼쪽 메뉴에서 **프로젝트 서비스**를 클릭하세요.
3. **프로젝트 서비스** 화면에서 **Compute > Instance**를 클릭하세요.
4. **서비스 이용하기** 창에서 **확인**을 클릭하세요.

> [!NOTE]
> - 서비스를 활성화하면 왼쪽 메뉴 아래쪽의 **이용 중인 서비스** 영역에 해당 서비스가 카테고리별로 표시됩니다. 해당 서비스를 클릭해 필요한 리소스를 관리할 수 있습니다.
> - 설정한 리전에 따라 일부 서비스는 제공되지 않을 수 있습니다.
> - Instance 서비스를 활성화하면 관련된 기본 인프라 서비스가 함께 활성화됩니다.
{% endstep %}

{% step %}
### 기본 네트워크 설정하기

인스턴스 원격 접속에 필요한 기본 네트워크 리소스인 VPC, 서브넷, 라우팅 테이블의 이름을 설정합니다. 이후 학습 모듈에서도 같은 이름으로 리소스를 찾으므로 이름을 그대로 입력하세요.

1. **Network > VPC**를 클릭하세요.
2. `Default Network`(CIDR: 192.168.0.0/16)를 선택한 후 **변경**을 클릭하세요.
3. **VPC 변경** 창에서 다음 내용을 입력한 후 **확인**을 클릭하세요.
    - 이름: `MyVPC`
4. **알림** 창에서 **확인**을 클릭하세요.
5. **Network > Subnet**을 클릭하세요.
6. `Default Network`(CIDR: 192.168.0.0/24)를 선택한 후 **변경**을 클릭하세요.
7. **서브넷 변경** 창에서 다음 내용을 입력한 후 **확인**을 클릭하세요.
    - 이름: `MySubnet`
8. **알림** 창에서 **확인**을 클릭하세요.
9. **Network > Routing**을 클릭하세요.
10. `vpc-`로 시작하는 라우팅 테이블을 선택한 후 **변경**을 클릭하세요.
11. **라우팅 테이블 변경** 창에서 다음 내용을 입력한 후 **확인**을 클릭하세요.
    - 이름: `MyRT`
12. **알림** 창에서 **확인**을 클릭하세요.
{% endstep %}

{% step %}
### Linux 인스턴스 생성하기

1. **Compute > Instance**를 클릭하세요.
2. **+ 인스턴스 생성**을 클릭하세요.
3. **인스턴스 생성** 화면에서 다음 정보를 설정한 후 **인스턴스 생성**을 클릭하세요.
    - **인스턴스 템플릿**
        - 사용: `사용 안 함`
    - **OS 설정**: `신규 생성 및 설정`(기본값)
    - **이미지**
        - **공용 이미지**에서 이미지 이름이 `Ubuntu Server 22.04 LTS`인 이미지를 선택합니다.
    - **루트 블록 스토리지**
        - 블록 스토리지 타입: `HDD`
        - 블록 스토리지 크기(GB): `20`
        - 삭제 정책: `인스턴스 삭제 시 삭제`. 실습을 마치고 인스턴스를 삭제할 때 루트 블록 스토리지도 함께 삭제되어 불필요한 요금이 발생하지 않습니다.
    - **인스턴스 정보**
        - 가용성 영역: `임의의 가용성 영역`
        - 배치 정책: `사용 안 함`(기본값)
        - 인스턴스 이름: `linux-server-basic`
        - 인스턴스 타입: **인스턴스 타입 선택**을 클릭하고 인스턴스 타입 이름이 `t2.c1m1`(분류: Standard, 타입: t2, vCPU: 1, 메모리: 1GB)인 항목을 선택한 후 **선택**을 클릭합니다.
        - 인스턴스 수: `1`
        - 키페어: **+ 생성**을 클릭하고 키페어 선택 하단의 입력 필드에 `MyKey`를 입력한 후 **키페어 생성**을 클릭합니다. 이어서 **키페어 다운로드**를 클릭해 `MyKey.pem` 파일을 내려받습니다.
    - **네트워크 설정**: `네트워크 인터페이스 생성`
    - **네트워크**
        - **사용 가능한 서브넷**에서 `MySubnet (192.168.0.0/24)`을 클릭해 선택된 서브넷으로 사용합니다.
    - **플로팅 IP**: 외부에서 SSH로 접속하려면 공인 IP가 필요하므로 **설정 변경**을 클릭하고 다음과 같이 설정합니다.
        - 사용: `사용`
        - IP 풀: `Public Network`
        - 삭제 보호: `사용 안 함`
        - 연결할 서브넷: `MySubnet (192.168.0.0/24)`
    - **보안 그룹**: SSH 접속을 허용하는 보안 그룹을 새로 만듭니다.
        - **보안 그룹 생성**을 클릭하고 **보안 그룹 생성** 창에서 다음 정보를 설정한 후 **확인**을 클릭합니다.
            - 이름: `MySG-SSH`
            - **보안 규칙 추가**의 **+**를 클릭해 다음 보안 규칙을 추가합니다.
                - 방향: `수신`
                - IP 프로토콜: `SSH`. IP 프로토콜을 선택하면 포트 정보가 자동으로 입력됩니다. IP 프로토콜을 `사용자 정의 TCP`로 선택하면 포트를 직접 입력할 수 있으며, 이 경우 **포트** 입력 필드에 `22`를 입력합니다.
                - Ether: `IPv4`
                - 원격: `CIDR - 0.0.0.0/0`
        - **성공** 창에서 **확인**을 클릭합니다.
        - **보안 그룹 선택**에서 앞에서 생성한 `MySG-SSH`를 선택합니다.
    - **추가 블록 스토리지**: `사용 안 함`(기본값)
    - **사용자 스크립트**: 빈칸(기본값)
    - **삭제 보호**: `사용 안 함`(기본값)

    > [!NOTE]
    > 공용 이미지 목록에서 이미지를 빠르게 찾으려면 **공용 이미지** 탭 하단의 **전체 이미지** 드롭다운 메뉴에서 **OS > Ubuntu**를 선택하거나, 오른쪽 검색 입력 필드에 `Ubuntu Server 22.04`를 입력하세요.

4. **인스턴스 생성 정보** 창에서 **인스턴스 생성**을 클릭하세요.
5. 인스턴스 생성 작업이 진행됩니다. 인스턴스는 몇 분 안에 생성이 완료됩니다.

> [!WARNING]
> 키페어 파일은 키페어를 생성할 때 한 번만 내려받을 수 있습니다. 내려받은 `MyKey.pem` 파일을 기억하기 쉬운 경로에 안전하게 보관하세요. 이미 생성한 `MyKey` 키페어가 있다면 **키페어 선택** 드롭다운 메뉴에서 선택해도 되지만, 이 경우에도 `MyKey.pem` 파일을 가지고 있어야 접속할 수 있습니다. 자세한 내용은 [Instance 개요의 키페어](https://docs.nhncloud.com/ko/Compute/Instance/ko/overview/#key-pair)를 참고하세요.
{% endstep %}

{% endstepper %}

## 인스턴스 접속 및 Nginx 웹 서버 구동

{% stepper %}

{% step %}
### SSH로 원격 접속하기

1. **Network > Floating IP**를 클릭하세요.
2. 플로팅 IP 목록에서 **연결된 장치** 열이 `linux-server-basic`인 IP 주소를 복사해 기록하세요. 이 주소로 인스턴스에 접속합니다.
3. 사용 중인 PC의 운영체제에 맞춰 SSH로 원격 접속하세요.

{% tabs %}
{% tab title="Windows" %}
1. Windows **시작**을 클릭한 후 `Windows PowerShell`을 검색해 실행하세요.

    > [!NOTE]
    > **Windows 키(⊞)+R**을 눌러 실행 창을 연 뒤 **열기** 입력 필드에 `powershell.exe`를 입력하고 Enter 키를 눌러도 Windows PowerShell이 실행됩니다.

2. 내려받은 키페어 파일 `MyKey.pem`이 있는 폴더로 이동하세요.

    ```powershell
    cd {mykey_folder}
    ```

3. SSH 키 파일은 본인만 읽을 수 있도록 권한을 엄격하게 제한해야 접속할 수 있습니다. 다음 명령으로 `MyKey.pem`의 권한을 초기화하세요.

    ```powershell
    icacls MyKey.pem /reset
    ```

4. PowerShell을 실행한 사용자 계정에 `MyKey.pem` 읽기 권한을 부여하세요.

    ```powershell
    icacls MyKey.pem /grant:r "$($env:username):(r)"
    ```

5. `MyKey.pem` 파일이 상위 폴더의 권한을 상속받지 않도록 설정하세요.

    ```powershell
    icacls MyKey.pem /inheritance:r
    ```

6. `ssh` 명령으로 인스턴스에 접속하세요. `{floating_ip}`에는 앞에서 복사한 플로팅 IP 주소를 입력합니다.

    ```powershell
    ssh -i MyKey.pem ubuntu@{floating_ip}
    ```

    `Are you sure you want to continue connecting (yes/no/[fingerprint])?` 문구가 나오면 `yes`를 입력하고 Enter 키를 누르세요.

7. `lsb_release` 명령으로 접속한 Linux 버전을 확인하세요.

    ```sh
    lsb_release -a
    ```
{% endtab %}
{% tab title="macOS" %}
1. Dock에서 **터미널** 앱을 실행하거나, Spotlight에서 **터미널**을 검색해 실행하세요.

    > [!NOTE]
    > **Command(⌘)+Space**를 눌러 Spotlight를 실행한 뒤 검색 입력 필드에 `터미널`을 입력하고 Return 키를 눌러도 터미널이 실행됩니다.

2. 내려받은 키페어 파일 `MyKey.pem`이 있는 디렉터리로 이동하세요.

    ```sh
    cd {mykey_directory}
    ```

3. SSH 키 파일은 본인만 읽을 수 있어야 접속할 수 있으므로, 다음 명령으로 `MyKey.pem`의 권한을 설정하세요.

    ```sh
    chmod 600 MyKey.pem
    ```

4. `ssh` 명령으로 인스턴스에 접속하세요. `{floating_ip}`에는 앞에서 복사한 플로팅 IP 주소를 입력합니다.

    ```sh
    ssh -i MyKey.pem ubuntu@{floating_ip}
    ```

    `Are you sure you want to continue connecting (yes/no/[fingerprint])?` 문구가 나오면 `yes`를 입력하고 Return 키를 누르세요.

5. `lsb_release` 명령으로 접속한 Linux 버전을 확인하세요.

    ```sh
    lsb_release -a
    ```
{% endtab %}
{% endtabs %}
{% endstep %}

{% step %}
### 웹 서버 설치 및 구동하기

1. 인스턴스에 원격 접속한 상태에서 다음 명령을 입력해 Nginx 웹 서버를 설치하세요.

    ```sh
    sudo apt update -y
    sudo apt install nginx -y
    ```

2. 설치가 완료되면 다음 명령으로 웹 서버가 구동되는지 확인하세요. Nginx 기본 페이지의 HTML이 출력되면 웹 서버가 정상적으로 구동된 것입니다.

    ```sh
    curl localhost
    ```

    ![curl localhost 명령 실행 결과로 Nginx 기본 페이지의 HTML이 출력된 화면](images/network-setup-curl-result.png)
{% endstep %}

{% endstepper %}

## 참고 자료

- [리전 가이드](https://docs.nhncloud.com/ko/nhncloud/ko/region-guide/)
- [Instance](https://docs.nhncloud.com/ko/Compute/Instance/ko/overview/)
- [System Image](https://en.wikipedia.org/wiki/System_image)
- [VPC](https://docs.nhncloud.com/ko/Network/VPC/ko/overview/)
- [Subnet](https://docs.nhncloud.com/ko/Network/VPC/ko/console-guide/#subnet)
- [Floating IP](https://www.nhncloud.com/kr/service/network/floating-ip)
- [CIDR](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing)
- [공개 키 암호 기법](https://en.wikipedia.org/wiki/Public-key_cryptography)
- [SSH](https://en.wikipedia.org/wiki/Secure_Shell)
- [VM(virtual machine, 가상 머신)](https://en.wikipedia.org/wiki/Virtual_machine)
- [Internet Gateway](https://docs.nhncloud.com/ko/Network/Internet%20Gateway/ko/overview/)
- [Nginx](https://en.wikipedia.org/wiki/Nginx)
- [웹 서버](https://en.wikipedia.org/wiki/Web_server)
- [Linux](https://en.wikipedia.org/wiki/Linux)
- [Network Interface](https://docs.nhncloud.com/ko/Network/Network%20Interface/ko/overview/)

## 이전 단계

- [3. IAM 계정과 거버넌스 설정](iam-accounts.md)

## 다음 단계

- [5. 보안 설정](configure-security.md)
