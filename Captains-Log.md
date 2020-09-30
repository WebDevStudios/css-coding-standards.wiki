`@see` [#wdscodingstandards](https://twitter.com/hashtag/wdscodingstandards?src=hashtag_click&f=live) Follow along on Twitter.

---

## 09.30.2020

- Chat with Greg and Corey and found we needed to port over all the rules from our [stylelint based config)(https://github.com/WebDevStudios/css-coding-standards/blob/master/.sass-lint.yml) to a new stylelint config that is less-than-complete [on wd_s)(https://github.com/WebDevStudios/wd_s/blob/master/.stylelintrc.js)
- Found https://github.com/PhilippBaschke/convert-to-stylelint/blob/master/docs/conversion-tables/scss-lint.md but still need to hunt down a converter
- Started porting over some configs, first from [wd_s](https://github.com/WebDevStudios/css-coding-standards/blob/feature/stylelint/src/wd_s.js), then started porting [sasslint rules](https://github.com/WebDevStudios/css-coding-standards/blob/feature/stylelint/src/sass-lint-ports.js), and even some [generic ones](https://github.com/WebDevStudios/css-coding-standards/blob/feature/stylelint/src/rules.js)

It is going to take me some time to port these over...

Some bookmarks:
- [`1.0.1` of our sasslint configs](https://github.com/WebDevStudios/css-coding-standards/blob/1.0.1/.sass-lint.yml#L37)
- [sasslint rules](https://github.com/sasstools/sass-lint/tree/develop/docs/rules)
- [Conversions to stylelint](https://github.com/PhilippBaschke/convert-to-stylelint/blob/master/docs/conversion-tables/scss-lint.md)
- [Stylelint Rules](https://stylelint.io/user-guide/rules/list)
- [Current Rules ported over](https://github.com/WebDevStudios/css-coding-standards/tree/feature/stylelint/src)

---