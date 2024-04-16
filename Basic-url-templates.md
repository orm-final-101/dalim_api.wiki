
App | Method | URL | Description | Request | Response | 상태 | 권한
-- | -- | -- | -- | -- | -- | -- | --
races | GET | /races/ | 대회 목록 조회: race_status 와 해당 키워드가 포함된 title, description이 있는 목록 표시 | /races/?race_status=0&search=”keyword“   (race_status & search로 필터링) | [{"id": 1, "title": "양천구마라톤","reg_status": "접수중","d_day":12,"location": "서울 양천운동장","start_date": “2024/05/30”,"end_date": “2024/05/31”,"reg_start_date": “2024/04/15”,"reg_end_date": “2024/05/27”,”courses”: ["full", "half", "5km", "3km"], "thumbnail_image": "이미지 path", "is_favorite": false,}] | 완료 | ALL
  | | | |   |  | | 
