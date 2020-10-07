`@see` [#wdscodingstandards](https://twitter.com/hashtag/wdscodingstandards?src=hashtag_click&f=live) Follow along on Twitter.

---

## 10.07.2020

- Created (based on a fork) [WebDevStudios/stylelint-no-debug](https://github.com/WebDevStudios/stylelint-no-debug) so we can have the no `@debug` rule
- I think I may be slowly moving away from [WebDevStudios/coding-standards-dev](https://github.com/WebDevStudios/coding-standards-dev) as I have learned a bit more about module development and I may not need a centralized system anymore (so expect this to get deprecated soon)
- Also moving away from using `npm version --no-git-tag` style and just letting `npm version MAJOR|MINOR|PATCH` do the work for me, so expect things to change there and documentation will need to be updated too!
- Installed our new no `@debug` rule on `css-coding-standards`
- Learning a TON about how to develop modules
- Port of a few more rules

## 10.05.2020

- Started porting more styles from sass-lint
- This is going to take a while, so far 45 minutes/1 hour on `no-color-literals`
- Started [PR](https://github.com/WebDevStudios/css-coding-standards/pull/9) so people can see work in progress
- Got `no-color-literals` ported, with variable assignment support and rgb support (found [sh-waqar/stylelint-declaration-use-variable](https://github.com/sh-waqar/stylelint-declaration-use-variable) which helped me with this as it was not a built-in with style-lint)

I am betting that a lot of these ports are going to require some plugins for help, and I am even anticipating having to write our own for some of these rules, which is going to bloat the overall effort a bit w/ time.

- Created a [todo](https://github.com/WebDevStudios/css-coding-standards/blob/feature/stylelint/sass-ports-todo.md) list to help me keep track of what is ported or not, will keep going on this...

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