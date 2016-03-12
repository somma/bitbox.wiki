# Detect Methods

## 파일 기반 탐지
시스템에 특정 파일이 존재하는지 여부를 통해서 가상환경인지 판단한다. 

    예)
    "C:\\Program Files (x86)\\Parallels\\Parallels Tools",
    "C:\\Program Files\\VMware\\VMware Tools",
    "C:\\Windows\\System32\\drivers\\vm3dmp.sys",
    "C:\\Windows\\System32\\drivers\\vmci.sys",
    "C:\\Windows\\System32\\drivers\\vmhgfs.sys",
    "C:\\Windows\\System32\\drivers\\vmmouse.sys",
    "C:\\Windows\\System32\\drivers\\vmusbmouse.sys",


## 드라이버 및 디바이스 이름 기반 탐지
윈도우 명령어 driverquery를 이용하여 로드된 드라이버중 VMware관련된 드라이버를 탐지 후 가상환경인지 판단한다.


    예)
	"\\\\.\\vmci",
    "\\\\.\\vmhgfs",
    "\\\\.\\vmmouse",
    "\\\\.\\vmawdsk",
    "\\\\.\\vmusbmouse"
	
	
## MAC 주소 기반 탐지
IPv4 MAC주소의 6자리중 앞에 3자리가 특정 패턴이면 가상환경이라 판단한다.


    예)
	"00:05:69:xx:xx:xx",
	"00:0C:29:xx:xx:xx",
	"00:1C:14:xx:xx:xx",
    "00:50:56:xx:xx:xx"
	
	
## 프로세스 기반 탐지

## 레지스트리 기반 탐지

## 서비스 이름 기반 탐지

## 시스템/환경 정보 기반 탐지 (WMI)
