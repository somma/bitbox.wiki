##SMBIOS(System Management BIOS)
System Management BIOS(SMBIOS)은  컴퓨터의 저장된 BIOS 정보를 읽을 수 있는 데이터 구조(접근 방법) 형태로 사용가능하게 한다.
1999년, 통합되기 이전에 Ditributed Management Task Force(DMTF)의 범위의 부분이다. SMBIOS 기능을 DMBIOS, Desktop Management 인터페이스(DMI)와 소통한다. 



    struct RawSMBIOSData
    {
        BYTE    Used20CallingMethod;
        BYTE    SMBIOSMajorVersion;
        BYTE    SMBIOSMinorVersion;
        BYTE    DmiRevision;
        DWORD    Length;
        BYTE    SMBIOSTableData[];
    };