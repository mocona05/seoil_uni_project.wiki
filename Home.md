ESP32 DEVKIT DOIT MODULE을 사용한 C언어 학습 프로젝트 진행

ESP2 DOIT KIET는 ESPRESSIF사의 ESP32 MODEL을 사용한 제품이다.

[ESP32 DEVKIT DOIT GITHUB 링크](https://github.com/Nicholas3388/LuaNode)

[ESP32 DEVKIT DOIT  CIRCUIT 링크](https://docs.zoho.com/file/kohvpddd1cff937ec4de5a828ac624e60a74d)

![ESP32 DEVKIT DOIT 이미지](https://user-images.githubusercontent.com/11598835/96086997-1f078280-0efe-11eb-97f0-928dc4777cde.png)

ESP32 DEVKIT DOIT KIT는 WROOM-32 모듈을이 장착되었으며 USB 포트와 전원 공급용 레귤레이터와 전원 LED, GPIO로 제어가능한 LED가 1개 실장되어 있다.

[ESP-WROOM-32 MODULE DATASHEET링크](https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32_datasheet_en.pdf)

어댑터 PCB 기능
 1. 터치센서(정전용량)
 2. RGB LED (SK6812 * 2EA)
 3. LED  *3색
 4. SD MEMORY(SPI 방식)
 5. 외장 배터리 연결가능 :JP3
 6. 아날로그 비디오 및 오디오 출력 : JP2
 7. PUSH S/W * 2EA
 8. THERMO COUPLE 측정
 9. CAN-BUS
10. BATTERY 전압 측정
11. UART 방식 HMI LCD 연결포트(NEXTION LCD)
12. 외부 I2C 연결 커넥터

어댑터 PCB 회로

![학습용 어댑터 PCB 회로](https://user-images.githubusercontent.com/11598835/96087331-a5bc5f80-0efe-11eb-81ba-360de21daddd.png)

어댑터 PCB 외관

![2D PCB 외관](https://user-images.githubusercontent.com/11598835/96087193-71e13a00-0efe-11eb-8aa7-b5da6ddde902.png)
![3D PCB 외관](https://user-images.githubusercontent.com/11598835/96398372-ad357e80-1206-11eb-90f1-ac7ee1629436.png)

온도센값을 WEB SERVER로 동작시켜 표시

![온도센서 웹서버 실행 이미지](https://user-images.githubusercontent.com/11598835/96087397-bec51080-0efe-11eb-92fd-a57f4e27fd32.png)

