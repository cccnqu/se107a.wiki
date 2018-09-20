# Error

## 錯誤處理機制

避免： 使用 if 避開

捕獲: 

1. assert
2. throw + try catch

```js
throw Error('...')
...

try {
  ...
} catch {
  ...
}
```