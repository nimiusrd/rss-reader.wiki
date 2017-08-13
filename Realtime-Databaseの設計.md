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
配列だと構造をフラットにするときに都合が悪い．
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
https://firebase.google.com/docs/database/web/structure-data にしたがって機械的にフラットする．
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
      },
      "items": {
        "piyo": {
          "title": "string",
          "url": "string",
          "description": "string",
          "preference": "number"
        }
      }
    }
  }
}
```
インデントレベル:5になった．

# より良い構造にする

## `/feeds/:feedid/items`の分離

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
      },
      "items": {
        "piyo": true
      }
    }
  },
  "items": {
    "hoge": {
      "fuga": {
        "piyo": {
          "title": "string",
          "url": "string",
          "description": "string",
          "preference": "number",
          "users": {
            "hoge": true
          },
          "feeds": {
            "fuga": true
          }
        }
      }
    }
  }
}
```
インデントレベル:6になった．

## `/items/:userid/:feedid/:itemid/preference`の分離
`/items/:userid/:feedid/:itemid/preference`はユーザーに依存するが，その他の部分はしていないので分離するとネストが一つ減る．
すなわち，`/items/:userid/:feedid/:itemid/`から``/items/:feedid/:itemid/`にできる．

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
      },
      "items": {
        "piyo": true
      }
    }
  },
  "items": {
    "fuga": {
      "piyo": {
        "title": "string",
        "url": "string",
        "description": "string",
        "users": {
          "hoge": true
        },
        "feeds": {
          "fuga": true
        }
      }
    }
  },
  "preferences": {
    "hoge": {
      "fuga": {
        "piyo": {
          "value": "number",
          "users": {
            "hoge": true
          },
          "feeds": {
            "fuga": true
          },
          "items": {
            "piyo": true
          }
        }
      }
    }
  }
}
```
インデントレベル:5になった．
