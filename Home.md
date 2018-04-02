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

