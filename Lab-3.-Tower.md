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

각각의 기술에 대한 개념 설명은 이후 보다 자세히 설명하도록 하겠습니다.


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
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드6.JPG]]
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드7.JPG]]
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드8.JPG]]
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드9.JPG]]
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드10.JPG]]
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드11.JPG]]
[[https://github.com/SmartX-Labs/Mini/blob/master/images/3.TowerLab/슬라이드12.JPG]]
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
