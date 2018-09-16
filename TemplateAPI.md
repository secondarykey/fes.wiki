テンプレート上でのAPIアクセスを紹介しておきます

## Xxxxx.Key.StringID

Xxxxx.Key.StringID でデータのIDを取得できます。

```
<a href="/page/{{ .Page.Key.StringID }}">このページ</a>
```

という風に行うと自分のページのリンクが作成できます。

## ページテンプレートの埋め込み

サイトテンプレート内で
```
{{ template "page_template" . }}
```
と記述するとそのページのテンプレートを読み込みます。
※現在テンプレートへの直接アクセスは行っていません。

## Xxxx.Name

設定しているサイトの名称が取得できます 

```
{{ .Site.Name }}
{{ .Page.Name }}
```

titleなどに使用するとよいでしょう。

## Xxxx.Description

```
{{ .Site.Description }}
{{ .Page.Description }}
```

サイトの説明文です。metaなどに埋め込みます

## 日付情報

記事などの日付を取得し、表示します。

```
{{ convertDate .Site.CreatedAt }}
{{ convertDate .Page.CreatedAt }}
{{ convertDate .Site.UpdatedAt }}
{{ convertDate .Page.UpdatedAt }}
```

データの作成日、更新日を設定できますが、
現在は日本の時刻、表記にしか対応していません。

## PageData.Content | html,plane

ページデータにアクセスするにはhtmlかplaneを前につけます 

```
{{ html .PageData.Content }} 
{{ plane .PageData.Content }} 
```

という風になります。
ページのコンテンツにタグを使っている場合はhtml、
単純にテキストとして扱いたい場合はplaneを指定します。

## File

ファイルデータへのアクセスは基本的にURLベースになります。
/file/{file id}
でアクセスでき、ファイルは登録時に名称を使用しているので

```
<img src="/file/logo.png">
```

という感じのアクセスになります。
ページに設定した画像はページのIDで保存しているので
```
<img src="/file/{{.Page.Key.StringID}}">
```
という感じでアクセスします。

## More

基本的なデータは上記でアクセス可能ですが、何個か特殊な処理があります。

### Children

そのページの子ページの情報にアクセスします リストでそのページの以下にアクセスしたい場合は

```
<ul>
{{ range .Children }}
   <li> <a href="{{.Dir}}{{.Key.StringID}}"> {{.Name}} </a> </li>
{{ end }}
</ul>
```

という風に行います。
range内ではページデータが取れているのでPageで説明のあったAPIが使用可能です。 
※[PageData]は使用できません

またリンクを書く時は{{.Dir}}を利用します。
Dirは「/page/」を返しますが、管理画面時に「/manage/page/view/」を返してくれるので、
「公開してないページ」をリンクで確認することができるようになります。

### list

```
{{ range list "page id" }} 
{{ end }}
```

Childrenは自分の子のページを取得しますが、listはページIDに対する子ページのリストを返します
例えば
「トップ(ID=AAA)」-「ニュース(ID=BBB)」-「ニュース一覧」
みたいな構成のページでトップにニュースの一覧を表示したい場合は
list "BBB"とするとニュース一覧が表示されます。
※現在は件数指定ができない

### Dir

Childrenでも書いていますが、Dirは公開ページと未公開ページ時に動的に変更してくれます。・

{{ range .Children }}
   <a href="{{$.Dir}}{{ .Key.StringID }}">Page</a>
{{ end }}

### Top

トップへのリンクページのURLを返します。
「/」でもOKですが、管理画面時に管理画面用のトップページにリンクしてくれます。

```
<a href="{{.Top}}">TOP</a>
```

### mark

```
{{mark}}
```

書き込むと管理用のページを見た場合、「秘」とマークが出るようになります。
まだEnableにしていないページや、Publishしてないページを確認することができます。