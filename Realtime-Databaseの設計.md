# とりあえず適当に書く
```json
{
  "users": {
    "hoge": {
      "feeds": [
        {
          "title": "string",
          "url": "string",
          "items": [
            {
              "title": "string",
              "url": "string",
              "description": "string",
              "preference": "number"
            }
          ]
        },
      ],
    }
  }
}
```
インデントレベル:7になった

# 配列をマップにする

```json
{
  "users": {
    "hoge": {
      "feeds": {
        "fuga": {
          "title": "string",
          "url": "string",
          "items": {
            "piyo": {
              "title": "string",
              "url": "string",
              "description": "string",
              "preference": "number"
            }
          }
        },
      },
    }
  }
}
```
インデントレベル:7のまま


# フラットにする

```json
{
  "users": {
    "hoge": {
      "feeds": {
        "fuga": true
      }
    }
  },
  "feeds": {
    "fuga": {
      "title": "string",
      "url": "string",
      "users": {
        "hoge": true
      }
    }
  }
}
```
インデントレベル:4になった
