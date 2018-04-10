##### Table of Contents


Operators
 - [BeginsWith](#beginswith)
 - [Contains](#contains)
 - [ContainsWord](#containsword)
 - [DetectSQLi](#detectsqli)
 - [DetectXSS](#detectxss)
 - [EndsWith](#endswith)
 - [Eq](#eq)
 - [FuzzyHash](#fuzzyhash)
 - [Ge](#ge)
 - [GeoLookup](#geolookup)
 - [GsbLookup](#gsblookup)
 - [Gt](#gt)
 - [InspectFile](#inspectfile)
 - [IpMatch](#ipmatch)
 - [IpMatchFromFile](#ipmatchfromfile)
 - [Le](#le)
 - [Lt](#lt)
 - [NoMatch](#nomatch)
 - [PmFromFile](#pmfromfile)
 - [Rx](#rx)
 - [StrEq](#streq)
 - [StrMatch](#strmatch)
 - [UnconditionalMatch](#unconditionalmatch)
 - [ValidateByteRange](#validatebyterange)
 - [ValidateDTD](#validatedtd)
 - [ValidateHash](#validatehash)
 - [ValidateSchema](#validateschema)
 - [ValidateUrlEncoding](#validateurlencoding)
 - [ValidateUtf8Encoding](#validateutf8encoding)
 - [VerifyCC](#verifycc)
 - [VerifyCPF](#verifycpf)
 - [VerifySSN](#verifyssn)
 - [Within](#within)
Variables
 - [ARGS_COMBINED_SIZE](#args_combined_size)
 - [ARGS_GET_NAMES](#args_get_names)
 - [ARGS_GET](#args_get)
 - [ARGS_NAMES](#args_names)
 - [ARGS_POST_NAMES](#args_post_names)
 - [ARGS_POST](#args_post)
 - [ARGS](#args)
 - [AUTH_TYPE](#auth_type)
 - [DURATION](#duration)
 - [ENV](#env)
 - [FILES_COMBINED_SIZE](#files_combined_size)
 - [FILES_NAMES](#files_names)
 - [FILES_SIZES](#files_sizes)
 - [FILES_TMP_CONTENT](#files_tmp_content)
 - [FILES_TMPNAMES](#files_tmpnames)
 - [FILES](#files)
 - [FULL_REQUEST](#full_request)
 - [FULL_REQUEST_LENGTH](#full_request_length)
 - [GEO](#geo)
 - [HIGHEST_SEVERITY](#highest_severity)
 - [INBOUND_DATA_ERROR](#inbound_data_error)
 - [MATCHED_VAR](#matched_var)
 - [MATCHED_VAR_NAME](#matched_var_name)
 - [MATCHED_VARS_NAMES](#matched_vars_names)
 - [MATCHED_VARS](#matched_vars)
 - [MODSEC_BUILD](#modsec_build)
 - [MULTIPART_FILENAME](#multipart_filename)
 - [MULTIPART_NAME](#multipart_name)
 - [](#)
 - [](#)
 - [MULTIPART_CRLF_LF_LINES](#multipart_crlf_lf_lines)
 - [MULTIPART_DATA_AFTER](#multipart_data_after)
 - [MULTIPART_DATA_BEFORE](#multipart_data_before)
 - [MULTIPART_FILE_LIMIT_EXCEEDED](#multipart_file_limit_exceeded)
 - [MULTIPART_HEADER_FOLDING](#multipart_header_folding)
 - [MULTIPART_INVALID_HEADER_FOLDING](#multipart_invalid_header_folding)
 - [MULTIPART_INVALID_PART](#multipart_invalid_part)
 - [MULTIPART_INVALID_QUOTING](#multipart_invalid_quoting)
 - [MULTIPART_LF_LINE](#multipart_lf_line)
 - [MULTIPART_MISSING_SEMICOLON](#multipart_missing_semicolon)
 - [MULTIPART_STRICT_ERROR](#multipart_strict_error)
 - [MULTIPART_UNMATCHED_BOUNDARY](#multipart_unmatched_boundary)
 - [OUTBOUND_DATA_ERROR](#outbound_data_error)
 - [PATH_INFO](#path_info)
 - [QUERY_STRING](#query_string)
 - [REMOTE_ADDR](#remote_addr)
 - [REMOTE_HOST](#remote_host)
 - [REMOTE_PORT](#remote_port)
 - [REMOTE_USER](#remote_user)
 - [REQBODY_ERROR](#reqbody_error)
 - [REQBODY_ERROR_MSG](#reqbody_error_msg)
 - [REQBODY_PROCESSOR](#reqbody_processor)
 - [](#)
 - [ReqbodyProcessorErrorMsg](#reqbodyprocessorerrormsg)
 - [REQUEST_BASENAME](#request_basename)
 - [REQUEST_BODY](#request_body)
 - [REQUEST_BODY_LENGTH](#request_body_length)
 - [REQUEST_COOKIES_NAMES](#request_cookies_names)
 - [REQUEST_COOKIES](#request_cookies)
 - [REQUEST_FILENAME](#request_filename)
 - [REQUEST_HEADERS_NAMES](#request_headers_names)
 - [REQUEST_HEADERS](#request_headers)
 - [REQUEST_LINE](#request_line)
 - [](#)
 - [REQUEST_PROTOCOL](#request_protocol)
 - [REQUEST_URI](#request_uri)
 - [REQUEST_URI_RAW](#request_uri_raw)
 - [](#)
 - [RESPONSE_BODY](#response_body)
 - [RESPONSE_CONTENT_LENGTH](#response_content_length)
 - [RESPONSE_CONTENT_TYPE](#response_content_type)
 - [RESPONSE_HEADERS_NAMES](#response_headers_names)
 - [RESPONSE_HEADERS](#response_headers)
 - [RESPONSE_PROTOCOL](#response_protocol)
 - [RESPONSE_STATUS](#response_status)
 - [RULE](#rule)
 - [SERVER_ADDR](#server_addr)
 - [SERVER_NAME](#server_name)
 - [SERVER_PORT](#server_port)
 - [SESSIONID](#sessionid)
 - [SESSION](#session)
 - [STATUS](#status)
 - [TIME](#time)
 - [TIME_DAY](#time_day)
 - [TIME_EPOCH](#time_epoch)
 - [TIME_HOUR](#time_hour)
 - [TIME_MIN](#time_min)
 - [TIME_MON](#time_mon)
 - [TIME_SEC](#time_sec)
 - [TIME_WDAY](#time_wday)
 - [TIME_YEAR](#time_year)
 - [TX](#tx)
 - [UNIQUEID](#uniqueid)
 - [URLENCODED_ERROR](#urlencoded_error)
 - [USERID](#userid)
 - [USER](#user)
 - [WEBAPPID](#webappid)
 - [](#)
Actions




## BeginsWith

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/begins_with.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/begins_with.h) and [src/operators/begins_with.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/begins_with.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-11 | [3ab5c80](https://github.com/SpiderLabs/ModSecurity/commit/3ab5c8057dbaeec5b42f3280eb2dfc89606fa118) | v3.0.0-rc1~255 | [@zimmerle](https://github.com/zimmerle) | Updates the fuzzer sub-project |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-08-11 | [9a7506f](https://github.com/SpiderLabs/ModSecurity/commit/9a7506f9e9e7df46d2b26533426a7c5c37bce96e) | v3.0.0-rc1~725 | [@zimmerle](https://github.com/zimmerle) | Adds support to the beginsWith operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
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





## Contains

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/contains.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/contains.h) and [src/operators/contains.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/contains.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-05-05 | [d0e0002](https://github.com/SpiderLabs/ModSecurity/commit/d0e000228312d0f0be359ba7f1d8f562f95a16c8) | v3.0.0-rc1~445 | [@zimmerle](https://github.com/zimmerle) | Fix the regression tests as reported on #1142 |
2016-02-16 | [ed8b0c8](https://github.com/SpiderLabs/ModSecurity/commit/ed8b0c85d774ec6e4bf0a0ce3f85501fc929cf6a) | v3.0.0-rc1~477 | [@zimmerle](https://github.com/zimmerle) | Fix `capture' memory management |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-09-02 | [7afd931](https://github.com/SpiderLabs/ModSecurity/commit/7afd93196d0744a737f20361a599714ae7962b55) | v3.0.0-rc1~680 | [@zimmerle](https://github.com/zimmerle) | Adds contains to the list of operators compatibles with the capture action |
2015-07-27 | [4462fd8](https://github.com/SpiderLabs/ModSecurity/commit/4462fd84ecb59610ab45ff1b89d2ee765a45a796) | v3.0.0-rc1~787 | [@zimmerle](https://github.com/zimmerle) | Adds support to negative on the contains operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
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





## ContainsWord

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
#### Test Online

#### Details

The example would match on: -1 union *select* BENCHMARK(2142500,MD5(CHAR(115,113,108,109,97,112))) FROM wp_users WHERE ID=1 and (ascii(substr(user_login,1,1))&0x01=0) from wp_users where ID=1--
But not on:
Your site has a wide *select*ion of computers.
<details><summary>Version history</summary>

Implementation at: [src/operators/contains_word.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/contains_word.h) and [src/operators/contains_word.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/contains_word.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-08-10 | [64cbb15](https://github.com/SpiderLabs/ModSecurity/commit/64cbb15335f1b99126b7ed014384a3a688b708c1) | v3.0.0-rc1~730 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @containsWord operator |
2015-08-02 | [2f4d469](https://github.com/SpiderLabs/ModSecurity/commit/2f4d4691c9d0f0561b2cab8744c17100a7f2ef1d) | v3.0.0-rc1~774 | [@zimmerle](https://github.com/zimmerle) | Disables @containsWord operator to enable the libpcre migration |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 15 tests for this operator. Available at: [containsWord.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/containsWord.json)


_Showing the first 10 tests_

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





## DetectSQLi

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/detect_sqli.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/detect_sqli.h) and [src/operators/detect_sqli.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/detect_sqli.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-09 | [70ace0f](https://github.com/SpiderLabs/ModSecurity/commit/70ace0faa4fe274eafbeb06465e89c2ab459e553) | v3.0.1~18 | [@zimmerle](https://github.com/zimmerle) | Adds capture action to detectSQLi |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-02 | [9cda4c0](https://github.com/SpiderLabs/ModSecurity/commit/9cda4c0be035e43e449c53f499d8cac069451e08) | v3.0.0-rc1~202 | [@zimmerle](https://github.com/zimmerle) | cosmetics: Having the parser in a better shape regarding operators 1/2 |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-09-12 | [0a22f88](https://github.com/SpiderLabs/ModSecurity/commit/0a22f880ddfcd55401c02fc4207bac3fdd55044d) | v3.0.0-rc1~304 | [@zimmerle](https://github.com/zimmerle) | Adds support to custom operator's message in case of a match |
2016-02-16 | [ed8b0c8](https://github.com/SpiderLabs/ModSecurity/commit/ed8b0c85d774ec6e4bf0a0ce3f85501fc929cf6a) | v3.0.0-rc1~477 | [@zimmerle](https://github.com/zimmerle) | Fix `capture' memory management |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-18 | [de79848](https://github.com/SpiderLabs/ModSecurity/commit/de79848285020c5047d02a0e734efdf157d9c3f2) | v3.0.0-rc1~555 | [@zimmerle](https://github.com/zimmerle) | Code cosmetics |
2015-10-27 | [7afc079](https://github.com/SpiderLabs/ModSecurity/commit/7afc07914f319504552651643c7ae13aca021201) | v3.0.0-rc1~578 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix static analysis warnings |
2015-10-27 | [11a1045](https://github.com/SpiderLabs/ModSecurity/commit/11a1045f4797519a193e1b4f30518dfd3f111fce) | v3.0.0-rc1~579 | [@zimmerle](https://github.com/zimmerle) | Adds support to capture this fingerprint of the detectSQLi operator |
2015-09-17 | [ed86c24](https://github.com/SpiderLabs/ModSecurity/commit/ed86c24df60d9f206590113044774b0770d2408d) | v3.0.0-rc1~631 | [@zimmerle](https://github.com/zimmerle) | Adds checks for the NO_LOGS definition and improved the vars resolution time |
2015-08-13 | [1de6d07](https://github.com/SpiderLabs/ModSecurity/commit/1de6d07dfd680d27ba309b597f2a4b0abee901f2) | v3.0.0-rc1~712 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @detectSQLi operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 3 tests for this operator. Available at: [detectSQLi.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/detectSQLi.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
</details>





## DetectXSS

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/detect_xss.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/detect_xss.h) and [src/operators/detect_xss.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/detect_xss.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-09 | [22334c9](https://github.com/SpiderLabs/ModSecurity/commit/22334c9bb60e8e7fd072fba51fefe2b4a1c39abc) | v3.0.1~15 | Victor Hora | Adds capture action to detectXSS |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-02 | [9cda4c0](https://github.com/SpiderLabs/ModSecurity/commit/9cda4c0be035e43e449c53f499d8cac069451e08) | v3.0.0-rc1~202 | [@zimmerle](https://github.com/zimmerle) | cosmetics: Having the parser in a better shape regarding operators 1/2 |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-09-12 | [0a22f88](https://github.com/SpiderLabs/ModSecurity/commit/0a22f880ddfcd55401c02fc4207bac3fdd55044d) | v3.0.0-rc1~304 | [@zimmerle](https://github.com/zimmerle) | Adds support to custom operator's message in case of a match |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-27 | [7afc079](https://github.com/SpiderLabs/ModSecurity/commit/7afc07914f319504552651643c7ae13aca021201) | v3.0.0-rc1~578 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix static analysis warnings |
2015-09-17 | [ed86c24](https://github.com/SpiderLabs/ModSecurity/commit/ed86c24df60d9f206590113044774b0770d2408d) | v3.0.0-rc1~631 | [@zimmerle](https://github.com/zimmerle) | Adds checks for the NO_LOGS definition and improved the vars resolution time |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-08-13 | [4baee88](https://github.com/SpiderLabs/ModSecurity/commit/4baee88eb386f12d2eab2a24c0de6d95a2c74833) | v3.0.0-rc1~713 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @detectXSS operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 3 tests for this operator. Available at: [detectXSS.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/detectXSS.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
</details>





## EndsWith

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/ends_with.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ends_with.h) and [src/operators/ends_with.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ends_with.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-08-11 | [209a3db](https://github.com/SpiderLabs/ModSecurity/commit/209a3db47f33b20a250a6624bc03c0d3774f3970) | v3.0.0-rc1~726 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @endsWith operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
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





## Eq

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/eq.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/eq.h) and [src/operators/eq.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/eq.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-08-10 | [f62e17c](https://github.com/SpiderLabs/ModSecurity/commit/f62e17c67c6afdbbd4b0eecbab2f440b67ecf719) | v3.0.0-rc1~738 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @eq operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 13 tests for this operator. Available at: [eq.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/eq.json)


_Showing the first 10 tests_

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




#### Notes

- If a value is provided that cannot be converted to an integer
(i.e a string) this operator will treat that value as 0.



## FuzzyHash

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
#### Test Online

#### Details

For further information on ssdeep, visit its site:
http://ssdeep.sourceforge.net/
<details><summary>Version history</summary>

Implementation at: [src/operators/fuzzy_hash.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/fuzzy_hash.h) and [src/operators/fuzzy_hash.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/fuzzy_hash.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-12-05 | [e9f3312](https://github.com/SpiderLabs/ModSecurity/commit/e9f3312ea9f5ccc0fd1ad88b609b851924d9c6a3) | v3.0.0~4 | Izik Abramov | fixed compilation error with disable_debug_log flag |
2017-11-14 | [9c0ed61](https://github.com/SpiderLabs/ModSecurity/commit/9c0ed6109d05287bb506c87d39114ea85a3079b1) | v3.0.0~9 | [@zimmerle](https://github.com/zimmerle) | Fix assorted minor memory management issues |
2017-11-13 | [b7698d6](https://github.com/SpiderLabs/ModSecurity/commit/b7698d689947bcf3953e5b11c8fa7e9ff3f3e4b3) | v3.0.0~10 | [@zimmerle](https://github.com/zimmerle) | Fix memory leak in @fuzzyHash |
2017-11-13 | [3fb71f3](https://github.com/SpiderLabs/ModSecurity/commit/3fb71f32d835480bad8a496c2ad422f6432b4ecc) | v3.0.0~12 | [@zimmerle](https://github.com/zimmerle) | Coding style fixes |
2017-10-25 | [7622866](https://github.com/SpiderLabs/ModSecurity/commit/7622866f97befb54213e38c532676efa9c133dd8) | v3.0.0~33 | [@zimmerle](https://github.com/zimmerle) | Adds support for @fuzzyHash |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-18 | [ac10d88](https://github.com/SpiderLabs/ModSecurity/commit/ac10d8863cc29d16bbb84f27ba08edabaef64e71) | v3.0.0-rc1~532 | [@zimmerle](https://github.com/zimmerle) | Changes the operator evaluate method to only support two arguments |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>





## Ge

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
#### Test Online

#### Notes

- If a value is provided that cannot be converted to an integer
(i.e a string) this operator will treat that value as 0.


#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/ge.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ge.h) and [src/operators/ge.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ge.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-20 | [90c74be](https://github.com/SpiderLabs/ModSecurity/commit/90c74beca1544dc7c3b0364f9f078b4bd767d01b) | v3.0.0-rc1~599 | [@zimmerle](https://github.com/zimmerle) | Fix the init method signature in some operators |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-07-27 | [35901c1](https://github.com/SpiderLabs/ModSecurity/commit/35901c1ebedbe228e5fe21cfd7e69ba36b8e9870) | v3.0.0-rc1~786 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator ge |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 12 tests for this operator. Available at: [ge.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/ge.json)


_Showing the first 10 tests_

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





## GeoLookup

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
#### Test Online

#### Details

See the GEO variable for an example and more information on various
fields available.
<details><summary>Version history</summary>

Implementation at: [src/operators/geo_lookup.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/geo_lookup.h) and [src/operators/geo_lookup.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/geo_lookup.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-21 | [df169ea](https://github.com/SpiderLabs/ModSecurity/commit/df169ea1084fec81a1421b68cb2a806b7c2413cf) | v3.0.1~12 | [@zimmerle](https://github.com/zimmerle) | Adds support for libMaxMind |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2017-01-02 | [9cda4c0](https://github.com/SpiderLabs/ModSecurity/commit/9cda4c0be035e43e449c53f499d8cac069451e08) | v3.0.0-rc1~202 | [@zimmerle](https://github.com/zimmerle) | cosmetics: Having the parser in a better shape regarding operators 1/2 |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-20 | [09a9585](https://github.com/SpiderLabs/ModSecurity/commit/09a958544dd54e3b5705f98df93e5f82490b9597) | v3.0.0-rc1~551 | [@zimmerle](https://github.com/zimmerle) | Makes @geoLookup optional depending on the availability of libGeoIP |
2015-10-29 | [b6ae058](https://github.com/SpiderLabs/ModSecurity/commit/b6ae0585cde36cb93db3a5b6bf4ff53ed95ad686) | v3.0.0-rc1~574 | [@zimmerle](https://github.com/zimmerle) | Refactoring: Place m_variables inside Collections |
2015-10-28 | [787be98](https://github.com/SpiderLabs/ModSecurity/commit/787be9812267badbd788b951b66b98c1c154ff64) | v3.0.0-rc1~575 | [@zimmerle](https://github.com/zimmerle) | Refactoring: Pass all the control over the variables to the Variables class |
2015-08-02 | [8575c10](https://github.com/SpiderLabs/ModSecurity/commit/8575c1078164c0b6a4f65a32525482a917f02cc0) | v3.0.0-rc1~772 | [@zimmerle](https://github.com/zimmerle) | unit-test: Fix the geoip debug code |
2015-07-31 | [7ff38e9](https://github.com/SpiderLabs/ModSecurity/commit/7ff38e90188d32e632c52c6f365168407ff31d22) | v3.0.0-rc1~777 | [@zimmerle](https://github.com/zimmerle) | Temporarily disable Geo Lookup logs to avoid crash on unit tests |
2015-07-20 | [e189055](https://github.com/SpiderLabs/ModSecurity/commit/e189055ec326bcb7b0d303c27980d6acc845cb4d) | v3.0.0-rc1~841 | [@zimmerle](https://github.com/zimmerle) | Adds support to GeoIP operator and variables. |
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





## GsbLookup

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/gsblookup.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/gsblookup.h) and [src/operators/gsblookup.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/gsblookup.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-18 | [ac10d88](https://github.com/SpiderLabs/ModSecurity/commit/ac10d8863cc29d16bbb84f27ba08edabaef64e71) | v3.0.0-rc1~532 | [@zimmerle](https://github.com/zimmerle) | Changes the operator evaluate method to only support two arguments |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>





## Gt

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

 <details><summary>Version history</summary>

Implementation at: [src/operators/gt.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/gt.h) and [src/operators/gt.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/gt.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-07-27 | [235bf9c](https://github.com/SpiderLabs/ModSecurity/commit/235bf9c0108621109379fc53ecc476ebaab7c1cd) | v3.0.0-rc1~784 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator gt |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 12 tests for this operator. Available at: [gt.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/gt.json)


_Showing the first 10 tests_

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




- If a value is provided that cannot be converted to an
integer (i.e a string) this operator will treat that value as 0.
<details><summary>Version history</summary>

Implementation at: [src/operators/gt.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/gt.h) and [src/operators/gt.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/gt.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-07-27 | [235bf9c](https://github.com/SpiderLabs/ModSecurity/commit/235bf9c0108621109379fc53ecc476ebaab7c1cd) | v3.0.0-rc1~784 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator gt |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 12 tests for this operator. Available at: [gt.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/gt.json)


_Showing the first 10 tests_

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





## InspectFile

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/inspect_file.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/inspect_file.h) and [src/operators/inspect_file.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/inspect_file.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-21 | [138e301](https://github.com/SpiderLabs/ModSecurity/commit/138e301695d53680ddd51c52346b058ed42a6503) | v3.0.1~9 | Andrei Belov | Reverse logic of checking output in @inspectFile |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-11-13 | [3fb71f3](https://github.com/SpiderLabs/ModSecurity/commit/3fb71f32d835480bad8a496c2ad422f6432b4ecc) | v3.0.0~12 | [@zimmerle](https://github.com/zimmerle) | Coding style fixes |
2017-11-05 | [a676f31](https://github.com/SpiderLabs/ModSecurity/commit/a676f313c3f9277ae007b09d79fa698f61947ce6) | v3.0.0~26 | [@zimmerle](https://github.com/zimmerle) | Initial support for Lua script engine |
2017-10-31 | [1866a3a](https://github.com/SpiderLabs/ModSecurity/commit/1866a3a9eb59e293b12a5ca37513d3763b8bd5bb) | v3.0.0~27 | [@zimmerle](https://github.com/zimmerle) | Adds support for the @inspectFile operator |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-18 | [ac10d88](https://github.com/SpiderLabs/ModSecurity/commit/ac10d8863cc29d16bbb84f27ba08edabaef64e71) | v3.0.0-rc1~532 | [@zimmerle](https://github.com/zimmerle) | Changes the operator evaluate method to only support two arguments |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-20 | [90c74be](https://github.com/SpiderLabs/ModSecurity/commit/90c74beca1544dc7c3b0364f9f078b4bd767d01b) | v3.0.0-rc1~599 | [@zimmerle](https://github.com/zimmerle) | Fix the init method signature in some operators |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>





## IpMatch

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/ip_match.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ip_match.h) and [src/operators/ip_match.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ip_match.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-20 | [59af8ab](https://github.com/SpiderLabs/ModSecurity/commit/59af8ab842b09b436041b66bb9f58eb433d8207c) | v3.0.0-rc1~598 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: fixed the coding style |
2015-10-20 | [90c74be](https://github.com/SpiderLabs/ModSecurity/commit/90c74beca1544dc7c3b0364f9f078b4bd767d01b) | v3.0.0-rc1~599 | [@zimmerle](https://github.com/zimmerle) | Fix the init method signature in some operators |
2015-08-03 | [774d897](https://github.com/SpiderLabs/ModSecurity/commit/774d897351f24062712f89c046909755c8de1f6c) | v3.0.0-rc1~769 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator @ipMatchFromFile and @ipMatchF |
2015-07-30 | [f811ec6](https://github.com/SpiderLabs/ModSecurity/commit/f811ec65184640f84b7bdbd74a7bd6e296e0b803) | v3.0.0-rc1~778 | [@zimmerle](https://github.com/zimmerle) | Adds support to @ipMatch operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 3623 tests for this operator. Available at: [ipMatch.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/ipMatch.json)


_Showing the first 10 tests_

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





## IpMatchFromFile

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/ip_match_from_file.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ip_match_from_file.h) and [src/operators/ip_match_from_file.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/ip_match_from_file.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-02-26 | [dca6423](https://github.com/SpiderLabs/ModSecurity/commit/dca642369ea007ebe256675e7cf056cc73c9398c) | v3.0.1~36 | [@zimmerle](https://github.com/zimmerle) | Fix on top of #1677 |
2018-02-22 | [e3b6b4c](https://github.com/SpiderLabs/ModSecurity/commit/e3b6b4ccff5b4388bde4485049af382a21d4cbb8) | v3.0.1~47 | [@zimmerle](https://github.com/zimmerle) | Fix resource load on ip match from file |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [a88dc8e](https://github.com/SpiderLabs/ModSecurity/commit/a88dc8efa9160654b3f98fe719eb1b58f5ec1e0c) | v3.0.0-rc1~174 | [@zimmerle](https://github.com/zimmerle) | Changes the check script to detect segfaults |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-06 | [e54ef72](https://github.com/SpiderLabs/ModSecurity/commit/e54ef72051866ef56d53666df5693df7501c1bc0) | v3.0.0-rc1~613 | [@zimmerle](https://github.com/zimmerle) | Looks for external resources in the same path of the rule |
2015-08-03 | [774d897](https://github.com/SpiderLabs/ModSecurity/commit/774d897351f24062712f89c046909755c8de1f6c) | v3.0.0-rc1~769 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator @ipMatchFromFile and @ipMatchF |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>




#### Notes

- As of v2.9.0-RC1 this operator also supports to load content served
by an HTTPS server.
- When used with content served by a HTTPS server, the directive
SecRemoteRulesFailAction can be used to configure a warning instead of
an abort, when the remote content could not be retrieved.



## Le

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/le.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/le.h) and [src/operators/le.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/le.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-07-27 | [7b45542](https://github.com/SpiderLabs/ModSecurity/commit/7b4554216e95191e52f2a2a527450088dcd9e8d0) | v3.0.0-rc1~782 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator le |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 12 tests for this operator. Available at: [le.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/le.json)


_Showing the first 10 tests_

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




#### Notes

- If a value is provided that cannot be converted to an integer
(i.e a string) this operator will treat that value as 0.



## Lt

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/lt.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/lt.h) and [src/operators/lt.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/lt.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-07-27 | [606f03b](https://github.com/SpiderLabs/ModSecurity/commit/606f03be4373a70e3ece5bbb0c465a4bb49202b3) | v3.0.0-rc1~783 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator gt |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 12 tests for this operator. Available at: [lt.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/lt.json)


_Showing the first 10 tests_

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




#### Notes

- If a value is provided that cannot be converted to an integer
(i.e a string) this operator will treat that value as 0.



## NoMatch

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/no_match.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/no_match.h) and [src/operators/no_match.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/no_match.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-19 | [a88dc8e](https://github.com/SpiderLabs/ModSecurity/commit/a88dc8efa9160654b3f98fe719eb1b58f5ec1e0c) | v3.0.0-rc1~174 | [@zimmerle](https://github.com/zimmerle) | Changes the check script to detect segfaults |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-08-13 | [ad65a1a](https://github.com/SpiderLabs/ModSecurity/commit/ad65a1abeaadd7d7afcc6f76e4b68332058d6966) | v3.0.0-rc1~715 | [@zimmerle](https://github.com/zimmerle) | Adds @noMatch operator |
</details>


<details><summary>Unit Tests</summary>

Total of 3 tests for this operator. Available at: [noMatch.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/noMatch.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | _null_ | False |
| _null_ | TestCase | False |
| TestCase | _null_ | False |
</details>





## PmFromFile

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/pm_from_file.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/pm_from_file.h) and [src/operators/pm_from_file.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/pm_from_file.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-09-07 | [1c91e80](https://github.com/SpiderLabs/ModSecurity/commit/1c91e807778f826b20d45abcef9a204e8f313d01) | v3.0.0~66 | [@zimmerle](https://github.com/zimmerle) | Extends acmp_prepare to pm_from_file |
2017-05-02 | [c97db2f](https://github.com/SpiderLabs/ModSecurity/commit/c97db2f36191371a1d9ce69a18385a12fcfcf2a4) | v3.0.0-rc1~109 | [@zimmerle](https://github.com/zimmerle) | Adds verbose message when a resource is not found. |
2017-01-19 | [a88dc8e](https://github.com/SpiderLabs/ModSecurity/commit/a88dc8efa9160654b3f98fe719eb1b58f5ec1e0c) | v3.0.0-rc1~174 | [@zimmerle](https://github.com/zimmerle) | Changes the check script to detect segfaults |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [424418f](https://github.com/SpiderLabs/ModSecurity/commit/424418f54b540d90821947d90665786725608035) | v3.0.0-rc1~263 | [@zimmerle](https://github.com/zimmerle) | Renames msc_system.[h|cc] to system.[h|cc] |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-11-03 | [507ec44](https://github.com/SpiderLabs/ModSecurity/commit/507ec44cc2b4366a7ab4107ec9b15eb74416abd1) | v3.0.0-rc1~269 | [@zimmerle](https://github.com/zimmerle) | Refactoring on `utils.cc' and adjacents |
2016-11-03 | [f1e742c](https://github.com/SpiderLabs/ModSecurity/commit/f1e742c159b7bfd05a1319a9579a428c62364310) | v3.0.0-rc1~272 | [@zimmerle](https://github.com/zimmerle) | Moves system related functions from `utils' to `utils/system' |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-07-12 | [4cf6c71](https://github.com/SpiderLabs/ModSecurity/commit/4cf6c714ac40b8ef70931bb6ad9f079c1349ad94) | v3.0.0-rc1~328 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-30 | [48704c2](https://github.com/SpiderLabs/ModSecurity/commit/48704c27a9016bbc9b2e72034782fc13ace2c58a) | v3.0.0-rc1~572 | [@zimmerle](https://github.com/zimmerle) | Removes some memory leaks |
2015-10-06 | [e54ef72](https://github.com/SpiderLabs/ModSecurity/commit/e54ef72051866ef56d53666df5693df7501c1bc0) | v3.0.0-rc1~613 | [@zimmerle](https://github.com/zimmerle) | Looks for external resources in the same path of the rule |
2015-08-04 | [0720fd4](https://github.com/SpiderLabs/ModSecurity/commit/0720fd4790de924ea20d28dfd076590ed54940c6) | v3.0.0-rc1~765 | [@zimmerle](https://github.com/zimmerle) | Adds operator @pmFromFile and @pmF |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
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



## Rx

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
#### Test Online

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
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-01 | [450c966](https://github.com/SpiderLabs/ModSecurity/commit/450c966da0d03daa077a2198f16514ec7fb3a2f4) | v3.0.1~27 | [@zimmerle](https://github.com/zimmerle) | Fix a set of compilation warnings |
2018-02-02 | [de7c5c8](https://github.com/SpiderLabs/ModSecurity/commit/de7c5c89bb20e366b624c21b8fc66adf0301974a) | v3.0.1~54 | [@zimmerle](https://github.com/zimmerle) | Using shared var for variables names |
2018-01-28 | [6f7fdd9](https://github.com/SpiderLabs/ModSecurity/commit/6f7fdd9493428d68403c8f599948d1a4c75262ea) | v3.0.1~55 | [@zimmerle](https://github.com/zimmerle) | Using direct variable access instead m_collections |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2018-01-02 | [768a76a](https://github.com/SpiderLabs/ModSecurity/commit/768a76a61ee39df59dca13395829e2d411e91ff3) | v3.0.1~68 | [@zimmerle](https://github.com/zimmerle) | perf. improvement/rx: Only compute dynamic regex in case of macro |
2017-10-06 | [fa7973a](https://github.com/SpiderLabs/ModSecurity/commit/fa7973a4ef99b0d91122d16ffee51744288d037f) | v3.0.0~54 | [@zimmerle](https://github.com/zimmerle) | Removes a regex optimization added at #1536 |
2017-08-17 | [a760302](https://github.com/SpiderLabs/ModSecurity/commit/a76030256ea914ca7bedf1a6636b4a3e3afa8713) | v3.0.0~57 | asterite | support macro expansion in @rx |
2017-08-03 | [3a048ee](https://github.com/SpiderLabs/ModSecurity/commit/3a048ee2dbb1078f23404f886945b760a27c68aa) | v3.0.0-rc1~10 | michaelgranzow-avi | Support --enable-debug-logs=no option of configure script (#2) |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2017-01-02 | [9cda4c0](https://github.com/SpiderLabs/ModSecurity/commit/9cda4c0be035e43e449c53f499d8cac069451e08) | v3.0.0-rc1~202 | [@zimmerle](https://github.com/zimmerle) | cosmetics: Having the parser in a better shape regarding operators 1/2 |
2016-11-29 | [e6b5801](https://github.com/SpiderLabs/ModSecurity/commit/e6b58014dbffb744fb27a353383fac5752e791a4) | v3.0.0-rc1~235 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix some static analysis report |
2016-11-23 | [eecb90c](https://github.com/SpiderLabs/ModSecurity/commit/eecb90cfd0cfdfc914091a16d5e2303b78a03d85) | v3.0.0-rc1~242 | [@zimmerle](https://github.com/zimmerle) | setvar: needs review |
2016-11-22 | [c339194](https://github.com/SpiderLabs/ModSecurity/commit/c339194c02d7bfb883131da2eb176a6a4b061ab5) | v3.0.0-rc1~243 | [@zimmerle](https://github.com/zimmerle) | Changes operator rx to use regexp::searchAll |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2016-05-05 | [d0e0002](https://github.com/SpiderLabs/ModSecurity/commit/d0e000228312d0f0be359ba7f1d8f562f95a16c8) | v3.0.0-rc1~445 | [@zimmerle](https://github.com/zimmerle) | Fix the regression tests as reported on #1142 |
2016-02-16 | [ed8b0c8](https://github.com/SpiderLabs/ModSecurity/commit/ed8b0c85d774ec6e4bf0a0ce3f85501fc929cf6a) | v3.0.0-rc1~477 | [@zimmerle](https://github.com/zimmerle) | Fix `capture' memory management |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-16 | [c800214](https://github.com/SpiderLabs/ModSecurity/commit/c800214e6d6d1242640a3d140fc410caf19a0dc2) | v3.0.0-rc1~607 | [@zimmerle](https://github.com/zimmerle) | Fix pcre_exec matched string |
2015-10-06 | [e54ef72](https://github.com/SpiderLabs/ModSecurity/commit/e54ef72051866ef56d53666df5693df7501c1bc0) | v3.0.0-rc1~613 | [@zimmerle](https://github.com/zimmerle) | Looks for external resources in the same path of the rule |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-09-17 | [2451bf0](https://github.com/SpiderLabs/ModSecurity/commit/2451bf05d733e90e5daad5c8071feb4c01574785) | v3.0.0-rc1~630 | [@zimmerle](https://github.com/zimmerle) | Using pcre (with JIT) instead of pcrecpp |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-08-22 | [1065e29](https://github.com/SpiderLabs/ModSecurity/commit/1065e297b2e44c31f0e25dc42c54507fd97e1e1b) | v3.0.0-rc1~701 | [@zimmerle](https://github.com/zimmerle) | Fix several minor issues on the seclang grammar |
2015-08-05 | [4f47651](https://github.com/SpiderLabs/ModSecurity/commit/4f47651a6f68ae7aae1427c3f9070262ca0bbb85) | v3.0.0-rc1~763 | [@zimmerle](https://github.com/zimmerle) | Adds variable TX and action "capture". |
2015-08-03 | [6cd4c04](https://github.com/SpiderLabs/ModSecurity/commit/6cd4c0492aec84bc61d6936bad4051d6390f88dc) | v3.0.0-rc1~770 | [@zimmerle](https://github.com/zimmerle) | Adds support to the Rx operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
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




#### Notes

- This operator supports the "capture" action.



## StrEq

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/str_eq.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/str_eq.h) and [src/operators/str_eq.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/str_eq.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-07-27 | [170cb60](https://github.com/SpiderLabs/ModSecurity/commit/170cb60c8285140f92819c4e1a4ff89757294fb6) | v3.0.0-rc1~785 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @streq operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>





## StrMatch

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/str_match.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/str_match.h) and [src/operators/str_match.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/str_match.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-16 | [9d60dc6](https://github.com/SpiderLabs/ModSecurity/commit/9d60dc6df86a1bf73fc94fc291fa4b69abd9ad19) | v3.0.0-rc1~647 | [@zimmerle](https://github.com/zimmerle) | Adds macro expansion for all operators |
2015-08-10 | [70c2621](https://github.com/SpiderLabs/ModSecurity/commit/70c2621af35a0c6e5cc7efadf4d30fdbd913cd4e) | v3.0.0-rc1~737 | [@zimmerle](https://github.com/zimmerle) | Adds support to the strmatch operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>





## UnconditionalMatch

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/unconditional_match.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/unconditional_match.h) and [src/operators/unconditional_match.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/unconditional_match.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-02 | [9cda4c0](https://github.com/SpiderLabs/ModSecurity/commit/9cda4c0be035e43e449c53f499d8cac069451e08) | v3.0.0-rc1~202 | [@zimmerle](https://github.com/zimmerle) | cosmetics: Having the parser in a better shape regarding operators 1/2 |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-06-21 | [0d53dda](https://github.com/SpiderLabs/ModSecurity/commit/0d53dda1a1055b5ee328ef501fcfa11be67a9872) | v3.0.0-rc1~377 | [@zimmerle](https://github.com/zimmerle) | Adds support to @unconditionalMatch |
</details>


<details><summary>Unit Tests</summary>

Total of 3 tests for this operator. Available at: [unconditionalMatch.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/unconditionalMatch.json)


| Input | Parameter | Result |
|:----:|:---:|:---:|
| _null_ | _null_ | True |
| _null_ | TestCase | True |
| TestCase | _null_ | True |
</details>





## ValidateByteRange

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/validate_byte_range.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_byte_range.h) and [src/operators/validate_byte_range.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_byte_range.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-08-02 | [86e74fa](https://github.com/SpiderLabs/ModSecurity/commit/86e74fac58c0273d4d2bd07119a6df3690bd9603) | v3.0.0-rc1~21 | asterite | validateByteRange: correctly handle bytes > 127 |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-08-26 | [fb0afdb](https://github.com/SpiderLabs/ModSecurity/commit/fb0afdb34b9c7c6f26aba666188a3111c0c5cd85) | v3.0.0-rc1~309 | [@zimmerle](https://github.com/zimmerle) | Fix @validateByteRange initialization |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-06 | [e54ef72](https://github.com/SpiderLabs/ModSecurity/commit/e54ef72051866ef56d53666df5693df7501c1bc0) | v3.0.0-rc1~613 | [@zimmerle](https://github.com/zimmerle) | Looks for external resources in the same path of the rule |
2015-08-11 | [a324ff9](https://github.com/SpiderLabs/ModSecurity/commit/a324ff9317db16cecac711b2b32cf682e063bf74) | v3.0.0-rc1~723 | [@zimmerle](https://github.com/zimmerle) | Fix validate byte range table initizliation |
2015-08-10 | [2f81b62](https://github.com/SpiderLabs/ModSecurity/commit/2f81b62d1710666701efb955a44e97dc657d41b5) | v3.0.0-rc1~731 | [@zimmerle](https://github.com/zimmerle) | Adds missing return to ValidateByteRange::init |
2015-08-02 | [3a4cef6](https://github.com/SpiderLabs/ModSecurity/commit/3a4cef6fb19853c0ae0fb2476784a3188bd1f869) | v3.0.0-rc1~771 | [@zimmerle](https://github.com/zimmerle) | cosmetic: Fix ValidateByteRange coding style. |
2015-07-27 | [a05fa82](https://github.com/SpiderLabs/ModSecurity/commit/a05fa8287bf0c38e1e5c5f18aff2d9fba83c6efd) | v3.0.0-rc1~780 | [@zimmerle](https://github.com/zimmerle) | Adds support to the validateByteRange operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/validate_dtd.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_dtd.h) and [src/operators/validate_dtd.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_dtd.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-02-21 | [ac10078](https://github.com/SpiderLabs/ModSecurity/commit/ac100785d1d7e82bbf522e6e06feec5bea243028) | v3.0.1~50 | [@zimmerle](https://github.com/zimmerle) | Fix compilation issue while xml is disabled |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-08-03 | [3a048ee](https://github.com/SpiderLabs/ModSecurity/commit/3a048ee2dbb1078f23404f886945b760a27c68aa) | v3.0.0-rc1~10 | michaelgranzow-avi | Support --enable-debug-logs=no option of configure script (#2) |
2017-05-02 | [c97db2f](https://github.com/SpiderLabs/ModSecurity/commit/c97db2f36191371a1d9ce69a18385a12fcfcf2a4) | v3.0.0-rc1~109 | [@zimmerle](https://github.com/zimmerle) | Adds verbose message when a resource is not found. |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [424418f](https://github.com/SpiderLabs/ModSecurity/commit/424418f54b540d90821947d90665786725608035) | v3.0.0-rc1~263 | [@zimmerle](https://github.com/zimmerle) | Renames msc_system.[h|cc] to system.[h|cc] |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-11-03 | [507ec44](https://github.com/SpiderLabs/ModSecurity/commit/507ec44cc2b4366a7ab4107ec9b15eb74416abd1) | v3.0.0-rc1~269 | [@zimmerle](https://github.com/zimmerle) | Refactoring on `utils.cc' and adjacents |
2016-11-03 | [f1e742c](https://github.com/SpiderLabs/ModSecurity/commit/f1e742c159b7bfd05a1319a9579a428c62364310) | v3.0.0-rc1~272 | [@zimmerle](https://github.com/zimmerle) | Moves system related functions from `utils' to `utils/system' |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2016-05-18 | [f989ecd](https://github.com/SpiderLabs/ModSecurity/commit/f989ecd5cb73046ef4a64b032eb6bc8d737c520c) | v3.0.0-rc1~429 | [@zimmerle](https://github.com/zimmerle) | Adds support to SecXMLExternalEntity |
2016-05-12 | [3e8defb](https://github.com/SpiderLabs/ModSecurity/commit/3e8defb853313ee6401b5a388367be5dba140bd2) | v3.0.0-rc1~436 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator @validateDTD |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-18 | [ac10d88](https://github.com/SpiderLabs/ModSecurity/commit/ac10d8863cc29d16bbb84f27ba08edabaef64e71) | v3.0.0-rc1~532 | [@zimmerle](https://github.com/zimmerle) | Changes the operator evaluate method to only support two arguments |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>




#### Notes

- You must enable the SecXmlExternalEntity directive.



## ValidateHash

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/validate_hash.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_hash.h) and [src/operators/validate_hash.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_hash.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-18 | [ac10d88](https://github.com/SpiderLabs/ModSecurity/commit/ac10d8863cc29d16bbb84f27ba08edabaef64e71) | v3.0.0-rc1~532 | [@zimmerle](https://github.com/zimmerle) | Changes the operator evaluate method to only support two arguments |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>





## ValidateSchema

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/validate_schema.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_schema.h) and [src/operators/validate_schema.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_schema.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-02-21 | [ac10078](https://github.com/SpiderLabs/ModSecurity/commit/ac100785d1d7e82bbf522e6e06feec5bea243028) | v3.0.1~50 | [@zimmerle](https://github.com/zimmerle) | Fix compilation issue while xml is disabled |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-10-10 | [41bf7f7](https://github.com/SpiderLabs/ModSecurity/commit/41bf7f716bb2e3bbb91bc4d7931a52c7e23f66b7) | v3.0.0~47 | [@zimmerle](https://github.com/zimmerle) | Calls xml init and xml cleanup to avoid memory leak |
2017-08-03 | [3a048ee](https://github.com/SpiderLabs/ModSecurity/commit/3a048ee2dbb1078f23404f886945b760a27c68aa) | v3.0.0-rc1~10 | michaelgranzow-avi | Support --enable-debug-logs=no option of configure script (#2) |
2017-05-02 | [c97db2f](https://github.com/SpiderLabs/ModSecurity/commit/c97db2f36191371a1d9ce69a18385a12fcfcf2a4) | v3.0.0-rc1~109 | [@zimmerle](https://github.com/zimmerle) | Adds verbose message when a resource is not found. |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-12-28 | [88fb456](https://github.com/SpiderLabs/ModSecurity/commit/88fb456a16de5a811298edeb253c080fb4f0b274) | v3.0.0-rc1~217 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Reduces the static analysis warnings |
2016-11-04 | [424418f](https://github.com/SpiderLabs/ModSecurity/commit/424418f54b540d90821947d90665786725608035) | v3.0.0-rc1~263 | [@zimmerle](https://github.com/zimmerle) | Renames msc_system.[h|cc] to system.[h|cc] |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-11-03 | [f1e742c](https://github.com/SpiderLabs/ModSecurity/commit/f1e742c159b7bfd05a1319a9579a428c62364310) | v3.0.0-rc1~272 | [@zimmerle](https://github.com/zimmerle) | Moves system related functions from `utils' to `utils/system' |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2016-05-18 | [f989ecd](https://github.com/SpiderLabs/ModSecurity/commit/f989ecd5cb73046ef4a64b032eb6bc8d737c520c) | v3.0.0-rc1~429 | [@zimmerle](https://github.com/zimmerle) | Adds support to SecXMLExternalEntity |
2016-05-11 | [6a40752](https://github.com/SpiderLabs/ModSecurity/commit/6a4075250045ca8a37049ce010a5212611db5e5a) | v3.0.0-rc1~437 | [@zimmerle](https://github.com/zimmerle) | Adds XML variable, xml body request processor and @validateSchema |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-18 | [ac10d88](https://github.com/SpiderLabs/ModSecurity/commit/ac10d8863cc29d16bbb84f27ba08edabaef64e71) | v3.0.0-rc1~532 | [@zimmerle](https://github.com/zimmerle) | Changes the operator evaluate method to only support two arguments |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>




#### Notes

- You must enable the SecXmlExternalEntity directive.



## ValidateUrlEncoding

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/validate_url_encoding.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_url_encoding.h) and [src/operators/validate_url_encoding.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/validate_url_encoding.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2017-01-02 | [9cda4c0](https://github.com/SpiderLabs/ModSecurity/commit/9cda4c0be035e43e449c53f499d8cac069451e08) | v3.0.0-rc1~202 | [@zimmerle](https://github.com/zimmerle) | cosmetics: Having the parser in a better shape regarding operators 1/2 |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-17 | [ed86c24](https://github.com/SpiderLabs/ModSecurity/commit/ed86c24df60d9f206590113044774b0770d2408d) | v3.0.0-rc1~631 | [@zimmerle](https://github.com/zimmerle) | Adds checks for the NO_LOGS definition and improved the vars resolution time |
2015-08-14 | [cff74e7](https://github.com/SpiderLabs/ModSecurity/commit/cff74e7ceafd00d836b273c1fd31ac5d1ca2eae1) | v3.0.0-rc1~711 | [@zimmerle](https://github.com/zimmerle) | Fix ValidateUrlEncoding corner case |
2015-08-12 | [d5fe21c](https://github.com/SpiderLabs/ModSecurity/commit/d5fe21ce3c88a2e7339f1a7620e3b540a331edc6) | v3.0.0-rc1~717 | [@zimmerle](https://github.com/zimmerle) | Code cosmetics: reduce the amount of cppcheck warnings |
2015-08-11 | [1b0a918](https://github.com/SpiderLabs/ModSecurity/commit/1b0a9183301a85d454c3c48882212d141586b0e9) | v3.0.0-rc1~719 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @validateUrlEncoding operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 14 tests for this operator. Available at: [validateUrlEncoding.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/validateUrlEncoding.json)


_Showing the first 10 tests_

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





## ValidateUtf8Encoding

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
#### Test Online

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
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-02 | [9cda4c0](https://github.com/SpiderLabs/ModSecurity/commit/9cda4c0be035e43e449c53f499d8cac069451e08) | v3.0.0-rc1~202 | [@zimmerle](https://github.com/zimmerle) | cosmetics: Having the parser in a better shape regarding operators 1/2 |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-09-17 | [ed86c24](https://github.com/SpiderLabs/ModSecurity/commit/ed86c24df60d9f206590113044774b0770d2408d) | v3.0.0-rc1~631 | [@zimmerle](https://github.com/zimmerle) | Adds checks for the NO_LOGS definition and improved the vars resolution time |
2015-08-10 | [f231df1](https://github.com/SpiderLabs/ModSecurity/commit/f231df16ad46cc272345fb152ddc239a6ef8604a) | v3.0.0-rc1~735 | [@zimmerle](https://github.com/zimmerle) | Adds support to the ValidateUtf8Encoding operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 32 tests for this operator. Available at: [validateUtf8Encoding.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/validateUtf8Encoding.json)


_Showing the first 10 tests_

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/verify_cc.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/verify_cc.h) and [src/operators/verify_cc.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/verify_cc.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-09 | [df25c48](https://github.com/SpiderLabs/ModSecurity/commit/df25c48f53953578875bf3dc6a15665b6ff84ee1) | v3.0.1~20 | [@zimmerle](https://github.com/zimmerle) | Adds capture action to verifyCC |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-09-20 | [ae8698d](https://github.com/SpiderLabs/ModSecurity/commit/ae8698d8cf94f89880e3a420c2783cb7b04f8eaa) | v3.0.0-rc1~295 | Andrei Belov | Makes JIT support in PCRE to be optional |
2016-07-05 | [afd7a21](https://github.com/SpiderLabs/ModSecurity/commit/afd7a21d11854ec1510b5ab4430f4f4c5dc7377c) | v3.0.0-rc1~352 | Alexey Zelkin | Correctly handle return values from pcre_study(3) |
2016-06-16 | [8b9041c](https://github.com/SpiderLabs/ModSecurity/commit/8b9041c2da73605fa50cd2641a23a4f1c05644ff) | v3.0.0-rc1~395 | [@zimmerle](https://github.com/zimmerle) | Fix memory leak on VerifyCC operator |
2016-06-15 | [9919026](https://github.com/SpiderLabs/ModSecurity/commit/99190266201fe5e18a64e3c35d1c5adc273ff238) | v3.0.0-rc1~402 | [@zimmerle](https://github.com/zimmerle) | Fixes regarding memory management |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-10-27 | [7afc079](https://github.com/SpiderLabs/ModSecurity/commit/7afc07914f319504552651643c7ae13aca021201) | v3.0.0-rc1~578 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix static analysis warnings |
2015-10-27 | [93031d9](https://github.com/SpiderLabs/ModSecurity/commit/93031d93d08647ab9bde12a0ed2c8c89ee2dbaca) | v3.0.0-rc1~580 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style issues |
2015-10-26 | [2a062b7](https://github.com/SpiderLabs/ModSecurity/commit/2a062b7fe20b2d40328a6e362f761ffe8d235ea2) | v3.0.0-rc1~582 | [@zimmerle](https://github.com/zimmerle) | Not using pcrecpp on verifycc anymore |
2015-09-17 | [ed86c24](https://github.com/SpiderLabs/ModSecurity/commit/ed86c24df60d9f206590113044774b0770d2408d) | v3.0.0-rc1~631 | [@zimmerle](https://github.com/zimmerle) | Adds checks for the NO_LOGS definition and improved the vars resolution time |
2015-08-12 | [d5fe21c](https://github.com/SpiderLabs/ModSecurity/commit/d5fe21ce3c88a2e7339f1a7620e3b540a331edc6) | v3.0.0-rc1~717 | [@zimmerle](https://github.com/zimmerle) | Code cosmetics: reduce the amount of cppcheck warnings |
2015-08-12 | [21400ba](https://github.com/SpiderLabs/ModSecurity/commit/21400ba45407414d913d322e74c7819b097491f9) | v3.0.0-rc1~718 | [@zimmerle](https://github.com/zimmerle) | Adds support to the @verifyCC operator |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>


<details><summary>Unit Tests</summary>

Total of 69 tests for this operator. Available at: [verifyCC.json](https://github.com/SpiderLabs/secrules-language-tests/blob/master/operators/verifyCC.json)


_Showing the first 10 tests_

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





## VerifyCPF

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/verify_cpf.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/verify_cpf.h) and [src/operators/verify_cpf.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/verify_cpf.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-08 | [0b494c4](https://github.com/SpiderLabs/ModSecurity/commit/0b494c4cdce62c6aa8770263e3f595c1882af619) | v3.0.1~23 | [@zimmerle](https://github.com/zimmerle) | Adds capture action to verifyCPF |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-11-13 | [3fb71f3](https://github.com/SpiderLabs/ModSecurity/commit/3fb71f32d835480bad8a496c2ad422f6432b4ecc) | v3.0.0~12 | [@zimmerle](https://github.com/zimmerle) | Coding style fixes |
2017-06-28 | [25175dd](https://github.com/SpiderLabs/ModSecurity/commit/25175dd80020a3c2836e3709fd1ce2e38fc3beee) | v3.0.0-rc1~79 | [@zimmerle](https://github.com/zimmerle) | Adds support to verify CPF operator |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-18 | [ac10d88](https://github.com/SpiderLabs/ModSecurity/commit/ac10d8863cc29d16bbb84f27ba08edabaef64e71) | v3.0.0-rc1~532 | [@zimmerle](https://github.com/zimmerle) | Changes the operator evaluate method to only support two arguments |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>





## VerifySSN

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
#### Test Online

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
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-03-09 | [77a885d](https://github.com/SpiderLabs/ModSecurity/commit/77a885da5f2dccd619bd532acccaa98d1d8546cf) | v3.0.1~21 | [@zimmerle](https://github.com/zimmerle) | Adds capture action to verifySSN |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-11-13 | [3fb71f3](https://github.com/SpiderLabs/ModSecurity/commit/3fb71f32d835480bad8a496c2ad422f6432b4ecc) | v3.0.0~12 | [@zimmerle](https://github.com/zimmerle) | Coding style fixes |
2017-06-27 | [ad8182e](https://github.com/SpiderLabs/ModSecurity/commit/ad8182e2a8364de97ae0f377f52f45b957dedab4) | v3.0.0-rc1~83 | [@zimmerle](https://github.com/zimmerle) | Adds support to the verify ssn operator |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-18 | [ac10d88](https://github.com/SpiderLabs/ModSecurity/commit/ac10d8863cc29d16bbb84f27ba08edabaef64e71) | v3.0.0-rc1~532 | [@zimmerle](https://github.com/zimmerle) | Changes the operator evaluate method to only support two arguments |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
</details>





## Within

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
#### Test Online

#### Details

 <details><summary>Version history</summary>

Implementation at: [src/operators/within.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/within.h) and [src/operators/within.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/operators/within.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-02 | [dad9045](https://github.com/SpiderLabs/ModSecurity/commit/dad90452ae8222f5f77dfdcc93ab3594020b5b52) | v3/master~1 | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to operators |
2018-01-27 | [43bba3f](https://github.com/SpiderLabs/ModSecurity/commit/43bba3f942fc29c3525143ac41e9ddeb24c7c04f) | v3.0.1~56 | [@zimmerle](https://github.com/zimmerle) | Removes the depricated MacroExpansion class |
2018-01-22 | [a299997](https://github.com/SpiderLabs/ModSecurity/commit/a299997e02ab266d527db1da99e4b8c261fa9842) | v3.0.1~59 | [@zimmerle](https://github.com/zimmerle) | Using run time string on the operators |
2017-02-26 | [e2af60e](https://github.com/SpiderLabs/ModSecurity/commit/e2af60e7656a14ceb489fd7b4e68f042aa971025) | v3.0.0-rc1~132 | [@zimmerle](https://github.com/zimmerle) | Expands log_cb to share ruleMessage structure instead text |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
2017-01-04 | [59114dd](https://github.com/SpiderLabs/ModSecurity/commit/59114dd5984942a6587ee5810295a56536b85469) | v3.0.0-rc1~201 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators parsers (2/2) |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-10-19 | [8757840](https://github.com/SpiderLabs/ModSecurity/commit/8757840bc3c2231060c2af1853a83d258f0129ed) | v3.0.0-rc1~286 | [@zimmerle](https://github.com/zimmerle) | Refactoring on the operators: negation is now being handled globally |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-08-10 | [b883888](https://github.com/SpiderLabs/ModSecurity/commit/b883888c0382c1465d34d03586718aeb8f04468b) | v3.0.0-rc1~732 | [@zimmerle](https://github.com/zimmerle) | Adds support to the operator @within |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-06-26 | [95cb4c5](https://github.com/SpiderLabs/ModSecurity/commit/95cb4c56ab90ec19fea4a7beea8ed070e1e61e23) | v3.0.0-rc1~903 | [@zimmerle](https://github.com/zimmerle) | Very first commit: libmodsecurity |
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




#### Notes

- There are no delimiters for this operator, it is therefore often
  necessary to artificially impose some; this can be done using setvar.
  For instance in the example below, without the imposed delimiters
  (of '/') this rule would also match on the 'range' header (along with
  many other combinations), since 'range' is within the provided
  parameter. With the imposed delimiters, the rule would check for
  '/range/' when the range header is provided, and therefore would not
  match since '/range/ is not part of the @within parameter.



## ARGS_COMBINED_SIZE


Contains the combined size of all request parameters. Files are excluded
from the calculation. This variable can be useful, for example, to create a
rule to ensure that the total size of the argument data is below a certain
threshold. The following rule detects a request whose para- meters are more
than 2500 bytes long:
```
 SecRule ARGS_COMBINED_SIZE "@gt 2500" "id:12"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/args_combined_size.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/args_combined_size.h) and [src/variables/args_combined_size.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/args_combined_size.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## ARGS_GET_NAMES


ARGS_GET_NAMES is similar to ARGS_NAMES, but contains only the names of query string parameters.

 <details><summary>Version history</summary>

Implementation at: [src/variables/args_get_names.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/args_get_names.h) and [src/variables/args_get_names.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/args_get_names.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-08-23 | [9069a45](https://github.com/SpiderLabs/ModSecurity/commit/9069a453e5baaef3293b58c80aa1d22e0a4962ef) | v3.0.0-rc1~8 | [@zimmerle](https://github.com/zimmerle) | Revert "Treating ARGS_NAMES as an array instead of scalar" |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## ARGS_GET


ARGS_GET is similar to ARGS, but contains only query string parameters.

 <details><summary>Version history</summary>

Implementation at: [src/variables/args_get.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/args_get.h) and [src/variables/args_get.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/args_get.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## ARGS_NAMES


Contains all request parameter names. You can search for specific parameter
names that you want to inspect. In a positive policy scenario, you can also
whitelist (using an inverted rule with the exclamation mark) only the
authorized argument names. This example rule allows only two argument names:
p and a:
```
 SecRule ARGS_NAMES "!^(p|a)$" "id:13"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/args_names.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/args_names.h) and [src/variables/args_names.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/args_names.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-08-23 | [9069a45](https://github.com/SpiderLabs/ModSecurity/commit/9069a453e5baaef3293b58c80aa1d22e0a4962ef) | v3.0.0-rc1~8 | [@zimmerle](https://github.com/zimmerle) | Revert "Treating ARGS_NAMES as an array instead of scalar" |
2017-08-22 | [1d3c4c6](https://github.com/SpiderLabs/ModSecurity/commit/1d3c4c670db1bb475c83cd2f24455bb5bd6ee6a4) | v3.0.0-rc1~11 | [@zimmerle](https://github.com/zimmerle) | Treating ARGS_NAMES as an array instead of scalar |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## ARGS_POST_NAMES


ARGS_POST_NAMES is similar to ARGS_NAMES, but contains only the names of
request body parameters.

 <details><summary>Version history</summary>

Implementation at: [src/variables/args_post_names.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/args_post_names.h) and [src/variables/args_post_names.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/args_post_names.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-08-23 | [9069a45](https://github.com/SpiderLabs/ModSecurity/commit/9069a453e5baaef3293b58c80aa1d22e0a4962ef) | v3.0.0-rc1~8 | [@zimmerle](https://github.com/zimmerle) | Revert "Treating ARGS_NAMES as an array instead of scalar" |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## ARGS_POST


ARGS_POST is similar to ARGS, but only contains arguments from the POST
body.

 <details><summary>Version history</summary>

Implementation at: [src/variables/args_post.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/args_post.h) and [src/variables/args_post.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/args_post.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## ARGS


ARGS is a collection and can be used on its own (means all arguments
including the POST Payload), with a static parameter (matches arguments
with that name), or with a regular expression (matches all arguments with
name that matches the regular expression). To look at only the query
string or body arguments, see the ARGS_GET and ARGS_POST collections.
Some variables are actually collections, which are expanded into more
variables at runtime. The following example will examine all request
arguments:
```
 SecRule ARGS dirty "id:7"
```
Sometimes, however, you will want to look only at parts of a collection.
This can be achieved with the help of the selection operator(colon). The
following example will only look at the arguments named p (do note that, in
general, requests can contain multiple arguments with the same name):
```
 SecRule ARGS:p dirty "id:8"
```
It is also possible to specify exclusions. The following will examine all
request arguments for the word dirty, except the ones named z (again, there
can be zero or more arguments named z):
```
 SecRule ARGS|!ARGS:z dirty "id:9"
```
There is a special operator that allows you to count how many variables
there are in a collection. The following rule will trigger if there is more
than zero arguments in the request (ignore the second parameter for the
time being):
```
 SecRule &ARGS !^0$ "id:10"
```
And sometimes you need to look at an array of parameters, each with a
slightly different name. In this case you can specify a regular expression
in the selection operator itself. The following rule will look into all
arguments whose names begin with id_:
```
 SecRule ARGS:/^id_/ dirty "id:11"
```
Note : Using ARGS:p will not result in any invocations against the operator
if argument p does not exist.

 <details><summary>Version history</summary>

Implementation at: [src/variables/args.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/args.h) and [src/variables/args.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/args.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## AUTH_TYPE


This variable holds the authentication method used to validate a user, if
any of the methods built into HTTP are used. In a reverse-proxy deployment,
this information will not be available if the authentication is handled in
the backend web server.
```
 SecRule AUTH_TYPE "Basic" "id:14"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/auth_type.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/auth_type.h) and [src/variables/auth_type.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/auth_type.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## DURATION


Contains the number of milliseconds elapsed since the beginning of the
current transaction. Available starting with 2.6.0.

 <details><summary>Version history</summary>

Implementation at: [src/variables/duration.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/duration.h) and [src/variables/duration.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/duration.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-12-27 | [a7f465c](https://github.com/SpiderLabs/ModSecurity/commit/a7f465cf3aab56c085560a99fcda6defbed81868) | v3.0.0-rc1~210 | [@zimmerle](https://github.com/zimmerle) | Avoids string copy by working with pointers while resolving variables |
2016-11-04 | [424418f](https://github.com/SpiderLabs/ModSecurity/commit/424418f54b540d90821947d90665786725608035) | v3.0.0-rc1~263 | [@zimmerle](https://github.com/zimmerle) | Renames msc_system.[h|cc] to system.[h|cc] |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-11-03 | [f1e742c](https://github.com/SpiderLabs/ModSecurity/commit/f1e742c159b7bfd05a1319a9579a428c62364310) | v3.0.0-rc1~272 | [@zimmerle](https://github.com/zimmerle) | Moves system related functions from `utils' to `utils/system' |
2016-05-03 | [5643d2f](https://github.com/SpiderLabs/ModSecurity/commit/5643d2fa287ce51cf3041b0afe3b9e41daa49011) | v3.0.0-rc1~449 | [@zimmerle](https://github.com/zimmerle) | Warming up to the remote collections support |
2016-01-14 | [4db5cc7](https://github.com/SpiderLabs/ModSecurity/commit/4db5cc7d2620edae64cf5642435c48b6c078d5ee) | v3.0.0-rc1~504 | [@zimmerle](https://github.com/zimmerle) | Refactoring on Transaction class: adding comments and renaming variables |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-04 | [5bef19a](https://github.com/SpiderLabs/ModSecurity/commit/5bef19aa4d0f9e5b55d6693c39a7150c86a5b676) | v3.0.0-rc1~568 | [@zimmerle](https://github.com/zimmerle) | Variables resolution results now stored into a std::vector instead of std::list |
2015-10-28 | [776502e](https://github.com/SpiderLabs/ModSecurity/commit/776502e02157d5c3ca7178f99d608f0d7e24fd98) | v3.0.0-rc1~577 | [@zimmerle](https://github.com/zimmerle) | Refactoring: changes ModSecurityStringVar to transaction::Variable |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-07-31 | [a4cf218](https://github.com/SpiderLabs/ModSecurity/commit/a4cf218a3e6396a7d21f2b831c052933d5b70a5c) | v3.0.0-rc1~775 | [@zimmerle](https://github.com/zimmerle) | Removes chrono references to make it compile with gcc 4.8.x |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-07-22 | [16bb253](https://github.com/SpiderLabs/ModSecurity/commit/16bb253d0e2ee9206c5f9a884661c6902c911b33) | v3.0.0-rc1~804 | [@zimmerle](https://github.com/zimmerle) | Adds all variables to the 'Variables' name space |
</details>





## ENV


Collection that provides access to environment variables set by ModSecurity
or other server modules. Requires a single parameter to specify the name of
the desired variable.
```
 # Set environment variable
 SecRule REQUEST_FILENAME "printenv" "phase:2,id:15,pass,setenv:tag=suspicious"

 # Inspect environment variable
 SecRule ENV:tag "suspicious" "id:16"

 # Reading an environment variable from other Apache module (mod_ssl)
 SecRule TX:ANOMALY_SCORE "@gt 0" "phase:5,id:16,msg:'%{env.ssl_cipher}'"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/env.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/env.h) and [src/variables/env.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/env.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2018-02-02 | [de7c5c8](https://github.com/SpiderLabs/ModSecurity/commit/de7c5c89bb20e366b624c21b8fc66adf0301974a) | v3.0.1~54 | [@zimmerle](https://github.com/zimmerle) | Using shared var for variables names |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-12-27 | [a7f465c](https://github.com/SpiderLabs/ModSecurity/commit/a7f465cf3aab56c085560a99fcda6defbed81868) | v3.0.0-rc1~210 | [@zimmerle](https://github.com/zimmerle) | Avoids string copy by working with pointers while resolving variables |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-11-03 | [507ec44](https://github.com/SpiderLabs/ModSecurity/commit/507ec44cc2b4366a7ab4107ec9b15eb74416abd1) | v3.0.0-rc1~269 | [@zimmerle](https://github.com/zimmerle) | Refactoring on `utils.cc' and adjacents |
2016-05-03 | [5643d2f](https://github.com/SpiderLabs/ModSecurity/commit/5643d2fa287ce51cf3041b0afe3b9e41daa49011) | v3.0.0-rc1~449 | [@zimmerle](https://github.com/zimmerle) | Warming up to the remote collections support |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-04 | [5bef19a](https://github.com/SpiderLabs/ModSecurity/commit/5bef19aa4d0f9e5b55d6693c39a7150c86a5b676) | v3.0.0-rc1~568 | [@zimmerle](https://github.com/zimmerle) | Variables resolution results now stored into a std::vector instead of std::list |
2015-11-03 | [e641c3c](https://github.com/SpiderLabs/ModSecurity/commit/e641c3cc17d4f21e3a3ab357b0ae132859df3a69) | v3.0.0-rc1~570 | [@zimmerle](https://github.com/zimmerle) | Huge improve in the variables resolution time |
2015-10-28 | [776502e](https://github.com/SpiderLabs/ModSecurity/commit/776502e02157d5c3ca7178f99d608f0d7e24fd98) | v3.0.0-rc1~577 | [@zimmerle](https://github.com/zimmerle) | Refactoring: changes ModSecurityStringVar to transaction::Variable |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-07-26 | [e016b72](https://github.com/SpiderLabs/ModSecurity/commit/e016b72a8e49d2e93e9301fc6f8b2cddb509de6a) | v3.0.0-rc1~791 | [@zimmerle](https://github.com/zimmerle) | Handles better the memory utilization |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-07-22 | [16bb253](https://github.com/SpiderLabs/ModSecurity/commit/16bb253d0e2ee9206c5f9a884661c6902c911b33) | v3.0.0-rc1~804 | [@zimmerle](https://github.com/zimmerle) | Adds all variables to the 'Variables' name space |
</details>





## FILES_COMBINED_SIZE


Contains the total size of the files transported in request body. Available
only on inspected multipart/form-data requests.
```
 SecRule FILES_COMBINED_SIZE "@gt 100000" "id:18"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/files_combined_size.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/files_combined_size.h) and [src/variables/files_combined_size.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/files_combined_size.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## FILES_NAMES


Contains a list of form fields that were used for file upload. Available
only on inspected multipart/form-data requests.
```
 SecRule FILES_NAMES "^upfile$" "id:19"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/files_names.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/files_names.h) and [src/variables/files_names.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/files_names.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## FILES_SIZES


Contains a list of individual file sizes. Useful for implementing a size
limitation on individual uploaded files. Available only on inspected
multipart/form-data requests.
```
 SecRule FILES_SIZES "@gt 100" "id:20"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/files_sizes.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/files_sizes.h) and [src/variables/files_sizes.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/files_sizes.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## FILES_TMP_CONTENT


Contains a key-value set where value is the content of the file which was
uploaded. Useful when used together with @fuzzyHash.
```
 SecRule FILES_TMP_CONTENT "@fuzzyHash $ENV{CONF_DIR}/ssdeep.txt 1" "id:192372,log,deny"
```
Note: SecUploadKeepFiles should be set to 'On' in order to have this collection filled.

 <details><summary>Version history</summary>

Implementation at: [src/variables/files_tmp_content.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/files_tmp_content.h) and [src/variables/files_tmp_content.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/files_tmp_content.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## FILES_TMPNAMES


Contains a list of temporary files’ names on the disk. Useful when used
together with @inspectFile. Available only on inspected multipart/form-data
requests.
```
 SecRule FILES_TMPNAMES "@inspectFile /path/to/inspect_script.pl" "id:21"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/files_tmp_names.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/files_tmp_names.h) and [src/variables/files_tmp_names.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/files_tmp_names.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## FILES


Contains a collection of original file names (as they were called on the
remote user’s filesys- tem). Available only on inspected
multipart/form-data requests.
```
 SecRule FILES "@rx \.conf$" "id:17"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/files.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/files.h) and [src/variables/files.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/files.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## FULL_REQUEST


Contains the complete request: Request line, Request headers and Request
body (if any). The last available only if SecRequestBodyAccess was set to
On. Note that all properties of SecRequestBodyAccess will be respected
here, such as: SecRequestBodyLimit.
```
 SecRule FULL_REQUEST "User-Agent: ModSecurity Regression Tests" "id:21"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/full_request.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/full_request.h) and [src/variables/full_request.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/full_request.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## FULL_REQUEST_LENGTH


Represents the amount of bytes that FULL_REQUEST may use.
```
 SecRule FULL_REQUEST_LENGTH "@eq 205" "id:21"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/full_request_length.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/full_request_length.h) and [src/variables/full_request_length.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/full_request_length.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## GEO


GEO is a collection populated by the results of the last @geoLookup
operator. The collection can be used to match geographical fields
looked from an IP address or hostname.
Fields:
- COUNTRY_CODE: Two character country code. EX: US, GB, etc.
- COUNTRY_CODE3: Up to three character country code.
- COUNTRY_NAME: The full country name.
- COUNTRY_CONTINENT: The two character continent that the country is located. EX: EU
- REGION: The two character region. For US, this is state. For Canada, providence, etc.
- CITY: The city name if supported by the database.
- POSTAL_CODE: The postal code if supported by the database.
- LATITUDE: The latitude if supported by the database.
- LONGITUDE: The longitude if supported by the database.
- DMA_CODE: The metropolitan area code if supported by the database. (US only)
- AREA_CODE: The phone system area code. (US only)
```
 SecGeoLookupDb /usr/local/geo/data/GeoLiteCity.dat
 SecRule REMOTE_ADDR "@geoLookup" "chain,id:22,drop,msg:'Non-GB IP address'"
 SecRule GEO:COUNTRY_CODE "!@streq GB"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/geo.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/geo.h) and [src/variables/geo.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/geo.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## HIGHEST_SEVERITY


This variable holds the highest severity of any rules that have matched so
far. Severities are numeric values and thus can be used with comparison
operators such as @lt, and so on. A value of 255 indicates that no severity
has been set.
```
 SecRule HIGHEST_SEVERITY "@le 2" "phase:2,id:23,deny,status:500,msg:'severity %{HIGHEST_SEVERITY}'"
```
Note: Higher severities have a lower numeric value.

 <details><summary>Version history</summary>

Implementation at: [src/variables/highest_severity.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/highest_severity.h) and [src/variables/highest_severity.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/highest_severity.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2018-02-02 | [de7c5c8](https://github.com/SpiderLabs/ModSecurity/commit/de7c5c89bb20e366b624c21b8fc66adf0301974a) | v3.0.1~54 | [@zimmerle](https://github.com/zimmerle) | Using shared var for variables names |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-12-27 | [a7f465c](https://github.com/SpiderLabs/ModSecurity/commit/a7f465cf3aab56c085560a99fcda6defbed81868) | v3.0.0-rc1~210 | [@zimmerle](https://github.com/zimmerle) | Avoids string copy by working with pointers while resolving variables |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-05-03 | [5643d2f](https://github.com/SpiderLabs/ModSecurity/commit/5643d2fa287ce51cf3041b0afe3b9e41daa49011) | v3.0.0-rc1~449 | [@zimmerle](https://github.com/zimmerle) | Warming up to the remote collections support |
2016-01-14 | [4db5cc7](https://github.com/SpiderLabs/ModSecurity/commit/4db5cc7d2620edae64cf5642435c48b6c078d5ee) | v3.0.0-rc1~504 | [@zimmerle](https://github.com/zimmerle) | Refactoring on Transaction class: adding comments and renaming variables |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-04 | [5bef19a](https://github.com/SpiderLabs/ModSecurity/commit/5bef19aa4d0f9e5b55d6693c39a7150c86a5b676) | v3.0.0-rc1~568 | [@zimmerle](https://github.com/zimmerle) | Variables resolution results now stored into a std::vector instead of std::list |
2015-10-28 | [776502e](https://github.com/SpiderLabs/ModSecurity/commit/776502e02157d5c3ca7178f99d608f0d7e24fd98) | v3.0.0-rc1~577 | [@zimmerle](https://github.com/zimmerle) | Refactoring: changes ModSecurityStringVar to transaction::Variable |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-07-22 | [16bb253](https://github.com/SpiderLabs/ModSecurity/commit/16bb253d0e2ee9206c5f9a884661c6902c911b33) | v3.0.0-rc1~804 | [@zimmerle](https://github.com/zimmerle) | Adds all variables to the 'Variables' name space |
</details>





## INBOUND_DATA_ERROR


This variable will be set to 1 when the request body size is above the
setting configured by SecRequestBodyLimit directive. Your policies should
always contain a rule to check this variable. Depending on the rate of
false positives and your default policy you should decide whether to block
or just warn when the rule is triggered.
The best way to use this variable is as in the example below:
```
 SecRule INBOUND_DATA_ERROR "@eq 1" "phase:1,id:24,t:none,log,pass,msg:'Request Body Larger than SecRequestBodyLimit Setting'"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/inbound_data_error.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/inbound_data_error.h) and [src/variables/inbound_data_error.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/inbound_data_error.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## MATCHED_VAR


This variable holds the value of the most-recently matched variable. It is
similar to the TX:0, but it is automatically supported by all operators and
there is no need to specify the capture action.
```
 SecRule ARGS pattern chain,deny,id:25
 SecRule MATCHED_VAR "further scrutiny"
```
Note: Be aware that this variable holds data for the last operator match.
This means that if there are more than one matches, only the last one will
be populated. Use MATCHED_VARS variable if you want all matches.

 <details><summary>Version history</summary>

Implementation at: [src/variables/matched_var.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/matched_var.h) and [src/variables/matched_var.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/matched_var.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## MATCHED_VAR_NAME


This variable holds the full name of the variable that was matched against.
```
 SecRule ARGS pattern "chain,deny,id:27"
 SecRule MATCHED_VAR_NAME "@eq ARGS:param"
```
Note: Be aware that this variable holds data for the last operator match.
This means that if there are more than one matches, only the last one will
be populated. Use MATCHED_VARS_NAMES variable if you want all matches.

 <details><summary>Version history</summary>

Implementation at: [src/variables/matched_var_name.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/matched_var_name.h) and [src/variables/matched_var_name.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/matched_var_name.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## MATCHED_VARS_NAMES


Similar to MATCHED_VAR_NAME except that it is a collection of all matches
for the current operator check.
```
 SecRule ARGS pattern "chain,deny,id:28"
 SecRule MATCHED_VARS_NAMES "@eq ARGS:param"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/matched_vars_names.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/matched_vars_names.h) and [src/variables/matched_vars_names.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/matched_vars_names.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## MATCHED_VARS


Similar to MATCHED_VAR except that it is a collection of all matches for
the current operator check.
```
 SecRule ARGS pattern "chain,deny,id:26"
 SecRule MATCHED_VARS "@eq ARGS:param"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/matched_vars.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/matched_vars.h) and [src/variables/matched_vars.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/matched_vars.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## MODSEC_BUILD


This variable holds the ModSecurity build number. This variable is intended
to be used to check the build number prior to using a feature that is
available only in a certain build. Example:
```
 SecRule MODSEC_BUILD "!@ge 02050102" "skipAfter:12345,id:29"
 SecRule ARGS "@pm some key words" "id:12345,deny,status:500"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/modsec_build.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/modsec_build.h) and [src/variables/modsec_build.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/modsec_build.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-12-27 | [a7f465c](https://github.com/SpiderLabs/ModSecurity/commit/a7f465cf3aab56c085560a99fcda6defbed81868) | v3.0.0-rc1~210 | [@zimmerle](https://github.com/zimmerle) | Avoids string copy by working with pointers while resolving variables |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-05-03 | [5643d2f](https://github.com/SpiderLabs/ModSecurity/commit/5643d2fa287ce51cf3041b0afe3b9e41daa49011) | v3.0.0-rc1~449 | [@zimmerle](https://github.com/zimmerle) | Warming up to the remote collections support |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-04 | [5bef19a](https://github.com/SpiderLabs/ModSecurity/commit/5bef19aa4d0f9e5b55d6693c39a7150c86a5b676) | v3.0.0-rc1~568 | [@zimmerle](https://github.com/zimmerle) | Variables resolution results now stored into a std::vector instead of std::list |
2015-10-28 | [776502e](https://github.com/SpiderLabs/ModSecurity/commit/776502e02157d5c3ca7178f99d608f0d7e24fd98) | v3.0.0-rc1~577 | [@zimmerle](https://github.com/zimmerle) | Refactoring: changes ModSecurityStringVar to transaction::Variable |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-07-22 | [dc0b13a](https://github.com/SpiderLabs/ModSecurity/commit/dc0b13ad74b143cbda587c7606af1d71300c55e7) | v3.0.0-rc1~803 | [@zimmerle](https://github.com/zimmerle) | Cosmetic: fix copyright header |
2015-07-22 | [16bb253](https://github.com/SpiderLabs/ModSecurity/commit/16bb253d0e2ee9206c5f9a884661c6902c911b33) | v3.0.0-rc1~804 | [@zimmerle](https://github.com/zimmerle) | Adds all variables to the 'Variables' name space |
</details>





## MULTIPART_FILENAME


This variable contains the multipart data from field FILENAME.

 <details><summary>Version history</summary>

Implementation at: [src/variables/multipart_file_name.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_file_name.h) and [src/variables/multipart_file_name.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_file_name.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2018-01-10 | [2d892a3](https://github.com/SpiderLabs/ModSecurity/commit/2d892a3176633bb24860c20e838c6922110320e0) | v3.0.1~62 | [@zimmerle](https://github.com/zimmerle) | Adds support for multipart vars on the parser |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## MULTIPART_NAME


This variable contains the multipart data from field NAME.

 <details><summary>Version history</summary>

Implementation at: [src/variables/multipart_name.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_name.h) and [src/variables/multipart_name.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_name.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2018-01-10 | [2d892a3](https://github.com/SpiderLabs/ModSecurity/commit/2d892a3176633bb24860c20e838c6922110320e0) | v3.0.1~62 | [@zimmerle](https://github.com/zimmerle) | Adds support for multipart vars on the parser |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>







 <details><summary>Version history</summary>

Implementation at: [src/variables/multipart_boundary_quoted.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_boundary_quoted.h) and [src/variables/multipart_boundary_quoted.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_boundary_quoted.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2018-01-10 | [2d892a3](https://github.com/SpiderLabs/ModSecurity/commit/2d892a3176633bb24860c20e838c6922110320e0) | v3.0.1~62 | [@zimmerle](https://github.com/zimmerle) | Adds support for multipart vars on the parser |
</details>







 <details><summary>Version history</summary>

Implementation at: [src/variables/multipart_boundary_whitespace.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_boundary_whitespace.h) and [src/variables/multipart_boundary_whitespace.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_boundary_whitespace.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2018-01-10 | [2d892a3](https://github.com/SpiderLabs/ModSecurity/commit/2d892a3176633bb24860c20e838c6922110320e0) | v3.0.1~62 | [@zimmerle](https://github.com/zimmerle) | Adds support for multipart vars on the parser |
</details>





## MULTIPART_CRLF_LF_LINES


This flag variable will be set to 1 whenever a multi-part request uses
mixed line terminators. The multipart/form-data RFC requires CRLF sequence
to be used to terminate lines. Since some client implementations use only
LF to terminate lines you might want to allow them to proceed under certain
circumstances (if you want to do this you will need to stop using
MULTIPART_STRICT_ERROR and check each multi-part flag variable
individually, avoiding MULTIPART_LF_LINE). However, mixing CRLF and LF line
terminators is dangerous as it can allow for evasion. Therefore, in such
cases, you will have to add a check for MULTIPART_CRLF_LF_LINES.

 <details><summary>Version history</summary>

Implementation at: [src/variables/multipart_crlf_lf_lines.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_crlf_lf_lines.h) and [src/variables/multipart_crlf_lf_lines.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_crlf_lf_lines.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
</details>





## MULTIPART_DATA_AFTER



 <details><summary>Version history</summary>

Implementation at: [src/variables/multipart_data_after.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_data_after.h) and [src/variables/multipart_data_after.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_data_after.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## MULTIPART_DATA_BEFORE



 <details><summary>Version history</summary>

Implementation at: [src/variables/multipart_data_before.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_data_before.h) and [src/variables/multipart_data_before.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_data_before.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2018-01-10 | [2d892a3](https://github.com/SpiderLabs/ModSecurity/commit/2d892a3176633bb24860c20e838c6922110320e0) | v3.0.1~62 | [@zimmerle](https://github.com/zimmerle) | Adds support for multipart vars on the parser |
</details>





## MULTIPART_FILE_LIMIT_EXCEEDED



 <details><summary>Version history</summary>

Implementation at: [src/variables/multipart_file_limit_exceeded.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_file_limit_exceeded.h) and [src/variables/multipart_file_limit_exceeded.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_file_limit_exceeded.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## MULTIPART_HEADER_FOLDING



 <details><summary>Version history</summary>

Implementation at: [src/variables/multipart_header_folding.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_header_folding.h) and [src/variables/multipart_header_folding.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_header_folding.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## MULTIPART_INVALID_HEADER_FOLDING



 <details><summary>Version history</summary>

Implementation at: [src/variables/multipart_invalid_header_folding.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_invalid_header_folding.h) and [src/variables/multipart_invalid_header_folding.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_invalid_header_folding.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## MULTIPART_INVALID_PART



 <details><summary>Version history</summary>

Implementation at: [src/variables/multipart_invalid_part.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_invalid_part.h) and [src/variables/multipart_invalid_part.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_invalid_part.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2018-01-10 | [2d892a3](https://github.com/SpiderLabs/ModSecurity/commit/2d892a3176633bb24860c20e838c6922110320e0) | v3.0.1~62 | [@zimmerle](https://github.com/zimmerle) | Adds support for multipart vars on the parser |
</details>





## MULTIPART_INVALID_QUOTING



 <details><summary>Version history</summary>

Implementation at: [src/variables/multipart_invalid_quoting.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_invalid_quoting.h) and [src/variables/multipart_invalid_quoting.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_invalid_quoting.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## MULTIPART_LF_LINE



 <details><summary>Version history</summary>

Implementation at: [src/variables/multipart_lf_line.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_lf_line.h) and [src/variables/multipart_lf_line.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_lf_line.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2018-01-10 | [2d892a3](https://github.com/SpiderLabs/ModSecurity/commit/2d892a3176633bb24860c20e838c6922110320e0) | v3.0.1~62 | [@zimmerle](https://github.com/zimmerle) | Adds support for multipart vars on the parser |
</details>





## MULTIPART_MISSING_SEMICOLON



 <details><summary>Version history</summary>

Implementation at: [src/variables/multipart_missing_semicolon.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_missing_semicolon.h) and [src/variables/multipart_missing_semicolon.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/multipart_missing_semicolon.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2018-01-10 | [2d892a3](https://github.com/SpiderLabs/ModSecurity/commit/2d892a3176633bb24860c20e838c6922110320e0) | v3.0.1~62 | [@zimmerle](https://github.com/zimmerle) | Adds support for multipart vars on the parser |
</details>





## MULTIPART_STRICT_ERROR


    MULTIPART_STRICT_ERROR will be set to 1 when any of the following variables
    is also set to 1: REQBODY_PROCESSOR_ERROR, MULTIPART_BOUNDARY_QUOTED,
    MULTIPART_BOUNDARY_WHITESPACE, MULTIPART_DATA_BEFORE, MULTIPART_DATA_AFTER,
    MULTIPART_HEADER_FOLDING, MULTIPART_LF_LINE, MULTIPART_MISSING_SEMICOLON
    MULTIPART_INVALID_QUOTING MULTIPART_INVALID_HEADER_FOLDING
    MULTIPART_FILE_LIMIT_EXCEEDED. Each of these variables covers one unusual
    (although sometimes legal) aspect of the request body in
    multipart/form-data format. Your policies should always contain a rule to
    check either this variable (easier) or one or more individual variables (if
    you know exactly what you want to accomplish). Depending on the rate of
    false positives and your default policy you should decide whether to block
    or just warn when the rule is triggered.
    The best way to use this variable is as in the example below:
    = SecRule MULTIPART_STRICT_ERROR "!@eq 0" "phase:2,id:30,t:none,log,deny,msg:'Multipart request body failed strict validation: PE %{REQBODY_PROCESSOR_ERROR}, BQ %{MULTIPART_BOUNDARY_QUOTED}, BW %{MULTIPART_BOUNDARY_WHITESPACE}, DB %{MULTIPART_DATA_BEFORE}, DA %{MULTIPART_DATA_AFTER}, HF %{MULTIPART_HEADER_FOLDING}, \
LF %{MULTIPART_LF_LINE}, SM %{MULTIPART_MISSING_SEMICOLON}, IQ %{MULTIPART_INVALID_QUOTING}, IQ %{MULTIPART_INVALID_HEADER_FOLDING}, FE %{MULTIPART_FILE_LIMIT_EXCEEDED}'"
    The multipart/form-data parser was upgraded in ModSecurity v2.1.3 to
    actively look for signs    of evasion. Many variables (as listed above)
    were added to expose various facts discovered during the parsing process.
    The MULTIPART_STRICT_ERROR variable is handy to check on all abnormalities
    at once. The individual variables allow detection to be fine-tuned
    according to your circumstances in order to reduce the number of false
    positives.


Details


    


## MULTIPART_UNMATCHED_BOUNDARY


    Set to 1 when, during the parsing phase of a multipart/request-body,
    ModSecurity encounters what feels like a boundary but it is not. Such an
    event may occur when evasion of ModSecurity is attempted.
    The best way to use this variable is as in the example below:
    = SecRule MULTIPART_UNMATCHED_BOUNDARY "!@eq 0" \
"phase:2,id:31,t:none,log,deny,msg:'Multipart parser detected a possible unmatched boundary.'"
    Change the rule from blocking to logging-only if many false positives are
    encountered.


Details


    


## OUTBOUND_DATA_ERROR


This variable will be set to 1 when the response body size is above the
setting configured by SecResponseBodyLimit directive. Your policies should
always contain a rule to check this variable. Depending on the rate of
false positives and your default policy you should decide whether to block
or just warn when the rule is triggered.
The best way to use this variable is as in the example below:
```
 SecRule OUTBOUND_DATA_ERROR "@eq 1" "phase:1,id:32,t:none,log,pass,msg:'Response Body Larger than SecResponseBodyLimit Setting'"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/outbound_data_error.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/outbound_data_error.h) and [src/variables/outbound_data_error.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/outbound_data_error.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## PATH_INFO


Contains the extra request URI information, also known as path info. (For
example, in the URI /index.php/123, /123 is the path info.) Available only
in embedded deployments.
```
 SecRule PATH_INFO "^/(bin|etc|sbin|opt|usr)" "id:33"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/path_info.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/path_info.h) and [src/variables/path_info.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/path_info.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## QUERY_STRING


Contains the query string part of a request URI. The value in QUERY_STRING
is always provided raw, without URL decoding taking place.
```
 SecRule QUERY_STRING "attack" "id:34"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/query_string.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/query_string.h) and [src/variables/query_string.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/query_string.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## REMOTE_ADDR


This variable holds the IP address of the remote client.
```
 SecRule REMOTE_ADDR "@ipMatch 192.168.1.101" "id:35"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/remote_addr.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/remote_addr.h) and [src/variables/remote_addr.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/remote_addr.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## REMOTE_HOST


If the Apache directive HostnameLookups is set to On, then this variable
will hold the remote hostname resolved through DNS. If the directive is set
to Off, this variable it will hold the remote IP address (same as
REMOTE_ADDR). Possible uses for this variable would be to deny known bad
client hosts or network blocks, or conversely, to allow in authorized
hosts.
```
 SecRule REMOTE_HOST "\.evil\.network\org$" "id:36"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/remote_host.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/remote_host.h) and [src/variables/remote_host.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/remote_host.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## REMOTE_PORT


This variable holds information on the source port that the client used
when initiating the connection to our web server.
In the following example, we are evaluating to see whether the REMOTE_PORT
is less than 1024, which would indicate that the user is a privileged user:
```
 SecRule REMOTE_PORT "@lt 1024" "id:37"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/remote_port.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/remote_port.h) and [src/variables/remote_port.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/remote_port.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## REMOTE_USER


This variable holds the username of the authenticated user. If there are no
password access controls in place (Basic or Digest authentication), then
this variable will be empty.
```
 SecRule REMOTE_USER "@streq admin" "id:38"
```
Note: In a reverse-proxy deployment, this information will not be available
if the authentication is handled in the backend web server.

 <details><summary>Version history</summary>

Implementation at: [src/variables/remote_user.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/remote_user.h) and [src/variables/remote_user.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/remote_user.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-11-13 | [3fb71f3](https://github.com/SpiderLabs/ModSecurity/commit/3fb71f32d835480bad8a496c2ad422f6432b4ecc) | v3.0.0~12 | [@zimmerle](https://github.com/zimmerle) | Coding style fixes |
2017-08-27 | [7ac6bf7](https://github.com/SpiderLabs/ModSecurity/commit/7ac6bf7241768021c5bd83c144122cbfd159c1cb) | v3.0.0-rc1~4 | [@zimmerle](https://github.com/zimmerle) | Fix memory issues while resolving variables |
2017-08-24 | [003a8e8](https://github.com/SpiderLabs/ModSecurity/commit/003a8e8e5f33f4bbbc0e8c349b25faec74bb0440) | v3.0.0-rc1~5 | [@zimmerle](https://github.com/zimmerle) | Uses shared_ptr on variable names |
2017-02-14 | [4ad3574](https://github.com/SpiderLabs/ModSecurity/commit/4ad3574cf2e6fdf6daac15794039a9f8e26a5e22) | v3.0.0-rc1~150 | [@zimmerle](https://github.com/zimmerle) | Adds offset regression tests and assorted fixes on var's offsets |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-12-27 | [a7f465c](https://github.com/SpiderLabs/ModSecurity/commit/a7f465cf3aab56c085560a99fcda6defbed81868) | v3.0.0-rc1~210 | [@zimmerle](https://github.com/zimmerle) | Avoids string copy by working with pointers while resolving variables |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-07-12 | [4cf6c71](https://github.com/SpiderLabs/ModSecurity/commit/4cf6c714ac40b8ef70931bb6ad9f079c1349ad94) | v3.0.0-rc1~328 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2016-05-23 | [348cf3b](https://github.com/SpiderLabs/ModSecurity/commit/348cf3bfabb55b9d4085a2ea9543f0d7f3c066f1) | v3.0.0-rc1~426 | [@zimmerle](https://github.com/zimmerle) | Adds support to the REMOTE_USER variable |
</details>





## REQBODY_ERROR


Contains the status of the request body processor used for request body
parsing. The values can be 0 (no error) or 1 (error). This variable will be
set by request body processors (typically the multipart/request-data
parser, JSON or the XML parser) when they fail to do their work.
```
 SecRule REQBODY_ERROR "@eq 1" deny,phase:2,id:39
```
Note: Your policies must have a rule to check for request body processor
errors at the very beginning of phase 2. Failure to do so will leave the
door open for impedance mismatch attacks. It is possible, for example, that
a payload that cannot be parsed by ModSecurity can be successfully parsed
by more tolerant parser operating in the application. If your policy
dictates blocking, then you should reject the request if error is detected.
When operating in detection-only mode, your rule should alert with high
severity when request body processing fails.

 <details><summary>Version history</summary>

Implementation at: [src/variables/reqbody_error.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/reqbody_error.h) and [src/variables/reqbody_error.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/reqbody_error.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## REQBODY_ERROR_MSG


If there’s been an error during request body parsing, the variable will
contain the following error message:
```
 SecRule REQBODY_ERROR_MSG "failed to parse" "id:40"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/reqbody_error_msg.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/reqbody_error_msg.h) and [src/variables/reqbody_error_msg.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/reqbody_error_msg.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## REQBODY_PROCESSOR


Contains the name of the currently used request body processor. The
possible values are URLENCODED, MULTIPART, and XML.
```
 SecRule REQBODY_PROCESSOR "^XML$ chain,id:41"
 SecRule XML "@validateDTD /opt/apache-frontend/conf/xml.dtd"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/reqbody_processor.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/reqbody_processor.h) and [src/variables/reqbody_processor.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/reqbody_processor.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>







 <details><summary>Version history</summary>

Implementation at: [src/variables/reqbody_processor_error.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/reqbody_processor_error.h) and [src/variables/reqbody_processor_error.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/reqbody_processor_error.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## ReqbodyProcessorErrorMsg



 <details><summary>Version history</summary>

Implementation at: [src/variables/reqbody_processor_error_msg.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/reqbody_processor_error_msg.h) and [src/variables/reqbody_processor_error_msg.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/reqbody_processor_error_msg.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## REQUEST_BASENAME


This variable holds just the filename part of REQUEST_FILENAME (e.g.,
index.php).
```
 SecRule REQUEST_BASENAME "^login\.php$" phase:2,id:42,t:none,t:lowercase
```
Note: Please note that anti-evasion transformations are not applied to this
variable by default. REQUEST_BASENAME will recognise both / and \ as path
separators. You should understand that the value of this variable depends
on what was provided in request, and that it does not have to correspond to
the resource (on disk) that will be used by the web server.

 <details><summary>Version history</summary>

Implementation at: [src/variables/request_base_name.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_base_name.h) and [src/variables/request_base_name.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_base_name.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## REQUEST_BODY


Holds the raw request body. This variable is available only if the
URLENCODED request body processor was used, which will occur by default
when the application/x-www-form-urlencoded content type is detected, or if
the use of the URLENCODED request body parser was forced.
```
 SecRule REQUEST_BODY "^username=\w{25,}\&password=\w{25,}\&Submit\=login$" "id:43"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/request_body.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_body.h) and [src/variables/request_body.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_body.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## REQUEST_BODY_LENGTH


Contains the number of bytes read from a request body.

 <details><summary>Version history</summary>

Implementation at: [src/variables/request_body_length.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_body_length.h) and [src/variables/request_body_length.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_body_length.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## REQUEST_COOKIES_NAMES


This variable is a collection of the names of all request cookies. For
example, the following rule will trigger if the JSESSIONID cookie is not
present:
```
 SecRule &REQUEST_COOKIES_NAMES:JSESSIONID "@eq 0" "id:45"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/request_cookies_names.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_cookies_names.h) and [src/variables/request_cookies_names.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_cookies_names.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## REQUEST_COOKIES


This variable is a collection of all of request cookies (values only).
Example: the following example is using the Ampersand special operator to
count how many variables are in the collection. In this rule, it would
trigger if the request does not include any Cookie headers.
```
 SecRule &REQUEST_COOKIES "@eq 0" "id:44"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/request_cookies.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_cookies.h) and [src/variables/request_cookies.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_cookies.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## REQUEST_FILENAME


This variable holds the relative request URL without the query string part
(e.g., /index.php).
```
 SecRule REQUEST_FILENAME "^/cgi-bin/login\.php$" phase:2,id:46,t:none,t:normalizePath
```
Note: Please note that anti-evasion transformations are not used on
REQUEST_FILENAME, which means that you will have to specify them in the
rules that use this variable.

 <details><summary>Version history</summary>

Implementation at: [src/variables/request_file_name.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_file_name.h) and [src/variables/request_file_name.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_file_name.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## REQUEST_HEADERS_NAMES


This variable is a collection of the names of all of the request headers.
```
 SecRule REQUEST_HEADERS_NAMES "^x-forwarded-for" "log,deny,id:48,status:403,t:lowercase,msg:'Proxy Server Used'"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/request_headers_names.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_headers_names.h) and [src/variables/request_headers_names.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_headers_names.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-10-20 | [c4fcb36](https://github.com/SpiderLabs/ModSecurity/commit/c4fcb36f4cdd941fca413f85f7ff8603f257a3d9) | v3.0.0~38 | [@zimmerle](https://github.com/zimmerle) | Fix log while displaying the name of a dict selection by regex |
2017-08-23 | [9069a45](https://github.com/SpiderLabs/ModSecurity/commit/9069a453e5baaef3293b58c80aa1d22e0a4962ef) | v3.0.0-rc1~8 | [@zimmerle](https://github.com/zimmerle) | Revert "Treating ARGS_NAMES as an array instead of scalar" |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## REQUEST_HEADERS


This variable can be used as either a collection of all of the request
headers or can be used to inspect selected headers (by using the
REQUEST_HEADERS:Header-Name syntax).
```
 SecRule REQUEST_HEADERS:Host "^[\d\.]+$" "deny,id:47,log,status:400,msg:'Host header is a numeric IP address'"
```
Note: ModSecurity will treat multiple headers that have identical names in
accordance with how the webserver treats them. For Apache this means that
they will all be concatenated into a single header with a comma as the
deliminator.

 <details><summary>Version history</summary>

Implementation at: [src/variables/request_headers.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_headers.h) and [src/variables/request_headers.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_headers.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## REQUEST_LINE


This variable holds the complete request line sent to the server (including
the request method and HTTP version information).
```
 # Allow only POST, GET and HEAD request methods, as well as only
 # the valid protocol versions
 SecRule REQUEST_LINE "!(^((?:(?:POS|GE)T|HEAD))|HTTP/(0\.9|1\.0|1\.1)$)" "phase:1,id:49,log,block,t:none"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/request_line.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_line.h) and [src/variables/request_line.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_line.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>






This variable holds the request method used in the transaction.
```
 SecRule REQUEST_METHOD "^(?:CONNECT|TRACE)$" "id:50,t:none"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/request_method.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_method.h) and [src/variables/request_method.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_method.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## REQUEST_PROTOCOL


This variable holds the request protocol version information.
```
 SecRule REQUEST_PROTOCOL "!^HTTP/(0\.9|1\.0|1\.1)$" "id:51"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/request_protocol.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_protocol.h) and [src/variables/request_protocol.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_protocol.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## REQUEST_URI


This variable holds the full request URL including the query string data
(e.g., /index.php? p=X). However, it will never contain a domain name, even
if it was provided on the request line.
```
 SecRule REQUEST_URI "attack" "phase:1,id:52,t:none,t:urlDecode,t:lowercase,t:normalizePath"
```
Note: Please note that anti-evasion transformations are not used on
REQUEST_URI, which means that you will have to specify them in the rules
that use this variable.

 <details><summary>Version history</summary>

Implementation at: [src/variables/request_uri.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_uri.h) and [src/variables/request_uri.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_uri.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## REQUEST_URI_RAW


Same as REQUEST_URI but will contain the domain name if it was provided on
the request line (e.g., http://www.example.com/index.php?p=X).
```
 SecRule REQUEST_URI_RAW "http:/" "phase:1,id:53,t:none,t:urlDecode,t:lowercase,t:normalizePath"
```
Note: Please note that anti-evasion transformations are not used on
REQUEST_URI_RAW, which means that you will have to specify them in the
rules that use this variable.

 <details><summary>Version history</summary>

Implementation at: [src/variables/request_uri_raw.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_uri_raw.h) and [src/variables/request_uri_raw.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/request_uri_raw.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>







 <details><summary>Version history</summary>

Implementation at: [src/variables/resource.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/resource.h) and [src/variables/resource.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/resource.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2018-02-02 | [de7c5c8](https://github.com/SpiderLabs/ModSecurity/commit/de7c5c89bb20e366b624c21b8fc66adf0301974a) | v3.0.1~54 | [@zimmerle](https://github.com/zimmerle) | Using shared var for variables names |
2018-01-28 | [6f7fdd9](https://github.com/SpiderLabs/ModSecurity/commit/6f7fdd9493428d68403c8f599948d1a4c75262ea) | v3.0.1~55 | [@zimmerle](https://github.com/zimmerle) | Using direct variable access instead m_collections |
2018-01-27 | [f17af95](https://github.com/SpiderLabs/ModSecurity/commit/f17af957281b0598e6cbec26bdc4212389079de4) | v3.0.1~57 | [@zimmerle](https://github.com/zimmerle) | Using RunTimeString on setvar action |
2017-11-08 | [082a3e3](https://github.com/SpiderLabs/ModSecurity/commit/082a3e328759c0824479c34e1dc0e234686156bb) | v3.0.0~15 | [@zimmerle](https://github.com/zimmerle) | Adds support to SecWebAppID |
2017-10-30 | [9369efc](https://github.com/SpiderLabs/ModSecurity/commit/9369efcb90229a8e5a4eb410f7d7db0691c56f62) | v3.0.0~29 | [@zimmerle](https://github.com/zimmerle) | Adds support to the collection RESOURCE |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
</details>





## RESPONSE_BODY


This variable holds the data for the response body, but only when response
body buffering is enabled.
```
 SecRule RESPONSE_BODY "ODBC Error Code" "phase:4,id:54,t:none"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/response_body.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/response_body.h) and [src/variables/response_body.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/response_body.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## RESPONSE_CONTENT_LENGTH


Response body length in bytes. Can be available starting with phase 3, but
it does not have to be (as the length of response body is not always known
in advance). If the size is not known, this variable will contain a zero.
If RESPONSE_CONTENT_LENGTH contains a zero in phase 5 that means the actual
size of the response body was 0. The value of this variable can change
between phases if the body is modified. For example, in embedded mode,
mod_deflate can compress the response body between phases 4 and 5.

 <details><summary>Version history</summary>

Implementation at: [src/variables/response_content_length.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/response_content_length.h) and [src/variables/response_content_length.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/response_content_length.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## RESPONSE_CONTENT_TYPE


Response content type. Available only starting with phase 3. The value
available in this variable is taken directly from the internal structures
of Apache, which means that it may contain the information that is not yet
available in response headers. In embedded deployments, you should always
refer to this variable, rather than to RESPONSE_HEADERS:Content-Type.

 <details><summary>Version history</summary>

Implementation at: [src/variables/response_content_type.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/response_content_type.h) and [src/variables/response_content_type.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/response_content_type.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## RESPONSE_HEADERS_NAMES


This variable is a collection of the response header names.
```
 SecRule RESPONSE_HEADERS_NAMES "Set-Cookie" "phase:3,id:56,t:none"
```
The same limitations apply as the ones discussed in RESPONSE_HEADERS.

 <details><summary>Version history</summary>

Implementation at: [src/variables/response_headers_names.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/response_headers_names.h) and [src/variables/response_headers_names.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/response_headers_names.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-08-23 | [9069a45](https://github.com/SpiderLabs/ModSecurity/commit/9069a453e5baaef3293b58c80aa1d22e0a4962ef) | v3.0.0-rc1~8 | [@zimmerle](https://github.com/zimmerle) | Revert "Treating ARGS_NAMES as an array instead of scalar" |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## RESPONSE_HEADERS


This variable refers to response headers, in the same way as
REQUEST_HEADERS does to request headers.
```
 SecRule RESPONSE_HEADERS:X-Cache "MISS" "id:55"
```
This variable may not have access to some headers when running in embedded
mode. Headers such as Server, Date, Connection, and Content-Type could be
added just prior to sending the data to the client. This data should be
available in phase 5 or when deployed in proxy mode.

 <details><summary>Version history</summary>

Implementation at: [src/variables/response_headers.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/response_headers.h) and [src/variables/response_headers.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/response_headers.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## RESPONSE_PROTOCOL


This variable holds the HTTP response protocol information.
```
 SecRule RESPONSE_PROTOCOL "^HTTP\/0\.9" "phase:3,id:57,t:none"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/response_protocol.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/response_protocol.h) and [src/variables/response_protocol.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/response_protocol.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## RESPONSE_STATUS


This variable holds the HTTP response status code:
```
 SecRule RESPONSE_STATUS "^[45]" "phase:3,id:58,t:none"
```
This variable may not work as expected in embedded mode, as Apache
sometimes handles certain requests differently, and without invoking
ModSecurity (all other modules).

 <details><summary>Version history</summary>

Implementation at: [src/variables/response_status.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/response_status.h) and [src/variables/response_status.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/response_status.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## RULE


This is a special collection that provides access to the id, rev, severity,
logdata, and msg fields of the rule that triggered the action. It can be
used to refer to only the same rule in which it resides.

 <details><summary>Version history</summary>

Implementation at: [src/variables/rule.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/rule.h) and [src/variables/rule.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/rule.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-11-28 | [a776cce](https://github.com/SpiderLabs/ModSecurity/commit/a776cce6d7723c3f3ae004e43662068f760a7896) | v3.0.0-rc1~237 | [@zimmerle](https://github.com/zimmerle) | Changes RULE variable group to be save at transient collection |
2016-11-08 | [3ee7b24](https://github.com/SpiderLabs/ModSecurity/commit/3ee7b2492849be9abdee0e7b931458bc9b63227f) | v3.0.0-rc1~259 | [@zimmerle](https://github.com/zimmerle) | Adds refCounter to actions |
2016-11-04 | [2244e87](https://github.com/SpiderLabs/ModSecurity/commit/2244e874e28e06fc73ec494b2a9273883244c3ca) | v3.0.0-rc1~261 | [@zimmerle](https://github.com/zimmerle) | Moves static methods from class String to the namespace string |
2016-11-04 | [62a0cb4](https://github.com/SpiderLabs/ModSecurity/commit/62a0cb468bc4d9ce89a40713bb34808939acea8c) | v3.0.0-rc1~262 | [@zimmerle](https://github.com/zimmerle) | Renames utils/msc_string.[h|cc] to utils/string.[h|cc] |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-11-03 | [507ec44](https://github.com/SpiderLabs/ModSecurity/commit/507ec44cc2b4366a7ab4107ec9b15eb74416abd1) | v3.0.0-rc1~269 | [@zimmerle](https://github.com/zimmerle) | Refactoring on `utils.cc' and adjacents |
2016-11-01 | [73c4d69](https://github.com/SpiderLabs/ModSecurity/commit/73c4d691744b9bb2317670eddcc8d783ac565117) | v3.0.0-rc1~273 | [@zimmerle](https://github.com/zimmerle) | Moves string related functions from `utils' to `utils/string' |
2016-07-21 | [5d64f73](https://github.com/SpiderLabs/ModSecurity/commit/5d64f73817a98c78dd8db3fa9d70e079a9abac72) | v3.0.0-rc1~317 | [@zimmerle](https://github.com/zimmerle) | Makes RULE collection to be resolved inside a macro expansion |
2016-07-12 | [4cf6c71](https://github.com/SpiderLabs/ModSecurity/commit/4cf6c714ac40b8ef70931bb6ad9f079c1349ad94) | v3.0.0-rc1~328 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2016-06-20 | [56d084a](https://github.com/SpiderLabs/ModSecurity/commit/56d084a7f426bfc3f3c01984c7580aa474ac9a2e) | v3.0.0-rc1~382 | [@zimmerle](https://github.com/zimmerle) | Adds support the variable rule |
</details>





## SERVER_ADDR


This variable contains the IP address of the server.
```
 SecRule SERVER_ADDR "@ipMatch 192.168.1.100" "id:67"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/server_addr.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/server_addr.h) and [src/variables/server_addr.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/server_addr.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## SERVER_NAME


This variable contains the transaction’s hostname or IP address, taken from
the request itself (which means that, in principle, it should not be
trusted).
```
 SecRule SERVER_NAME "hostname\.com$" "id:68"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/server_name.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/server_name.h) and [src/variables/server_name.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/server_name.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## SERVER_PORT


This variable contains the local port that the web server (or reverse
proxy) is listening on.
```
 SecRule SERVER_PORT "^80$" "id:69"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/server_port.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/server_port.h) and [src/variables/server_port.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/server_port.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## SESSIONID


This variable contains the value set with setsid. See SESSION (above) for a
complete example.

 <details><summary>Version history</summary>

Implementation at: [src/variables/session_id.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/session_id.h) and [src/variables/session_id.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/session_id.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## SESSION


This variable is a collection that contains session information. It becomes
available only after setsid is executed.
The following example shows how to initialize SESSION using setsid, how to
use setvar to increase the SESSION.score values, how to set the
SESSION.blocked variable, and finally, how to deny the connection based on
the SESSION:blocked value:
```
 # Initialize session storage
 SecRule REQUEST_COOKIES:PHPSESSID !^$ "phase:2,id:70,nolog,pass,setsid:%{REQUEST_COOKIES.PHPSESSID}"

 # Increment session score on attack
 SecRule REQUEST_URI "^/cgi-bin/finger$" "phase:2,id:71,t:none,t:lowercase,t:normalizePath,pass,setvar:SESSION.score=+10"

 # Detect too many attacks in a session
 SecRule SESSION:score "@gt 50" "phase:2,id:72,pass,setvar:SESSION.blocked=1"

 # Enforce session block
 SecRule SESSION:blocked "@eq 1" "phase:2,id:73,deny,status:403"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/session.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/session.h) and [src/variables/session.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/session.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2018-02-02 | [de7c5c8](https://github.com/SpiderLabs/ModSecurity/commit/de7c5c89bb20e366b624c21b8fc66adf0301974a) | v3.0.1~54 | [@zimmerle](https://github.com/zimmerle) | Using shared var for variables names |
2018-01-28 | [6f7fdd9](https://github.com/SpiderLabs/ModSecurity/commit/6f7fdd9493428d68403c8f599948d1a4c75262ea) | v3.0.1~55 | [@zimmerle](https://github.com/zimmerle) | Using direct variable access instead m_collections |
2018-01-27 | [f17af95](https://github.com/SpiderLabs/ModSecurity/commit/f17af957281b0598e6cbec26bdc4212389079de4) | v3.0.1~57 | [@zimmerle](https://github.com/zimmerle) | Using RunTimeString on setvar action |
2017-11-08 | [082a3e3](https://github.com/SpiderLabs/ModSecurity/commit/082a3e328759c0824479c34e1dc0e234686156bb) | v3.0.0~15 | [@zimmerle](https://github.com/zimmerle) | Adds support to SecWebAppID |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## STATUS



 <details><summary>Version history</summary>

Implementation at: [src/variables/status.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/status.h) and [src/variables/status.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/status.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
</details>





## TIME


This variable holds a formatted string representing the time (hour:minute:second).
```
 SecRule TIME "^(([1](8|9))|([2](0|1|2|3))):\d{2}:\d{2}$" "id:74"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/time.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time.h) and [src/variables/time.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-12-27 | [a7f465c](https://github.com/SpiderLabs/ModSecurity/commit/a7f465cf3aab56c085560a99fcda6defbed81868) | v3.0.0-rc1~210 | [@zimmerle](https://github.com/zimmerle) | Avoids string copy by working with pointers while resolving variables |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-05-03 | [5643d2f](https://github.com/SpiderLabs/ModSecurity/commit/5643d2fa287ce51cf3041b0afe3b9e41daa49011) | v3.0.0-rc1~449 | [@zimmerle](https://github.com/zimmerle) | Warming up to the remote collections support |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-04 | [5bef19a](https://github.com/SpiderLabs/ModSecurity/commit/5bef19aa4d0f9e5b55d6693c39a7150c86a5b676) | v3.0.0-rc1~568 | [@zimmerle](https://github.com/zimmerle) | Variables resolution results now stored into a std::vector instead of std::list |
2015-10-28 | [776502e](https://github.com/SpiderLabs/ModSecurity/commit/776502e02157d5c3ca7178f99d608f0d7e24fd98) | v3.0.0-rc1~577 | [@zimmerle](https://github.com/zimmerle) | Refactoring: changes ModSecurityStringVar to transaction::Variable |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-07-22 | [16bb253](https://github.com/SpiderLabs/ModSecurity/commit/16bb253d0e2ee9206c5f9a884661c6902c911b33) | v3.0.0-rc1~804 | [@zimmerle](https://github.com/zimmerle) | Adds all variables to the 'Variables' name space |
2015-07-22 | [6f7d3fa](https://github.com/SpiderLabs/ModSecurity/commit/6f7d3fa67a8c13291e93d64f5c4c86fde7672b77) | v3.0.0-rc1~820 | [@zimmerle](https://github.com/zimmerle) | Adds support to the TIME* variables |
</details>





## TIME_DAY


This variable holds the current date (1–31). The following rule triggers
on a transaction that’s happening anytime between the 10th and 20th in a
month:
```
 SecRule TIME_DAY "^(([1](0|1|2|3|4|5|6|7|8|9))|20)$" "id:75"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/time_day.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_day.h) and [src/variables/time_day.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_day.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-12-27 | [a7f465c](https://github.com/SpiderLabs/ModSecurity/commit/a7f465cf3aab56c085560a99fcda6defbed81868) | v3.0.0-rc1~210 | [@zimmerle](https://github.com/zimmerle) | Avoids string copy by working with pointers while resolving variables |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-05-03 | [5643d2f](https://github.com/SpiderLabs/ModSecurity/commit/5643d2fa287ce51cf3041b0afe3b9e41daa49011) | v3.0.0-rc1~449 | [@zimmerle](https://github.com/zimmerle) | Warming up to the remote collections support |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-04 | [5bef19a](https://github.com/SpiderLabs/ModSecurity/commit/5bef19aa4d0f9e5b55d6693c39a7150c86a5b676) | v3.0.0-rc1~568 | [@zimmerle](https://github.com/zimmerle) | Variables resolution results now stored into a std::vector instead of std::list |
2015-10-28 | [776502e](https://github.com/SpiderLabs/ModSecurity/commit/776502e02157d5c3ca7178f99d608f0d7e24fd98) | v3.0.0-rc1~577 | [@zimmerle](https://github.com/zimmerle) | Refactoring: changes ModSecurityStringVar to transaction::Variable |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-07-22 | [16bb253](https://github.com/SpiderLabs/ModSecurity/commit/16bb253d0e2ee9206c5f9a884661c6902c911b33) | v3.0.0-rc1~804 | [@zimmerle](https://github.com/zimmerle) | Adds all variables to the 'Variables' name space |
2015-07-22 | [6f7d3fa](https://github.com/SpiderLabs/ModSecurity/commit/6f7d3fa67a8c13291e93d64f5c4c86fde7672b77) | v3.0.0-rc1~820 | [@zimmerle](https://github.com/zimmerle) | Adds support to the TIME* variables |
</details>





## TIME_EPOCH


This variable holds the time in seconds since 1970.

 <details><summary>Version history</summary>

Implementation at: [src/variables/time_epoch.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_epoch.h) and [src/variables/time_epoch.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_epoch.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-12-27 | [a7f465c](https://github.com/SpiderLabs/ModSecurity/commit/a7f465cf3aab56c085560a99fcda6defbed81868) | v3.0.0-rc1~210 | [@zimmerle](https://github.com/zimmerle) | Avoids string copy by working with pointers while resolving variables |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-05-03 | [5643d2f](https://github.com/SpiderLabs/ModSecurity/commit/5643d2fa287ce51cf3041b0afe3b9e41daa49011) | v3.0.0-rc1~449 | [@zimmerle](https://github.com/zimmerle) | Warming up to the remote collections support |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-04 | [5bef19a](https://github.com/SpiderLabs/ModSecurity/commit/5bef19aa4d0f9e5b55d6693c39a7150c86a5b676) | v3.0.0-rc1~568 | [@zimmerle](https://github.com/zimmerle) | Variables resolution results now stored into a std::vector instead of std::list |
2015-10-28 | [776502e](https://github.com/SpiderLabs/ModSecurity/commit/776502e02157d5c3ca7178f99d608f0d7e24fd98) | v3.0.0-rc1~577 | [@zimmerle](https://github.com/zimmerle) | Refactoring: changes ModSecurityStringVar to transaction::Variable |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-07-22 | [16bb253](https://github.com/SpiderLabs/ModSecurity/commit/16bb253d0e2ee9206c5f9a884661c6902c911b33) | v3.0.0-rc1~804 | [@zimmerle](https://github.com/zimmerle) | Adds all variables to the 'Variables' name space |
2015-07-22 | [6f7d3fa](https://github.com/SpiderLabs/ModSecurity/commit/6f7d3fa67a8c13291e93d64f5c4c86fde7672b77) | v3.0.0-rc1~820 | [@zimmerle](https://github.com/zimmerle) | Adds support to the TIME* variables |
</details>





## TIME_HOUR


This variable holds the current hour value (0–23). The following rule
triggers when a request is made “off hours”:
```
 SecRule TIME_HOUR "^(0|1|2|3|4|5|6|[1](8|9)|[2](0|1|2|3))$" "id:76"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/time_hour.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_hour.h) and [src/variables/time_hour.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_hour.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-12-27 | [a7f465c](https://github.com/SpiderLabs/ModSecurity/commit/a7f465cf3aab56c085560a99fcda6defbed81868) | v3.0.0-rc1~210 | [@zimmerle](https://github.com/zimmerle) | Avoids string copy by working with pointers while resolving variables |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-05-03 | [5643d2f](https://github.com/SpiderLabs/ModSecurity/commit/5643d2fa287ce51cf3041b0afe3b9e41daa49011) | v3.0.0-rc1~449 | [@zimmerle](https://github.com/zimmerle) | Warming up to the remote collections support |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-04 | [5bef19a](https://github.com/SpiderLabs/ModSecurity/commit/5bef19aa4d0f9e5b55d6693c39a7150c86a5b676) | v3.0.0-rc1~568 | [@zimmerle](https://github.com/zimmerle) | Variables resolution results now stored into a std::vector instead of std::list |
2015-10-28 | [776502e](https://github.com/SpiderLabs/ModSecurity/commit/776502e02157d5c3ca7178f99d608f0d7e24fd98) | v3.0.0-rc1~577 | [@zimmerle](https://github.com/zimmerle) | Refactoring: changes ModSecurityStringVar to transaction::Variable |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-07-22 | [16bb253](https://github.com/SpiderLabs/ModSecurity/commit/16bb253d0e2ee9206c5f9a884661c6902c911b33) | v3.0.0-rc1~804 | [@zimmerle](https://github.com/zimmerle) | Adds all variables to the 'Variables' name space |
2015-07-22 | [6f7d3fa](https://github.com/SpiderLabs/ModSecurity/commit/6f7d3fa67a8c13291e93d64f5c4c86fde7672b77) | v3.0.0-rc1~820 | [@zimmerle](https://github.com/zimmerle) | Adds support to the TIME* variables |
</details>





## TIME_MIN


This variable holds the current minute value (0–59). The following rule
triggers during the last half hour of every hour:
```
 SecRule TIME_MIN "^(3|4|5)" "id:77"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/time_min.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_min.h) and [src/variables/time_min.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_min.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-12-27 | [a7f465c](https://github.com/SpiderLabs/ModSecurity/commit/a7f465cf3aab56c085560a99fcda6defbed81868) | v3.0.0-rc1~210 | [@zimmerle](https://github.com/zimmerle) | Avoids string copy by working with pointers while resolving variables |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-05-03 | [5643d2f](https://github.com/SpiderLabs/ModSecurity/commit/5643d2fa287ce51cf3041b0afe3b9e41daa49011) | v3.0.0-rc1~449 | [@zimmerle](https://github.com/zimmerle) | Warming up to the remote collections support |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-04 | [5bef19a](https://github.com/SpiderLabs/ModSecurity/commit/5bef19aa4d0f9e5b55d6693c39a7150c86a5b676) | v3.0.0-rc1~568 | [@zimmerle](https://github.com/zimmerle) | Variables resolution results now stored into a std::vector instead of std::list |
2015-10-28 | [776502e](https://github.com/SpiderLabs/ModSecurity/commit/776502e02157d5c3ca7178f99d608f0d7e24fd98) | v3.0.0-rc1~577 | [@zimmerle](https://github.com/zimmerle) | Refactoring: changes ModSecurityStringVar to transaction::Variable |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-07-22 | [16bb253](https://github.com/SpiderLabs/ModSecurity/commit/16bb253d0e2ee9206c5f9a884661c6902c911b33) | v3.0.0-rc1~804 | [@zimmerle](https://github.com/zimmerle) | Adds all variables to the 'Variables' name space |
2015-07-22 | [6f7d3fa](https://github.com/SpiderLabs/ModSecurity/commit/6f7d3fa67a8c13291e93d64f5c4c86fde7672b77) | v3.0.0-rc1~820 | [@zimmerle](https://github.com/zimmerle) | Adds support to the TIME* variables |
</details>





## TIME_MON


This variable holds the current month value (0–11). The following rule
matches if the month is either November (value 10) or December (value 11):
```
 SecRule TIME_MON "^1" "id:78"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/time_mon.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_mon.h) and [src/variables/time_mon.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_mon.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-12-27 | [a7f465c](https://github.com/SpiderLabs/ModSecurity/commit/a7f465cf3aab56c085560a99fcda6defbed81868) | v3.0.0-rc1~210 | [@zimmerle](https://github.com/zimmerle) | Avoids string copy by working with pointers while resolving variables |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-05-03 | [5643d2f](https://github.com/SpiderLabs/ModSecurity/commit/5643d2fa287ce51cf3041b0afe3b9e41daa49011) | v3.0.0-rc1~449 | [@zimmerle](https://github.com/zimmerle) | Warming up to the remote collections support |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-04 | [5bef19a](https://github.com/SpiderLabs/ModSecurity/commit/5bef19aa4d0f9e5b55d6693c39a7150c86a5b676) | v3.0.0-rc1~568 | [@zimmerle](https://github.com/zimmerle) | Variables resolution results now stored into a std::vector instead of std::list |
2015-10-28 | [776502e](https://github.com/SpiderLabs/ModSecurity/commit/776502e02157d5c3ca7178f99d608f0d7e24fd98) | v3.0.0-rc1~577 | [@zimmerle](https://github.com/zimmerle) | Refactoring: changes ModSecurityStringVar to transaction::Variable |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-07-22 | [16bb253](https://github.com/SpiderLabs/ModSecurity/commit/16bb253d0e2ee9206c5f9a884661c6902c911b33) | v3.0.0-rc1~804 | [@zimmerle](https://github.com/zimmerle) | Adds all variables to the 'Variables' name space |
2015-07-22 | [6f7d3fa](https://github.com/SpiderLabs/ModSecurity/commit/6f7d3fa67a8c13291e93d64f5c4c86fde7672b77) | v3.0.0-rc1~820 | [@zimmerle](https://github.com/zimmerle) | Adds support to the TIME* variables |
</details>





## TIME_SEC


This variable holds the current second value (0–59).
```
 SecRule TIME_SEC "@gt 30" "id:79"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/time_sec.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_sec.h) and [src/variables/time_sec.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_sec.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-12-27 | [a7f465c](https://github.com/SpiderLabs/ModSecurity/commit/a7f465cf3aab56c085560a99fcda6defbed81868) | v3.0.0-rc1~210 | [@zimmerle](https://github.com/zimmerle) | Avoids string copy by working with pointers while resolving variables |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-05-03 | [5643d2f](https://github.com/SpiderLabs/ModSecurity/commit/5643d2fa287ce51cf3041b0afe3b9e41daa49011) | v3.0.0-rc1~449 | [@zimmerle](https://github.com/zimmerle) | Warming up to the remote collections support |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-04 | [5bef19a](https://github.com/SpiderLabs/ModSecurity/commit/5bef19aa4d0f9e5b55d6693c39a7150c86a5b676) | v3.0.0-rc1~568 | [@zimmerle](https://github.com/zimmerle) | Variables resolution results now stored into a std::vector instead of std::list |
2015-10-28 | [776502e](https://github.com/SpiderLabs/ModSecurity/commit/776502e02157d5c3ca7178f99d608f0d7e24fd98) | v3.0.0-rc1~577 | [@zimmerle](https://github.com/zimmerle) | Refactoring: changes ModSecurityStringVar to transaction::Variable |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-07-22 | [16bb253](https://github.com/SpiderLabs/ModSecurity/commit/16bb253d0e2ee9206c5f9a884661c6902c911b33) | v3.0.0-rc1~804 | [@zimmerle](https://github.com/zimmerle) | Adds all variables to the 'Variables' name space |
2015-07-22 | [6f7d3fa](https://github.com/SpiderLabs/ModSecurity/commit/6f7d3fa67a8c13291e93d64f5c4c86fde7672b77) | v3.0.0-rc1~820 | [@zimmerle](https://github.com/zimmerle) | Adds support to the TIME* variables |
</details>





## TIME_WDAY


This variable holds the current weekday value (0–6). The following rule
triggers only on Saturday and Sunday:
```
 SecRule TIME_WDAY "^(0|6)$" "id:80"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/time_wday.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_wday.h) and [src/variables/time_wday.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_wday.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-12-27 | [a7f465c](https://github.com/SpiderLabs/ModSecurity/commit/a7f465cf3aab56c085560a99fcda6defbed81868) | v3.0.0-rc1~210 | [@zimmerle](https://github.com/zimmerle) | Avoids string copy by working with pointers while resolving variables |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-05-03 | [5643d2f](https://github.com/SpiderLabs/ModSecurity/commit/5643d2fa287ce51cf3041b0afe3b9e41daa49011) | v3.0.0-rc1~449 | [@zimmerle](https://github.com/zimmerle) | Warming up to the remote collections support |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-04 | [5bef19a](https://github.com/SpiderLabs/ModSecurity/commit/5bef19aa4d0f9e5b55d6693c39a7150c86a5b676) | v3.0.0-rc1~568 | [@zimmerle](https://github.com/zimmerle) | Variables resolution results now stored into a std::vector instead of std::list |
2015-10-28 | [776502e](https://github.com/SpiderLabs/ModSecurity/commit/776502e02157d5c3ca7178f99d608f0d7e24fd98) | v3.0.0-rc1~577 | [@zimmerle](https://github.com/zimmerle) | Refactoring: changes ModSecurityStringVar to transaction::Variable |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-07-22 | [16bb253](https://github.com/SpiderLabs/ModSecurity/commit/16bb253d0e2ee9206c5f9a884661c6902c911b33) | v3.0.0-rc1~804 | [@zimmerle](https://github.com/zimmerle) | Adds all variables to the 'Variables' name space |
2015-07-22 | [6f7d3fa](https://github.com/SpiderLabs/ModSecurity/commit/6f7d3fa67a8c13291e93d64f5c4c86fde7672b77) | v3.0.0-rc1~820 | [@zimmerle](https://github.com/zimmerle) | Adds support to the TIME* variables |
</details>





## TIME_YEAR


This variable holds the current four-digit year value.
```
 SecRule TIME_YEAR "^2006$" "id:81"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/time_year.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_year.h) and [src/variables/time_year.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/time_year.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-12-27 | [a7f465c](https://github.com/SpiderLabs/ModSecurity/commit/a7f465cf3aab56c085560a99fcda6defbed81868) | v3.0.0-rc1~210 | [@zimmerle](https://github.com/zimmerle) | Avoids string copy by working with pointers while resolving variables |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-05-03 | [5643d2f](https://github.com/SpiderLabs/ModSecurity/commit/5643d2fa287ce51cf3041b0afe3b9e41daa49011) | v3.0.0-rc1~449 | [@zimmerle](https://github.com/zimmerle) | Warming up to the remote collections support |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-04 | [5bef19a](https://github.com/SpiderLabs/ModSecurity/commit/5bef19aa4d0f9e5b55d6693c39a7150c86a5b676) | v3.0.0-rc1~568 | [@zimmerle](https://github.com/zimmerle) | Variables resolution results now stored into a std::vector instead of std::list |
2015-10-28 | [776502e](https://github.com/SpiderLabs/ModSecurity/commit/776502e02157d5c3ca7178f99d608f0d7e24fd98) | v3.0.0-rc1~577 | [@zimmerle](https://github.com/zimmerle) | Refactoring: changes ModSecurityStringVar to transaction::Variable |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-07-22 | [16bb253](https://github.com/SpiderLabs/ModSecurity/commit/16bb253d0e2ee9206c5f9a884661c6902c911b33) | v3.0.0-rc1~804 | [@zimmerle](https://github.com/zimmerle) | Adds all variables to the 'Variables' name space |
2015-07-22 | [6f7d3fa](https://github.com/SpiderLabs/ModSecurity/commit/6f7d3fa67a8c13291e93d64f5c4c86fde7672b77) | v3.0.0-rc1~820 | [@zimmerle](https://github.com/zimmerle) | Adds support to the TIME* variables |
</details>





## TX


This is the transient transaction collection, which is used to store pieces
of data, create a transaction anomaly score, and so on. The variables
placed into this collection are available only until the transaction is
complete.
```
 # Increment transaction attack score on attack
 SecRule ARGS attack "phase:2,id:82,nolog,pass,setvar:TX.score=+5"
 # Block the transactions whose scores are too high
 SecRule TX:SCORE "@gt 20" "phase:2,id:83,log,deny"
```
Some variable names in the TX collection are reserved and cannot be used:
- TX:0: the matching value when using the @rx or @pm operator with the capture action
- TX:1-TX:9: the captured subexpression value when using the @rx operator with capturing parens and the capture action
- TX:MSC_.*: ModSecurity processing flags
- MSC_PCRE_LIMITS_EXCEEDED: Set to nonzero if PCRE match limits are exceeded. See SecPcreMatchLimit and SecPcreMatchLimitRecursion for more information.

 <details><summary>Version history</summary>

Implementation at: [src/variables/tx.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/tx.h) and [src/variables/tx.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/tx.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2018-02-02 | [de7c5c8](https://github.com/SpiderLabs/ModSecurity/commit/de7c5c89bb20e366b624c21b8fc66adf0301974a) | v3.0.1~54 | [@zimmerle](https://github.com/zimmerle) | Using shared var for variables names |
2018-01-28 | [6f7fdd9](https://github.com/SpiderLabs/ModSecurity/commit/6f7fdd9493428d68403c8f599948d1a4c75262ea) | v3.0.1~55 | [@zimmerle](https://github.com/zimmerle) | Using direct variable access instead m_collections |
2018-01-27 | [f17af95](https://github.com/SpiderLabs/ModSecurity/commit/f17af957281b0598e6cbec26bdc4212389079de4) | v3.0.1~57 | [@zimmerle](https://github.com/zimmerle) | Using RunTimeString on setvar action |
2017-03-29 | [4d03ef5](https://github.com/SpiderLabs/ModSecurity/commit/4d03ef512e8c9e7a3eb0b5e5929042716e8ce561) | v3.0.0-rc1~118 | [@zimmerle](https://github.com/zimmerle) | Fix TX dictionary element name on logs |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-05-03 | [5643d2f](https://github.com/SpiderLabs/ModSecurity/commit/5643d2fa287ce51cf3041b0afe3b9e41daa49011) | v3.0.0-rc1~449 | [@zimmerle](https://github.com/zimmerle) | Warming up to the remote collections support |
2016-01-13 | [a51e707](https://github.com/SpiderLabs/ModSecurity/commit/a51e70751725ba55c336577e24d3bed29462f8b9) | v3.0.0-rc1~506 | [@zimmerle](https://github.com/zimmerle) | Renames class Assay to Transaction |
2015-12-10 | [42ce047](https://github.com/SpiderLabs/ModSecurity/commit/42ce0475b27e58be2131a5f5e2ab2daefdc4e9cd) | v3.0.0-rc1~535 | [@zimmerle](https://github.com/zimmerle) | Coding style: changes the namespace in the comments |
2015-11-30 | [b5a4387](https://github.com/SpiderLabs/ModSecurity/commit/b5a43871e6d9d3ef1615a11e7505eff25454e5fb) | v3.0.0-rc1~541 | [@zimmerle](https://github.com/zimmerle) | Changes library namespace from ModSecurity to modsecurity |
2015-11-04 | [5bef19a](https://github.com/SpiderLabs/ModSecurity/commit/5bef19aa4d0f9e5b55d6693c39a7150c86a5b676) | v3.0.0-rc1~568 | [@zimmerle](https://github.com/zimmerle) | Variables resolution results now stored into a std::vector instead of std::list |
2015-11-03 | [e641c3c](https://github.com/SpiderLabs/ModSecurity/commit/e641c3cc17d4f21e3a3ab357b0ae132859df3a69) | v3.0.0-rc1~570 | [@zimmerle](https://github.com/zimmerle) | Huge improve in the variables resolution time |
2015-10-28 | [776502e](https://github.com/SpiderLabs/ModSecurity/commit/776502e02157d5c3ca7178f99d608f0d7e24fd98) | v3.0.0-rc1~577 | [@zimmerle](https://github.com/zimmerle) | Refactoring: changes ModSecurityStringVar to transaction::Variable |
2015-09-28 | [b497091](https://github.com/SpiderLabs/ModSecurity/commit/b497091017dcab98116e83156a648ce0149b80a6) | v3.0.0-rc1~625 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: Fix coding style |
2015-09-18 | [076a029](https://github.com/SpiderLabs/ModSecurity/commit/076a02951c47535aa0b2e74e4ba5260c7df738ab) | v3.0.0-rc1~629 | [@zimmerle](https://github.com/zimmerle) | Huge performance improvement: passing variables as pointers avoiding copies |
2015-08-05 | [4f47651](https://github.com/SpiderLabs/ModSecurity/commit/4f47651a6f68ae7aae1427c3f9070262ca0bbb85) | v3.0.0-rc1~763 | [@zimmerle](https://github.com/zimmerle) | Adds variable TX and action "capture". |
</details>





## UNIQUEID



 <details><summary>Version history</summary>

Implementation at: [src/variables/unique_id.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/unique_id.h) and [src/variables/unique_id.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/unique_id.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## URLENCODED_ERROR


This variable is created when an invalid URL encoding is encountered during
the parsing of a query string (on every request) or during the parsing of
an application/x-www-form-urlencoded request body (only on the requests
that use the URLENCODED request body processor).

 <details><summary>Version history</summary>

Implementation at: [src/variables/url_encoded_error.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/url_encoded_error.h) and [src/variables/url_encoded_error.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/url_encoded_error.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## USERID


This variable contains the value set with setuid.
```
 # Initialize user tracking
 SecAction "nolog,id:84,pass,setuid:%{REMOTE_USER}"

 # Is the current user the administrator?
 SecRule USERID "admin" "id:85"
```

 <details><summary>Version history</summary>

Implementation at: [src/variables/user_id.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/user_id.h) and [src/variables/user_id.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/user_id.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-20 | [c1f11ab](https://github.com/SpiderLabs/ModSecurity/commit/c1f11ab4e5462f72aaf21e8e642769cec9fac75a) | v3.0.0-rc1~173 | [@zimmerle](https://github.com/zimmerle) | Cosmetics: assorted fixes on the coding style |
2017-01-19 | [ecbf292](https://github.com/SpiderLabs/ModSecurity/commit/ecbf292f6dc4ffaf70d0f5c0021bab83674b0005) | v3.0.0-rc1~176 | [@zimmerle](https://github.com/zimmerle) | Adds first PoC for the operator offset feature |
</details>





## USER



 <details><summary>Version history</summary>

Implementation at: [src/variables/user.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/user.h) and [src/variables/user.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/user.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2018-02-02 | [de7c5c8](https://github.com/SpiderLabs/ModSecurity/commit/de7c5c89bb20e366b624c21b8fc66adf0301974a) | v3.0.1~54 | [@zimmerle](https://github.com/zimmerle) | Using shared var for variables names |
2018-01-28 | [6f7fdd9](https://github.com/SpiderLabs/ModSecurity/commit/6f7fdd9493428d68403c8f599948d1a4c75262ea) | v3.0.1~55 | [@zimmerle](https://github.com/zimmerle) | Using direct variable access instead m_collections |
2018-01-27 | [f17af95](https://github.com/SpiderLabs/ModSecurity/commit/f17af957281b0598e6cbec26bdc4212389079de4) | v3.0.1~57 | [@zimmerle](https://github.com/zimmerle) | Using RunTimeString on setvar action |
</details>





## WEBAPPID


This variable contains the current application name, which is set in
configuration using SecWebAppId.

 <details><summary>Version history</summary>

Implementation at: [src/variables/web_app_id.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/web_app_id.h) and [src/variables/web_app_id.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/web_app_id.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2017-11-13 | [3fb71f3](https://github.com/SpiderLabs/ModSecurity/commit/3fb71f32d835480bad8a496c2ad422f6432b4ecc) | v3.0.0~12 | [@zimmerle](https://github.com/zimmerle) | Coding style fixes |
2017-11-08 | [23cf656](https://github.com/SpiderLabs/ModSecurity/commit/23cf656f931b4ce3b7504157c9be9a0be2df061a) | v3.0.0~14 | [@zimmerle](https://github.com/zimmerle) | Adds support to WEBAPPID variable |
</details>





## 


Special collection used to interact with the XML parser. It can be used
standalone as a target for the validateDTD and validateSchema operator.
Otherwise, it must contain a valid XPath expression, which will then be
evaluated against a previously parsed XML DOM tree.
```
 SecDefaultAction log,deny,status:403,phase:2,id:90
 SecRule REQUEST_HEADERS:Content-Type ^text/xml$ "phase:1,id:87,t:lowercase,nolog,pass,ctl:requestBodyProcessor=XML"
 SecRule REQBODY_PROCESSOR "!^XML$" skipAfter:12345,id:88
 SecRule XML:/employees/employee/name/text() Fred "id:89"
 SecRule XML:/xq:employees/employee/name/text() Fred "id:12345,xmlns:xq=http://www.example.com/employees"
```
The first XPath expression does not use namespaces. It would match against
payload such as this one:
```
 <employees>
     <employee>
         <name>Fred Jones</name>
         <address location="home">
             <street>900 Aurora Ave.</street>
             <city>Seattle</city>
             <state>WA</state>
             <zip>98115</zip>
         </address>
         <address location="work">
             <street>2011 152nd Avenue NE</street>
             <city>Redmond</city>
             <state>WA</state>
             <zip>98052</zip>
         </address>
         <phone location="work">(425)555-5665</phone>
         <phone location="home">(206)555-5555</phone>
         <phone location="mobile">(206)555-4321</phone>
     </employee>
 </employees>
 The second XPath expression does use namespaces. It would match the following payload:
 <xq:employees xmlns:xq="http://www.example.com/employees">
     <employee>
         <name>Fred Jones</name>
         <address location="home">
             <street>900 Aurora Ave.</street>
             <city>Seattle</city>
             <state>WA</state>
             <zip>98115</zip>
         </address>
         <address location="work">
             <street>2011 152nd Avenue NE</street>
             <city>Redmond</city>
             <state>WA</state>
             <zip>98052</zip>
         </address>
         <phone location="work">(425)555-5665</phone>
         <phone location="home">(206)555-5555</phone>
         <phone location="mobile">(206)555-4321</phone>
     </employee>
 </xq:employees>
```
Note the different namespace used in the second example.

 <details><summary>Version history</summary>

Implementation at: [src/variables/xml.h](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/xml.h) and [src/variables/xml.cc](https://github.com/SpiderLabs/ModSecurity/blob/v3/master/src/variables/xml.cc)


| Date | Ref | Tag | Author | Commit summary |
|:----:|:---:|:---:|:------:|:-------------- |
2018-04-10 | [a8f2e07](https://github.com/SpiderLabs/ModSecurity/commit/a8f2e07cae2b351335bcc6d6903066e5bc1f90da) | v3/master | [@zimmerle](https://github.com/zimmerle) | Adds embedded documentation to variables |
2018-02-21 | [ac10078](https://github.com/SpiderLabs/ModSecurity/commit/ac100785d1d7e82bbf522e6e06feec5bea243028) | v3.0.1~50 | [@zimmerle](https://github.com/zimmerle) | Fix compilation issue while xml is disabled |
2018-02-02 | [eeec7ef](https://github.com/SpiderLabs/ModSecurity/commit/eeec7efb68adbe1f3ddae7bac06702f53bd5ee1e) | v3.0.1~53 | [@zimmerle](https://github.com/zimmerle) | Renames collection::Variable to VariableValue |
2018-02-02 | [de7c5c8](https://github.com/SpiderLabs/ModSecurity/commit/de7c5c89bb20e366b624c21b8fc66adf0301974a) | v3.0.1~54 | [@zimmerle](https://github.com/zimmerle) | Using shared var for variables names |
2017-08-27 | [7ac6bf7](https://github.com/SpiderLabs/ModSecurity/commit/7ac6bf7241768021c5bd83c144122cbfd159c1cb) | v3.0.0-rc1~4 | [@zimmerle](https://github.com/zimmerle) | Fix memory issues while resolving variables |
2017-08-24 | [003a8e8](https://github.com/SpiderLabs/ModSecurity/commit/003a8e8e5f33f4bbbc0e8c349b25faec74bb0440) | v3.0.0-rc1~5 | [@zimmerle](https://github.com/zimmerle) | Uses shared_ptr on variable names |
2017-08-03 | [3a048ee](https://github.com/SpiderLabs/ModSecurity/commit/3a048ee2dbb1078f23404f886945b760a27c68aa) | v3.0.0-rc1~10 | michaelgranzow-avi | Support --enable-debug-logs=no option of configure script (#2) |
2017-04-05 | [e2bbe98](https://github.com/SpiderLabs/ModSecurity/commit/e2bbe9858f463969ab3f8ded38ba6ce8d2826c88) | v3.0.0-rc1~114 | [@zimmerle](https://github.com/zimmerle) | XML Parser: removes unnecessary message from debug logs |
2017-01-31 | [e95efa0](https://github.com/SpiderLabs/ModSecurity/commit/e95efa05cc251685dc2005f4428177965678a8e8) | v3.0.0-rc1~167 | [@zimmerle](https://github.com/zimmerle) | Fix assorted memory and static analysis errors |
2017-01-26 | [f2d149f](https://github.com/SpiderLabs/ModSecurity/commit/f2d149fc5f200e2e87783ca1aa240ff08fd69f34) | v3.0.0-rc1~170 | [@zimmerle](https://github.com/zimmerle) | Extends the direct access model to other collections |
2017-01-17 | [e955551](https://github.com/SpiderLabs/ModSecurity/commit/e95555132ef3664cf491eee0727672ab5804b6b7) | v3.0.0-rc1~180 | [@zimmerle](https://github.com/zimmerle) | Contionuation of 1 time variable patch |
2016-12-28 | [f62dc28](https://github.com/SpiderLabs/ModSecurity/commit/f62dc287c9998c87e943cb7a7143160d8443b315) | v3.0.0-rc1~208 | [@zimmerle](https://github.com/zimmerle) | Uses pointer instead of std::string copies while applying transformations |
2016-12-27 | [a7f465c](https://github.com/SpiderLabs/ModSecurity/commit/a7f465cf3aab56c085560a99fcda6defbed81868) | v3.0.0-rc1~210 | [@zimmerle](https://github.com/zimmerle) | Avoids string copy by working with pointers while resolving variables |
2016-11-08 | [3ee7b24](https://github.com/SpiderLabs/ModSecurity/commit/3ee7b2492849be9abdee0e7b931458bc9b63227f) | v3.0.0-rc1~259 | [@zimmerle](https://github.com/zimmerle) | Adds refCounter to actions |
2016-11-04 | [4ced1d1](https://github.com/SpiderLabs/ModSecurity/commit/4ced1d18e0d7ab07cc753e5c96f879781bc325a7) | v3.0.0-rc1~264 | [@zimmerle](https://github.com/zimmerle) | Using full path in the header inclusion |
2016-07-12 | [4078677](https://github.com/SpiderLabs/ModSecurity/commit/4078677b7fa1f6dbdbfd11faec5b18cf66b9b5e0) | v3.0.0-rc1~331 | [@zimmerle](https://github.com/zimmerle) | Cosmetic changes: applies changes suggested by static analysis |
2016-05-18 | [f989ecd](https://github.com/SpiderLabs/ModSecurity/commit/f989ecd5cb73046ef4a64b032eb6bc8d737c520c) | v3.0.0-rc1~429 | [@zimmerle](https://github.com/zimmerle) | Adds support to SecXMLExternalEntity |
2016-05-18 | [1f45d6c](https://github.com/SpiderLabs/ModSecurity/commit/1f45d6cea8a45e43adbe77824910c8d0745c26fb) | v3.0.0-rc1~432 | [@zimmerle](https://github.com/zimmerle) | Adds full support to the libxml action |
2016-05-11 | [6a40752](https://github.com/SpiderLabs/ModSecurity/commit/6a4075250045ca8a37049ce010a5212611db5e5a) | v3.0.0-rc1~437 | [@zimmerle](https://github.com/zimmerle) | Adds XML variable, xml body request processor and @validateSchema |
</details>





