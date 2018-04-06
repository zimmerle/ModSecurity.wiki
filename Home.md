## BeginsWith

#### Description

Returns true if the parameter string is found at the beginning of the
input. Macro expansion is performed on the parameter string before
comparison.


&#x2718; Does not macro expansion


#### Syntax

```
@beginsWith string
```

#### Examples

 - Detect request line that does not begin with "GET"
```
 SecRule REQUEST_LINE "!@beginsWith GET" "id:149"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/begins_with.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/begins_with.h) and [src/operators/begins_with.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/begins_with.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | tags/v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | tags/v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-11 | [3ab5c80](https://github.com/SpiderLabs/ModSecurity/commit/3ab5c8057dbaeec5b42f3280eb2dfc89606fa118) | tags/v3.0.0-rc1~255 | [@zimmerle](https://github.com/zimmerle) | Updates the fuzzer sub-project |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | tags/v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-08-11 | [9a7506f](https://github.com/SpiderLabs/ModSecurity/commit/9a7506f9e9e7df46d2b26533426a7c5c37bce96e) | tags/v3.0.0-rc1~725 | [@zimmerle](https://github.com/zimmerle) | Adds support to the beginsWith operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 6 tests for this operator. Available at: [beginsWith.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/beginsWith.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | _null_ | True |
| _null_ | TestCase | False |
| TestCase | _null_ | True |
| abcdef | abcdef | True |
| abcdefghi | abcdef | True |
| abc | abcdef | False |
</details>


<details><summary>Regression Tests</summary>

</details>



## Contains

#### Description

Returns true if the parameter string is found anywhere in the input.
Macro expansion is performed on the parameter string before comparison.


&#x2718; Does not macro expansion


#### Syntax

```
@contains string
```

#### Examples

 - Detect ".php" anywhere in the request line
```
 SecRule REQUEST_LINE "@contains .php" "id:150"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/contains.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/contains.h) and [src/operators/contains.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/contains.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | tags/v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | tags/v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-05-05 | [d0e0002](https://github.com/SpiderLabs/ModSecurity/commit/d0e000228312d0f0be359ba7f1d8f562f95a16c8) | tags/v3.0.0-rc1~445 | [@zimmerle](https://github.com/zimmerle) | Fix the regression tests as reported on #1142 |
2016-02-16 | [ed8b0c8](https://github.com/SpiderLabs/ModSecurity/commit/ed8b0c85d774ec6e4bf0a0ce3f85501fc929cf6a) | tags/v3.0.0-rc1~477 | [@zimmerle](https://github.com/zimmerle) | Fix `capture' memory management |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | tags/v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | tags/v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-09-02 | [7afd931](https://github.com/SpiderLabs/ModSecurity/commit/7afd93196d0744a737f20361a599714ae7962b55) | tags/v3.0.0-rc1~680 | [@zimmerle](https://github.com/zimmerle) | Adds contains to the list of operators compatibles with the capture action |
2015-07-27 | [4462fd8](https://github.com/SpiderLabs/ModSecurity/commit/4462fd84ecb59610ab45ff1b89d2ee765a45a796) | tags/v3.0.0-rc1~787 | [@zimmerle](https://github.com/zimmerle) | Adds support to negative on the contains operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 10 tests for this operator. Available at: [contains.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/contains.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | _null_ | True |
| _null_ | TestCase | False |
| TestCase | _null_ | True |
| abcdefghi | abc | True |
| abcdefghi | def | True |
| abcdefghi | ghi | True |
| abcdefghi | ghij | False |
| x | x | True |
| xyz | y | True |
| hidinX<-not quite, but is later on->hiding | hiding | True |
</details>


<details><summary>Regression Tests</summary>

</details>



## ContainsWord

#### Description

Returns true if the parameter string (with word boundaries) is found
anywhere in the input. Macro expansion is performed on the parameter
string before comparison.


&#x2718; Does not macro expansion


#### Syntax

```
@containsWord string
```

#### Examples

 - Detect "select" anywhere in ARGS
```
 SecRule ARGS "@containsWord select" "id:151"
```


#### Details

The example would match on: -1 union *select* BENCHMARK(2142500,MD5(CHAR(115,113,108,109,97,112))) FROM wp_users WHERE ID=1 and (ascii(substr(user_login,1,1))&0x01=0) from wp_users where ID=1--
But not on:
Your site has a wide *select*ion of computers.
<details><summary>Version history</summary>

Implementation at: [src/operators/contains_word.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/contains_word.h) and [src/operators/contains_word.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/contains_word.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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



## DetectSQLi

#### Description

Returns true if SQL injection payload is found. This operator uses
LibInjection to detect SQLi attacks.


&#x2718; Does not macro expansion


#### Syntax

```
@detectSQLi string
```

#### Examples

 - Detect SQL Injection inside request uri data"
```
 SecRule REQUEST_URI "@detectSQLi" "id:152"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/detect_sqli.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/detect_sqli.h) and [src/operators/detect_sqli.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/detect_sqli.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-09 | [70ace0f](https://github.com/SpiderLabs/ModSecurity/commit/70ace0faa4fe274eafbeb06465e89c2ab459e553) | tags/v3.0.1~18 | [@zimmerle](https://github.com/zimmerle) | Adds capture action to detectSQLi |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-02 | [9cda4c0](https://github.com/SpiderLabs/ModSecurity/commit/9cda4c0be035e43e449c53f499d8cac069451e08) | tags/v3.0.0-rc1~202 | [@zimmerle](https://github.com/zimmerle) | cosmetics: Having the parser in a better shape regarding operators 1/2 |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-09-12 | [0a22f88](https://github.com/SpiderLabs/ModSecurity/commit/0a22f880ddfcd55401c02fc4207bac3fdd55044d) | tags/v3.0.0-rc1~304 | [@zimmerle](https://github.com/zimmerle) | Adds support to custom operator's message in case of a match |
2016-02-16 | [ed8b0c8](https://github.com/SpiderLabs/ModSecurity/commit/ed8b0c85d774ec6e4bf0a0ce3f85501fc929cf6a) | tags/v3.0.0-rc1~477 | [@zimmerle](https://github.com/zimmerle) | Fix `capture' memory management |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-18 | [de79848](https://github.com/SpiderLabs/ModSecurity/commit/de79848285020c5047d02a0e734efdf157d9c3f2) | tags/v3.0.0-rc1~555 | [@zimmerle](https://github.com/zimmerle) | Code cosmetics |
2015-10-27 | [7afc079](https://github.com/SpiderLabs/ModSecurity/commit/7afc07914f319504552651643c7ae13aca021201) | tags/v3.0.0-rc1~578 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix static analysis warnings |
2015-10-27 | [11a1045](https://github.com/SpiderLabs/ModSecurity/commit/11a1045f4797519a193e1b4f30518dfd3f111fce) | tags/v3.0.0-rc1~579 | [@zimmerle](https://github.com/zimmerle) | Adds support to capture this fingerprint of the detectSQLi operator |
2015-09-17 | [ed86c24](https://github.com/SpiderLabs/ModSecurity/commit/ed86c24df60d9f206590113044774b0770d2408d) | tags/v3.0.0-rc1~631 | [@zimmerle](https://github.com/zimmerle) | Adds checks for the NO_LOGS definition and improved the vars resolution time |
2015-08-13 | [1de6d07](https://github.com/SpiderLabs/ModSecurity/commit/1de6d07dfd680d27ba309b597f2a4b0abee901f2) | tags/v3.0.0-rc1~712 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @detectSQLi operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 3 tests for this operator. Available at: [detectSQLi.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/detectSQLi.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
<details><summary>Regression Tests</summary>

</details>



## DetectXSS

#### Description

Returns true if XSS injection is found. This operator uses LibInjection
to detect XSS attacks.


&#x2718; Does not macro expansion


#### Syntax

```
@beginsWith string
```

#### Examples

 - Detect XSS Injection inside request body
```
 SecRule REQUEST_BODY "@detectXSS" "id:12345,log,deny"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/detect_xss.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/detect_xss.h) and [src/operators/detect_xss.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/detect_xss.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-09 | [22334c9](https://github.com/SpiderLabs/ModSecurity/commit/22334c9bb60e8e7fd072fba51fefe2b4a1c39abc) | tags/v3.0.1~15 | Victor Hora | Adds capture action to detectXSS |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-02 | [9cda4c0](https://github.com/SpiderLabs/ModSecurity/commit/9cda4c0be035e43e449c53f499d8cac069451e08) | tags/v3.0.0-rc1~202 | [@zimmerle](https://github.com/zimmerle) | cosmetics: Having the parser in a better shape regarding operators 1/2 |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-09-12 | [0a22f88](https://github.com/SpiderLabs/ModSecurity/commit/0a22f880ddfcd55401c02fc4207bac3fdd55044d) | tags/v3.0.0-rc1~304 | [@zimmerle](https://github.com/zimmerle) | Adds support to custom operator's message in case of a match |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-27 | [7afc079](https://github.com/SpiderLabs/ModSecurity/commit/7afc07914f319504552651643c7ae13aca021201) | tags/v3.0.0-rc1~578 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix static analysis warnings |
2015-09-17 | [ed86c24](https://github.com/SpiderLabs/ModSecurity/commit/ed86c24df60d9f206590113044774b0770d2408d) | tags/v3.0.0-rc1~631 | [@zimmerle](https://github.com/zimmerle) | Adds checks for the NO_LOGS definition and improved the vars resolution time |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | tags/v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-08-13 | [4baee88](https://github.com/SpiderLabs/ModSecurity/commit/4baee88eb386f12d2eab2a24c0de6d95a2c74833) | tags/v3.0.0-rc1~713 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @detectXSS operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 3 tests for this operator. Available at: [detectXSS.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/detectXSS.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
<details><summary>Regression Tests</summary>

</details>



## EndsWith

#### Description

Returns true if the parameter string is found at the end of the input.
Macro expansion is performed on the parameter string before comparison.


&#x2718; Does not macro expansion


#### Syntax

```
@endsWith string
```

#### Examples

 - Detect request line that does not end with "HTTP/1.1"
```
 SecRule REQUEST_LINE "!@endsWith HTTP/1.1" "id:152"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/ends_with.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ends_with.h) and [src/operators/ends_with.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ends_with.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | tags/v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | tags/v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | tags/v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-08-11 | [209a3db](https://github.com/SpiderLabs/ModSecurity/commit/209a3db47f33b20a250a6624bc03c0d3774f3970) | tags/v3.0.0-rc1~726 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @endsWith operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 7 tests for this operator. Available at: [endsWith.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/endsWith.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | _null_ | True |
| _null_ | TestCase | False |
| TestCase | _null_ | True |
| abcdefghi | abc | False |
| abcdefghi | def | False |
| abcdefghi | ghi | True |
| abcdef\0ghi | ghi | True |
</details>


<details><summary>Regression Tests</summary>

</details>



## Eq

#### Description

Performs numerical comparison and returns true if the input value is
equal to the provided parameter. Macro expansion is performed on the
parameter string before comparison.


&#x2718; Does not macro expansion


#### Syntax

```
@eq string
```

#### Examples

 - Detect exactly 15 request headers
```
 SecRule &REQUEST_HEADERS_NAMES "@eq 15" "id:153"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/eq.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/eq.h) and [src/operators/eq.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/eq.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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

- If a value is provided that cannot be converted to an integer
(i.e a string) this operator will treat that value as 0.



## FuzzyHash

#### Description

The fuzzyHash operator uses the ssdeep, which is a program for
computing context triggered piecewise hashes (CTPH). Also called fuzzy
hashes, CTPH can match inputs that have homologies. Such inputs have
sequences of identical bytes in the same order, although bytes in
between these sequences may be different in both content and length.


&#x2718; Does not macro expansion


#### Syntax

```
@fuzzyHash /path/to/ssdeep/hashes.txt threshold
```

#### Examples

 - Detect SQL Injection inside request uri data"
```
 SecRule REQUEST_BODY "@fuzzyHash /path/to/ssdeep/hashes.txt 6" "id:192372,log,deny"
```


#### Details

For further information on ssdeep, visit its site:
http://ssdeep.sourceforge.net/
<details><summary>Version history</summary>

Implementation at: [src/operators/fuzzy_hash.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/fuzzy_hash.h) and [src/operators/fuzzy_hash.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/fuzzy_hash.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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



## Ge

#### Description

Performs numerical comparison and returns true if the input value is
greater than or equal to the provided parameter. Macro expansion is
performed on the parameter string before comparison.


&#x2718; Does not macro expansion


#### Syntax

```
@detectSQLi string
```

#### Examples

 - Detect 15 or more request headers
```
 SecRule &REQUEST_HEADERS_NAMES "@ge 15" "id:154"
```


#### Notes

- If a value is provided that cannot be converted to an integer
(i.e a string) this operator will treat that value as 0.


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/ge.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ge.h) and [src/operators/ge.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ge.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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



## GeoLookup

#### Description

Performs a geolocation lookup using the IP address in input against the
geolocation database previously configured using SecGeoLookupDb. If the
lookup is successful, the obtained information is captured in the GEO
collection.


&#x2718; Does not macro expansion


#### Syntax

```
SecGeoLookupDb /path/to/GeoLiteCity.dat
@geoLookup
```

#### Examples

 - Configure geolocation database
```
 SecGeoLookupDb /path/to/GeoLiteCity.dat
```
 - Lookup IP address
```
 SecRule REMOTE_ADDR "@geoLookup" "phase:1,id:155,nolog,pass"
```
 - Block IP address for which geolocation failed
```
 SecRule &GEO "@eq 0" "phase:1,id:156,deny,msg:'Failed to lookup IP'"
```


#### Details

See the GEO variable for an example and more information on various
fields available.
<details><summary>Version history</summary>

Implementation at: [src/operators/geo_lookup.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/geo_lookup.h) and [src/operators/geo_lookup.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/geo_lookup.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-21 | [df169ea](https://github.com/SpiderLabs/ModSecurity/commit/df169ea1084fec81a1421b68cb2a806b7c2413cf) | tags/v3.0.1~12 | [@zimmerle](https://github.com/zimmerle) | Adds support for libMaxMind |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | tags/v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2017-01-02 | [9cda4c0](https://github.com/SpiderLabs/ModSecurity/commit/9cda4c0be035e43e449c53f499d8cac069451e08) | tags/v3.0.0-rc1~202 | [@zimmerle](https://github.com/zimmerle) | cosmetics: Having the parser in a better shape regarding operators 1/2 |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-20 | [09a9585](https://github.com/SpiderLabs/ModSecurity/commit/09a958544dd54e3b5705f98df93e5f82490b9597) | tags/v3.0.0-rc1~551 | [@zimmerle](https://github.com/zimmerle) | Makes @geoLookup optional depending on the availability of libGeoIP |
2015-10-29 | [b6ae058](https://github.com/SpiderLabs/ModSecurity/commit/b6ae0585cde36cb93db3a5b6bf4ff53ed95ad686) | tags/v3.0.0-rc1~574 | [@zimmerle](https://github.com/zimmerle) | Refactoring: Place m_variables inside Collections |
2015-10-28 | [787be98](https://github.com/SpiderLabs/ModSecurity/commit/787be9812267badbd788b951b66b98c1c154ff64) | tags/v3.0.0-rc1~575 | [@zimmerle](https://github.com/zimmerle) | Refactoring: Pass all the control over the variables to the Variables class |
2015-08-02 | [8575c10](https://github.com/SpiderLabs/ModSecurity/commit/8575c1078164c0b6a4f65a32525482a917f02cc0) | tags/v3.0.0-rc1~772 | [@zimmerle](https://github.com/zimmerle) | unit-test: Fix the geoip debug code |
2015-07-31 | [7ff38e9](https://github.com/SpiderLabs/ModSecurity/commit/7ff38e90188d32e632c52c6f365168407ff31d22) | tags/v3.0.0-rc1~777 | [@zimmerle](https://github.com/zimmerle) | Temporarily disable Geo Lookup logs to avoid crash on unit tests |
2015-07-20 | [e189055](https://github.com/SpiderLabs/ModSecurity/commit/e189055ec326bcb7b0d303c27980d6acc845cb4d) | tags/v3.0.0-rc1~841 | [@zimmerle](https://github.com/zimmerle) | Adds support to GeoIP operator and variables. |
</details>


<details><summary>Unit Tests</summary>

Total of 5 tests for this operator. Available at: [geoLookup.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/geoLookup.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | _null_ | False |
| _null_ | TestCase | False |
| 127.0.0.1 | _null_ | False |
| 216.75.21.122 | _null_ | False |
| www.modsecurity.org | _null_ | False |
</details>


<details><summary>Regression Tests</summary>

</details>



## GsbLookup

#### Description

Performs a local lookup of Google's Safe Browsing using URLs in input
against the GSB database previously configured using SecGsbLookupDb.
When combined with capture operator it will save the matched url into
tx.0 variable.


&#x2718; Does not macro expansion


#### Syntax

```
@gsbLookup REGEX
```

#### Examples

 - The gsbLookup operator matches on success and is thus best used in
 - combination with a block or redirect action. If you wish to block on
 - successful lookups, the following example demonstrates how best to do
 - it:
 - Configure Google Safe Browsing database
```
 SecGsbLookupDb /path/to/GsbMalware.dat
```
 - Check response bodies for malicious links
```
 SecRule RESPONSE_BODY "@gsbLookup =\"https?\:\/\/(.*?)\"" "phase:4,id:157,capture,log,block,msg:'Bad url detected in RESPONSE_BODY (Google Safe Browsing Check)',logdata:'http://www.google.com/safebrowsing/diagnostic?site=%{tx.0}'"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/gsblookup.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/gsblookup.h) and [src/operators/gsblookup.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/gsblookup.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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



## Gt

#### Description

Performs numerical comparison and returns true if the input value is
greater than the operator parameter. Macro expansion is performed on
the parameter string before comparison.


&#x2718; Does not macro expansion


#### Syntax

```
@gt number
```

```
Detect more than 15 headers in a request
= SecRule &REQUEST_HEADERS_NAMES "@gt 15" "id:158"
```

#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/gt.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/gt.h) and [src/operators/gt.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/gt.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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


- If a value is provided that cannot be converted to an
integer (i.e a string) this operator will treat that value as 0.
<details><summary>Version history</summary>

Implementation at: [src/operators/gt.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/gt.h) and [src/operators/gt.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/gt.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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



## InspectFile

#### Description

Executes an external program for every variable in the target list. The
contents of the variable is provided to the script as the first
parameter on the command line. The program must be specified as the
first parameter to the operator. As of version 2.5.0, if the supplied
program filename is not absolute, it is treated as relative to the
directory in which the configuration file resides. Also as of version
2.5.0, if the filename is determined to be a Lua script (based on its
.lua extension), the script will be processed by the internal Lua
engine. Internally processed scripts will often run faster (there is no
process creation overhead) and have full access to the transaction
context of ModSecurity.

The @inspectFile operator was initially designed for file inspection
(hence the name), but it can also be used in any situation that requires
decision making using external logic.


&#x2718; Does not macro expansion


#### Syntax

```
@inspectFile /path/to/file.ext
```

#### Examples

 - Execute external program to validate uploaded files
```
 SecRule FILES_TMPNAMES "@inspectFile /path/to/util/runav.pl" "id:159"
```
 - Example of using Lua script (placed in the same directory as the
 - configuration file):
```
 SecRule FILES_TMPNAMES "@inspectFile inspect.lua" "id:160"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/inspect_file.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/inspect_file.h) and [src/operators/inspect_file.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/inspect_file.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-21 | [138e301](https://github.com/SpiderLabs/ModSecurity/commit/138e301695d53680ddd51c52346b058ed42a6503) | tags/v3.0.1~9 | Andrei Belov | Reverse logic of checking output in @inspectFile |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-11-13 | [3fb71f3](https://github.com/SpiderLabs/ModSecurity/commit/3fb71f32d835480bad8a496c2ad422f6432b4ecc) | tags/v3.0.0~12 | [@zimmerle](https://github.com/zimmerle) | Coding style fixes |
2017-11-05 | [a676f31](https://github.com/SpiderLabs/ModSecurity/commit/a676f313c3f9277ae007b09d79fa698f61947ce6) | tags/v3.0.0~26 | [@zimmerle](https://github.com/zimmerle) | Initial support for Lua script engine |
2017-10-31 | [1866a3a](https://github.com/SpiderLabs/ModSecurity/commit/1866a3a9eb59e293b12a5ca37513d3763b8bd5bb) | tags/v3.0.0~27 | [@zimmerle](https://github.com/zimmerle) | Adds support for the @inspectFile operator |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-18 | [ac10d88](https://github.com/SpiderLabs/ModSecurity/commit/ac10d8863cc29d16bbb84f27ba08edabaef64e71) | tags/v3.0.0-rc1~532 | [@zimmerle](https://github.com/zimmerle) | Changes the operator evaluate method to only support two arguments |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-20 | [90c74be](https://github.com/SpiderLabs/ModSecurity/commit/90c74beca1544dc7c3b0364f9f078b4bd767d01b) | tags/v3.0.0-rc1~599 | [@zimmerle](https://github.com/zimmerle) | Fix the init method signature in some operators |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Regression Tests</summary>

</details>



## IpMatch

#### Description

Performs a fast ipv4 or ipv6 match of REMOTE_ADDR variable data. Can
handle the following formats:

- Full IPv4 Address - 192.168.1.100
- Network Block/CIDR Address - 192.168.1.0/24
- Full IPv6 Address - 2001:db8:85a3:8d3:1319:8a2e:370:7348
- Network Block/CIDR Address - 2001:db8:85a3:8d3:1319:8a2e:370:0/24


&#x2718; Does not macro expansion


#### Syntax

```
@ipMatch ips separated by comma
```

#### Examples

 - Individual Address:
```
 SecRule REMOTE_ADDR "@ipMatch 192.168.1.100" "id:161"
```
 - Multiple Addresses w/network block:
```
 SecRule REMOTE_ADDR "@ipMatch 192.168.1.100,192.168.1.50,10.10.50.0/24" "id:162"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/ip_match.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ip_match.h) and [src/operators/ip_match.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ip_match.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | tags/v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-20 | [59af8ab](https://github.com/SpiderLabs/ModSecurity/commit/59af8ab842b09b436041b66bb9f58eb433d8207c) | tags/v3.0.0-rc1~598 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: fixed the coding style |
2015-10-20 | [90c74be](https://github.com/SpiderLabs/ModSecurity/commit/90c74beca1544dc7c3b0364f9f078b4bd767d01b) | tags/v3.0.0-rc1~599 | [@zimmerle](https://github.com/zimmerle) | Fix the init method signature in some operators |
2015-08-03 | [774d897](https://github.com/SpiderLabs/ModSecurity/commit/774d897351f24062712f89c046909755c8de1f6c) | tags/v3.0.0-rc1~769 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator @ipMatchFromFile and @ipMatchF |
2015-07-30 | [f811ec6](https://github.com/SpiderLabs/ModSecurity/commit/f811ec65184640f84b7bdbd74a7bd6e296e0b803) | tags/v3.0.0-rc1~778 | [@zimmerle](https://github.com/zimmerle) | Adds support to @ipMatch operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 3623 tests for this operator. Available at: [ipMatch.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/ipMatch.json)


_Showing the first 10 tests

| Input | Parameter | Result |
|:----:|:---:|:---:|
| 10.10.10.10 | 10.10.10.10 | True |
| 10.10.10.11 | 10.10.10.10 | False |
| 10.10.10.11 | 10.10.10.0/21 | True |
| 10.10.7.254 | 10.10.10.0/21 | False |
| 10.10.8.1 | 10.10.10.0/21 | True |
| 10.10.16.1 | 10.10.10.0/21 | False |
| 10.10.15.254 | 10.10.10.0/21 | True |
| 192.168.1.254 | 192.168.1.0/24 | True |
| 10.10.10.11 | 156.149.249.1/8 | False |
| 156.149.152.152 | 156.149.249.1/8 | True |
| 10.10.10.11 | 10.0.0.0/24 | False |
</details>


<details><summary>Regression Tests</summary>

</details>



## IpMatchFromFile

#### Description

Performs a fast ipv4 or ipv6 match of REMOTE_ADDR variable, loading
data from a file. Can handle the following formats:

- Full IPv4 Address - 192.168.1.100
- Network Block/CIDR Address - 192.168.1.0/24
- Full IPv6 Address - 2001:db8:85a3:8d3:1319:8a2e:370:7348
- Network Block/CIDR Address - 2001:db8:85a3:8d3:1319:8a2e:370:0/24


&#x2718; Does not macro expansion


#### Syntax

```
@ipMatchFromFile /path/to/file.txt
```

#### Examples

```
 SecRule REMOTE_ADDR "@ipMatchFromFile ips.txt" "id:163"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/ip_match_from_file.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ip_match_from_file.h) and [src/operators/ip_match_from_file.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ip_match_from_file.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-02-26 | [dca6423](https://github.com/SpiderLabs/ModSecurity/commit/dca642369ea007ebe256675e7cf056cc73c9398c) | tags/v3.0.1~36 | [@zimmerle](https://github.com/zimmerle) | Fix on top of #1677 |
2018-02-22 | [e3b6b4c](https://github.com/SpiderLabs/ModSecurity/commit/e3b6b4ccff5b4388bde4485049af382a21d4cbb8) | tags/v3.0.1~47 | [@zimmerle](https://github.com/zimmerle) | Fix resource load on ip match from file |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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

- As of v2.9.0-RC1 this operator also supports to load content served
by an HTTPS server.
- When used with content served by a HTTPS server, the directive
SecRemoteRulesFailAction can be used to configure a warning instead of
an abort, when the remote content could not be retrieved.



## Le

#### Description

Performs numerical comparison and returns true if the input value is
less than or equal to the operator parameter. Macro expansion is
performed on the parameter string before comparison.


&#x2718; Does not macro expansion


@le integer


&#x2718; Does not macro expansion


#### Examples

 - Detect 15 or fewer headers in a request
```
 SecRule &REQUEST_HEADERS_NAMES "@le 15" "id:164"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/le.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/le.h) and [src/operators/le.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/le.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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

- If a value is provided that cannot be converted to an integer
(i.e a string) this operator will treat that value as 0.



## Lt

#### Description

Performs numerical comparison and returns true if the input value is less
than to the operator parameter. Macro expansion is performed on the
parameter string before comparison.


&#x2718; Does not macro expansion


#### Syntax

```
@le integer
```

#### Examples

 - Detect fewer than 15 headers in a request
```
 SecRule &REQUEST_HEADERS_NAMES "@lt 15" "id:165"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/lt.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/lt.h) and [src/operators/lt.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/lt.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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

- If a value is provided that cannot be converted to an integer
(i.e a string) this operator will treat that value as 0.



## NoMatch

#### Description

Will force the rule to always return false.


&#x2718; Does not macro expansion


#### Syntax

```
@noMatch
```

#### Examples

 - Detect 15 or fewer headers in a request
```
 SecRule &REQUEST_HEADERS_NAMES "@noMatch" "id:164"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/no_match.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/no_match.h) and [src/operators/no_match.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/no_match.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-19 | [a88dc8e](https://github.com/SpiderLabs/ModSecurity/commit/a88dc8efa9160654b3f98fe719eb1b58f5ec1e0c) | tags/v3.0.0-rc1~174 | [@zimmerle](https://github.com/zimmerle) | Changes the check script to detect segfaults |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-08-13 | [ad65a1a](https://github.com/SpiderLabs/ModSecurity/commit/ad65a1abeaadd7d7afcc6f76e4b68332058d6966) | tags/v3.0.0-rc1~715 | [@zimmerle](https://github.com/zimmerle) | Adds @noMatch operator |
</details>


<details><summary>Unit Tests</summary>

Total of 3 tests for this operator. Available at: [noMatch.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/noMatch.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | _null_ | False |
| _null_ | TestCase | False |
| TestCase | _null_ | False |
</details>


<details><summary>Regression Tests</summary>

</details>



## PmFromFile

#### Description

Performs a case-insensitive match of the provided phrases against the
desired input value. The operator uses a set-based matching algorithm
(Aho-Corasick), which means that it will match any number of keywords
in parallel. When matching of a large number of keywords is needed,
this operator performs much better than a regular expression.

This operator is the same as @pm, except that it takes a list of files
as arguments. It will match any one of the phrases listed in the file(s)
anywhere in the target value.


&#x2718; Does not macro expansion


#### Syntax

```
@le integer
```

#### Examples

 - Detect suspicious user agents using the keywords in the files
 - /path/to/blacklist1 and blacklist2 (the latter must be placed in the
 - same folder as the configuration file)
```
 SecRule REQUEST_HEADERS:User-Agent "@pmFromFile /path/to/blacklist1 blacklist2" "id:167"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/pm_from_file.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/pm_from_file.h) and [src/operators/pm_from_file.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/pm_from_file.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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

- Files must contain exactly one phrase per line. End of line markers
(both LF and CRLF) will be stripped from each phrase and any
whitespace trimmed from both the beginning and the end. Empty lines
and comment lines (those beginning with the # character) will be
ignored.
- To allow easier inclusion of phrase files with rule sets, relative
paths may be used to the phrase files. In this case, the path of the
file containing the rule is prepended to the phrase file path.
- The @pm operator phrases do not support metacharacters. Because this
operator does not check for boundaries when matching, false positives
are possible in some cases. For example, if you want to use @pm for IP
address matching, the phrase 1.2.3.4 will potentially match more than
one IP address (e.g., it will also match 1.2.3.40 or 1.2.3.41). To
avoid the false positives, you can use your own boundaries in phrases.
For example, use /1.2.3.4/ instead of just 1.2.3.4. Then, in your
rules, also add the boundaries where appropriate. You will find a
complete example in the example.



## RblProvider

#### Description

Looks up the input value in the RBL (real-time block list) given as
parameter. The parameter can be an IPv4 address or a hostname.


&#x2718; Does not macro expansion


#### Syntax

```
@rbl service uri
```

#### Examples

 - Detect 15 or fewer headers in a request
```
 SecRule &REQUEST_HEADERS_NAMES "@le 15" "id:164"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/rbl.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/rbl.h) and [src/operators/rbl.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/rbl.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-09 | [0f361b7](https://github.com/SpiderLabs/ModSecurity/commit/0f361b70653c0f2a334c4e447803e530bb834c1d) | tags/v3.0.1~19 | [@zimmerle](https://github.com/zimmerle) | Adds capture action to RBL |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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

- If the RBL used is dnsbl.httpbl.org (Honeypot Project RBL) then the
SecHttpBlKey directive must specify the user's registered API key.
- If the RBL used is either multi.uribl.com or zen.spamhaus.org combined
RBLs, it is possible to also parse the return codes in the last octet
of the DNS response to identify which specific RBL the IP was found
in.
- This operator supports the "capture" action.



## Rx

#### Description

Performs a regular expression match of the pattern provided
as parameter. This is the default operator; the rules that do not
explicitly specify an operator default to @rx.


&#x2718; Does not macro expansion


#### Syntax

```
@rx regular_expression
```

#### Examples

 - Detect Nikto
```
 SecRule REQUEST_HEADERS:User-Agent "@rx nikto" phase:1,id:173,t:lowercase
```
 - Detect Nikto with a case-insensitive pattern
```
 SecRule REQUEST_HEADERS:User-Agent "@rx (?i)nikto" phase:1,id:174,t:none
```
 - Detect Nikto with a case-insensitive pattern
```
 SecRule REQUEST_HEADERS:User-Agent "(?i)nikto" "id:175"
```


#### Details

Regular expressions are handled by the PCRE library
http://www.pcre.org. ModSecurity compiles its regular expressions with
the following settings:

- The entire input is treated as a single line, even when there are
newline characters present.
- All matches are case-sensitive. If you wish to perform
case-insensitive matching, you can either use the lowercase
transformation function or force case-insensitive matching by
prefixing the regular expression pattern with the (?i) modifier (a
PCRE feature; you will find many similar features in the PCRE
documentation).
- The PCRE_DOTALL and PCRE_DOLLAR_ENDONLY flags are set during
compilation, meaning that a single dot will match any character,
including the newlines, and a $ end anchor will not match a trailing
newline character.
- Regular expressions are a very powerful tool. You are strongly advised
to read the PCRE documentation to get acquainted with its features.
<details><summary>Version history</summary>

Implementation at: [src/operators/rx.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/rx.h) and [src/operators/rx.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/rx.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-01 | [450c966](https://github.com/SpiderLabs/ModSecurity/commit/450c966da0d03daa077a2198f16514ec7fb3a2f4) | tags/v3.0.1~27 | [@zimmerle](https://github.com/zimmerle) | Fix a set of compilation warnings |
2018-02-02 | [de7c5c8](https://github.com/SpiderLabs/ModSecurity/commit/de7c5c89bb20e366b624c21b8fc66adf0301974a) | tags/v3.0.1~54 | [@zimmerle](https://github.com/zimmerle) | Using shared var for variables names |
2018-01-28 | [6f7fdd9](https://github.com/SpiderLabs/ModSecurity/commit/6f7fdd9493428d68403c8f599948d1a4c75262ea) | tags/v3.0.1~55 | [@zimmerle](https://github.com/zimmerle) | Using direct variable access instead m_collections |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2018-01-02 | [768a76a](https://github.com/SpiderLabs/ModSecurity/commit/768a76a61ee39df59dca13395829e2d411e91ff3) | tags/v3.0.1~68 | [@zimmerle](https://github.com/zimmerle) | perf. improvement/rx: Only compute dynamic regex in case of macro |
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

- This operator supports the "capture" action.



## StrEq

#### Description

Performs a string comparison and returns true if the parameter string is
identical to the input string. Macro expansion is performed on the
parameter string before comparison.


&#x2718; Does not macro expansion


#### Syntax

```
@streq string
```

#### Examples

 - Detect request parameters "foo" that do not # contain "bar", exactly.
```
 SecRule ARGS:foo "!@streq bar" "id:176"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/str_eq.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/str_eq.h) and [src/operators/str_eq.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/str_eq.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | tags/v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-07-27 | [170cb60](https://github.com/SpiderLabs/ModSecurity/commit/170cb60c8285140f92819c4e1a4ff89757294fb6) | tags/v3.0.0-rc1~785 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @streq operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Regression Tests</summary>

</details>



## StrMatch

#### Description

Performs a string match of the provided word against the desired
input value. The operator uses the pattern matching Boyer-Moore-Horspool
algorithm, which means that it is a single pattern matching operator.
This operator performs much better than a regular expression.


&#x2718; Does not macro expansion


#### Syntax

```
@le integer
```

#### Examples

 - Detect suspicious client by looking at the user agent identification
```
 SecRule REQUEST_HEADERS:User-Agent "@strmatch WebZIP" "id:177"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/str_match.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/str_match.h) and [src/operators/str_match.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/str_match.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | tags/v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-08-10 | [70c2621](https://github.com/SpiderLabs/ModSecurity/commit/70c2621af35a0c6e5cc7efadf4d30fdbd913cd4e) | tags/v3.0.0-rc1~737 | [@zimmerle](https://github.com/zimmerle) | Adds support to the strmatch operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Regression Tests</summary>

</details>



## UnconditionalMatch

#### Description

Will force the rule to always return true. This is similar to SecAction
however all actions that occur as a result of a rule matching will fire
such as the setting of MATCHED_VAR. This can also be part a chained
rule.


&#x2718; Does not macro expansion


#### Syntax

```
@le integer
```

#### Examples

```
 SecRule REMOTE_ADDR "@unconditionalMatch" "id:1000,phase:1,pass,nolog,t:hexEncode,setvar:TX.ip_hash=%{MATCHED_VAR}"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/unconditional_match.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/unconditional_match.h) and [src/operators/unconditional_match.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/unconditional_match.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-02 | [9cda4c0](https://github.com/SpiderLabs/ModSecurity/commit/9cda4c0be035e43e449c53f499d8cac069451e08) | tags/v3.0.0-rc1~202 | [@zimmerle](https://github.com/zimmerle) | cosmetics: Having the parser in a better shape regarding operators 1/2 |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-06-21 | [0d53dda](https://github.com/SpiderLabs/ModSecurity/commit/0d53dda1a1055b5ee328ef501fcfa11be67a9872) | tags/v3.0.0-rc1~377 | [@zimmerle](https://github.com/zimmerle) | Adds support to @unconditionalMatch |
</details>


<details><summary>Unit Tests</summary>

Total of 3 tests for this operator. Available at: [unconditionalMatch.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/unconditionalMatch.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | _null_ | True |
| _null_ | TestCase | True |
| TestCase | _null_ | True |
</details>


<details><summary>Regression Tests</summary>

</details>



## ValidateByteRange

#### Description

Validates that the byte values used in input fall into the range
specified by the operator parameter. This operator matches on an
input value that contains bytes that are not in the specified
range.

The validateByteRange is most useful when used to detect the presence
of NUL bytes, which don’t have a legitimate use, but which are often
used as an evasion technique.


&#x2718; Does not macro expansion


#### Syntax

```
@le integer
```

#### Examples

 - Enforce very strict byte range for request parameters (only
 - works for the applications that do not use the languages other
 - than English).
```
 SecRule ARGS "@validateByteRange 10, 13, 32-126" "id:178"
```
 - Do not allow NULL bytes
```
 SecRule ARGS "@validateByteRange 1-255" "id:179"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/validate_byte_range.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_byte_range.h) and [src/operators/validate_byte_range.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_byte_range.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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

- You can force requests to consist only of bytes from a certain byte
range. This can be useful to avoid stack overflow attacks (since they
usually contain "random" binary content). Default range values are 0
and 255, i.e. all byte values are allowed. This directive does not check
byte range in a POST payload when multipart/form-data encoding (file
upload) is used. Doing so would prevent binary files from being
uploaded. However, after the parameters are extracted from such request
they are checked for a valid range.



## ValidateDTD

#### Description

Validates the XML DOM tree against the supplied DTD. The DOM tree
must have been built previously using the XML request body processor.
This operator matches when the validation fails.


&#x2718; Does not macro expansion


#### Syntax

```
@validateDTD /path/to/file
```

#### Examples

 - Parse the request bodies that contain XML
```
 SecRule REQUEST_HEADERS:Content-Type ^text/xml$ "phase:1,id:180,nolog,pass,t:lowercase,ctl:requestBodyProcessor=XML"
```
 - Validate XML payload against DTD
```
 SecRule XML "@validateDTD /path/to/xml.dtd" "phase:2,id:181,deny,msg:'Failed DTD validation'"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/validate_dtd.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_dtd.h) and [src/operators/validate_dtd.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_dtd.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-02-21 | [ac10078](https://github.com/SpiderLabs/ModSecurity/commit/ac100785d1d7e82bbf522e6e06feec5bea243028) | tags/v3.0.1~50 | [@zimmerle](https://github.com/zimmerle) | Fix compilation issue while xml is disabled |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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

- You must enable the SecXmlExternalEntity directive.



## ValidateHash

#### Description

Validates REQUEST_URI that contains data protected by the hash engine.


&#x2718; Does not macro expansion


#### Syntax

```
@validatehash
```

#### Examples

 - Validates requested URI that matches a regular expression.
```
 SecRule REQUEST_URI "@validatehash" "product_info|product_list" "phase:1,deny,id:123456"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/validate_hash.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_hash.h) and [src/operators/validate_hash.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_hash.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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



## ValidateSchema

#### Description

Validates the XML DOM tree against the supplied XML Schema. The DOM tree
must have been built previously using the XML request body processor.
This operator matches when the validation fails.


&#x2718; Does not macro expansion


#### Syntax

```
@validateSchema /path/to/xml.xsd
```

#### Examples

 - Parse the request bodies that contain XML
```
 SecRule REQUEST_HEADERS:Content-Type ^text/xml$ "phase:1,id:190,nolog,pass,t:lowercase,ctl:requestBodyProcessor=XML"
```
 - Validate XML payload against DTD
```
 SecRule XML "@validateSchema /path/to/xml.xsd" "phase:2,id:191,deny,msg:'Failed DTD validation'"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/validate_schema.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_schema.h) and [src/operators/validate_schema.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_schema.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-02-21 | [ac10078](https://github.com/SpiderLabs/ModSecurity/commit/ac100785d1d7e82bbf522e6e06feec5bea243028) | tags/v3.0.1~50 | [@zimmerle](https://github.com/zimmerle) | Fix compilation issue while xml is disabled |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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

- You must enable the SecXmlExternalEntity directive.



## ValidateUrlEncoding

#### Description

Validates the URL-encoded characters in the provided input string.

ModSecurity will automatically decode the URL-encoded characters in
request parameters, which means that there is little sense in applying
the @validateUrlEncoding operator to them —that is, unless you know that
some of the request parameters were URL-encoded more than once. Use this
operator against raw input, or against the input that you know is
URL-encoded. For example, some applications will URL-encode cookies,
although that’s not in the standard. Because it is not in the standard,
ModSecurity will neither validate nor decode such encodings.


&#x2718; Does not macro expansion


#### Syntax

```
@validateUrlEncoding
```

#### Examples

 - Validate URL-encoded characters in the request URI
```
 SecRule REQUEST_URI_RAW "@validateUrlEncoding" "id:192"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/validate_url_encoding.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_url_encoding.h) and [src/operators/validate_url_encoding.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_url_encoding.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | tags/v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | tags/v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2017-01-02 | [9cda4c0](https://github.com/SpiderLabs/ModSecurity/commit/9cda4c0be035e43e449c53f499d8cac069451e08) | tags/v3.0.0-rc1~202 | [@zimmerle](https://github.com/zimmerle) | cosmetics: Having the parser in a better shape regarding operators 1/2 |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-17 | [ed86c24](https://github.com/SpiderLabs/ModSecurity/commit/ed86c24df60d9f206590113044774b0770d2408d) | tags/v3.0.0-rc1~631 | [@zimmerle](https://github.com/zimmerle) | Adds checks for the NO_LOGS definition and improved the vars resolution time |
2015-08-14 | [cff74e7](https://github.com/SpiderLabs/ModSecurity/commit/cff74e7ceafd00d836b273c1fd31ac5d1ca2eae1) | tags/v3.0.0-rc1~711 | [@zimmerle](https://github.com/zimmerle) | Fix ValidateUrlEncoding corner case |
2015-08-12 | [d5fe21c](https://github.com/SpiderLabs/ModSecurity/commit/d5fe21ce3c88a2e7339f1a7620e3b540a331edc6) | tags/v3.0.0-rc1~717 | [@zimmerle](https://github.com/zimmerle) | Code cosmetics: reduce the amount of cppcheck warnings |
2015-08-11 | [1b0a918](https://github.com/SpiderLabs/ModSecurity/commit/1b0a9183301a85d454c3c48882212d141586b0e9) | tags/v3.0.0-rc1~719 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @validateUrlEncoding operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 14 tests for this operator. Available at: [validateUrlEncoding.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/validateUrlEncoding.json)


_Showing the first 10 tests

| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | _null_ | False |
| Hello%20World! | _null_ | False |
| Hello+World! | _null_ | False |
| HelloWorld! | _null_ | False |
| %00Hello%20World! | _null_ | False |
| Hello%20World!%00 | _null_ | False |
| %00 | _null_ | False |
| %ff | _null_ | False |
| %0 | _null_ | True |
| %f | _null_ | True |
| % | _null_ | True |
</details>


<details><summary>Regression Tests</summary>

</details>



## ValidateUtf8Encoding

#### Description

Check whether the input is a valid UTF-8 string.


&#x2718; Does not macro expansion


#### Syntax

```
@validateUtf8Encoding
```

#### Examples

 - Make sure all request parameters contain only valid UTF-8
```
 SecRule ARGS "@validateUtf8Encoding" "id:193"
```


#### Details

The @validateUtf8Encoding operator detects the following problems:

- Not enough bytes : UTF-8 supports two-, three-, four-, five-, and
six-byte encodings. ModSecurity will locate cases when one or more
bytes is/are missing from a character.
- Invalid characters : The two most significant bits in most characters
should be fixed to 0x80. Some attack techniques use different values
as an evasion technique.
- Overlong characters : ASCII characters are mapped directly into UTF-8,
which means that an ASCII character is one UTF-8 character at the same
time. However, in UTF-8 many ASCII characters can also be encoded with
two, three, four, five, and six bytes. This is no longer legal in the
newer versions of Unicode, but many older implementations still
support it. The use of overlong UTF-8 characters is common for
evasion.
<details><summary>Version history</summary>

Implementation at: [src/operators/validate_utf8_encoding.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_utf8_encoding.h) and [src/operators/validate_utf8_encoding.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_utf8_encoding.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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

- Most, but not all applications use UTF-8. If you are dealing with an
application that does, validating that all request parameters are
valid UTF-8 strings is a great way to prevent a number of evasion
techniques that use the assorted UTF-8 weaknesses. False positives
are likely if you use this operator in an application that does not
use UTF-8.
- Many web servers will also allow UTF-8 in request URIs. If yours does,
you can verify the request URI using @validateUtf8Encoding.



## VerifyCC

#### Description

Detects credit card numbers in input. This operator will first use the
supplied regular expression to perform an initial match, following up
with the Luhn algorithm calculation to minimize false positives.


&#x2718; Does not macro expansion


#### Syntax

```
@verifyCC regex
```

#### Examples

 - Detect credit card numbers in parameters and prevent them from being logged to audit log
```
 SecRule ARGS "@verifyCC \d{13,16}" "phase:2,id:194,nolog,pass,msg:'Potential credit card number',sanitiseMatched"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/verify_cc.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/verify_cc.h) and [src/operators/verify_cc.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/verify_cc.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-09 | [df25c48](https://github.com/SpiderLabs/ModSecurity/commit/df25c48f53953578875bf3dc6a15665b6ff84ee1) | tags/v3.0.1~20 | [@zimmerle](https://github.com/zimmerle) | Adds capture action to verifyCC |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | tags/v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | tags/v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | tags/v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-09-20 | [ae8698d](https://github.com/SpiderLabs/ModSecurity/commit/ae8698d8cf94f89880e3a420c2783cb7b04f8eaa) | tags/v3.0.0-rc1~295 | Andrei Belov | Makes JIT support in PCRE to be optional |
2016-07-05 | [afd7a21](https://github.com/SpiderLabs/ModSecurity/commit/afd7a21d11854ec1510b5ab4430f4f4c5dc7377c) | tags/v3.0.0-rc1~352 | Alexey Zelkin | Correctly handle return values from pcre_study(3) |
2016-06-16 | [8b9041c](https://github.com/SpiderLabs/ModSecurity/commit/8b9041c2da73605fa50cd2641a23a4f1c05644ff) | tags/v3.0.0-rc1~395 | [@zimmerle](https://github.com/zimmerle) | Fix memory leak on VerifyCC operator |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | tags/v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | tags/v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | tags/v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | tags/v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-27 | [7afc079](https://github.com/SpiderLabs/ModSecurity/commit/7afc07914f319504552651643c7ae13aca021201) | tags/v3.0.0-rc1~578 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix static analysis warnings |
2015-10-27 | [93031d9](https://github.com/SpiderLabs/ModSecurity/commit/93031d93d08647ab9bde12a0ed2c8c89ee2dbaca) | tags/v3.0.0-rc1~580 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style issues |
2015-10-26 | [2a062b7](https://github.com/SpiderLabs/ModSecurity/commit/2a062b7fe20b2d40328a6e362f761ffe8d235ea2) | tags/v3.0.0-rc1~582 | [@zimmerle](https://github.com/zimmerle) | Not using pcrecpp on verifycc anymore |
2015-09-17 | [ed86c24](https://github.com/SpiderLabs/ModSecurity/commit/ed86c24df60d9f206590113044774b0770d2408d) | tags/v3.0.0-rc1~631 | [@zimmerle](https://github.com/zimmerle) | Adds checks for the NO_LOGS definition and improved the vars resolution time |
2015-08-12 | [d5fe21c](https://github.com/SpiderLabs/ModSecurity/commit/d5fe21ce3c88a2e7339f1a7620e3b540a331edc6) | tags/v3.0.0-rc1~717 | [@zimmerle](https://github.com/zimmerle) | Code cosmetics: reduce the amount of cppcheck warnings |
2015-08-12 | [21400ba](https://github.com/SpiderLabs/ModSecurity/commit/21400ba45407414d913d322e74c7819b097491f9) | tags/v3.0.0-rc1~718 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @verifyCC operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | tags/v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | tags/v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 69 tests for this operator. Available at: [verifyCC.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/verifyCC.json)


_Showing the first 10 tests

| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | d+ | False |
| _null_ | \d* | False |
| TestCase | (?:^|[^\d])(\d+)(?:[^\d]|$) | False |
| TestCase | TestCase | False |
| TestCase | .* | False |
| 5484605089158216 | (?:^|[^\d])(\d+)(?:[^\d]|$) | True |
| 5574407071707154 | (?:^|[^\d])(\d+)(?:[^\d]|$) | True |
| 5351341509714210 | (?:^|[^\d])(\d+)(?:[^\d]|$) | True |
| 5585166974020647 | (?:^|[^\d])(\d+)(?:[^\d]|$) | True |
| 5492180332479256 | (?:^|[^\d])(\d+)(?:[^\d]|$) | True |
| 5111178142162816 | (?:^|[^\d])(\d+)(?:[^\d]|$) | True |
</details>


<details><summary>Regression Tests</summary>

</details>



## VerifyCPF

#### Description

Detects CPF numbers (Brazilian social number) in input. This operator
will first use the supplied regular expression to perform an initial
match, following up with an algorithm calculation to minimize false
positives.


&#x2718; Does not macro expansion


#### Syntax

```
@verifyCPF regex
```

#### Examples

 - Detect CPF numbers in parameters and prevent them from being logged to audit log
```
 SecRule ARGS "@verifyCPF /^([0-9]{3}\.){2}[0-9]{3}-[0-9]{2}$/" "phase:2,id:195,nolog,pass,msg:'Potential CPF number',sanitiseMatched"
```


#### Details

None<details><summary>Version history</summary>

Implementation at: [src/operators/verify_cpf.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/verify_cpf.h) and [src/operators/verify_cpf.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/verify_cpf.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-08 | [0b494c4](https://github.com/SpiderLabs/ModSecurity/commit/0b494c4cdce62c6aa8770263e3f595c1882af619) | tags/v3.0.1~23 | [@zimmerle](https://github.com/zimmerle) | Adds capture action to verifyCPF |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-11-13 | [3fb71f3](https://github.com/SpiderLabs/ModSecurity/commit/3fb71f32d835480bad8a496c2ad422f6432b4ecc) | tags/v3.0.0~12 | [@zimmerle](https://github.com/zimmerle) | Coding style fixes |
2017-06-28 | [25175dd](https://github.com/SpiderLabs/ModSecurity/commit/25175dd80020a3c2836e3709fd1ce2e38fc3beee) | tags/v3.0.0-rc1~79 | [@zimmerle](https://github.com/zimmerle) | Adds support to verify CPF operator |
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



## VerifySSN

#### Description

Detects US social security numbers (SSN) in input. This operator will
first use the supplied regular expression to perform an initial match,
following up with an SSN algorithm calculation to minimize false
positives.


&#x2718; Does not macro expansion


#### Syntax

```
@verifySSN regex
```

#### Examples

 - Detect social security numbers in parameters and
 - prevent them from being logged to audit log
```
 SecRule ARGS "@verifySSN \d{3}-?\d{2}-?\d{4}" "phase:2,id:196,nolog,pass,msg:'Potential social security number',sanitiseMatched"
```


#### Details

A Social Security number is broken up into 3 sections:

- Area (3 digits)
- Group (2 digits)
- Serial (4 digits)

verifySSN checks:

- Must have 9 digits
- Cannot be a sequence number (ie,, 123456789, 012345678)
- Cannot be a repetition sequence number ( ie 11111111 , 222222222)
- Cannot have area and/or group and/or serial zeroed sequences
- Area code must be less than 740
- Area code must be different then 666
<details><summary>Version history</summary>

Implementation at: [src/operators/verify_ssn.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/verify_ssn.h) and [src/operators/verify_ssn.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/verify_ssn.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-09 | [77a885d](https://github.com/SpiderLabs/ModSecurity/commit/77a885da5f2dccd619bd532acccaa98d1d8546cf) | tags/v3.0.1~21 | [@zimmerle](https://github.com/zimmerle) | Adds capture action to verifySSN |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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



## Within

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

None<details><summary>Version history</summary>

Implementation at: [src/operators/within.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/within.h) and [src/operators/within.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/within.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [c68c4fa](https://github.com/SpiderLabs/ModSecurity/commit/c68c4faeab6f64a05e05dcfd47a6dcbd3a7fcd5a) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | tags/v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | tags/v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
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



