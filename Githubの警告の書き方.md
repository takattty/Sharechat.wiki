# 一言でどうすればいいかを示す
```
Remediation
Upgrade jquery to version 3.5.0 or later. For example:

"dependencies": {
  "jquery": ">=3.5.0"
}
or…
"devDependencies": {
  "jquery": ">=3.5.0"
}
Always verify the validity and compatibility of suggestions with your codebase.
```

## 詳細


### こういう名前の警告
GHSA-gxr4-xjj5-5px2

### 影響度
moderate severity

### 脆弱性のあるバージョン提示
Vulnerable versions: >= 1.2, < 3.5.0

### パッチ後のバージョン提示
Patched version: 3.5.0

### どんな影響があるかの詳細
Impact
Passing HTML from untrusted sources - even after sanitizing it - to one of jQuery's DOM manipulation methods (i.e. .html(), .append(), and others) may execute untrusted code.

### この問題はどういう風に解決できたか
Patches
This problem is patched in jQuery 3.5.0.

### 回避策。つまりアップグレードせずに問題を回避する方法の提示
Workarounds
To workaround the issue without upgrading, adding the following to your code:

jQuery.htmlPrefilter = function( html ) {
	return html;
};
You need to use at least jQuery 1.12/2.2 or newer to be able to apply this workaround.

### 参照先
References
https://blog.jquery.com/2020/04/10/jquery-3-5-0-released/
https://jquery.com/upgrade-guide/3.5/

### 詳細
For more information
If you have any questions or comments about this advisory, search for a relevant issue in the jQuery repo. If you don't find an answer, open a new issue.


# まねしたい所
- ゴールが明確（最初でどうしたらいいかわかるし、どんな状態が解決出来た状態なのかがはっきりしている）
- どんな影響があるか具体的にわかる
- 参照先も提示している




