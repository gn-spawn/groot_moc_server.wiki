Welcome to the groot_moc_server wiki!

## Users
GET `/users`

```javascript
[{
  id: "1",
  user_id: "8a32cbd6-0",
  user_name: "tehu0",
  twitter_icon_url: "https://pbs.twimg.com/media/C8Qy-EtVwAEZqq6.jpg",
  other_account_urls: null,
  like_tags: [{id: 1, name: "ポケモン"}],
  hate_tags: [{id: 1, name: "テラスハウス"}],
}]
```
GET `/users/1` で個別のユーザー

エンドポイントまだ
- 

## Tags
`/tags`

```javascript
tags: [
      {
        id: 1,
        name: "ポケモン",
      },

      {
        id: 2,
        name: "映画"
      },
      {
        id: 3,
        name: "スポーツ"
      }
    ]
```

自分のユーザの好きな