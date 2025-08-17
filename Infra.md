# VPN 설정
mochiquery는 비용문제로 클라우드가 아닌, 개인서버에 구축된 K8S로 진행합니다.
보안이슈로 K8S를 사용하기 위해서는 VPN을 사용해야 하며, wireguard를 사용합니다.

## 1. wireguard 클라이언트 설치
wireguard 서버는 공유기에서 제공하고 있으며, wireguard 서버와 통신하여 vpn사용을 위해 클라이언트 프로그램 설치가 필요합니다.

### 1-1. MAC
+ 설치

  맥 사용자는 app store에서 wireguard를 설치해줍니다
  <img width="979" height="450" alt="Image" src="https://github.com/user-attachments/assets/52d8f12a-2991-448e-8bd2-57412cd894e7" />


  설치후에 실행하면 다음과 같이 vpn 연결 설정 화면이 나타납니다.
  <img width="789" height="491" alt="Image" src="https://github.com/user-attachments/assets/c88341bb-9be6-4733-b24f-932b5017be3c" />


  좌측 하단의 +누르게 되면 다음과 같이 두개의 선택지가 나오고, `import Tunnel from file`을 클릭해서 사전에 공유받은 config 파일을 import 합니다.
  <img width="301" height="119" alt="Image" src="https://github.com/user-attachments/assets/ed35f235-6578-4fd4-8340-b1586b0e85fc" />


  다음과 같이, 추가한 vpn 정보가 나오게 되고, activate를 누르면 vpn에 연결됩니다.(해제는 deactivate)
  <img width="780" height="485" alt="Image" src="https://github.com/user-attachments/assets/e2310f0a-c06c-42f0-994c-b11150676b10" />


  연결이 완료되면 k8s 컨트롤 플레인 노드에 ping을 쏴서 정상연결을 테스트 합니다
  <img width="704" height="142" alt="Image" src="https://github.com/user-attachments/assets/018eb78b-e3c5-42fb-98ff-f92fc3b9b9ff" />

+ 사용
  
  맥 사용자의 경우, wireguard 프로그램을 실행하게 되면 아래와 같이, 상단 바에 아이콘이 나오게 됩니다.
  클릭하게 되면 등록한 이름의 vpn이 보이고 이를 클릭하면 바로 연결이 됩니다.(예시의 경우 맥북_개인)
  <img width="260" height="200" alt="Image" src="https://github.com/user-attachments/assets/7ba58eb2-891b-4c5a-b6a1-1263f75cfccf" />


### 1-2. WINDOWS

+ 설치
  윈도우 사용자의 경우에는 아래 사이트에 접근해서 버전에 맞는 프로그램을 설치해줍니다.
  설치사이트 링크 : https://www.wireguard.com/install/

  설치 후 실행하게 되면, vpn목록을 확인하고 등록할 수 있는 화면이 나오게 됩니다.
  중앙의 `import Tunnel from file`을 클릭해서 사전에 공유받은 config 파일을 import 합니다.
  <img width="661" height="520" alt="Image" src="https://github.com/user-attachments/assets/fadb9755-de76-47d1-b977-798f739dec76" />

  등록에 성공하면 다음과 같이 연결할 vpn 정보가 나옵니다.
  activate를 클릭하게 되면 vpn 연결이 진행됩니다.
  <img width="654" height="510" alt="Image" src="https://github.com/user-attachments/assets/a5ccce52-7bf1-4341-94f4-55e947593387" />

  연결이 성공했으면, `192.168.0.8` 로 PING을 날려서 확인합니다
  (아래 캡처는 블로그에서 가져온 캡처로 mac가이드에 있는 것처럼 ip 바꿔서 진행하면 됩니다)
  <img width="411" height="209" alt="Image" src="https://github.com/user-attachments/assets/0cf87dbe-fadc-46ed-b6a6-e9b2080b276f" />
