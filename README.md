# 학과도감 쓰레드 카드 이미지

쓰레드 공식 API는 이미지 글을 올릴 때 **누구나 열 수 있는 이미지 주소**가 필요합니다.
그래서 카드 이미지만 이 저장소에 따로 모아 둡니다. 토큰·게시 대기열·통계는 비공개 저장소 `hakgwa-dogam-threads`에 있고, 여기에는 이미 쓰레드에 공개될 카드 그림만 있습니다.

- 주소 형식: `https://raw.githubusercontent.com/dodreamsong1979-bot/hakgwa-dogam-cards/main/cards/card_<편번호>.png`
- 만드는 법: `hakgwa-dogam-threads` 저장소에서 `python3 tools/cards.py <폴더> <편번호>` 후 `cards/`에 복사
- 이 저장소가 **공개(Public)** 여야 쓰레드가 이미지를 가져갈 수 있습니다. 비공개면 게시 코드가 자동으로 글만 올립니다.
