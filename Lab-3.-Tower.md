#Tower Lab
![](https://raw.githubusercontent.com/SmartX-Labs/Mini/master/images/Lab3.Tower.JPG)
![](https://raw.githubusercontent.com/SmartX-Labs/Mini/master/images/Lab1to3.JPG)


* Tower Lab은 앞선 Lab에서 구축한 Playground의 관제를 위한 Control Tower의 개념을 이해하고 실제로 구축하는 과정입니다. 이를 위해 Kafka를 통해 수집한 상태 정보 데이터를 시각화하는 예제를 포함하고 있습니다.
* 내용은 아래의 세 섹션으로 구성되어 있습니다.
 * Control Tower 구축
 * Visibility Center 구축
 * Use case: Operation Data Visibility Service

##Slides Release History
(아직 버전 관리에 미숙하여 적절한 버전명으로 보기 어려우나 향후 개선을 위하여 기존의 기록 그대로 남겨둡니다.)

###1.3.0 (May 2016)
* Slide Download: [Tower_Lab_v1.3.pdf](https://github.com/SmartX-Labs/Mini/raw/master/Lab-3.%20Tower/Tower_Lab_v1.3.pdf)
* Release Note
 * 실습 내용 전체를 포괄할 수 있도록 Lab 명칭 변경 (Build → Tower)
 * Hypervisor에 대한 개념 설명 중 ESXi와 혼동하여 잘못 작성되었던 오류 수정
 
###1.2.0 (May 2016)
* Slide Downloaad: [Build_Lab_v1.2.pdf](https://github.com/SmartX-Labs/Mini/raw/master/Lab-3.%20Tower/Build_Lab_v1.2.pdf)
* Release Note
 * NUC에 대한 상태 정보 모니터링 추가를 위해 Flume agent를 동작 시키는 Docker Container 관련 내용 추가
 * Lab의 실습 순서 변경에 따라 이 랩에서는 Control Tower에 대해 보다 집중할 수 있게끔 내용 정리

###1.1.0 (May 2016)
* Slide Download: [Build_Lab_v1.1.pdf](https://github.com/SmartX-Labs/Mini/raw/master/Lab-3.%20Tower/Build_Lab_v1.1.pdf)
* Release Note
 * Flume agent 실행에 필요한 명령어 중 파워포인트 자동 완성으로 인해 발생한 오타 수정
 * 간헐적으로 apt-get 사용시 느린 다운로드 속도로 문제가 발생하여 source 주소를 daum의 ftp 주소로 변경하는 내용 추가

###1.0.0 (May 2016)
* Slide Download: [Build_Lab_v1.0.pdf](https://github.com/SmartX-Labs/Mini/raw/master/Lab-3.%20Tower/Build_Lab_v1.0.pdf)
* Release Note
 * Build Lab 초안 작성: 전체 개요 설명을 위한 그림과 Control Tower 구축과 이를 검증하기 위한 서비스 예제 추가

###0.1.0 (April 2016)
* Release Note
 * (구)Playground Lab 최종본 작성: 전체 Playground를 구성하는 박스에 대한 소프트웨어 설치 및 설정