# voca-audio — 0505 VOCA 단어장 녹음 음원

0505.co.kr 단어장(home2 `voca0505_*.html`)이 쓰는 음원만 모아 둔 저장소. GitHub Pages로 공개된다.
주소: `https://nmyway77.github.io/voca-audio/audio/<파일>`

- 강마다 3개: `<책>_uNN_en.mp3`(영어 단어, Kokoro Heart) · `<책>_uNN_kr.mp3`(한국어 뜻, MeloTTS 한국어) · `<책>_uNN.json`(단어별 구간 초)
- 녹음은 seoro-audio2의 무료 녹음 Actions로 만들고, home2 `_seoro_tools/voca_rec.py attach`가 이 저장소 `audio/`에 넣는다.
- 단어장 쪽은 `window.VOCA_REC = {base, book, units}`로 녹음이 있는 강을 안다. 녹음 없는 강은 기기 음성.
