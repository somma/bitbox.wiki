# 탐지 대상

## 실행환경
	+ host
		- vmware
		- virtual box
	+ guest
		- windows 7 x86/x64
		- windows 10 x86/x64
	+ 고려사항
		- WoW64

## 레지스트리 (정황주)
	- vmware/virtual box 를 탐지 할 수 있는 reg 정보 수집
	- 코딩

## 서비스 (박상희)
	- vmware/virtual box 를 탐지 할 수 있는 service 정보 수집
	- 코딩

## 프로세스 (최성문)
	- 동일
	+ 프로세스 메모리

## 장치 (조원배)
	- \\.\device\vmci




## vmware backdoor
	- port io
	- idtr
	- ldtr 등등

## cpu 정보
	- cpu 온도
	- cpu voltage
	- cpu id
	- vmx 지원 여부 


## advanced
	-  DMI Information;
	- IDE/AHCI devices (harddisks, cd-rom's);
	- ACPI OEM Information;
	- Ethernet Adapter MAC address;
	- PXE Boot data;
	- ACPI DSDT (Differentiated System Description Table);
	- ACPI SSDT (Secondary System Descriptor Table);
	- VGA Video BIOS data;
	- BIOS data;
	- VM splashscreen (optional, just for nice looking).


