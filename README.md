# 젤다의 전설 무쥬라의 가면 한글패치

**Nintendo 64 북미판 1.0**　·　비공식 한국어 패치　·　제작 및 원배포 **주부토(Jubuto)**

[최신 패치 다운로드](https://github.com/jubuto5Oh/Majoras-Mask-N64-Korean-Patch/releases/latest)　·　[변경 이력](CHANGELOG.md)　·　[오류 제보](https://github.com/jubuto5Oh/Majoras-Mask-N64-Korean-Patch/issues)

본편 대사와 아이템 설명, 메뉴와 인터페이스를 한글화했습니다. 새 파일을 만들 때 **L 버튼**으로 한글 자판과 영문 자판을 전환할 수 있으며, 한글 자판에서 **Z, R 버튼**으로 한글 음절 하나를 임의로 확정-취소할 수 있습니다.

1.6부터는 이름을 한글·영문·숫자·기호 병용 혹은 단독으로 최대 8자까지 명명할 수 있습니다.

대사는 일본 N64판을 기반으로 하며, 3DS 공식 한국어판의 고유명사와 일부 표현을 참고했습니다. 또한 일부 진행 조건과 조작 안내에는 북미 N64판을 참조했습니다.

## 다운로드

[최신 배포 페이지](https://github.com/jubuto5Oh/Majoras-Mask-N64-Korean-Patch/releases/latest)의 **Assets**에서 `The_Legend_of_Zelda_Majoras_Mask_ko_(버전명)` ZIP 파일을 받으십시오.

## 준비할 파일

| 항목 | 대상 |
| --- | --- |
| 게임 | The Legend of Zelda: Majora’s Mask |
| 기종과 판본 | Nintendo 64 · USA 1.0 (Rev 0) |
| 게임 코드 | `NZSE` |
| 원본 형식 | 압축을 푼 빅엔디언 `.z64` · 32 MiB (33,554,432바이트) |
| 원본 SHA-256 | `efb1365b3ae362604514c0f9a1a2d11f5dc8688ba5be660a37debf5e3be43f2b` |

가급적 본인이 소유한 북미판 카트리지 혹은 정품 기기에서 추출한 원본을 준비하십시오. 일본판·유럽판, 3DS 리메이크판, 2Ship2Harkinian 및 패치가 이미 적용된 ROM에는 사용할 수 없습니다. 배포 파일에는 게임 원본과 패치 완료 ROM이 포함되어 있지 않습니다.

## 적용 방법

1. 배포용 ZIP의 압축을 풀고 폴더 안의 `apply.html`을 웹 브라우저로 여십시오.
2. **원본 ROM**에서 북미판 원본 `.z64`를 선택하십시오.
3. **한글 패치**에서 동 폴더의 `The_Legend_of_Zelda_Majoras_Mask_ko.bps`를 선택하십시오.
4. **패치 적용**을 누르고 ‘적용 및 해시 검증 완료’가 뜨면 **패치한 ROM 저장**을 누르십시오.
5. 저장된 `The_Legend_of_Zelda_Majoras_Mask_ko.z64`파일을 에뮬레이터 등에서 구동하십시오. 파일 크기는 35 MiB입니다.

적용기는 기기에서 원본과 패치를 읽어 처리하며 ROM을 서버에 전송하지 않습니다. 배포본마다 적용기가 검사하는 BPS의 크기와 해시가 다를 수 있으므로 편의성을 위해 다른 묶음의 파일과 섞지 마십시오.

<details>
<summary>기존 세이브를 이어서 사용하려면</summary>

기존 `.fla` 파일을 먼저 백업하십시오. 새 ROM으로 세이브 데이터를 불러오지 못하면 에뮬레이터가 새 ROM에 사용하는 세이브 데이터 경로와 파일명을 확인하십시오. 해당 경로에 기존 세이브의 사본을 같은 이름으로 넣으십시오.

*1.6 이후 버전에서 만든 확장된 이름의 저장 데이터를 1.5.2 이하 패치버전에서 불러오면 한글이 포함된 이름의 뒷부분이 잘릴 수 있습니다. 예를 들어 한글 8자로 지은 이름은 앞 4자만 표시됩니다.

</details>

## 제작자 테스트 환경

Windows 11

| 에뮬레이터 | 그래픽 환경 |
| --- | --- |
| Project64 Dev-4.0.0.5752-ae9b102b | GLideN64 · Nerrel의 MMN64HD v1.1b 텍스처 팩 적용 |
| Rosalie’s Mupen GUI (RMG) v0.9.0 | 외부 텍스처 팩 미적용 |

텍스처 팩은 별도 자료이며 패치에 포함되지 않습니다. Nintendo 64 실기 테스트는 진행 중에 있습니다.

**1.8.1 r1 최신 패치 버전은 아직 테스트되지 않았습니다!**

## 문제 발견 시

[Issues](https://github.com/jubuto5Oh/Majoras-Mask-N64-Korean-Patch/issues)에 패치 버전과 개정 번호, 에뮬레이터와 그래픽 플러그인, 게임 속 장소와 시간, 문제가 발생하기 직전에 한 행동을 적어 주십시오. 대사나 화면 문제라면 스크린샷을 첨부해 주시면 좋습니다.
또는 원배포자 본인이 공유했으며, 공유처에서 연관된 언급을 허용한 경우 해당 배포글 경로로 제보해도 좋습니다.

## 이용 안내

이 패치는 주부토(Jubuto)가 제작한 비공식 한국어 패치입니다. 원작과 공식 한국어판 번역의 권리는 각 권리자에게 있습니다.

- 패치를 소개할 때는 제작자명과 [원배포처](https://github.com/jubuto5Oh/Majoras-Mask-N64-Korean-Patch) 링크를 함께 적어 주십시오.
- 패치 파일의 무단 재업로드와 유상 판매를 금합니다. 원본 ROM과 패치 완료 ROM은 공유하지 마십시오.
- 카카오 큰글씨(Kakao Big Sans Regular), Noto Sans CJK KR, Noto Serif CJK KR, Galmuri11을 변환한 글자표에는 SIL Open Font License 1.1이 적용됩니다. 서체별 고지와 라이선스 전문은 배포용 ZIP의 `licenses` 폴더에 있습니다.
