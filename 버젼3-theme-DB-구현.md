#  custom theme
## 커스텀 테마 생성 페이지 
- API request body
- (POST) /custom-theme
```js
{
  themeTitle: '커스텀 타이틀 01',
  playlist:[
    {
      trackName: 'on the ground',
      artistName: '로제',
      videoId: 'vxFQEwPjrZg', 
    },{
    // 다른 트랙..
    }
  ]
}
```

## db에 저장할 때..
### custom-theme 스키마 예시
```js
{
  themeTitle: '커스텀 타이틀 01',
  playlist: [{
    objectId(),
    objectId(),
    // ...
    // { type: mongoose.Schema.Types.ObjectId, ref: 'Url' },
    // 다른 스키마의 object Id, ref는 `Url`
  }],
}
```

### 서버에서
- playlist의 노래들은 다 반복문을 이용하여 `url`로 따로 저장하기
- 생성한 `url` 들을 `theme schema`의 playlist에 바인딩하기
- `custom theme`을 DB에 저장

#### 노래 하나하나를 따로 Url로 저장하는 이유
- 각 노래마다 얼마나 맞췄고 얼마나 재생되었는지 바인딩해서 통계내고 그래프로 그리기 위해 (아주 먼 미래에...버젼4에서..)
- 그러기위해선 얼마나 맞췄는지 카운팅하는 DB 설계가 필요
