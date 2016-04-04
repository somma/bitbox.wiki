# ACPI OEM Information

## ACPI(Advanced Configuration and Power Interface)
* 하드웨어 감지
* 메인 보드 및 장치 구성
* 전원 관리

## ACPI 표
* RSDP(루트 시스템 서술 포인터)
* RSDT(루트 시스템 서술 테이블)
* DSDT(차별화된 시스템 서술 테이블)
* XSDT(확장 시스템 서술 테이블)
* FADT(고정 ACPI 서술 테이블)
* FACS(펌웨어 ACPI 제어 구조)
* SBST(스마트 배터리 테이블)
* ECDT(임베디드 컨트롤러 시동 리소스 테이블)
* MADT(다중 APIC 서술 테이블)
* SRAT(시스템 리소스 어피니티 테이블)
* SLIT(시스템 지역화 거리 정보 테이블)
* SLIC(소프트웨어 허가 서술 테이블)
* SSDT(두 번째 시스템 서술자 테이블)

## ACPI 정보
* 위키 : https://ko.wikipedia.org/wiki/ACPI
* ACPI : http://www.acpi.info/
* 인텔 ACPI 관련 링크 : https://acpica.org/


## ACPI 정보 획득
* GetSystemFirmwareTable 
  + https://msdn.microsoft.com/ko-kr/library/windows/desktop/ms724379(v=vs.85).aspx

* FirmwareTablesView 뷰어를 이용한 조회
![](http://www.nextofwindows.com/wp-content/uploads/2013/06/FirmwareTablesView.png)


## ACPI 정보 획득 예제 코드
	typedef struct acpi_header {
		char signature[4];
		int length;
		char revision;
		char checksum;
		char oem_id[4];
	} ACPI_HDR;


	int main()
	{
		char *buf = NULL;
		char oem_id[7];
		int retVal = 0;
		ACPI_HDR *p_acpi_hdr = NULL;
		printf("Getting ACPI inforamtion Program\n");

		retVal = GetSystemFirmwareTable('ACPI', 'PCAF', NULL, 0);
		if (0 < retVal) {
			buf = new char[retVal];
			retVal = GetSystemFirmwareTable('ACPI', 'PCAF', buf, retVal);
			
			p_acpi_hdr = (ACPI_HDR *)buf;
			strncpy_s(oem_id, p_acpi_hdr->oem_id, 6);
			printf("[%s] : %s\n", "PCAF", oem_id);

			if (buf != NULL) delete[] buf;
		}
 	   return 0;
	}

![](http://i65.tinypic.com/3013akl.jpg)


## ACPI 정보 획득 추가 해결 사항

* ACPI 표로 파라미터로 넘기면 제대로 출력이 되지 않음
* PCAF 에만 출력이 가능함