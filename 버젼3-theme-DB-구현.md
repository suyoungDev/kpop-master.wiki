#  custom theme
## input body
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

## db에 올릴 때
### theme collections 예시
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