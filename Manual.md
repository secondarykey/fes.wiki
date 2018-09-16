## 最初のページ

起動して/manage/にアクセスすると、初期データを投入します。
サイトテンプレートに

```
<html>
  <head>
    <title>{{ .Site.Name }} {{ .Page.Name }}</title>
  </head>
  <body>
  {{ template "page_template" . }}
  </body>
</html>
```

ページテンプレートに

```
{{ .Page.Description }}
{{ html .PageData.Content }}
```

という簡易的なデータが登録されます。
最初のページデータもそれによって登録されている状態です。

## 最初のページ

表示するデータはPageになります。

/page/{id} によりアクセス可能です

## ファイルへのアクセス

登録されたファイル名がIDになりそのまま登録できます。
/file/{id} でファイル登録されたデータにアクセスできます。

