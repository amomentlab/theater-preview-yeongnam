# 극장 미리보기 — 대구·경상·부산·울산

공연자가 극장에 가기 전에 **온라인 리허설**을 하는 웹 도구 — 도착해서 당황하지 않게.
실제 극장의 공개 도면·기술자료·사진으로 무대·객석·배튼·조명 걸이를 3D로 세우고, 오브제를 올리고, 막을 걸고, 조명을 켜고, 객석을 채워 앉아 보고, 장면을 넘겨 본다.

**바로 써 보기: https://amomentlab.github.io/theater-preview-yeongnam/** — 설치 없이 휴대폰·컴퓨터 브라우저에서 열린다. 만든 것은 그 브라우저에만 저장되고 어디로도 보내지 않는다.

**써 보고 의견 주세요:** [의견 보내기(GitHub 이슈)](https://github.com/amomentlab/theater-preview-yeongnam/issues/new) — 틀린 극장 치수, 없는 극장·악기, 막힌 곳, 바라는 기능 무엇이든.

## 쓰는 법
첫 화면 **«우리 공연 올려 보기»** 를 누르면 다섯 화면이 차례로 묻는다: **극장 → 무대에 설 사람(배우·국악 편성) → 세트 크기 → 빛 → 확인.** 마지막에 «올려 보기»를 누르면 그대로 무대가 서고, 극장에 맞는지(양옆·뒤·위 여유)가 바로 나온다.
그 뒤로는 위쪽 다섯 단계 **1 극장 → 2 무대 → 3 조명 → 4 장면 → 5 점검** 에서 고친다. 처음이면 첫 화면의 «예시 공연»부터 본다.

### 만들어 보기
- **다르게 보기**(무대 오른쪽 아래) — 같은 무대를 대형·분위기·각도를 바꿔 여섯 안으로 보여 준다. 누르면 무대에 올라가고, 고르기 전에는 무대가 그대로다
- **대형**(2 무대) — 한 줄·사선·V자·반원·원진·을자진·오방진 등 14가지로 한 번에 세운다. «다음 장면으로 만들기»를 켜면 걸어서 바뀌는 장면이 된다. 진풀이 5종(원진·을자진·방울진·오방진·장사진)의 자리 모양은 [가정]
- **분위기**(3 조명) — 한낮·달밤·굿판·그림자 등 9가지 빛
- **대본에서 장면 나누기**(4 장면) — 대본을 붙여 넣으면 장면·대사·지문·등장인물로 나눈다. «1장»·«S#1»·«1-1»·«# 제목»·«프롤로그»에서 나누고, 대사는 «이름: 대사»로 읽는다. 대사 시간은 분당 300자 [가정]
- **장면판**(4 장면) — 장면마다 그림·대사·소리·메모. 인쇄/PDF
- **영상으로 저장**(4 장면) — 1080p·초당 30장 MP4. 가로·세로·정사각, 대사 자막, 넣어 둔 음악. 장면마다 각도를 기억시킬 수 있다
- **시안**(맨 위) — 무대를 통째로 40개까지 담아 두고 둘을 나란히 비교한다. 다른 시안·예시·파일을 열 때는 하던 작업이 저절로 담긴다(최근 20개). 이 브라우저에만 저장된다
- **네 자리에서 보기**(1 극장 ▸ 객석에 앉아 보기) — 앞·가운데·뒤·끝자리에서 동시에

### 함께 보기
- **공유**(맨 위 · 좁은 화면은 5 점검 맨 아래) — 무대·객석·평면·점검을 모은 그림 한 장, 보기 전용 링크(장면의 대사는 들어가고 대본 원문·시안·음악·연락처·장면판의 소리와 메모는 빠진다), 무대 파일
- **테크니컬 라이더**(더 보기) — 무대에서 자동으로 채운 한국어·영어 라이더. 워드/PDF

### 단계별로 자세히
- **1 극장** — 극장 선택 (처음엔 계명아트센터가 열린다 · 목록에 없으면 «치수로 만들기»)
   - **이 공연을 다른 극장으로 옮기기** — 사람·세트·막·조명·장면을 통째로 옮기고 안 맞는 것을 알려 준다. «치수 그대로» / «무대에 맞춰»(간격만 줄임). «이 극장을 옮기기 전으로»로 되돌린다
- **2 무대 ▸ 사람·국악기·세트** 올리기 — 버튼 → 무대 클릭으로 놓고 끌어서 이동, R 돌리기, ⌘D(Ctrl+D) 복제, ⌘Z(Ctrl+Z)·«↶ 되돌리기». 놓은 것을 클릭하면 오른쪽 위 편집 카드
   - 배우: 키(1.0~2.1m)·성별·서기/앉기(책상다리)·옷 색
   - 국악기·전통 오브제·마이크 84종 + «편성 한 번에»(사물놀이 앉은반·판소리·산조·삼현육각·판굿 원진·**부채춤 군무**·**기악합주**). 부채춤은 대형을 바꾸며 춤추고 판굿은 원을 돌며 친다 — 평면도와 고른 사람은 «시작 자리»로 보인다. 움직임은 실제 안무·가락을 옮긴 것이 아니라 [가정]. 자료 `assets/gugak.json` (* = 치수 일부 추정)
   - 악기를 놓으면 **연주자가 바닥에 앉아 함께** 나온다(들고 치거나 메는 악기·큰 틀 북은 서서). 자리 = 방석 / 대나무 돗자리 / 의자, 연주자 없이 악기만 놓기도 된다
   - 병풍(산수·글씨·모란·십장생·일월오봉·책가도·묵죽·흰 무지), 2폭 가리개, 대발, 대자리·화문석·멍석
- **2 무대 ▸ 막·현수막** 무대미술 걸기(배튼 행잉) — 배경막·샤막·머리막·다리막·현수막·걸린 세트 판·매단 소품. 버튼 → 위에서 본 평면에서 배튼(파란 = 막·세트용, 주황 = 조명용) 클릭
   - 편집 카드: «내리기/끝까지 올리기», 아래 끝 높이, 크기, **그림 입히기**(도안·사진을 막에)
   - «끝까지 올리면 객석에서 보임/안 보임» — 가장 불리한 좌석의 눈에서 프로시니엄 윗선·머리막 아래 끝을 지나는 시선으로 계산(좌우는 무시)
   - 배튼 최고 높이는 자료가 없으면 «그리드 아래 1.2m» [가정]
- **3 조명** 켜 보기 — «기본 조명 자동 걸기»(무대 6구역 앞조명 + 뒷조명 3, 45°에 가까운 걸이 자동 선택) 또는 «+ 조명기 걸기»로 한 대씩. 종류·밝기·컬러 필터·포커스 → «공연처럼 보기». 빛 밝기는 화면용 상대값(조도 아님)
   - **워크 라이트**(L 키 · 무대 작업등)와 **객석등**(H 키)을 따로 켜고 끈다 · «공연처럼 보기» · 블랙아웃(B 키)
   - **무빙라이트 6대 걸기** → 모으기·부채꼴·좌우·원 그리기·물결·배우 따라가기·무늬·색·멈추기. 줌·포커스는 편집 카드에서
   - 팔로우 스팟 · 호리존트 · 헤이즈(빛줄기) · 주막 여닫기. 극장 보유 대수와 «보유보다 많이 걸었음» 경고(공개 장비 목록 기준, 분류 일부 [가정])
- **1 극장 ▸ 객석에 앉아 보기** 관객 채우기 — 관객 0~100%(앞줄부터 / 가운데부터 / 고르게). 객석 시점(3)에서 «이 자리 시야 재기» → 무대 바닥(배우 발)·얼굴 높이(1.5m) 표본 35점 중 몇 % 보이는지(앞사람 머리·단·난간·세트 가림 포함, 초록 = 보임 / 빨강 = 가림)
- **4 장면** 넘기기(큐) — 배우·세트 위치, 막 높이, 조명 밝기·색·포커스·줌·무늬·움직임, 워크 라이트·객석등, 주막을 «+ 지금 상태를 장면으로». «GO»(G 키)로 다음 장면까지 정한 초 동안 바뀐다. 장면은 자동저장·내보내기에 포함
   - 장면 사이에 서 있는 배우는 새 자리까지 **걸어서** 간다. 배우를 고르고 «길 찍기»로 지나갈 자리를 찍는다. 너무 빠르거나, 부딪히거나, 무대 밖이면 ⚠️ 가 뜬다
   - **이어서 보기**(P 키) — 처음부터 끝까지 시간대로 돌려 전체 길이를 본다. «음악 넣기» 뒤 «GO 찍기»를 누르고 들으면서 G 를 누르면 장면 길이가 음악에 맞춰진다(음악 파일은 이 브라우저에만 저장, 내보내기에 안 들어감)
- **5 점검** 내 공연에 맞나? — 세트 크기·필요 객석·조명 대수·매달 높이 → 극장별 ✅/⚠️/⛔ + 여유 치수 + 비교표 · **무대 마킹표**(바닥에 테이프 붙일 모서리 좌표와 축척 도면, A4·A3 인쇄)
- **1 극장 ▸ 도면 깔기**(고급): 도면 이미지 → 두 점 축척 → 무대 중앙 찍기
- 화면 아래 보기 단추: 평면(1) · 3D(2) · 객석 시점(3) · 걸어보기(4, W·A·S·D) · 객석 시점 빠른 버튼(맨 앞 가운데·한가운데·맨 뒤·앞쪽 맨 끝·2층 맨 앞)

## 실행
정적 파일이다. 아무 정적 호스팅(GitHub Pages 등)에 폴더째 올리거나, 로컬에서 `열기.command`(맥) 또는
`python3 -m http.server` 후 `http://localhost:8000/index.html`. (GLB 를 읽으므로 `file://` 로 직접 열면 극장 모델이 안 뜬다)

## 극장 (112곳 — 대구 17 · 경북 27 · 부산 31 · 울산 9 · 경남 28)
좌석 = 모델 좌석(공식 좌석) · 가정 = 공개 자료에 없어 [가정]으로 둔 값의 수 · 조사 노트 `venues/<id>/조사.md`. 공개 도면·기술자료·사진으로 세운 것이라 실제와 다를 수 있다 — 대관 전 극장 기술팀과 확인한다.
다른 지역: [서울·경기·인천](https://amomentlab.github.io/theater-preview/) · [강원·충청](https://amomentlab.github.io/theater-preview-gangwon-chungcheong/) · [전라·광주](https://amomentlab.github.io/theater-preview-honam/) · [제주](https://amomentlab.github.io/theater-preview-jeju/)

### 대구 (17곳)
- 삼국유사교육문화회관 공연장 · 군위군 — 좌석 457석(공식 457) · 가정 35건 · `gunwi_samgukyusa_hall`
- 대덕문화전당 공연장 (Daedeok Culture Hall) · 남구 — 좌석 530석(공식 536) · 가정 7건 · `daedeok_culture_hall`
- 계명아트센터 · 달서구 — 좌석 1928석(공식 1928) · 가정 14건 · `keimyung_arts_center`
- 달서아트센터 와룡홀 (Dalseo Arts Center Waryong Hall) · 달서구 — 좌석 209석(공식 212) · 가정 15건 · `dalseo_arts_waryong`
- 달서아트센터 청룡홀 (Dalseo Arts Center Cheongryong Hall) · 달서구 — 좌석 455석(공식 460) · 가정 12건 · `dalseo_arts_cheongryong`
- 대구문화예술회관 비슬홀 (Daegu Arts Center Biseul Hall) · 달서구 — 좌석 236석(공식 239) · 가정 3건 · `daegu_arts_biseul`
- 대구문화예술회관 팔공홀 (Daegu Arts Center Palgong Hall) · 달서구 — 좌석 1008석(공식 1008) · 가정 15건 · `daegu_arts_palgong`
- 아양아트센터 아양홀 (Ayang Arts Center Ayang Hall) · 동구 — 좌석 1112석(공식 1111) · 가정 31건 · `ayang_arts_ayanghall`
- 대구오페라하우스 (Daegu Opera House) · 북구 — 좌석 1480석(공식 1480) · 가정 44건 · `daegu_opera_house`
- 행복북구문화재단 어울아트센터 오봉홀 (Eoul Arts Center Obong Hall) · 북구 — 좌석 112석(공식 112) · 가정 6건 · `eoul_arts_obong`
- 행복북구문화재단 어울아트센터 함지홀 (Eoul Arts Center Hamji Hall) · 북구 — 좌석 417석(공식 417) · 가정 22건 · `eoul_arts_hamji`
- 대구광역시 서구문화회관 공연장 (Daegu Seogu Culture Center Theater) · 서구 — 좌석 447석(공식 447) · 가정 14건 · `daegu_seogu_culture`
- 수성아트피아 소극장 (Suseong Artpia Small Theater) · 수성구 — 좌석 297석(공식 301) · 가정 20건 · `suseong_artpia_small`
- 수성아트피아 용지홀(대극장) (Suseong Artpia Yongji Hall) · 수성구 — 좌석 1147석(공식 1159) · 가정 16건 · `suseong_artpia_yongji`
- 대구콘서트하우스 챔버홀 (Daegu Concert House Chamber Hall) · 중구 — 좌석 244석(공식 248) · 가정 12건 · `daegu_concerthouse_chamber`
- 봉산문화회관 가온홀 · 중구 — 좌석 419석(공식 419) · 가정 10건 · `bongsan_gaon_hall`
- 봉산문화회관 스페이스라온 (Bongsan Cultural Center Space Raon) · 중구 — 좌석 80석(공식 80) · 가정 10건 · `bongsan_space_raon`

### 경북 (27곳)
- 경산시민회관 대강당 (Gyeongsan Civic Center Auditorium) · 경산시 — 좌석 732석(공식 732) · 가정 14건 · `gyeongsan_civic_grand`
- 경주예술의전당 원화홀 · 경주시 — 좌석 325석(공식 325) · 가정 14건 · `gyeongju_arts_wonhwa`
- 경주예술의전당 화랑홀 (Gyeongju Arts Center Hwarang Hall) · 경주시 — 좌석 1019석(공식 1019) · 가정 25건 · `gyeongju_arts_hwarang`
- 대가야문화누리 가야금홀 · 고령군 — 좌석 630석(공식 630) · 가정 29건 · `goryeong_gayageum_hall`
- 구미문화예술회관 소공연장 (Gumi Arts Center Small Hall) · 구미시 — 좌석 280석(공식 283) · 가정 6건 · `gumi_arts_small`
- 구미시문화예술회관 대공연장 (Gumi Arts Center Main Performance Hall) · 구미시 — 좌석 1183석(공식 1183) · 가정 27건 · `gumi_arts_grand`
- 김천문화예술회관 대공연장 · 김천시 — 좌석 835석(공식 835) · 가정 28건 · `gimcheon_arts_grand`
- 김천문화예술회관 소공연장 · 김천시 — 좌석 184석(공식 184) · 가정 29건 · `gimcheon_arts_small`
- 문경문화예술회관 대공연장 (Mungyeong Culture & Arts Center Grand Hall) · 문경시 — 좌석 724석(공식 724) · 가정 9건 · `mungyeong_arts_grand`
- 문경문화예술회관 문희아트홀 (Munhee Art Hall) · 문경시 — 좌석 313석(공식 313) · 가정 10건 · `mungyeong_munhee_hall`
- 상주문화회관 대공연장 (Sangju Culture Hall Grand Theater) · 상주시 — 좌석 512석(공식 512) · 가정 21건 · `sangju_culture_grand`
- 성주문화예술회관 대공연장 (Seongju Culture & Arts Center Main Hall) · 성주군 — 좌석 822석(공식 822) · 가정 19건 · `seongju_arts_grand`
- 경상북도 동락관 · 안동시 — 좌석 862석(공식 862) · 가정 53건 · `gb_dongrak_hall`
- 안동문화예술의전당 백조홀 (Andong Culture & Art Center Baekjo Hall) · 안동시 — 좌석 277석(공식 279) · 가정 4건 · `andong_arts_baekjo`
- 안동문화예술의전당 웅부홀 (Andong Culture & Arts Center Woongbu Hall) · 안동시 — 좌석 984석(공식 994) · 가정 20건 · `andong_arts_ungbu`
- 영덕무형문화재전수관 공연장 (Yeongdeok Intangible Cultural Heritage Training Center) · 영덕군 — 좌석 154석(공식 154) · 가정 5건 · `yeongdeok_intangible_center`
- 예주문화예술회관 (Yeongdeok YEJU Culture Art Center) · 영덕군 — 좌석 618석(공식 618) · 가정 8건 · `yeongdeok_yeju_arts`
- 영주문화예술회관 까치홀(대공연장) (Yeongju Culture & Arts Center Kkachi Hall) · 영주시 — 좌석 492석(공식 498) · 가정 28건 · `yeongju_arts_grand`
- 영천시민회관 스타홀 (Yeongcheon Citizen Hall Star Hall) · 영천시 — 좌석 791석(공식 791) · 가정 8건 · `yeongcheon_starhall`
- 예천군문화회관 공연장 (Yecheon-gun Culture Center) · 예천군 — 좌석 711석(공식 711) · 가정 17건 · `yecheon_culture_hall`
- 울릉한마음회관 공연장 (Ulleung Harmony Assembly Hall Theater) · 울릉군 — 좌석 425석(공식 425) · 가정 11건 · `ulleung_hanmaum_hall`
- 울진문화예술회관 (Uljin Culture & Arts Center) · 울진군 — 좌석 492석(공식 492) · 가정 10건 · `uljin_arts_hall`
- 의성문화회관 문소홀 (Uiseong Cultural Center Munso Hall) · 의성군 — 좌석 992석(공식 998) · 가정 22건 · `uiseong_munso_hall`
- 청송문화예술회관 대공연장 (Cheongsong Art & Culture Center Grand Hall) · 청송군 — 좌석 431석(공식 425) · 가정 6건 · `cheongsong_arts_grand`
- 칠곡군교육문화회관 대공연장 (Chilgok Educational & Cultural Center Grand Hall) · 칠곡군 — 좌석 718석(공식 718) · 가정 22건 · `chilgok_edu_grand`
- 대잠홀 (Daejam Hall) · 포항시 남구 — 좌석 597석(공식 597) · 가정 12건 · `pohang_daejam_hall`
- 포항문화예술회관 대공연장 (Pohang Culture and Arts Center Main Hall) · 포항시 북구 — 좌석 973석(공식 973) · 가정 16건 · `pohang_arts_grand`

### 부산 (31곳)
- 낙동아트센터 앙상블극장 · 강서구 — 좌석 280석(공식 280) · 가정 8건 · `nakdong_ensemble`
- 낙동아트센터 콘서트홀 · 강서구 — 좌석 974석(공식 974) · 가정 24건 · `nakdong_concert`
- 금정문화회관 금빛누리홀 (대공연장) · 금정구 — 좌석 874석(공식 880) · 가정 24건 · `geumjeong_geumbit`
- 금정문화회관 은빛샘홀 (소공연장) · 금정구 — 좌석 389석(공식 394) · 가정 22건 · `geumjeong_eunbit`
- 정관에듀파크 소학대홀 · 기장군 — 좌석 618석(공식 626) · 가정 15건 · `jeonggwan_sohakdae`
- 드림씨어터 (Dream Theatre Busan) · 남구 — 좌석 1699석(공식 1727) · 가정 13건 · `dream_theatre_busan`
- 부산문화회관 대극장 · 남구 — 좌석 1403석(공식 1417) · 가정 9건 · `bscc_grand`
- 부산문화회관 사랑채극장 (Sarangche Theater, Busan Cultural Center) · 남구 — 좌석 308석(공식 312) · 가정 14건 · `bscc_sarangchae`
- 부산문화회관 중극장 (Busan Cultural Center Medium Theater) · 남구 — 좌석 775석(공식 783) · 가정 19건 · `bscc_mid`
- 부산문화회관 챔버홀 (Busan Cultural Center Chamber Hall) · 남구 — 좌석 410석(공식 410) · 가정 11건 · `bscc_chamber`
- 부산예술회관 공연장 · 남구 — 좌석 295석(공식 295) · 가정 27건 · `bsart_hall`
- 부산시민회관 대극장 (Busan Citizen's Hall Grand Theater) · 동구 — 좌석 1606석(공식 1624) · 가정 20건 · `busan_citizen_grand`
- 부산시민회관 소극장 (Busan Citizen's Hall Little Theater) · 동구 — 좌석 389석(공식 395) · 가정 18건 · `busan_citizen_small`
- 동래문화회관 대극장 · 동래구 — 좌석 505석(공식 505) · 가정 7건 · `dongnae_grand`
- 동래문화회관 소극장 · 동래구 — 좌석 150석(공식 150) · 가정 28건 · `dongnae_small`
- 국립부산국악원 연악당 (National Gugak Center Busan, Yeonakdang) · 부산진구 — 좌석 678석(공식 686) · 가정 23건 · `gugak_busan_yeonak`
- 국립부산국악원 예지당 (National Gugak Center Busan, Yejidang) · 부산진구 — 좌석 273석(공식 276) · 가정 15건 · `gugak_busan_yeji`
- 부산광역시교육청학생예술문화회관 대극장 (Busan Education Arts and Culture Center for Students, Grand Theater) · 북구 — 좌석 989석(공식 999) · 가정 22건 · `busan_edu_student_grand`
- 부산북구문화예술회관 공연장 · 북구 — 좌석 341석(공식 341) · 가정 17건 · `busan_bukgu_art`
- 부산학생예술문화회관 소극장 · 북구 — 좌석 132석(공식 132) · 가정 23건 · `busan_edu_student_small`
- 을숙도문화회관 대공연장 · 사하구 — 좌석 709석(공식 709) · 가정 33건 · `eulsukdo_grand`
- 을숙도문화회관 소공연장 · 사하구 — 좌석 208석(공식 208) · 가정 10건 · `eulsukdo_small`
- F1963 석천홀 · 수영구 — 좌석 450석(공식 450) · 가정 4건 · `f1963_seokcheon`
- 영도문화예술회관 봉래홀 · 영도구 — 좌석 422석(공식 428) · 가정 15건 · `yeongdo_bongnae`
- 영도문화예술회관 절영홀 · 영도구 — 좌석 151석(공식 153) · 가정 9건 · `yeongdo_jeolyeong`
- 민주공원 소극장(작은방) · 중구 — 좌석 116석(공식 116) · 가정 15건 · `demopark_small`
- 민주공원 중극장(큰방) · 중구 — 좌석 416석(공식 416) · 가정 14건 · `demopark_hall`
- 소향씨어터 우리은행홀 · 해운대구 — 좌석 1134석(공식 1134) · 가정 62건 · `sohyang_theater`
- 영화의전당 하늘연극장 (Busan Cinema Center Haneulyeon Theater) · 해운대구 — 좌석 833석(공식 841) · 가정 18건 · `dureraum_haneul`
- 해운대문화회관 고운홀 (Haeundae Cultural Center, Goun Hall) · 해운대구 — 좌석 130석(공식 130) · 가정 13건 · `haeundae_cc_goun`
- 해운대문화회관 해운홀 (Haeundae Cultural Center, Haeun Hall) · 해운대구 — 좌석 453석(공식 458) · 가정 27건 · `haeundae_cc_haeun`

### 울산 (9곳)
- 울산문화예술회관 대공연장 (Ulsan Culture & Arts Center Grand Hall) · 남구 — 좌석 1499석(공식 1499) · 가정 21건 · `ulsan_cac_grand`
- 울산문화예술회관 소공연장 (Ulsan Culture & Arts Center Little Hall) · 남구 — 좌석 472석(공식 476) · 가정 15건 · `ulsan_cac_small`
- HD아트센터 대공연장 · 동구 — 좌석 964석(공식 964) · 가정 58건 · `hd_artscenter_grand`
- HD아트센터 소공연장 · 동구 — 좌석 216석(공식 218) · 가정 16건 · `hd_artscenter_small`
- 울산북구문화예술회관 공연장 · 북구 — 좌석 445석(공식 453) · 가정 29건 · `ulsan_bukgu_art`
- 서울주문화센터 공연장 (WUCC Concert Hall) · 울주군 — 좌석 322석(공식 326) · 가정 16건 · `seoulju_cc_hall`
- 울주문화예술회관 공연장 · 울주군 — 좌석 342석(공식 342) · 가정 32건 · `ulju_arts`
- 울산광역시학생교육문화회관 소원홀(대공연장) · 중구 — 좌석 701석(공식 711) · 가정 6건 · `ulsan_student_edu_grand`
- 울산중구문화의전당 함월홀 · 중구 — 좌석 494석(공식 499) · 가정 13건 · `ulsan_junggu_hamwol`

### 경남 (28곳)
- 거제문화예술회관 대극장 (Geoje Arts Center Grand Theater) · 거제시 — 좌석 1087석(공식 1087) · 가정 5건 · `geoje_arts_grand`
- 거제문화예술회관 소극장 (Geoje Arts Center Small Theater) · 거제시 — 좌석 418석(공식 418) · 가정 7건 · `geoje_arts_small`
- 거창문화센터 공연장 (Geochang Cultural Center Theater) · 거창군 — 좌석 700석(공식 700) · 가정 11건 · `geochang_culture`
- 김해문화의전당 누리홀 (Gimhae Nuri Hall) · 김해시 — 좌석 519석(공식 525) · 가정 10건 · `gimhae_nuri`
- 김해문화의전당 마루홀 (Gimhae Arts and Sports Center Maru Hall) · 김해시 — 좌석 1342석(공식 1342) · 가정 11건 · `gimhae_maru`
- 김해서부문화센터 하늬홀 (West Gimhae Culture Center Hanui Hall) · 김해시 — 좌석 649석(공식 649) · 가정 7건 · `gimhae_west_haneui`
- 밀양아리랑아트센터 대공연장 (Miryang Arirang Art Center Grand) · 밀양시 — 좌석 765석(공식 765) · 가정 62건 · `miryang_arirang_grand`
- 밀양아리랑아트센터 소공연장 (Miryang Arirang Art Center Small) · 밀양시 — 좌석 236석(공식 236) · 가정 28건 · `miryang_arirang_small`
- 사천시문화예술회관 대공연장 (Sacheon City Culture & Art Center Grand Hall) · 사천시 — 좌석 814석(공식 814) · 가정 18건 · `sacheon_arts_grand`
- 산청문화예술회관 대공연장 · 산청군 — 좌석 492석(공식 492) · 가정 52건 · `sancheong_arts_grand`
- 양산문화예술회관 대공연장 · 양산시 — 좌석 788석(공식 788) · 가정 14건 · `yangsan_arts_grand`
- 양산문화예술회관 소공연장 · 양산시 — 좌석 162석(공식 162) · 가정 22건 · `yangsan_arts_small`
- 의령군민문화회관 공연장 (Uiryeong Cultural Center Performance Hall) · 의령군 — 좌석 354석(공식 354) · 가정 9건 · `uiryeong_civic`
- 경남문화예술회관 대공연장 (Gyeongnam Culture & Art Center Grand Hall) · 진주시 — 좌석 1528석(공식 1528) · 가정 13건 · `gnac_grand`
- 창녕문화예술회관 대공연장 (Changnyeong Culture & Arts Center Grand Theater) · 창녕군 — 좌석 490석(공식 490) · 가정 15건 · `changnyeong_arts_grand`
- 진해문화센터 공연장 (Jinhae Culture Center Theater) · 창원시 — 좌석 388석(공식 388) · 가정 9건 · `jinhae_culture`
- 3·15아트센터 대극장 (3·15 Art Center Grand Theater) · 창원시 마산회원구 — 좌석 1162석(공식 1182) · 가정 16건 · `changwon_315_grand`
- 3·15아트센터 소극장 (3·15 Art Center Small Theater) · 창원시 마산회원구 — 좌석 455석(공식 455) · 가정 38건 · `changwon_315_small`
- 성산아트홀 대극장 (Seongsan Art Hall Grand Theater) · 창원시 성산구 — 좌석 1630석(공식 1630) · 가정 21건 · `changwon_seongsan_grand`
- 성산아트홀 소극장 (Seongsan Art Hall Small Theater) · 창원시 성산구 — 좌석 510석(공식 510) · 가정 16건 · `changwon_seongsan_small`
- 진해아트홀 공연장 (Jinhae Arts Hall) · 창원시 진해구 — 좌석 590석(공식 590) · 가정 10건 · `jinhae_arthall`
- 통영국제음악당 블랙박스 (TIMF Black Box) · 통영시 — 좌석 254석(공식 254) · 가정 6건 · `tongyeong_timf_blackbox`
- 통영국제음악당 콘서트홀 (TIMF Concert Hall) · 통영시 — 좌석 1309석(공식 1309) · 가정 10건 · `tongyeong_timf_concert`
- 통영시민문화회관 대극장 · 통영시 — 좌석 868석(공식 868) · 가정 11건 · `tongyeong_civic_grand`
- 통영시민문화회관 소극장 · 통영시 — 좌석 290석(공식 290) · 가정 11건 · `tongyeong_civic_small`
- 함안문화예술회관 대공연장 (Haman Culture & Art Center Main Hall) · 함안군 — 좌석 504석(공식 504) · 가정 10건 · `haman_arts_grand`
- 함양문화예술회관 대공연장 (Hamyang Culture & Arts Center Great Theater) · 함양군 — 좌석 480석(공식 480) · 가정 21건 · `hamyang_arts_grand`
- 합천군문화예술회관 공연장 (Hapcheon Culture & Arts Center Theatre) · 합천군 — 좌석 340석(공식 340) · 가정 9건 · `hapcheon_arts`


## ⚠️ 고지
- 모델은 **실측이 아니다.** 공개 자료로 만든 추정 모델이며, 화면의 **(가정)·\*** 는 출처 없는 추정치다.
- 대관 결정 전 반드시 극장 대관·기술 담당에게 최신 도면·장비 목록을 받아 확인할 것.
- 극장 이름·자료의 권리는 각 극장에 있다. 이 도구는 비공식이며 극장과 무관하다.

## 출처·라이선스
- **코드**(index.html 등): MIT — `LICENSE`
- **직접 만든 모델·극장 모델·그림**: CC BY 4.0 — `LICENSE-ASSETS.md`. **AI로 만든 에셋은 예외**(아래 표시한 것): 이 앱과 함께 쓰는 것만 허용, AI 학습에 쓰기 금지
- 텍스처: Poly Haven·ambientCG — CC0 (`textures/CREDITS.md`). **예외: CGV 6관 모델 내장 이미지는 제작자가 Higgsfield 로 생성한 AI 이미지, 좌석은 Meshy 생성 메시 (CC0 아님)**
- 국악기·오브제 모델: 직접 제작(블렌더). **탈 3종·어·나각 모델과 병풍(글씨 제외)·북 용 그림은 AI 생성(Higgsfield) — 실존 유물의 복제가 아님, CC0 아님**
- 공연자 모델 5종: **AI 생성(참고 그림 Higgsfield, 입체 Meshy) 뒤 블렌더에서 뼈대 작업 — 실존 인물이 아님, CC0 아님.** 복색 세부와 장단 움직임은 가정
- 3D 라이브러리: three.js r160 (MIT, `vendor/three/LICENSE`) — 묶음에 포함, 인터넷 없이 동작
- 극장 자료: 각 극장 공식 기술자료·도면(대관 안내 공개본), 공식 사진 — `venues/<극장>/조사.md` 에 항목별 출처
- 품질 기준·검증 기록은 공개 저장소에 넣지 않았다(내부 작업 문서)
