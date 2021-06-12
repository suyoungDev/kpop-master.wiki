#  custom theme
## 커스텀 테마 생성 페이지 
- API request body
- (POST) /custom-theme
```js
{
  themeTitle: '커스텀 타이틀 01',
  playlist:[{
    trackName: 'on the ground',
    artistName: '로제',
    videoId: 'vxFQEwPjrZg', 
  },{
    // 다른 트랙..
  }]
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
- playlist에 있는 애들은 다 `for...loop`로 `url`로 저장
- 생성하고 저장한 `url` 들을 `theme스키마`의 playlist에 바인딩하기
- 이후 그 생성한 `custom theme`을 db에 저장