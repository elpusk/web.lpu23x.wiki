* 2023년 9월 26일 요청 사항 - 2023.10.24 에 처리됨.
  - 전송 범위(16 진수 자리 수로)를 설정 할 수 있도록 변경 요청.
   * 전송 범위 설정이 적용되는 요건
     - 현재 interface 가 USB Keyboard(lpu237), RS232 또는 USB virtual COM(lpu238) mode  일 때.
     - i-button 전송 mode 가 None mode 일 때
     - i-button 접촉 시, 얻어지는 8 byte 크기(16 진수로 표시하면 16 자리) 의 key 값을 PC로 전송 시
   * 예상 변경 요소
     - firmware
       * ganymede v5.21 에서 v5.22 로 변경.
       * callisto v3.22 에서 v3.23 로 변경.
       * europa v1.0 에서 v1.1 로 변경.
     - software
       * mapper(lpu230.exe) v1.46.0.4 에서 v1.47.0.4 로 변경.
       * tg_lpu237_dll.dll v4.0 에서 v4.1 로 변경. 
       * tg_lpu237_fw.dll v4.0 에서 v4.1 로 변경. 
       * tg_lpu237_ibutton.dll v4.0 에서 v4.1 로 변경. 
       * tg_lpu237_tools.dll v4.0 에서 v4.1 로 변경. 

   * 예상 마감일 - 2023.10.25(수요일)

   * Q/A
     - 왜 interface 가 USB HID Vendor mode 일 때는 적용되지 않는가?
       * USB HID Vendor mode 는 정해진 프로토콜에 따라 사용자 프로그램을 만들어서 사용 것으로, 사용자 프로그램 개발 시, 사용자가 자리 수 수정 가능.
       * 이 mode 에 자리 수가 변경 가능해 지면, 이 mode 를 사용하는 관련 지원 DLL들 또한 변경이 필요.
     - 왜 [i-button 전송 mode](https://blog.naver.com/elpusk/222928056691) 중, None mode 에 만 적용되는가?
       * None mode를 제외한 나머지 mode는 모두 정의된 프로토콜의 일종으로 이 mode 의 변경은 기존 사용자 프로그램과의 호환성 붕괴 시키므로, 적용될 수 없음.
       * None mode는 일종의 사용 정의 mode이므로, i-button 접촉 시, 얻어지는 8 byte 크기(16 진수로 표시하면 16 자리) key 값의 전송 자리 수 설정 기능은 이 mode에 만 적용.
       * None mode 에서는  i-button 제거 시, 전송되는 값을 사용자가 정의 가능하므로, 제거 시, 자리 설정 기능은 불필요함.( ganymede v5.21 , callisto v3.22, europa v1.0 이상 )
 