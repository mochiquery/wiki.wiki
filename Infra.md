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