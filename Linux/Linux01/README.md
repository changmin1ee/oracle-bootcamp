# Linux01 - 리눅스 설치

## 배운 것
- 실습 환경: VMware Workstation, Oracle Linux 5.8 (64비트)
- 가상머신: 내 컴퓨터 안에서 다른 운영체제를 실행하는 가상의 컴퓨터. Custom으로 만들면 CPU, 메모리, 디스크, 네트워크를 직접 정할 수 있다
- 가상머신 설정: CPU 2 x 2, 메모리 4GB, 디스크 100GB, 네트워크 NAT
- 파티션: /boot(부팅에 필요한 파일) 1000MB, swap(메모리가 모자랄 때 쓰는 디스크 공간) 8000MB, /(나머지 파일) 남은 공간 전부
- 네트워크: IP를 직접 입력하고 호스트 이름은 oel5v8.localdomain으로 설정. IP와 게이트웨이는 VMnet8 주소 대역에 맞춘다
- 방화벽과 SELinux는 실습용이라 Disabled로 설정
- VMware Tools: 화면 크기 조절, 마우스 이동, 공유 폴더를 쓸 수 있게 해 주는 프로그램. ./vmware-install.pl로 설치
- 공유 폴더: 윈도우 폴더를 리눅스의 /mnt/hgfs/ 아래에서 볼 수 있다
- 설치 확인: uname -r은 커널 버전, rpm -q 패키지이름은 패키지가 설치되어 있는지 확인
- 스냅샷: 지금 상태를 저장해 두고, 문제가 생기면 그때로 되돌린다

## 헷갈렸던 것
- iso는 CD나 DVD의 내용을 파일 하나로 만든 형식이다. OEL5.8.iso는 리눅스 설치용, linux.iso는 VMware Tools 설치용으로 서로 다르다
- VMware 17에는 옛날 리눅스용 linux.iso가 들어 있지 않다. VMware 11에 있던 linux.iso를 CD/DVD에 직접 연결해서 설치했다
- rpm -q에서 is not installed가 나오면 설치할 때 빠진 패키지다. 설치 DVD의 Server 폴더에 있는 rpm 파일을 rpm -Uvh로 설치한다
- 공유 폴더는 복사본이 아니라 윈도우 폴더 그 자체다. 리눅스에서 지우면 윈도우에서도 지워진다
