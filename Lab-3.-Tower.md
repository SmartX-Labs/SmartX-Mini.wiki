#Lab-3. Tower

앞선 Lab에서는 Playground를 구성하는 각 박스 내부를 다루었고 이후에는 박스 간의 연결 과정을 살펴보았습니다.
Tower Lab에서는 이렇게 준비된 Playground를 관제하기 위하여 Tower를 구축하고,
예제를 통해 Playground의 상태를 확인하는 것을 목표로 합니다.

[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드3.JPG]]

Tower는 개인이 소지한 노트북 등의 PC에 구축합니다. 단, 해당 PC는 Playground와 같은 네트워크 상에 있음을 전제로 합니다.
이러한 환경에서 윈도우 또는 우분투 리눅스가 설치된 PC에서 편의를 위해 Virtual Machine을 통해 Control Tower를 구축합니다.
Control Tower 내부는 다시 각각의 기능에 따라 네 가지 Center로 구성되는데, 이는 Docker 기반의 Container로 작성됩니다.

다양한 가상화 기술들은 기존의 작업 환경과 무관하게 격리된 실습 환경을 손쉽게 구성하고 이후 배포 및 제거 등에도 용이합니다.
VM을 통해 환경을 통일하고, Container를 활용하여 손쉽게 다양한 기능을 배포받아 실행할 수 있습니다.

각각의 기술에 대한 개념은 이후 추가로 설명하도록 하겠습니다.


[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드4.JPG]]

이번 실습에서는 Control Tower 내의 여러 센터 중에
Visibility Center의 예제로서 각 박스에서 수집된 CPU 상태 정보를 실시간 그래프를 통해 확인할 계획입니다.
InterConnect Lab에서는 Raspberry Pi가 그 대상이었지만 이번에는 NUC도 포함합니다.

지난 Lab에서 Raspberry Pi의 상태 정보를 NUC에서 동작 중인 Kafka broker들에 차곡차곡 쌓게 만들었지만,
이렇게 수집된 정보를 NUC에 ssh를 통해 접속하여 consumer 컨테이너를 통해 확인했기 때문에 접근성 측면에서 비효율적이며
결과 화면 역시 콘솔 창에 메세지로 출력되는 까닭에 가독성도 떨어집니다.

Visibility Center에서는 Kafka Broker에 새로운 메세지가 도착할 경우
즉시 그 메세지를 수집하여 그래프를 통해 시각화 해주는 node.js 기반의 웹 서버를 포함하고 있습니다.
이를 통해 직접 NUC에 접근할 필요 없이 어떤 상황이 벌어지는지 보다 직관적으로 파악할 수 있습니다.

예제를 활용하여 원하는 데이터를 수집하고 이를 적절히 처리하여 결과물을 내놓는 방식의 서비스도 제공할 수 있을 것으로 기대합니다.

[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드5.JPG]]

실습의 순서는 Control Tower와 Visibility Center를 순차적으로 구축한 뒤, Visibility Center의 Operation Data Visibility Service 예제 진행을 위해 NUC의 상태 정보 수집을 위한 Container를 추가로 실행하고 환경에 따른 설정 후 결과 화면을 확인하는 것으로 진행됩니다.

## Control Tower 구축

[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드6.JPG]]
출처 wikipedia
간략히 요약하면 Hypervisor는 하나의 컴퓨터에서 여러 OS를 돌릴 수 있게 해주는 프로그램으로 생각할 수 있습니다.
호스트 OS 위에서 여러 게스트 OS가 동작함으로써 격리된 다양한 환경을 다룰 수 있습니다.
VMWare Workstation Player는 VMWare사가 제공하는 여러 솔루션 중 개인 사용자에게 무료로 제공되는 버전입니다.
시중에 다양한 무료 하이퍼바이저(VirtualBox 등)가 있으니 상황에 따라 맞춰서 사용하셔도 무관합니다.


[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드7.JPG]]

https://my.vmware.com/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/12_0
위의 링크로 접속하여 각자 PC 환경에 따라 윈도우 또는 리눅스 버전의 VMWare Workstation Player 설치 파일을 다운 받고
실행시킨 뒤 초기 설정 그대로 next 버튼을 눌러 설치를 완료하시면 됩니다.
다른 하이퍼바이저를 사용할 경우엔 가상 머신의 네트워크 설정은 NAT를 이용하게끔 하셔야 합니다.

[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드8.JPG]]

설치 완료 후 VMWare Workstation Player를 실행하면, 
무료 버전의 사용을 위해 e-mail 주소를 입력하고 이를 통해 주기적으로 날아오는 광고 메일을 받아 보시게 됩니다 (...)
수신 여부는 나중으로 미뤄두고, 좋은 소프트웨어를 무료로 사용하는 입장이니 감사한 마음으로 주소를 입력합시다.
그 뒤 메인화면에서 Create a New Virtual Machine를 클릭하여 새로운 가상 머신을 생성합니다.

[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드9.JPG]]

http://ftp.daumkakao.com/ubuntu-releases/14.04/ubuntu-14.04.4-desktop-amd64.iso

가상 머신 생성을 위해서는 게스트 OS 설치를 위한 이미지 파일이 필요합니다.
위의 링크를 통해 우분투 리눅스 14.04 버전을 다운 받은 뒤 이미지 파일의 경로를 지정해줍니다.
아직 최신 버전인 16.04에 대응하지 못하는 소프트웨어들이 있기에 14.04 버전을 활용합니다.


[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드10.JPG]]

Control Tower에서 활용할 계정 정보와 저장 공간의 경로와 그 크기 등을 설정해줌으로써 설치를 마무리합니다.
해당 내용은 각자의 상황에 맞춰 적절하게 입력해주시면 됩니다.

[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드11.JPG]]

이후 자동적으로 OS 설치 및 계정 생성이 진행되며 완료시 위의 그림과 같은 로그인 화면을 만나게 됩니다.
이제 Control Tower(VM)에 접속하여 몇 가지 환경 설정을 진행합시다.


[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드12.JPG]]

apt-get을 이용하여 패키지 설치를 진행할 경우 기본값으로는 우분투 공식 아카이브를 통해 내려받게끔 설정되어 있지만
이따금씩 지나치게 느린 속도로 작업에 문제가 생길 때가 있습니다.


[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드13.JPG]]
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드14.JPG]]
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드15.JPG]]
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드16.JPG]]
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드17.JPG]]
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드18.JPG]]
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드19.JPG]]
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드20.JPG]]
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드21.JPG]]
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드22.JPG]]