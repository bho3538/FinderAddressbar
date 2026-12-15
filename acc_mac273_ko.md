# macOS 27.3 이상에서 접근성 권한 부여

macOS 27.3 부터 '접근성 권한' 을 부여하는 방법이 변경되었습니다.  
시스템 설정의 '시스템 및 앱 보호 기능 오버라이드' 에 프로그램을 추가해야 합니다.

macOS 27.2 이하를 사용중인 경우 [초기 설정](manual_ko.md#초기-설정) 을 따르십시오.

# 설정 방법

1. '접근성 권한 상태' 옆의 '새로고침' 버튼을 누르십시오.
<img width="1224" height="888" alt="1" src="https://github.com/user-attachments/assets/a0eb88a3-ee95-43b8-9ae6-dedb260c1cd9" />

2. '시스템 설정' > '개인정보 보호 및 보안' 에서 아래로 스크롤하여 '시스템 및 앱 보호 기능 오버라이드' 를 클릭하십시오.
<img width="1704" height="1474" alt="2" src="https://github.com/user-attachments/assets/bde8f2af-56f9-4271-96f3-246b49b38e27" />

3. 목록 아래의 '+' 버튼을 누른 후, '최근 요청' 에서 'FinderAddrbar' 를 선택하십시오.
<img width="1488" height="1272" alt="3" src="https://github.com/user-attachments/assets/98d61fe9-a030-4ea6-8c10-822f8c56b3c2" />

4. "‘FinderAddrbar’ 앱이 제어할 앱 선택" 창이 뜨면 '시스템 보호 기능 오버라이드' 를 클릭하십시오.\
   오른쪽의 파란색 버튼은 '앱 선택' 입니다. 이 버튼을 누르지 마십시오.
<img width="1488" height="1272" alt="4" src="https://github.com/user-attachments/assets/e510481f-7b2a-4d41-9d6c-1000bf191dbf" />

5. 경고 화면이 표시됩니다. 왼쪽 아래의 "‘시스템 및 앱 보호 기능 오버라이드’ 허용" 을 클릭하십시오.
<img width="1488" height="1438" alt="5" src="https://github.com/user-attachments/assets/1adeff61-f957-469a-8068-385deac48931" />

6. Mac 로그인 암호를 입력한 후 '설정 수정' 을 클릭하십시오.
<img width="1488" height="1438" alt="6" src="https://github.com/user-attachments/assets/f7d3ca9c-0d69-451a-9605-18ea6047f963" />

7. 목록에 'FinderAddrbar' 가 '전체 Mac 및 모든 앱 제어' 로 표시되는지 확인하십시오.
<img width="1498" height="1260" alt="7" src="https://github.com/user-attachments/assets/72dbba95-2d63-49df-b1b7-14afd7d1eb0d" />

8. FinderAddrbar 로 돌아와 '새로고침' 버튼을 다시 누르십시오.  
   권한이 정상적으로 부여된 경우 버튼이 초록색으로 표시됩니다.
<img width="1224" height="888" alt="8" src="https://github.com/user-attachments/assets/170cfb4e-6f01-4f4e-9536-d56b40144647" />

이 후, [초기 설정](manual_ko.md#초기-설정) 의 '자동화 권한' 부여를 진행하십시오.

# 실시간 현황 끄기 (권장)

FinderAddrbar 가 Finder 를 제어하는 동안 macOS 가 '실시간 현황' 을 표시할 수 있으며, 사용에 방해가 될 수 있습니다.  
이 기능을 끄는 것을 권장합니다.

1. '시스템 및 앱 보호 기능 오버라이드' 목록에서 'FinderAddrbar' 오른쪽의 **(i)** 아이콘을 클릭하십시오.
2. '실시간 현황' 스위치를 끈 후 '완료' 를 누르십시오.
<img width="1498" height="1260" alt="9" src="https://github.com/user-attachments/assets/1e482c6c-3dad-4938-a649-f20db86926bc" />



참고 : 실시간 현황을 꺼도 앱의 활동은 항상 메뉴 막대에 표시됩니다.
