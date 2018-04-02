### RblProvider

#### Description

#### Syntax

#### Examples

#### Details

<details><summary>Version history</summary>

Implementation at: [src/operators/rbl.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/rbl.h) and [src/operators/rbl.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/rbl.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-03-09 | [0f361b7](https://github.com/SpiderLabs/ModSecurity/commit/0f361b70653c0f2a334c4e447803e530bb834c1d) | remotes/origin/v3/dev/fix-seccol_timeout_err_crs~2 | [@zimmerle](https://github.com/zimmerle) | Adds capture action to RBL |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-08-03 | [ca9cbf4](https://github.com/SpiderLabs/ModSecurity/commit/ca9cbf4ddc1de784c921eb3a8a06e6ef28c589b7) | tags/v3.0.0-rc1~28 | Victor Hora | Fix for @rbl operator to correctly recognize known supported RBL providers |
2017-07-29 | [53ff0e1](https://github.com/SpiderLabs/ModSecurity/commit/53ff0e1a57d5124e3a2c739ff50193902cbd0af2) | tags/v3.0.0-rc1~56 | Victor Hora | Adds initial support to SecHttpBlKey |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-12-28 | [88fb456](https://github.com/SpiderLabs/ModSecurity/commit/88fb456a16de5a811298edeb253c080fb4f0b274) | tags/v3.0.0-rc1~217 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Reduces the static analysis warnings |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-07 | [b48e4b3](https://github.com/SpiderLabs/ModSecurity/commit/b48e4b3a373c51df330c26bfb74eb1070719cec4) | tags/v3.0.0-rc1~293 | [@zimmerle](https://github.com/zimmerle) | refactoring: Moves Phases enum to outside ModSecurity class |
2016-10-05 | [c680ddf](https://github.com/SpiderLabs/ModSecurity/commit/c680ddf2cda4766df081fcf622f68ea9a6c0230f) | tags/v3.0.0-rc1~294 | [@zimmerle](https://github.com/zimmerle) | Refactoring on rulesProperties class |
2016-07-12 | [4078677](https://github.com/SpiderLabs/ModSecurity/commit/4078677b7fa1f6dbdbfd11faec5b18cf66b9b5e0) | tags/v3.0.0-rc1~331 | [@zimmerle](https://github.com/zimmerle) | Cosmetic changes: applies changes suggested by static analysis |
2016-03-18 | [c433910](https://github.com/SpiderLabs/ModSecurity/commit/c43391072c876d4b1cb30cdcfdddccf9dfcaf463) | tags/v3.0.0-rc1~463 | [@zimmerle](https://github.com/zimmerle) | Fix some issues reported by the static analysis |
2016-02-11 | [049e4eb](https://github.com/SpiderLabs/ModSecurity/commit/049e4eb69df4d3f7cd17d0a5c853b132b1e239bb) | tags/v3.0.0-rc1~484 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @rbl operator |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-18 | [ac10d88](https://github.com/SpiderLabs/ModSecurity/commit/ac10d8863cc29d16bbb84f27ba08edabaef64e71) | tags/v3.0.0-rc1~532 | [@zimmerle](https://github.com/zimmerle) | Changes the operator evaluate method to only support two arguments |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Regression Tests</summary>

</details>


#### Notes




### BeginsWith

#### Description

#### Syntax

#### Examples

#### Details

### Contains

#### Description

#### Syntax

#### Examples

#### Details

### ContainsWord

#### Description

#### Syntax

#### Examples

#### Details

select<details><summary>Version history</summary>

Implementation at: [src/operators/contains_word.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/contains_word.h) and [src/operators/contains_word.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/contains_word.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | remotes/origin/v3/dev/bb~21 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | tags/v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | tags/v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-08-10 | [64cbb15](https://github.com/SpiderLabs/ModSecurity/commit/64cbb15335f1b99126b7ed014384a3a688b708c1) | tags/v3.0.0-rc1~730 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @containsWord operator |
2015-08-02 | [2f4d469](https://github.com/SpiderLabs/ModSecurity/commit/2f4d4691c9d0f0561b2cab8744c17100a7f2ef1d) | tags/v3.0.0-rc1~774 | [@zimmerle](https://github.com/zimmerle) | Disables @containsWord operator to enable the libpcre migration |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 15 tests for this operator. Available at: [containsWord.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/containsWord.json)


_Showing the first 10 tests

| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | _null_ | True |
| _null_ | TestCase | False |
| TestCase | _null_ | True |
| abcdefghi | abc | False |
| abcdefghi | def | False |
| abcdefghi | ghi | False |
| abc def ghi | abc | True |
| abc def ghi | def | True |
| abc def ghi | ghi | True |
| abc\0def ghi | abc | True |
| abc\0def ghi | def | True |
</details>


<details><summary>Regression Tests</summary>

</details>


None<details><summary>Version history</summary>

Implementation at: [src/operators/contains_word.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/contains_word.h) and [src/operators/contains_word.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/contains_word.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | remotes/origin/v3/dev/bb~21 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | tags/v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | tags/v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-08-10 | [64cbb15](https://github.com/SpiderLabs/ModSecurity/commit/64cbb15335f1b99126b7ed014384a3a688b708c1) | tags/v3.0.0-rc1~730 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @containsWord operator |
2015-08-02 | [2f4d469](https://github.com/SpiderLabs/ModSecurity/commit/2f4d4691c9d0f0561b2cab8744c17100a7f2ef1d) | tags/v3.0.0-rc1~774 | [@zimmerle](https://github.com/zimmerle) | Disables @containsWord operator to enable the libpcre migration |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 15 tests for this operator. Available at: [containsWord.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/containsWord.json)


_Showing the first 10 tests

| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | _null_ | True |
| _null_ | TestCase | False |
| TestCase | _null_ | True |
| abcdefghi | abc | False |
| abcdefghi | def | False |
| abcdefghi | ghi | False |
| abc def ghi | abc | True |
| abc def ghi | def | True |
| abc def ghi | ghi | True |
| abc\0def ghi | abc | True |
| abc\0def ghi | def | True |
</details>


<details><summary>Regression Tests</summary>

</details>


### DetectSQLi

#### Description

#### Syntax

#### Examples

#### Details

### DetectXSS

#### Description

#### Syntax

#### Examples

#### Details

### EndsWith

#### Description

#### Syntax

#### Examples

#### Details

### Eq

#### Description

#### Syntax

#### Examples

#### Details

<details><summary>Version history</summary>

Implementation at: [src/operators/eq.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/eq.h) and [src/operators/eq.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/eq.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | remotes/origin/v3/dev/bb~21 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | tags/v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-08-10 | [f62e17c](https://github.com/SpiderLabs/ModSecurity/commit/f62e17c67c6afdbbd4b0eecbab2f440b67ecf719) | tags/v3.0.0-rc1~738 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @eq operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 13 tests for this operator. Available at: [eq.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/eq.json)


_Showing the first 10 tests

| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | 0 | True |
| _null_ | 5 | False |
| 0 | xxx | True |
| 5 | xxx | False |
| -1 | xxx | False |
| xxx | 0 | True |
| xxx | 5 | False |
| -5 | 0 | False |
| 0 | 0 | True |
| 5 | 0 | False |
| 0 | 5 | False |
</details>


<details><summary>Regression Tests</summary>

</details>


#### Notes




### FuzzyHash

#### Description

#### Syntax

#### Examples

#### Details

http://ssdeep.sourceforge.net/<details><summary>Version history</summary>

Implementation at: [src/operators/fuzzy_hash.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/fuzzy_hash.h) and [src/operators/fuzzy_hash.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/fuzzy_hash.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | remotes/origin/v3/dev/bb~21 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-12-05 | [e9f3312](https://github.com/SpiderLabs/ModSecurity/commit/e9f3312ea9f5ccc0fd1ad88b609b851924d9c6a3) | tags/v3.0.0~4 | Izik Abramov | fixed compilation error with disable_debug_log flag |
2017-11-14 | [9c0ed61](https://github.com/SpiderLabs/ModSecurity/commit/9c0ed6109d05287bb506c87d39114ea85a3079b1) | tags/v3.0.0~9 | [@zimmerle](https://github.com/zimmerle) | Fix assorted minor memory management issues |
2017-11-13 | [b7698d6](https://github.com/SpiderLabs/ModSecurity/commit/b7698d689947bcf3953e5b11c8fa7e9ff3f3e4b3) | tags/v3.0.0~10 | [@zimmerle](https://github.com/zimmerle) | Fix memory leak in @fuzzyHash |
2017-11-13 | [3fb71f3](https://github.com/SpiderLabs/ModSecurity/commit/3fb71f32d835480bad8a496c2ad422f6432b4ecc) | tags/v3.0.0~12 | [@zimmerle](https://github.com/zimmerle) | Coding style fixes |
2017-10-25 | [7622866](https://github.com/SpiderLabs/ModSecurity/commit/7622866f97befb54213e38c532676efa9c133dd8) | tags/v3.0.0~33 | [@zimmerle](https://github.com/zimmerle) | Adds support for @fuzzyHash |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-18 | [ac10d88](https://github.com/SpiderLabs/ModSecurity/commit/ac10d8863cc29d16bbb84f27ba08edabaef64e71) | tags/v3.0.0-rc1~532 | [@zimmerle](https://github.com/zimmerle) | Changes the operator evaluate method to only support two arguments |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | tags/v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Regression Tests</summary>

</details>


### Ge

#### Description

#### Syntax

#### Examples

#### Details

<details><summary>Version history</summary>

Implementation at: [src/operators/ge.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ge.h) and [src/operators/ge.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ge.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | remotes/origin/v3/dev/bb~21 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-20 | [90c74be](https://github.com/SpiderLabs/ModSecurity/commit/90c74beca1544dc7c3b0364f9f078b4bd767d01b) | tags/v3.0.0-rc1~599 | [@zimmerle](https://github.com/zimmerle) | Fix the init method signature in some operators |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | tags/v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-07-27 | [35901c1](https://github.com/SpiderLabs/ModSecurity/commit/35901c1ebedbe228e5fe21cfd7e69ba36b8e9870) | tags/v3.0.0-rc1~786 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator ge |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 12 tests for this operator. Available at: [ge.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/ge.json)


_Showing the first 10 tests

| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | 0 | True |
| _null_ | 5 | False |
| 5 | xxx | True |
| -1 | xxx | False |
| xxx | 0 | True |
| xxx | 5 | False |
| -5 | 0 | False |
| 0 | 0 | True |
| 5 | 0 | True |
| 0 | 5 | False |
| 5 | 5 | True |
</details>


<details><summary>Regression Tests</summary>

</details>


#### Notes




### GeoLookup

#### Description

#### Syntax

#### Examples

#### Details

### GsbLookup

#### Description

#### Syntax

#### Examples

 - http://www.google.com/safebrowsing/diagnostic?site=%{tx.0}'


#### Details

### Gt

#### Description

#### Syntax

#### Examples

#### Details

<details><summary>Version history</summary>

Implementation at: [src/operators/gt.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/gt.h) and [src/operators/gt.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/gt.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | remotes/origin/v3/dev/bb~21 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | tags/v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-07-27 | [235bf9c](https://github.com/SpiderLabs/ModSecurity/commit/235bf9c0108621109379fc53ecc476ebaab7c1cd) | tags/v3.0.0-rc1~784 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator gt |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 12 tests for this operator. Available at: [gt.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/gt.json)


_Showing the first 10 tests

| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | 0 | False |
| _null_ | 5 | False |
| 5 | xxx | True |
| -1 | xxx | False |
| xxx | -1 | True |
| xxx | 5 | False |
| -5 | 0 | False |
| 0 | 0 | False |
| 5 | 0 | True |
| 0 | 5 | False |
| 5 | 5 | False |
</details>


<details><summary>Regression Tests</summary>

</details>


#### Notes




### InspectFile

#### Description

#### Syntax

#### Examples

#### Details

### IpMatch

#### Description




&#x2718; Does not macro expansion


#### Syntax

#### Examples

#### Details

### IpMatchFromFile

#### Description




&#x2718; Does not macro expansion


#### Syntax

#### Examples

#### Details

<details><summary>Version history</summary>

Implementation at: [src/operators/ip_match_from_file.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ip_match_from_file.h) and [src/operators/ip_match_from_file.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ip_match_from_file.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-02-26 | [dca6423](https://github.com/SpiderLabs/ModSecurity/commit/dca642369ea007ebe256675e7cf056cc73c9398c) | remotes/origin/v3/dev/bb~1 | [@zimmerle](https://github.com/zimmerle) | Fix on top of #1677 |
2018-02-22 | [e3b6b4c](https://github.com/SpiderLabs/ModSecurity/commit/e3b6b4ccff5b4388bde4485049af382a21d4cbb8) | remotes/origin/v3/dev/bb~12 | [@zimmerle](https://github.com/zimmerle) | Fix resource load on ip match from file |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | tags/v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [a88dc8e](https://github.com/SpiderLabs/ModSecurity/commit/a88dc8efa9160654b3f98fe719eb1b58f5ec1e0c) | tags/v3.0.0-rc1~174 | [@zimmerle](https://github.com/zimmerle) | Changes the check script to detect segfaults |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | tags/v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-06 | [e54ef72](https://github.com/SpiderLabs/ModSecurity/commit/e54ef72051866ef56d53666df5693df7501c1bc0) | tags/v3.0.0-rc1~613 | [@zimmerle](https://github.com/zimmerle) | Looks for external resources in the same path of the rule |
2015-08-03 | [774d897](https://github.com/SpiderLabs/ModSecurity/commit/774d897351f24062712f89c046909755c8de1f6c) | tags/v3.0.0-rc1~769 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator @ipMatchFromFile and @ipMatchF |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Regression Tests</summary>

</details>


#### Notes




### Le

#### Description

#### Syntax

#### Examples

#### Details

<details><summary>Version history</summary>

Implementation at: [src/operators/le.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/le.h) and [src/operators/le.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/le.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | remotes/origin/v3/dev/bb~21 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | tags/v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-07-27 | [7b45542](https://github.com/SpiderLabs/ModSecurity/commit/7b4554216e95191e52f2a2a527450088dcd9e8d0) | tags/v3.0.0-rc1~782 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator le |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 12 tests for this operator. Available at: [le.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/le.json)


_Showing the first 10 tests

| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | 0 | True |
| _null_ | 5 | True |
| 5 | xxx | False |
| -1 | xxx | True |
| xxx | 0 | True |
| xxx | 5 | True |
| -5 | 0 | True |
| 0 | 0 | True |
| 5 | 0 | False |
| 0 | 5 | True |
| 5 | 5 | True |
</details>


<details><summary>Regression Tests</summary>

</details>


#### Notes




### Lt

#### Description

#### Syntax

#### Examples

#### Details

<details><summary>Version history</summary>

Implementation at: [src/operators/lt.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/lt.h) and [src/operators/lt.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/lt.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | remotes/origin/v3/dev/bb~21 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | tags/v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-07-27 | [606f03b](https://github.com/SpiderLabs/ModSecurity/commit/606f03be4373a70e3ece5bbb0c465a4bb49202b3) | tags/v3.0.0-rc1~783 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator gt |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 12 tests for this operator. Available at: [lt.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/lt.json)


_Showing the first 10 tests

| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | 0 | False |
| _null_ | 5 | True |
| 5 | xxx | False |
| -1 | xxx | True |
| xxx | -1 | False |
| xxx | 5 | True |
| -5 | 0 | True |
| 0 | 0 | False |
| 5 | 0 | False |
| 0 | 5 | True |
| 5 | 5 | False |
</details>


<details><summary>Regression Tests</summary>

</details>


#### Notes




### NoMatch

#### Description

#### Syntax

```
```

#### Examples

#### Details

### PmFromFile

#### Description

#### Syntax

#### Examples

#### Details

<details><summary>Version history</summary>

Implementation at: [src/operators/pm_from_file.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/pm_from_file.h) and [src/operators/pm_from_file.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/pm_from_file.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-09-07 | [1c91e80](https://github.com/SpiderLabs/ModSecurity/commit/1c91e807778f826b20d45abcef9a204e8f313d01) | tags/v3.0.0~66 | [@zimmerle](https://github.com/zimmerle) | Extends acmp_prepare to pm_from_file |
2017-05-02 | [c97db2f](https://github.com/SpiderLabs/ModSecurity/commit/c97db2f36191371a1d9ce69a18385a12fcfcf2a4) | tags/v3.0.0-rc1~109 | [@zimmerle](https://github.com/zimmerle) | Adds verbose message when a resource is not found. |
2017-01-19 | [a88dc8e](https://github.com/SpiderLabs/ModSecurity/commit/a88dc8efa9160654b3f98fe719eb1b58f5ec1e0c) | tags/v3.0.0-rc1~174 | [@zimmerle](https://github.com/zimmerle) | Changes the check script to detect segfaults |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [424418f](https://github.com/SpiderLabs/ModSecurity/commit/424418f54b540d90821947d90665786725608035) | tags/v3.0.0-rc1~263 | [@zimmerle](https://github.com/zimmerle) | Renames msc_system.[h|cc] to system.[h|cc] |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-11-03 | [507ec44](https://github.com/SpiderLabs/ModSecurity/commit/507ec44cc2b4366a7ab4107ec9b15eb74416abd1) | tags/v3.0.0-rc1~269 | [@zimmerle](https://github.com/zimmerle) | Refactoring on `utils.cc' and adjacents |
2016-11-03 | [f1e742c](https://github.com/SpiderLabs/ModSecurity/commit/f1e742c159b7bfd05a1319a9579a428c62364310) | tags/v3.0.0-rc1~272 | [@zimmerle](https://github.com/zimmerle) | Moves system related functions from `utils' to `utils/system' |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-07-12 | [4cf6c71](https://github.com/SpiderLabs/ModSecurity/commit/4cf6c714ac40b8ef70931bb6ad9f079c1349ad94) | tags/v3.0.0-rc1~328 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | tags/v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-30 | [48704c2](https://github.com/SpiderLabs/ModSecurity/commit/48704c27a9016bbc9b2e72034782fc13ace2c58a) | tags/v3.0.0-rc1~572 | [@zimmerle](https://github.com/zimmerle) | Removes some memory leaks |
2015-10-06 | [e54ef72](https://github.com/SpiderLabs/ModSecurity/commit/e54ef72051866ef56d53666df5693df7501c1bc0) | tags/v3.0.0-rc1~613 | [@zimmerle](https://github.com/zimmerle) | Looks for external resources in the same path of the rule |
2015-08-04 | [0720fd4](https://github.com/SpiderLabs/ModSecurity/commit/0720fd4790de924ea20d28dfd076590ed54940c6) | tags/v3.0.0-rc1~765 | [@zimmerle](https://github.com/zimmerle) | Adds operator @pmFromFile and @pmF |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 6 tests for this operator. Available at: [pmFromFile.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/pmFromFile.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
| xxxyyyzzz | test-cases/secrules-language-tests/operators/op/pmFromFile-01.dat | False |
| defxxxyyy | test-cases/secrules-language-tests/operators/op/pmFromFile-01.dat | True |
| xxxdefyyy | test-cases/secrules-language-tests/operators/op/pmFromFile-01.dat | True |
| xxxyyydef | test-cases/secrules-language-tests/operators/op/pmFromFile-01.dat | True |
| xxx yyy zzz | test-cases/secrules-language-tests/operators/op/pmFromFile-01.dat | True |
| xxx yyy | test-cases/secrules-language-tests/operators/op/pmFromFile-01.dat | False |
</details>


<details><summary>Regression Tests</summary>

</details>


#### Notes




### Rx

#### Description

#### Syntax

#### Examples

#### Details

http://www.pcre.org<details><summary>Version history</summary>

Implementation at: [src/operators/rx.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/rx.h) and [src/operators/rx.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/rx.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-03-01 | [450c966](https://github.com/SpiderLabs/ModSecurity/commit/450c966da0d03daa077a2198f16514ec7fb3a2f4) | remotes/origin/v3/dev/fix-seccol_timeout_err_crs~10 | [@zimmerle](https://github.com/zimmerle) | Fix a set of compilation warnings |
2018-02-02 | [de7c5c8](https://github.com/SpiderLabs/ModSecurity/commit/de7c5c89bb20e366b624c21b8fc66adf0301974a) | remotes/origin/v3/dev/bb~19 | [@zimmerle](https://github.com/zimmerle) | Using shared var for variables names |
2018-01-28 | [6f7fdd9](https://github.com/SpiderLabs/ModSecurity/commit/6f7fdd9493428d68403c8f599948d1a4c75262ea) | remotes/origin/v3/dev/bb~20 | [@zimmerle](https://github.com/zimmerle) | Using direct variable access instead m_collections |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | remotes/origin/v3/dev/bb~21 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2018-01-02 | [768a76a](https://github.com/SpiderLabs/ModSecurity/commit/768a76a61ee39df59dca13395829e2d411e91ff3) | remotes/origin/v3/dev/bb~33 | [@zimmerle](https://github.com/zimmerle) | perf. improvement/rx: Only compute dynamic regex in case of macro |
2017-10-06 | [fa7973a](https://github.com/SpiderLabs/ModSecurity/commit/fa7973a4ef99b0d91122d16ffee51744288d037f) | tags/v3.0.0~54 | [@zimmerle](https://github.com/zimmerle) | Removes a regex optimization added at #1536 |
2017-08-17 | [a760302](https://github.com/SpiderLabs/ModSecurity/commit/a76030256ea914ca7bedf1a6636b4a3e3afa8713) | tags/v3.0.0~57 | asterite | support macro expansion in @rx |
2017-08-03 | [3a048ee](https://github.com/SpiderLabs/ModSecurity/commit/3a048ee2dbb1078f23404f886945b760a27c68aa) | tags/v3.0.0-rc1~10 | michaelgranzow-avi | Support --enable-debug-logs=no option of configure script (#2) |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | tags/v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | tags/v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2017-01-02 | [9cda4c0](https://github.com/SpiderLabs/ModSecurity/commit/9cda4c0be035e43e449c53f499d8cac069451e08) | tags/v3.0.0-rc1~202 | [@zimmerle](https://github.com/zimmerle) | cosmetics: Having the parser in a better shape regarding operators 1/2 |
2016-11-29 | [e6b5801](https://github.com/SpiderLabs/ModSecurity/commit/e6b58014dbffb744fb27a353383fac5752e791a4) | tags/v3.0.0-rc1~235 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix some static analysis report |
2016-11-23 | [eecb90c](https://github.com/SpiderLabs/ModSecurity/commit/eecb90cfd0cfdfc914091a16d5e2303b78a03d85) | tags/v3.0.0-rc1~242 | [@zimmerle](https://github.com/zimmerle) | setvar: needs review |
2016-11-22 | [c339194](https://github.com/SpiderLabs/ModSecurity/commit/c339194c02d7bfb883131da2eb176a6a4b061ab5) | tags/v3.0.0-rc1~243 | [@zimmerle](https://github.com/zimmerle) | Changes operator rx to use regexp::searchAll |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | tags/v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2016-05-05 | [d0e0002](https://github.com/SpiderLabs/ModSecurity/commit/d0e000228312d0f0be359ba7f1d8f562f95a16c8) | tags/v3.0.0-rc1~445 | [@zimmerle](https://github.com/zimmerle) | Fix the regression tests as reported on #1142 |
2016-02-16 | [ed8b0c8](https://github.com/SpiderLabs/ModSecurity/commit/ed8b0c85d774ec6e4bf0a0ce3f85501fc929cf6a) | tags/v3.0.0-rc1~477 | [@zimmerle](https://github.com/zimmerle) | Fix `capture' memory management |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-16 | [c800214](https://github.com/SpiderLabs/ModSecurity/commit/c800214e6d6d1242640a3d140fc410caf19a0dc2) | tags/v3.0.0-rc1~607 | [@zimmerle](https://github.com/zimmerle) | Fix pcre_exec matched string |
2015-10-06 | [e54ef72](https://github.com/SpiderLabs/ModSecurity/commit/e54ef72051866ef56d53666df5693df7501c1bc0) | tags/v3.0.0-rc1~613 | [@zimmerle](https://github.com/zimmerle) | Looks for external resources in the same path of the rule |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | tags/v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | tags/v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-09-17 | [2451bf0](https://github.com/SpiderLabs/ModSecurity/commit/2451bf05d733e90e5daad5c8071feb4c01574785) | tags/v3.0.0-rc1~630 | [@zimmerle](https://github.com/zimmerle) | Using pcre (with JIT) instead of pcrecpp |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | tags/v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-08-22 | [1065e29](https://github.com/SpiderLabs/ModSecurity/commit/1065e297b2e44c31f0e25dc42c54507fd97e1e1b) | tags/v3.0.0-rc1~701 | [@zimmerle](https://github.com/zimmerle) | Fix several minor issues on the seclang grammar |
2015-08-05 | [4f47651](https://github.com/SpiderLabs/ModSecurity/commit/4f47651a6f68ae7aae1427c3f9070262ca0bbb85) | tags/v3.0.0-rc1~763 | [@zimmerle](https://github.com/zimmerle) | Adds variable TX and action "capture". |
2015-08-03 | [6cd4c04](https://github.com/SpiderLabs/ModSecurity/commit/6cd4c0492aec84bc61d6936bad4051d6390f88dc) | tags/v3.0.0-rc1~770 | [@zimmerle](https://github.com/zimmerle) | Adds support to the Rx operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 9 tests for this operator. Available at: [rx.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/rx.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
| qqtestqq | test | True |
| _null_ | _null_ | True |
| _null_ | TestCase | False |
| TestCase | _null_ | True |
| abcdefghi | abc | True |
| abcdefghi | def | True |
| abcdefghi | ghi | True |
| abcdefghi | ghij | False |
| SELECT pg_sleep(10); | (?i:(sleep\((\s*?)(\d*?)(\s*?)\)|benchmark\((.*?)\,(.*?)\))) | True |
</details>


<details><summary>Regression Tests</summary>

</details>



<details><summary>Version history</summary>

Implementation at: [src/operators/rx.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/rx.h) and [src/operators/rx.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/rx.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-03-01 | [450c966](https://github.com/SpiderLabs/ModSecurity/commit/450c966da0d03daa077a2198f16514ec7fb3a2f4) | remotes/origin/v3/dev/fix-seccol_timeout_err_crs~10 | [@zimmerle](https://github.com/zimmerle) | Fix a set of compilation warnings |
2018-02-02 | [de7c5c8](https://github.com/SpiderLabs/ModSecurity/commit/de7c5c89bb20e366b624c21b8fc66adf0301974a) | remotes/origin/v3/dev/bb~19 | [@zimmerle](https://github.com/zimmerle) | Using shared var for variables names |
2018-01-28 | [6f7fdd9](https://github.com/SpiderLabs/ModSecurity/commit/6f7fdd9493428d68403c8f599948d1a4c75262ea) | remotes/origin/v3/dev/bb~20 | [@zimmerle](https://github.com/zimmerle) | Using direct variable access instead m_collections |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | remotes/origin/v3/dev/bb~21 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2018-01-02 | [768a76a](https://github.com/SpiderLabs/ModSecurity/commit/768a76a61ee39df59dca13395829e2d411e91ff3) | remotes/origin/v3/dev/bb~33 | [@zimmerle](https://github.com/zimmerle) | perf. improvement/rx: Only compute dynamic regex in case of macro |
2017-10-06 | [fa7973a](https://github.com/SpiderLabs/ModSecurity/commit/fa7973a4ef99b0d91122d16ffee51744288d037f) | tags/v3.0.0~54 | [@zimmerle](https://github.com/zimmerle) | Removes a regex optimization added at #1536 |
2017-08-17 | [a760302](https://github.com/SpiderLabs/ModSecurity/commit/a76030256ea914ca7bedf1a6636b4a3e3afa8713) | tags/v3.0.0~57 | asterite | support macro expansion in @rx |
2017-08-03 | [3a048ee](https://github.com/SpiderLabs/ModSecurity/commit/3a048ee2dbb1078f23404f886945b760a27c68aa) | tags/v3.0.0-rc1~10 | michaelgranzow-avi | Support --enable-debug-logs=no option of configure script (#2) |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | tags/v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | tags/v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2017-01-02 | [9cda4c0](https://github.com/SpiderLabs/ModSecurity/commit/9cda4c0be035e43e449c53f499d8cac069451e08) | tags/v3.0.0-rc1~202 | [@zimmerle](https://github.com/zimmerle) | cosmetics: Having the parser in a better shape regarding operators 1/2 |
2016-11-29 | [e6b5801](https://github.com/SpiderLabs/ModSecurity/commit/e6b58014dbffb744fb27a353383fac5752e791a4) | tags/v3.0.0-rc1~235 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix some static analysis report |
2016-11-23 | [eecb90c](https://github.com/SpiderLabs/ModSecurity/commit/eecb90cfd0cfdfc914091a16d5e2303b78a03d85) | tags/v3.0.0-rc1~242 | [@zimmerle](https://github.com/zimmerle) | setvar: needs review |
2016-11-22 | [c339194](https://github.com/SpiderLabs/ModSecurity/commit/c339194c02d7bfb883131da2eb176a6a4b061ab5) | tags/v3.0.0-rc1~243 | [@zimmerle](https://github.com/zimmerle) | Changes operator rx to use regexp::searchAll |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | tags/v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2016-05-05 | [d0e0002](https://github.com/SpiderLabs/ModSecurity/commit/d0e000228312d0f0be359ba7f1d8f562f95a16c8) | tags/v3.0.0-rc1~445 | [@zimmerle](https://github.com/zimmerle) | Fix the regression tests as reported on #1142 |
2016-02-16 | [ed8b0c8](https://github.com/SpiderLabs/ModSecurity/commit/ed8b0c85d774ec6e4bf0a0ce3f85501fc929cf6a) | tags/v3.0.0-rc1~477 | [@zimmerle](https://github.com/zimmerle) | Fix `capture' memory management |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-16 | [c800214](https://github.com/SpiderLabs/ModSecurity/commit/c800214e6d6d1242640a3d140fc410caf19a0dc2) | tags/v3.0.0-rc1~607 | [@zimmerle](https://github.com/zimmerle) | Fix pcre_exec matched string |
2015-10-06 | [e54ef72](https://github.com/SpiderLabs/ModSecurity/commit/e54ef72051866ef56d53666df5693df7501c1bc0) | tags/v3.0.0-rc1~613 | [@zimmerle](https://github.com/zimmerle) | Looks for external resources in the same path of the rule |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | tags/v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | tags/v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-09-17 | [2451bf0](https://github.com/SpiderLabs/ModSecurity/commit/2451bf05d733e90e5daad5c8071feb4c01574785) | tags/v3.0.0-rc1~630 | [@zimmerle](https://github.com/zimmerle) | Using pcre (with JIT) instead of pcrecpp |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | tags/v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-08-22 | [1065e29](https://github.com/SpiderLabs/ModSecurity/commit/1065e297b2e44c31f0e25dc42c54507fd97e1e1b) | tags/v3.0.0-rc1~701 | [@zimmerle](https://github.com/zimmerle) | Fix several minor issues on the seclang grammar |
2015-08-05 | [4f47651](https://github.com/SpiderLabs/ModSecurity/commit/4f47651a6f68ae7aae1427c3f9070262ca0bbb85) | tags/v3.0.0-rc1~763 | [@zimmerle](https://github.com/zimmerle) | Adds variable TX and action "capture". |
2015-08-03 | [6cd4c04](https://github.com/SpiderLabs/ModSecurity/commit/6cd4c0492aec84bc61d6936bad4051d6390f88dc) | tags/v3.0.0-rc1~770 | [@zimmerle](https://github.com/zimmerle) | Adds support to the Rx operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 9 tests for this operator. Available at: [rx.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/rx.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
| qqtestqq | test | True |
| _null_ | _null_ | True |
| _null_ | TestCase | False |
| TestCase | _null_ | True |
| abcdefghi | abc | True |
| abcdefghi | def | True |
| abcdefghi | ghi | True |
| abcdefghi | ghij | False |
| SELECT pg_sleep(10); | (?i:(sleep\((\s*?)(\d*?)(\s*?)\)|benchmark\((.*?)\,(.*?)\))) | True |
</details>


<details><summary>Regression Tests</summary>

</details>


#### Notes




### StrEq

#### Description

#### Syntax

#### Examples

#### Details

### StrMatch

#### Description

#### Syntax

#### Examples

#### Details

### UnconditionalMatch

#### Description

#### Syntax

#### Examples

#### Details

### ValidateByteRange

#### Description

#### Syntax

#### Examples

#### Details

<details><summary>Version history</summary>

Implementation at: [src/operators/validate_byte_range.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_byte_range.h) and [src/operators/validate_byte_range.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_byte_range.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-08-02 | [86e74fa](https://github.com/SpiderLabs/ModSecurity/commit/86e74fac58c0273d4d2bd07119a6df3690bd9603) | tags/v3.0.0-rc1~21 | asterite | validateByteRange: correctly handle bytes > 127 |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | tags/v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | tags/v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-08-26 | [fb0afdb](https://github.com/SpiderLabs/ModSecurity/commit/fb0afdb34b9c7c6f26aba666188a3111c0c5cd85) | tags/v3.0.0-rc1~309 | [@zimmerle](https://github.com/zimmerle) | Fix @validateByteRange initialization |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | tags/v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-06 | [e54ef72](https://github.com/SpiderLabs/ModSecurity/commit/e54ef72051866ef56d53666df5693df7501c1bc0) | tags/v3.0.0-rc1~613 | [@zimmerle](https://github.com/zimmerle) | Looks for external resources in the same path of the rule |
2015-08-11 | [a324ff9](https://github.com/SpiderLabs/ModSecurity/commit/a324ff9317db16cecac711b2b32cf682e063bf74) | tags/v3.0.0-rc1~723 | [@zimmerle](https://github.com/zimmerle) | Fix validate byte range table initizliation |
2015-08-10 | [2f81b62](https://github.com/SpiderLabs/ModSecurity/commit/2f81b62d1710666701efb955a44e97dc657d41b5) | tags/v3.0.0-rc1~731 | [@zimmerle](https://github.com/zimmerle) | Adds missing return to ValidateByteRange::init |
2015-08-02 | [3a4cef6](https://github.com/SpiderLabs/ModSecurity/commit/3a4cef6fb19853c0ae0fb2476784a3188bd1f869) | tags/v3.0.0-rc1~771 | [@zimmerle](https://github.com/zimmerle) | cosmetic: Fix ValidateByteRange coding style. |
2015-07-27 | [a05fa82](https://github.com/SpiderLabs/ModSecurity/commit/a05fa8287bf0c38e1e5c5f18aff2d9fba83c6efd) | tags/v3.0.0-rc1~780 | [@zimmerle](https://github.com/zimmerle) | Adds support to the validateByteRange operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 8 tests for this operator. Available at: [validateByteRange.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/validateByteRange.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | 0-255 | False |
| TestCase | _null_ | True |
| TestCase | xxx | True |
|   | xxx | False |
| abcdefghi | 0-255 | False |
| abcdefghi | 97-105 | False |
| abcdefghij | 97-105 | True |
| Ð | 0-255 | False |
</details>


<details><summary>Regression Tests</summary>

</details>


#### Notes




### ValidateDTD

#### Description

#### Syntax

#### Examples

#### Details

<details><summary>Version history</summary>

Implementation at: [src/operators/validate_dtd.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_dtd.h) and [src/operators/validate_dtd.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_dtd.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-02-21 | [ac10078](https://github.com/SpiderLabs/ModSecurity/commit/ac100785d1d7e82bbf522e6e06feec5bea243028) | remotes/origin/v3/dev/bb~15 | [@zimmerle](https://github.com/zimmerle) | Fix compilation issue while xml is disabled |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-08-03 | [3a048ee](https://github.com/SpiderLabs/ModSecurity/commit/3a048ee2dbb1078f23404f886945b760a27c68aa) | tags/v3.0.0-rc1~10 | michaelgranzow-avi | Support --enable-debug-logs=no option of configure script (#2) |
2017-05-02 | [c97db2f](https://github.com/SpiderLabs/ModSecurity/commit/c97db2f36191371a1d9ce69a18385a12fcfcf2a4) | tags/v3.0.0-rc1~109 | [@zimmerle](https://github.com/zimmerle) | Adds verbose message when a resource is not found. |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [424418f](https://github.com/SpiderLabs/ModSecurity/commit/424418f54b540d90821947d90665786725608035) | tags/v3.0.0-rc1~263 | [@zimmerle](https://github.com/zimmerle) | Renames msc_system.[h|cc] to system.[h|cc] |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-11-03 | [507ec44](https://github.com/SpiderLabs/ModSecurity/commit/507ec44cc2b4366a7ab4107ec9b15eb74416abd1) | tags/v3.0.0-rc1~269 | [@zimmerle](https://github.com/zimmerle) | Refactoring on `utils.cc' and adjacents |
2016-11-03 | [f1e742c](https://github.com/SpiderLabs/ModSecurity/commit/f1e742c159b7bfd05a1319a9579a428c62364310) | tags/v3.0.0-rc1~272 | [@zimmerle](https://github.com/zimmerle) | Moves system related functions from `utils' to `utils/system' |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | tags/v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2016-05-18 | [f989ecd](https://github.com/SpiderLabs/ModSecurity/commit/f989ecd5cb73046ef4a64b032eb6bc8d737c520c) | tags/v3.0.0-rc1~429 | [@zimmerle](https://github.com/zimmerle) | Adds support to SecXMLExternalEntity |
2016-05-12 | [3e8defb](https://github.com/SpiderLabs/ModSecurity/commit/3e8defb853313ee6401b5a388367be5dba140bd2) | tags/v3.0.0-rc1~436 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator @validateDTD |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-18 | [ac10d88](https://github.com/SpiderLabs/ModSecurity/commit/ac10d8863cc29d16bbb84f27ba08edabaef64e71) | tags/v3.0.0-rc1~532 | [@zimmerle](https://github.com/zimmerle) | Changes the operator evaluate method to only support two arguments |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Regression Tests</summary>

</details>


#### Notes




### ValidateHash

#### Description

#### Syntax

```
```

#### Examples

#### Details

### ValidateSchema

#### Description

#### Syntax

#### Examples

#### Details

<details><summary>Version history</summary>

Implementation at: [src/operators/validate_schema.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_schema.h) and [src/operators/validate_schema.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_schema.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-02-21 | [ac10078](https://github.com/SpiderLabs/ModSecurity/commit/ac100785d1d7e82bbf522e6e06feec5bea243028) | remotes/origin/v3/dev/bb~15 | [@zimmerle](https://github.com/zimmerle) | Fix compilation issue while xml is disabled |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-10-10 | [41bf7f7](https://github.com/SpiderLabs/ModSecurity/commit/41bf7f716bb2e3bbb91bc4d7931a52c7e23f66b7) | tags/v3.0.0~47 | [@zimmerle](https://github.com/zimmerle) | Calls xml init and xml cleanup to avoid memory leak |
2017-08-03 | [3a048ee](https://github.com/SpiderLabs/ModSecurity/commit/3a048ee2dbb1078f23404f886945b760a27c68aa) | tags/v3.0.0-rc1~10 | michaelgranzow-avi | Support --enable-debug-logs=no option of configure script (#2) |
2017-05-02 | [c97db2f](https://github.com/SpiderLabs/ModSecurity/commit/c97db2f36191371a1d9ce69a18385a12fcfcf2a4) | tags/v3.0.0-rc1~109 | [@zimmerle](https://github.com/zimmerle) | Adds verbose message when a resource is not found. |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-12-28 | [88fb456](https://github.com/SpiderLabs/ModSecurity/commit/88fb456a16de5a811298edeb253c080fb4f0b274) | tags/v3.0.0-rc1~217 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Reduces the static analysis warnings |
2016-11-04 | [424418f](https://github.com/SpiderLabs/ModSecurity/commit/424418f54b540d90821947d90665786725608035) | tags/v3.0.0-rc1~263 | [@zimmerle](https://github.com/zimmerle) | Renames msc_system.[h|cc] to system.[h|cc] |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-11-03 | [f1e742c](https://github.com/SpiderLabs/ModSecurity/commit/f1e742c159b7bfd05a1319a9579a428c62364310) | tags/v3.0.0-rc1~272 | [@zimmerle](https://github.com/zimmerle) | Moves system related functions from `utils' to `utils/system' |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | tags/v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2016-05-18 | [f989ecd](https://github.com/SpiderLabs/ModSecurity/commit/f989ecd5cb73046ef4a64b032eb6bc8d737c520c) | tags/v3.0.0-rc1~429 | [@zimmerle](https://github.com/zimmerle) | Adds support to SecXMLExternalEntity |
2016-05-11 | [6a40752](https://github.com/SpiderLabs/ModSecurity/commit/6a4075250045ca8a37049ce010a5212611db5e5a) | tags/v3.0.0-rc1~437 | [@zimmerle](https://github.com/zimmerle) | Adds XML variable, xml body request processor and @validateSchema |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-18 | [ac10d88](https://github.com/SpiderLabs/ModSecurity/commit/ac10d8863cc29d16bbb84f27ba08edabaef64e71) | tags/v3.0.0-rc1~532 | [@zimmerle](https://github.com/zimmerle) | Changes the operator evaluate method to only support two arguments |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Regression Tests</summary>

</details>


#### Notes




### ValidateUrlEncoding

#### Description

#### Syntax

```
```

#### Examples

#### Details

### ValidateUtf8Encoding

#### Description

#### Syntax

```
```

#### Examples

#### Details


<details><summary>Version history</summary>

Implementation at: [src/operators/validate_utf8_encoding.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_utf8_encoding.h) and [src/operators/validate_utf8_encoding.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_utf8_encoding.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | tags/v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | tags/v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-02 | [9cda4c0](https://github.com/SpiderLabs/ModSecurity/commit/9cda4c0be035e43e449c53f499d8cac069451e08) | tags/v3.0.0-rc1~202 | [@zimmerle](https://github.com/zimmerle) | cosmetics: Having the parser in a better shape regarding operators 1/2 |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-17 | [ed86c24](https://github.com/SpiderLabs/ModSecurity/commit/ed86c24df60d9f206590113044774b0770d2408d) | tags/v3.0.0-rc1~631 | [@zimmerle](https://github.com/zimmerle) | Adds checks for the NO_LOGS definition and improved the vars resolution time |
2015-08-10 | [f231df1](https://github.com/SpiderLabs/ModSecurity/commit/f231df16ad46cc272345fb152ddc239a6ef8604a) | tags/v3.0.0-rc1~735 | [@zimmerle](https://github.com/zimmerle) | Adds support to the ValidateUtf8Encoding operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 32 tests for this operator. Available at: [validateUtf8Encoding.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/validateUtf8Encoding.json)


_Showing the first 10 tests

| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | _null_ | False |
| á½Î±Î»Î¿Î½ ÏÎ±Î³Îµá¿Î½ Î´á½»Î½Î±Î¼Î±Î¹Î ÏÎ¿á¿¦ÏÎ¿ Î¿á½ Î¼Îµ Î²Î»á½±ÏÏÎµÎ¹. | _null_ | False |
| Je peux manger du verre, Ã§a ne me fait pas de mal. | _null_ | False |
| Puedo comer vidrio, no me hace daÃ±o. | _null_ | False |
| Mi povas manÄi vitron, Äi ne damaÄas min. | _null_ | False |
| Ic mÃ¦g glÃ¦s eotan ond hit ne hearmiaÃ° me. | _null_ | False |
| ÐÐ¾Ð³Ñ ÑÐµÑÑÐ¸ ÑÑÐ°ÐºÐ»Ð¾ Ð° Ð´Ð° Ð¼Ð¸ Ð½Ðµ ÑÐºÐ¾Ð´Ð¸. | _null_ | False |
| Ð¯ Ð¼Ð¾Ð³Ñ ÐµÑÑÑ ÑÑÐµÐºÐ»Ð¾, Ð¾Ð½Ð¾ Ð¼Ð½Ðµ Ð½Ðµ Ð²ÑÐµÐ´Ð¸Ñ. | _null_ | False |
| Ô¿ÖÕ¶Õ¡Õ´ Õ¡ÕºÕ¡Õ¯Õ« Õ¸ÖÕ¿Õ¥Õ¬ Ö Õ«Õ¶Õ®Õ« Õ¡Õ¶Õ°Õ¡Õ¶Õ£Õ«Õ½Õ¿ Õ¹Õ¨Õ¶Õ¥ÖÖ | _null_ | False |
| Ø¬Ø§Ù ÙÙÙ Ø¨ÙÙØ±Ù Ø¨Ú­Ø§ Ø¶Ø±Ø±Ù Ø·ÙÙÙÙÙØ² | _null_ | False |
| à¤®à¥à¤ à¤à¤¾à¤à¤ à¤à¤¾ à¤¸à¤à¤¤à¤¾ à¤¹à¥à¤, à¤®à¥à¤à¥ à¤à¤¸ à¤¸à¥ à¤à¥à¤ à¤ªà¥à¤¡à¤¾ à¤¨à¤¹à¥à¤ à¤¹à¥à¤¤à¥. | _null_ | False |
</details>


<details><summary>Regression Tests</summary>

</details>


#### Notes




### VerifyCC

#### Description

#### Syntax

#### Examples

#### Details

### VerifyCPF

#### Description

#### Syntax

#### Examples

#### Details

### VerifySSN

#### Description

#### Syntax

#### Examples

#### Details


<details><summary>Version history</summary>

Implementation at: [src/operators/verify_ssn.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/verify_ssn.h) and [src/operators/verify_ssn.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/verify_ssn.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-03-09 | [77a885d](https://github.com/SpiderLabs/ModSecurity/commit/77a885da5f2dccd619bd532acccaa98d1d8546cf) | remotes/origin/v3/dev/fix-seccol_timeout_err_crs~4 | [@zimmerle](https://github.com/zimmerle) | Adds capture action to verifySSN |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-11-13 | [3fb71f3](https://github.com/SpiderLabs/ModSecurity/commit/3fb71f32d835480bad8a496c2ad422f6432b4ecc) | tags/v3.0.0~12 | [@zimmerle](https://github.com/zimmerle) | Coding style fixes |
2017-06-27 | [ad8182e](https://github.com/SpiderLabs/ModSecurity/commit/ad8182e2a8364de97ae0f377f52f45b957dedab4) | tags/v3.0.0-rc1~83 | [@zimmerle](https://github.com/zimmerle) | Adds support to the verify ssn operator |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-18 | [ac10d88](https://github.com/SpiderLabs/ModSecurity/commit/ac10d8863cc29d16bbb84f27ba08edabaef64e71) | tags/v3.0.0-rc1~532 | [@zimmerle](https://github.com/zimmerle) | Changes the operator evaluate method to only support two arguments |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Regression Tests</summary>

</details>



<details><summary>Version history</summary>

Implementation at: [src/operators/verify_ssn.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/verify_ssn.h) and [src/operators/verify_ssn.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/verify_ssn.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-03-09 | [77a885d](https://github.com/SpiderLabs/ModSecurity/commit/77a885da5f2dccd619bd532acccaa98d1d8546cf) | remotes/origin/v3/dev/fix-seccol_timeout_err_crs~4 | [@zimmerle](https://github.com/zimmerle) | Adds capture action to verifySSN |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-11-13 | [3fb71f3](https://github.com/SpiderLabs/ModSecurity/commit/3fb71f32d835480bad8a496c2ad422f6432b4ecc) | tags/v3.0.0~12 | [@zimmerle](https://github.com/zimmerle) | Coding style fixes |
2017-06-27 | [ad8182e](https://github.com/SpiderLabs/ModSecurity/commit/ad8182e2a8364de97ae0f377f52f45b957dedab4) | tags/v3.0.0-rc1~83 | [@zimmerle](https://github.com/zimmerle) | Adds support to the verify ssn operator |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-18 | [ac10d88](https://github.com/SpiderLabs/ModSecurity/commit/ac10d8863cc29d16bbb84f27ba08edabaef64e71) | tags/v3.0.0-rc1~532 | [@zimmerle](https://github.com/zimmerle) | Changes the operator evaluate method to only support two arguments |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Regression Tests</summary>

</details>


### Within

#### Description

Returns true if the input value (the needle) is found anywhere within
the @within parameter (the haystack). Macro expansion is performed on
the parameter string before comparison.


&#x2714; Supports macro expansion


#### Syntax

```
@within string separated by comma
```

#### Examples

 - Detect request methods other than GET, POST and HEAD 
```
SecRule REQUEST_METHOD "!@within GET,POST,HEAD"
```


#### Details

<details><summary>Version history</summary>

Implementation at: [src/operators/within.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/within.h) and [src/operators/within.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/within.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | remotes/origin/v3/dev/bb~21 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | remotes/origin/v3/dev/bb~24 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | tags/v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | tags/v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-08-10 | [b883888](https://github.com/SpiderLabs/ModSecurity/commit/b883888c0382c1465d34d03586718aeb8f04468b) | tags/v3.0.0-rc1~732 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator @within |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 7 tests for this operator. Available at: [within.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/within.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | _null_ | True |
| _null_ | TestCase | True |
| TestCase | _null_ | False |
| abc | abcdefghi | True |
| def | abcdefghi | True |
| ghi | abcdefghi | True |
| ghij | abcdefghi | False |
</details>


<details><summary>Regression Tests</summary>

</details>


#### Notes

- There are no delimiters for this operator, it is therefore often
  necessary to artificially impose some; this can be done using setvar.
  For instance in the example below, without the imposed delimiters
  (of '/') this rule would also match on the 'range' header (along with
  many other combinations), since 'range' is within the provided
  parameter. With the imposed delimiters, the rule would check for
  '/range/' when the range header is provided, and therefore would not
  match since '/range/ is not part of the @within parameter.


