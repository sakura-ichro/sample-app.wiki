# 使用ライブラリ等

## Nuxt

https://ja.nuxtjs.org/

Vue.jsのフレームワーク   
SPAモードを利用しています

## vuex

https://vuex.vuejs.org/ja/

通常のmethodsとactionやmutationを区別するため   
upperCaseを使用しています

```
actions = {
  async LOAD_DATA({commit}) {
    let {data} await axios.get('/api/admin/xxx')
    commit('LOAD_DATA', data)
  },
}
```

## pug

https://pugjs.org/api/getting-started.html

```
<template lang='pug'>
.box
  .button(@click="saveForm()") 登録する
</template>
```

## sass

https://sass-lang.com/

:exclamation:  scssではありません sass記法を採用しています

```
<style lang='sass'>
.box
  margin: 10px
</style>
```

## cssフレームワーク

* https://bulma.io/
* https://wikiki.github.io/

## lodash

https://lodash.com/docs/

配列操作関連

## moment

https://momentjs.com/

日時制御

## sheets-api

https://developers.google.com/sheets/guides/concepts?hl=ja

Googleスプレッドシート

## Chart.js

https://www.chartjs.org/

## 命名ルール

変数名などにローマ字を利用する場合は   
外務省ヘボン式を利用します

https://tools.m-bsys.com/original_tooles/romaji.php