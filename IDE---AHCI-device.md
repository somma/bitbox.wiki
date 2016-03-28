### ATA ?
* 개인용 컴퓨터 안에서 HDD, CD-ROM 드라이브와 같은 기억장치를 연결하는 표준 인터페이스

### IDE ?  
* Intergrated Drive Electronics 의 약자로서 CD / DVD, HDD Drive 와 같이 내부 저장장치에 사용되는 인터페이스

### AHCI ?
* Advance Host Controller Interface 의 약자로서 스토리지 드라이버에서 기본 명령어 대기열 및 핫 플러그와 같은 고급 직렬  ATA 기능을 
사용할 수 있는 인터페이스
* 병렬 구조의 ATA(PATA)에서 제공되지 않는 기능(핫 플러깅 등)을 제공하도록 설계된 호스트 버스 어댑터와 같은 시리얼 ATA(SATA) 장치들과 신호를 주고 받을 수 있도록 만든 하드웨어 구조


### NCQ ?
* 전용 명령어 대기열(NCQ)는 AHCI 에서 지원하는 기능이다. 이 기능을 사용하면 ATA 드라이버가 한 번에 2개 이상의 명령을 받아들이며 최적의 효율성을 위해 명령 순서를 동적으로 변경할 수 있다. NCQ를 지원하는 HDD와 함께 NCQ를 사용하면 임의의 작업 부하에 대한 스토리지 성능을 높일 수 있다. ; HDD를 한번에 여러개의 명령어를 보내고 수행함.

### 핫 스왑 ?
* 핫 스왑 또는 핫 플로그 라고 하는건 AHCI 및 인텔 매트릭스 스토리지 기술에 지원되는 기능이다. 핫 스왑 기능을 사용하려면 시스템 실행 중에도 장치를 제거하고 삽입할 수 있다. ; 부팅 상태에서도 하드웨어 설치 및 제거 가능

### Windows 7 x64 / windows 7 x86 (VM Ware)

![](http://cfile23.uf.tistory.com/image/212C5E4056F31F980F618F)

DVD/CD-ROM 드라이브

![](http://cfile24.uf.tistory.com/image/213CB34056F31F9805D6F0)
	* HKLM\SYSTEM\ConstrolSet001\Enum\IDE
	* 


디스크 드라이브 

![](http://cfile24.uf.tistory.com/image/2734964056F31F990A61DD)
	* HKLM\SYSTEM\CurrentControlSet\services\Disk\Enum 



VMWare에서 확인한 결과입니다.
이미지 생성할 때 가장 기본적으로 설정한 Typical 으로 설치했을 경우입니다. 다음엔 Custom으로 설치하여 IDE가 아닌 AHCI로 설치가 가능한지 확인해보겠습니다.

### Windows 7 x64 / windows 7 x86 (VBox)

DVD/CD-ROM 드라이브

![](http://cfile26.uf.tistory.com/image/2474EE3D56F3A4350B5DF4)
	* HKLM\SYSTEM\ConstrolSet001\Enum\IDE


디스크 드라이브 

![](http://cfile9.uf.tistory.com/image/214E063D56F3A4362614FB)
	* HKLM\SYSTEM\CurrentControlSet\services\Disk\Enum 

VMWare와 같이 기본적으로 설치했을 경우입니다.
수동으로 설치했을 경우에는 다르게 설정될 수 있음을 생각하고 더 많이 조사하겠습니다.

### Windows 10 x64 (VBox)

DVD/CD-ROM 드라이브, 디스크 드라이브
![](http://cfile1.uf.tistory.com/image/2515AD3A56F94117162783)
	* HKLM\SYSTEM\CurrentControlSet\Enum\SCSI

IDE/AHCI를 진행하면 할 수록 장치 연결 인터페이스 쪽으로 건들 수 밖에 없고, SCSI 도 할 수 밖에 없다고 느껴지네요. win10 x86 도 설치해보고 진행해보겠습니다.