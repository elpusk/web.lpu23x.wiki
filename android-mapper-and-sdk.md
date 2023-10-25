- 2023년 10월 25일 요청 사항
  - 안드로이드용 mapper(업데이트기능 포함)는 윈도우Mapper와 동일한 화면과 기능.
  - 안드로이드용 SDK는 윈도우 버전의 하단 메뉴얼상의 기능과 동일.
    * lpu230_api_tools_UM_KOR_V1.0.pdf
    * lpu230_api_UM_EN _002_1.6.pdf
    * lpu230_fw_api_UM_KOR_005.pdf
    * 가능한, API 함수명, 파라미터, 반환 값, 호출 순서등이 일치.
  - 안드로이드 버전 7~12 까지 대응.

- 기술적으로 해석한 요청 사항.
  - 안드로이드용 mapper(업데이트기능 포함)는 윈도우 mapper와 동일한 화면과 기능.
    * windows 용 mapper와 동일 기능, 유사한 GUI - Windows GUI component 와 Android GUI component 간 차이.
    * MIT licence 로 full source code 로 제공.
    * Playstore 등록 진행 없음.
  - 안드로이드 버전 7~12 까지 대응.
    * windows dll 에 대응해서 제공하는 linux 용 so 파일은 리눅스 kernel version 4.7.2(android 7.0 용 kernel version) 기반으로 테스트 되어야 함.
    * 제공된 android용 mapper 는 요청사에서 제공하는 andorid 7~12 가 porting 된 단말기에서 테스트 되어야 함. 
  - 안드로이드용 SDK는 윈도우 버전의 하단 메뉴얼상의 기능과 동일. 가능한, API 함수명, 파라미터, 반환 값, 호출 순서등이 일치.
    * windows dll 에 대응하는 linux 용 so 파일로 제공.
    * single-process 만 지원. 
    * i-button 읽기 **_미지원_**.
    * windows 에서 지원 했던 3개의 dll(tg_lpu237_dll.dll, tg_lpu237_fw.dll, tg_lpu237_tools.dll) 를 하나의 so 파일로.
    * 제공될 so 파일의 prototype 은 windows 용과 유사하게.
    * 제공될 so 파일에서 제공될 함수는
      - LPU237_dll_on
      - LPU237_dll_off
      - LPU237_get_list
      - LPU237_open
      - LPU237_close
      - LPU237_get_id
      - LPU237_cancel_wait_swipe
      - LPU237_enable
      - LPU237_disable
      - LPU237_enter_opos
      - LPU237_leave_opos
      - LPU237_wait_swipe_with_callback
      - LPU237_get_data
      - LPU237_fw_msr_update_callback
      - LPU237_fw_rom_load
      - LPU237_fw_rom_get_index
      - LPU237_fw_msr_get_name
      - LPU237_fw_msr_get_version
      - LPU237_fw_msr_get_version_major
      - LPU237_fw_msr_get_version_minor
      - LPU237_tools_msr_is_support_msr
      - LPU237_tools_msr_is_support_ibutton
      - LPU237_tools_msr_start_get_setting
      - LPU237_tools_msr_start_set_setting
      - LPU237_tools_msr_get_active_and_valied_interface
      - LPU237_tools_msr_set_interface
      - LPU237_tools_msr_set_interface_to_device_and_apply
      - LPU237_tools_msr_get_buzzer
      - LPU237_tools_msr_set_buzzer
      - LPU237_tools_msr_get_language
      - LPU237_tools_msr_set_language
      - LPU237_tools_msr_get_track_status
      - LPU237_tools_msr_set_track_status
      - LPU237_tools_msr_get_private_tag
      - LPU237_tools_msr_set_private_tag
      - LPU237_tools_msr_get_ibutton_mode
      - LPU237_tools_msr_set_ibutton_mode
      - LPU237_tools_msr_get_ibutton_tag
      - LPU237_tools_msr_set_ibutton_tag
      - LPU237_tools_msr_get_ibutton_remove_indication_tag
      - LPU237_tools_msr_set_ibutton_remove_indication_tag
      - LPU237_tools_msr_set_default
      - LPU237_tools_msr_get_ibutton_start_zero_base_offset_of_range

- 기타 사항.
  - 개발 기간 : 기본값 3개월(예측 불가능해서-_-;;)
  - 개발 진행 여부 :  미정(당사 사장님 허가 필요-_-;;)














































































