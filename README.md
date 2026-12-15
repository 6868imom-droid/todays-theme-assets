# todays-theme-assets

`@todays_theme.kr` 인스타그램 카드뉴스·릴스 자산의 **공개 호스팅** 저장소입니다.
인스타그램·스레드 Graph API 는 파일을 직접 받지 않고 **공개 HTTPS 주소에서 스스로 내려받기** 때문에,
발행 직전 자산을 이 저장소에 올리고 `raw.githubusercontent.com` 주소를 넘깁니다.

- 올리는 쪽: `work/meta_automation/publish_meta.py --github-repo 6868imom-droid/todays-theme-assets`
  (평일 20:30 장마감 루틴의 `run_daily.sh` 가 자동으로 호출)
- 경로: `meta/<날짜>/insta_<날짜>_card_1~6.jpg`, `meta/<날짜>/insta_<날짜>_reels.mp4`
- 주소: `https://raw.githubusercontent.com/6868imom-droid/todays-theme-assets/main/meta/<날짜>/<파일명>`
- 보관: **60일**이 지난 날짜 폴더는 다음 업로드 때 자동 삭제됩니다(원본은 작업 PC의 `downloads/`·`build/` 에 남습니다).
- 이 저장소의 파일은 이미 인스타그램·스레드에 공개 게시된 내용의 원본입니다. 직접 편집하지 마세요.
