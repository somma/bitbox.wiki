##SMBIOS(System Management BIOS)
System Management BIOS(SMBIOS)은  컴퓨터의 저장된 BIOS 정보를 읽을 수 있는 데이터 구조(접근 방법) 형태로 사용가능하게 한다.
1999년, 통합되기 이전에 Ditributed Management Task Force(DMTF)의 범위의 부분이다. SMBIOS 기능을 DMBIOS, Desktop Management 인터페이스(DMI)와 소통한다. 

##데이터 구조
 번전 2.7.1은 아래와 같은 특성을 따른다
 
        Type	Description
        0	BIOS Information
        1	System Information
        2	Baseboard (or Module) Information
        3	System Enclosure or Chassis
        4	Processor Information
        5	Memory Controller Information (Obsolete)
        6	Memory Module Information (Obsolete)
        7	Cache Information
        8	Port Connector Information
        9	System Slots
        10	On Board Devices Information
        11	OEM Strings
        12	System Configuration Options
        13	BIOS Language Information
        14	Group Associations
        15	System Event Log
        16	Physical Memory Array
        17	Memory Device
        18	32-Bit Memory Error Information
        19	Memory Array Mapped Address
        20	Memory Device Mapped Address
        21	Built-in Pointing Device
        22	Portable Battery
        23	System Reset
        24	Hardware Security
        25	System Power Controls
        26	Voltage Probe
        27	Cooling Device
        28	Temperature Probe
        29	Electrical Current Probe
        30	Out-of-Band Remote Access
        31	Boot Integrity Services (BIS) Entry Point
        32	System Boot Information
        33	64-Bit Memory Error Information
        34	Management Device
        35	Management Device Component
        36	Management Device Threshold Data
        37	Memory Channel
        38	IPMI Device Information
        39	System Power Supply
        40	Additional Information
        41	Onboard Devices Extended Information
        42	Management Controller Host Interface
        126	Inactive
        127	End-of-Table
        128–255	Available for system- and OEM- specific information

##데이터 구조체
    struct RawSMBIOSData
    {
        BYTE    Used20CallingMethod;
        BYTE    SMBIOSMajorVersion;
        BYTE    SMBIOSMinorVersion;
        BYTE    DmiRevision;
        DWORD    Length;
        BYTE    SMBIOSTableData[];
    };

## 예제 소스

	typedef struct RawSMBIOSData
	{
		BYTE    Used20CallingMethod;
		BYTE    SMBIOSMajorVersion;
		BYTE    SMBIOSMinorVersion;
		BYTE    DmiRevision;
		DWORD    Length;
		BYTE    SMBIOSTableData[];
	}RawSMBIOSData;


	int main()
	{
		char *buf = NULL;
		int retVal;
		RawSMBIOSData *p_bios_data = NULL;

		printf("Get SMBios Info program\n");

		retVal = GetSystemFirmwareTable('RSMB', 'RSMB', 0, NULL);
		if (0 < retVal) {
			buf = new char[retVal];
			retVal = GetSystemFirmwareTable('RSMB', 'RSMB', buf, retVal);
		
			p_bios_data = (RawSMBIOSData *)buf;
			if (retVal != NULL) delete[] buf;
		}
		return 0;
	}

