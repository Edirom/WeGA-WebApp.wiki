## v4.15.0

### Main features

* Introduce dedicated TEI source transcription rendering [6812aa636](https://github.com/Edirom/WeGA-WebApp/commit/6812aa63613a22587595cf4047d09df0a683b376)
* Expand the source apparatus with manuscript hands and structured text constitution [#772](https://github.com/Edirom/WeGA-WebApp/pull/772), [#802](https://github.com/Edirom/WeGA-WebApp/pull/802)
* Render additions and deletions that span TEI milestones [#798](https://github.com/Edirom/WeGA-WebApp/pull/798)
* Add a timeline for `var` documents, including event images [#799](https://github.com/Edirom/WeGA-WebApp/pull/799), [#823](https://github.com/Edirom/WeGA-WebApp/pull/823)
* Control facsimile visibility through publication settings [#801](https://github.com/Edirom/WeGA-WebApp/pull/801)
* Make text popovers accessible by keyboard [#805](https://github.com/Edirom/WeGA-WebApp/pull/805)
* Show manuscript creation dates in source previews [#796](https://github.com/Edirom/WeGA-WebApp/pull/796)
* Add the Bartlitz 100 special volume [#795](https://github.com/Edirom/WeGA-WebApp/pull/795)

### More changes

* Fix IIIF manifest page numbering [92da07e1f](https://github.com/Edirom/WeGA-WebApp/commit/92da07e1f30f08065498667b985580e94f80b5a8)
* Add titles and subjects to source linked data [d648a8fae](https://github.com/Edirom/WeGA-WebApp/commit/d648a8fae273053db5a9ec556045781290afa8ec)
* Update WeGA-WebApp-Mirador to v0.7.0 [1861f21a5](https://github.com/Edirom/WeGA-WebApp/commit/1861f21a585ffab428c4426f500af457e2f85cb9)
* Suppress empty provenance [8d92ab6a6](https://github.com/Edirom/WeGA-WebApp/commit/8d92ab6a6bf23ed9f4e0e78e62c87c1cc1248169)
* Handle page breaks within words [b2a395b27](https://github.com/Edirom/WeGA-WebApp/commit/b2a395b2701e4e46b5c1db16bd1902dc670bcbeb)
* Fix licenses [f6fdb1a5a](https://github.com/Edirom/WeGA-WebApp/commit/f6fdb1a5ab0c4e7d386cf21e656611dc1dd2ea24)
* Update `charDecl.xml` to v2.0.0 [dd914c2d5](https://github.com/Edirom/WeGA-WebApp/commit/dd914c2d5c3bd8647861e7feb6fdf206aeb34167)
* Align the last line of justified text to the left [3b41d17d3](https://github.com/Edirom/WeGA-WebApp/commit/3b41d17d30acbc1088b8c2e56594f3815a47000c)
* Fix path handling when calculating the last database update time [6338f6b7e](https://github.com/Edirom/WeGA-WebApp/commit/6338f6b7e6fa54682157ee7cd17030d4f93105b8)
* Add images to timeline events [898b822c5](https://github.com/Edirom/WeGA-WebApp/commit/898b822c50e4510259641dbf6ee13628824b5449)
* Add support for BC dates in the timeline [f2f14ca15](https://github.com/Edirom/WeGA-WebApp/commit/f2f14ca15f539ad36e6814c35c91c1fb18bb615e)
* Add further displacement descriptions [fd347b10e](https://github.com/Edirom/WeGA-WebApp/commit/fd347b10ed1cad572dbe65b6351df4bf624012cc)
* Remove the fallback author hand [09178faa3](https://github.com/Edirom/WeGA-WebApp/commit/09178faa38c4533537fc20c52fa94bd8d06f71d1)
* Prevent dismissed previews from reopening [5b28c06f4](https://github.com/Edirom/WeGA-WebApp/commit/5b28c06f4c707a52126c3d8ebd5fad05b272bce8)
* Close popovers with Escape [8ed7c8cbd](https://github.com/Edirom/WeGA-WebApp/commit/8ed7c8cbd4178ab1cb16a3813729818b9a3abb3a)
* Add keyboard focus for HTML popover anchors [cbec83799](https://github.com/Edirom/WeGA-WebApp/commit/cbec8379989eb07eabff5f37e0009925d99fee0a)
* Toggle facsimile visibility by `@publication` [d62dec2c8](https://github.com/Edirom/WeGA-WebApp/commit/d62dec2c8614a8487695368458cb020acd780e18)
* Add a fallback date description for creation dates encoded only in attributes [145b592f6](https://github.com/Edirom/WeGA-WebApp/commit/145b592f6bc08c456c81688457a710cecca9079a)
* Allow facsimiles by document ID [4f97004cd](https://github.com/Edirom/WeGA-WebApp/commit/4f97004cd1079cabe1aefa2e335fc849b187cf29)
* Implement the timeline [3158764e4](https://github.com/Edirom/WeGA-WebApp/commit/3158764e40e51541c880905733f0dbc9dc5c6e2b)
* Add popovers for `addSpan` and `delSpan` [8521eb3c2](https://github.com/Edirom/WeGA-WebApp/commit/8521eb3c2cde35e590e409454d8e6a2c521bd78c)
* Add icons for `addSpan` and `delSpan` [54b4eebcd](https://github.com/Edirom/WeGA-WebApp/commit/54b4eebcd45b1cfd6a92c0e43871f0a1322ce9f7)
* Add breadcrumbs and a URL for the Bartlitz 100 special volume [00d0ed238](https://github.com/Edirom/WeGA-WebApp/commit/00d0ed2387bcfbfbd1aca65c06c454b43555517c)
* Link from previews to source documents [911b2dfe3](https://github.com/Edirom/WeGA-WebApp/commit/911b2dfe32dd26a31c3bcf0ab20cc8392bedef4b)
* Process `tei:rs` elements in the correspondence widget [9fdd35c34](https://github.com/Edirom/WeGA-WebApp/commit/9fdd35c34d57d78d61c7b8ab790a708104a45313)
* Split text constitution into documentary and editorial sections [7a42a5b54](https://github.com/Edirom/WeGA-WebApp/commit/7a42a5b548b48693102f393355b85e137f8e9d35)
* Display source hands in the apparatus tab [5b96eeeb2](https://github.com/Edirom/WeGA-WebApp/commit/5b96eeeb20af385c3e7e069be45bd54d94e92664)
* Add a speaking URL for Weber iconography [cf574f09e](https://github.com/Edirom/WeGA-WebApp/commit/cf574f09efde604cca512054a39b9b4e5a16bd91)
* Add a nested source table of contents [a8187d137](https://github.com/Edirom/WeGA-WebApp/commit/a8187d137c94aeeb1b217c3fc8578569f678de8a)
* Add a special volume for the *Euryanthe* libretti [2f09b9550](https://github.com/Edirom/WeGA-WebApp/commit/2f09b95501509923b048b8f70d0c854d60f5a3b3)
* Prevent multiple popovers on the same anchor [c8fbe38ee](https://github.com/Edirom/WeGA-WebApp/commit/c8fbe38ee3d38aca6a86b84847a77403e0852a41)
* Fix preview popover positioning for links that wrap across lines [08f5ae405](https://github.com/Edirom/WeGA-WebApp/commit/08f5ae40513771ba7615889e540f49a0bd85a007)
* Render converted substitutions in the apparatus [caad47998](https://github.com/Edirom/WeGA-WebApp/commit/caad4799853a9892868c65eb3e2cebff356108e3)
* Show related works in the source apparatus [c2a65cd6c](https://github.com/Edirom/WeGA-WebApp/commit/c2a65cd6c123cb07fb83a69942b6bcbe0845f1a1)
* Improve the responsive layout of source pages [8a6b575bb](https://github.com/Edirom/WeGA-WebApp/commit/8a6b575bbaf28fc4507933c6d246568539eccca5)
* Render source front matter [d987507f4](https://github.com/Edirom/WeGA-WebApp/commit/d987507f471b16d13bcab0e92ace9ad3e3d80f50)
* Render speeches in sources [f479ef094](https://github.com/Edirom/WeGA-WebApp/commit/f479ef094a504a4ae00994022da2a22019081237)
* Render page breaks in sources [6243a9659](https://github.com/Edirom/WeGA-WebApp/commit/6243a96596cc6d05aad6d126a85170c5e01830f0)
* Add a dedicated TEI source transformation [6812aa636](https://github.com/Edirom/WeGA-WebApp/commit/6812aa63613a22587595cf4047d09df0a683b376)
* Fix jumping apparatus navigation [0d955608f](https://github.com/Edirom/WeGA-WebApp/commit/0d955608f8b3a83aad61989286f97eac2074315f)
* Set the minimum Node.js version to 24 [a579562ef](https://github.com/Edirom/WeGA-WebApp/commit/a579562efd8d99205d82619a48006bf4a3668ea2)
* Add a musical symbols fallback font for previews [a721660fa](https://github.com/Edirom/WeGA-WebApp/commit/a721660fa4e33dbbec363fc31a4fae6155f9b546)
* Fix citations for journals without a corresponding article [b6ccb75fb](https://github.com/Edirom/WeGA-WebApp/commit/b6ccb75fbd5de08dc6021d67e2680643953a3169)
* Create Wikipedia image links with HTTPS [c56f4f9ce](https://github.com/Edirom/WeGA-WebApp/commit/c56f4f9ceb64e9bddba93c11f2e18c5c30b979ed)

## v4.14.0

Main features:
* add xqsuite tests for biblio and wdt and integrate them into default tests [#588](https://github.com/Edirom/WeGA-WebApp/pull/588) 
* set up webpack and create bundled wega.js file [#604](https://github.com/Edirom/WeGA-WebApp/pull/604)
* update api index page [#646](https://github.com/Edirom/WeGA-WebApp/pull/646)
* Update CMIF v2 export and add language information [#614](https://github.com/Edirom/WeGA-WebApp/pull/614)
* process articles with multiple imprints in preview [#638](https://github.com/Edirom/WeGA-WebApp/pull/638)

More changes:
* Fix generic citation imprint separator [2b7e1fab9](https://github.com/Edirom/WeGA-WebApp/commit/2b7e1fab91681dc87c35bc1b3c4dae307defa0ce)
* refactor and move functions to new wega-commons.js [5d93cd42a](https://github.com/Edirom/WeGA-WebApp/commit/5d93cd42a3eb507ccd198e89b199f059c00d5215)
* update nav and footer [e76417cee](https://github.com/Edirom/WeGA-WebApp/commit/e76417ceeb4da525b0879ad11d29cb4ec252fd68)
* refactor code [254b4f045](https://github.com/Edirom/WeGA-WebApp/commit/254b4f0451366c29a1f91ba66d26e17ea492c7e4)
* update to wega-webapp-mirador v0.5.0 with Mirador v4.1.0 [ffe3b6b0f](https://github.com/Edirom/WeGA-WebApp/commit/ffe3b6b0f20a43adc394ea18542e9f6eb1b228e7)
* remove outdated and unused code [49a2a1580](https://github.com/Edirom/WeGA-WebApp/commit/49a2a1580c83273cf594ed19b4d2fb7c9b8ebccd)
* add caret to accept future minor and patch versions [fba62368a](https://github.com/Edirom/WeGA-WebApp/commit/fba62368a3f8e8d1b4e6900a45f53a7596940407)
* add exception to gitignore [54f38ad38](https://github.com/Edirom/WeGA-WebApp/commit/54f38ad38253a8d562c3a1e4a2a0f9d584c2a517)
* remove separate testing of pull requests [9e55c292a](https://github.com/Edirom/WeGA-WebApp/commit/9e55c292ab884115673bd2a3e77ffc9f20428854)
* fix erroneously changed testcases [d0825adef](https://github.com/Edirom/WeGA-WebApp/commit/d0825adef9e64aa8d9575a3cbabcbeab383eb13d)
* fix unit tests and add test for `bibl:printJournalCitationPerImprint#3` [cdafb9c41](https://github.com/Edirom/WeGA-WebApp/commit/cdafb9c41a9bbd85a13a05097aabe0b9181f9a49)
* new class names for imprint sections [1a0adfd65](https://github.com/Edirom/WeGA-WebApp/commit/1a0adfd655444596b6af7e2b42d89f7a7949a501)
* rework handling of multiple imprints with fallback [6543ef3ad](https://github.com/Edirom/WeGA-WebApp/commit/6543ef3adba004392ef862cc4397d1e9952dd260)
* simplify pipeline for list element construction [2dbe3aabb](https://github.com/Edirom/WeGA-WebApp/commit/2dbe3aabba0826b479549f34a4d6d2dec510dbdd)
* delete artifact guard expression [5e2c7cbd0](https://github.com/Edirom/WeGA-WebApp/commit/5e2c7cbd0a3a03687938b894f3fe8eb5c99f11fb)
* add tests for multiple imprints [cb35147d4](https://github.com/Edirom/WeGA-WebApp/commit/cb35147d4dcb1ae7b36c576c0f3d0de224287f06)
* update test-data URL [f861fb800](https://github.com/Edirom/WeGA-WebApp/commit/f861fb800fbbb5881e9ea9387e16a8fa2e457564)
* remove malfunctioning test [e9cf09870](https://github.com/Edirom/WeGA-WebApp/commit/e9cf0987004ecab5f046d3bbc94d5427c07dbd83)
* refactor function to display multiple imprints [bb4fa9aa0](https://github.com/Edirom/WeGA-WebApp/commit/bb4fa9aa044a582d55363d43787ffc3f07591ccc)
* add unit test for articles with multiple imprints [590299195](https://github.com/Edirom/WeGA-WebApp/commit/5902991953148f1f43413362737e19988e6f5646)
* process articles with multiple imprints in preview [8ed796562](https://github.com/Edirom/WeGA-WebApp/commit/8ed7965628945535a4e8dc2edb208d53d6952770)
* refrain from caching [f6d1d93b8](https://github.com/Edirom/WeGA-WebApp/commit/f6d1d93b8d8f9b767239e3b3e0839c336844c859)
* update comments [ed758511b](https://github.com/Edirom/WeGA-WebApp/commit/ed758511bbf469e46734f72f4f31a5ce6524940d)
* update `er:cached-external-request#2` [ff1f404b4](https://github.com/Edirom/WeGA-WebApp/commit/ff1f404b4a6a0f575982137b603d7cddc886754a)
* make use of `er:cached-external-request#2` [bcfb1fd48](https://github.com/Edirom/WeGA-WebApp/commit/bcfb1fd48bf5930e25b28358d90ff1aaef10e6b4)
* add missing namespace declaration [80f454b34](https://github.com/Edirom/WeGA-WebApp/commit/80f454b345e8bcb3536f8af1f1a07729208382e4)
* switch various links to https [4e3056db7](https://github.com/Edirom/WeGA-WebApp/commit/4e3056db72a0e322d00a3eae4e894a113d61df0f)
* add WeGA ID to sort index [406ff3d05](https://github.com/Edirom/WeGA-WebApp/commit/406ff3d059e1a6320c1935f4ae556b734dedc9c1)
* normalize link text for tests [55386ae7b](https://github.com/Edirom/WeGA-WebApp/commit/55386ae7b884c800ef19d725f3055b0f4cff547f)
* add yarn installation to Dockerfile [5b9f3d163](https://github.com/Edirom/WeGA-WebApp/commit/5b9f3d16385c0e6040dd64992ef92409755caef8)
* update .gitignore [93ce6667a](https://github.com/Edirom/WeGA-WebApp/commit/93ce6667a3467182d7e7bb33f6c56f04bf4cd4c0)
* add "if-function" to sass silence-deprecation [b62366b8d](https://github.com/Edirom/WeGA-WebApp/commit/b62366b8d141f080ddbe09d8aed403a2a7eb7d9f)
* set proper variables for image sizes [9958fe671](https://github.com/Edirom/WeGA-WebApp/commit/9958fe671963b58da4cabac0e0dad070e9648175)
* set query parameter for 'large' portraits to 330px [e2fa21483](https://github.com/Edirom/WeGA-WebApp/commit/e2fa214834df8268d15092172ba65fa1ab0e4ec5)
* Suppress `<tei:date>` only if there is an earlier sibling `<tei:date>` that would actually be emitted [bcfca840f](https://github.com/Edirom/WeGA-WebApp/commit/bcfca840fc89b8518dc6df3d56c71c6c9f1e6fff)
* use normalized string value for the label [884b264a0](https://github.com/Edirom/WeGA-WebApp/commit/884b264a0b4cbf489e65ea023fbbbf84ef0269cf)
* housekeeping [4e15d4d35](https://github.com/Edirom/WeGA-WebApp/commit/4e15d4d359b1befca5864f879d04852c0f3ec594)
* add new function `getAPIBase` [0f209f2fe](https://github.com/Edirom/WeGA-WebApp/commit/0f209f2fe333a4331a3a43d81f3e414851dbcfc5)
* add dedicated switch for "$api" prefix [1b7db0900](https://github.com/Edirom/WeGA-WebApp/commit/1b7db0900778e7bc8df557cdb77a7a86fa91cc7a)
* update footer and javascript imports [ba95a045a](https://github.com/Edirom/WeGA-WebApp/commit/ba95a045a9fe651d4af258db00d7a71f70e5e3ac)
* add API link to footer [ccf72311f](https://github.com/Edirom/WeGA-WebApp/commit/ccf72311f52a5fc51e6b572498ddf99aeaeba3be)
* remove comments [9c576e126](https://github.com/Edirom/WeGA-WebApp/commit/9c576e1269da6c418ed3bfd8b55d341d40977685)
* initialize code highlighting [d00d3c808](https://github.com/Edirom/WeGA-WebApp/commit/d00d3c808265ce32f4c24fc4781eba3438e5fd3c)
* add callback for code highlighting etc [40bea5800](https://github.com/Edirom/WeGA-WebApp/commit/40bea5800b36a4a1296527c6f685abaa5e766093)
* refactor code to employ highlight.js [342a375e0](https://github.com/Edirom/WeGA-WebApp/commit/342a375e0989e2e4a35b4cf3f9a1088a6d4ace8c)
* keep the `code` element as a wrapper from the template [e0389488e](https://github.com/Edirom/WeGA-WebApp/commit/e0389488ed14693b6e6aee0505b0e893f7f12e2a)
* add webpack bundling to the ANT build process [8705a92c2](https://github.com/Edirom/WeGA-WebApp/commit/8705a92c230ad52757069e7150262e25b0975f6d)
* update Javascripts imports [1c906e76e](https://github.com/Edirom/WeGA-WebApp/commit/1c906e76e736d882e894000c48a8552cff430e56)
* add webpack as bundler for javascript files [db28645c9](https://github.com/Edirom/WeGA-WebApp/commit/db28645c9003175529c4d6030220ee6acb3b59ff)
* remove google-code-prettify [af32f0de9](https://github.com/Edirom/WeGA-WebApp/commit/af32f0de995319aed2f120332572eb83e9a9c063)
* add language information to CMIF v2 export [3a24937f1](https://github.com/Edirom/WeGA-WebApp/commit/3a24937f192ef25fb136128a780b6ac5dbc241b5)
* introduce new helper function `ct:cmif2-ref#3` [87f51b6cb](https://github.com/Edirom/WeGA-WebApp/commit/87f51b6cb616f1457e69c3d4af10e8aa799cfddc)
* refactoring [5018c4773](https://github.com/Edirom/WeGA-WebApp/commit/5018c4773abafa9c32eede59effa83059dc648aa)
* prevent multiple dates [73a0ee0d1](https://github.com/Edirom/WeGA-WebApp/commit/73a0ee0d1b70cd5a7f5e3ecf64cc1cbdd9e15578)
* allow minor updates for vnu-jar [fbda69535](https://github.com/Edirom/WeGA-WebApp/commit/fbda69535101c1eb88af866a535c3b04f6f5d461)
* ant clean reset-all-expected-results [1ad86c067](https://github.com/Edirom/WeGA-WebApp/commit/1ad86c067b6ac542645a600ebb34849ac73c71d5)
* fix regression tests [6cafb7ddb](https://github.com/Edirom/WeGA-WebApp/commit/6cafb7ddbfcf37f2e42fe8bab5b4e1b3dae54c50)
* remove outdated link to buttons.bootstrap4.min.css [346bb7548](https://github.com/Edirom/WeGA-WebApp/commit/346bb754834dfe1f6a5caacf09676600bd45422e)
* update URL of test package [2aa7fbdaa](https://github.com/Edirom/WeGA-WebApp/commit/2aa7fbdaa99c7f2f02864c87b472d525c73565f3)
* update test URLs [84297bf8b](https://github.com/Edirom/WeGA-WebApp/commit/84297bf8be6232df32951b937295ced5fc4238a2)
* fix function calls [a89272151](https://github.com/Edirom/WeGA-WebApp/commit/a892721514cfd7ad7a32961e334d8ae122e9a948)
* add function `bt:normalize-hrefs#1` [82cf0f82c](https://github.com/Edirom/WeGA-WebApp/commit/82cf0f82c6ba526d53975b4cd15c7bb0ceb46e1a)
* improve failure checks [e028b18d6](https://github.com/Edirom/WeGA-WebApp/commit/e028b18d603054dd8866362b94806aea807d9297)
* adjust XQSuite tests to updated test files [aa65b750d](https://github.com/Edirom/WeGA-WebApp/commit/aa65b750dab3742b4320ef93e19319840d839b0d)
* point at updated URL of the testing package [c88a25007](https://github.com/Edirom/WeGA-WebApp/commit/c88a25007713c1d7914d5078935766ef94ec70ee)
* update test URLs [40311d6f9](https://github.com/Edirom/WeGA-WebApp/commit/40311d6f9474de609aa2e9f67048c007aec0a106)
* add XQSuite test target to ant build file [ca5a1504d](https://github.com/Edirom/WeGA-WebApp/commit/ca5a1504ded1589a51eddb7f40f59cd21cdf9c4d)
* explicitly set output parameters for serialization [61c649d48](https://github.com/Edirom/WeGA-WebApp/commit/61c649d48556dc5e0eaacf6a712cb6a508caa2ac)
* point at updated URL of the testing package [2c3d14cdd](https://github.com/Edirom/WeGA-WebApp/commit/2c3d14cdd9cb93da25a2219e2fdd677874db211d)
* update test URLs [c2d576ae5](https://github.com/Edirom/WeGA-WebApp/commit/c2d576ae50a07b86dc9c172e7c40be49fe5daf58)
* add descriptions to targets [f16b9e061](https://github.com/Edirom/WeGA-WebApp/commit/f16b9e0612b867e274a7881992e5c0c2611ac7a8)
* add xqsuite to build artifact [bc9c6e6b3](https://github.com/Edirom/WeGA-WebApp/commit/bc9c6e6b34f2cb33608d6d442986b4d65ad39b74)
* refactor code syntax [1be17e5cc](https://github.com/Edirom/WeGA-WebApp/commit/1be17e5cc2c3e260b152f674585aa53463dc2cff)
* refactor `$biblScope` syntax [028e876e0](https://github.com/Edirom/WeGA-WebApp/commit/028e876e0e5b8a6e4442aa22e4399d34e9d17564)
* add unit test for document imprint [27740c959](https://github.com/Edirom/WeGA-WebApp/commit/27740c959416571672a10ae526e03edc29605813)
* Refactor: Rename variable 'btn' to 'backToTopBtn' for clarity [d6def630e](https://github.com/Edirom/WeGA-WebApp/commit/d6def630ec092c4cf4881247df3ae1ac82a8934b)
* adjustments for new sass syntax [2b6d3f2ef](https://github.com/Edirom/WeGA-WebApp/commit/2b6d3f2ef2bd08a5d31f2666d38a3bfeaa3624d8)
* minify needs a more recent node version [03a7c04f4](https://github.com/Edirom/WeGA-WebApp/commit/03a7c04f47077bdc57cc88a804fa1a8909e82748)
* Fix: Add null check for backToTop button to prevent TypeError [d69a0cada](https://github.com/Edirom/WeGA-WebApp/commit/d69a0cada87648f033e4a41519f70ce4961997bd)
* Initial plan [80f7e2f0c](https://github.com/Edirom/WeGA-WebApp/commit/80f7e2f0cc1e8300a7d787f6f5d88f153dea8915)
* rework diff [2c8784302](https://github.com/Edirom/WeGA-WebApp/commit/2c8784302c4d8a3961eade687068baaf47281fbe)
* fix expected result [63f01f5b7](https://github.com/Edirom/WeGA-WebApp/commit/63f01f5b74990f049d20de7dd4909a5fea1c7cf5)
* circumvent non-working following-sibling axis [845eb48c7](https://github.com/Edirom/WeGA-WebApp/commit/845eb48c7c81c17993669a5312d299e369cd7fa3)
* update bot list [a5b7edfb7](https://github.com/Edirom/WeGA-WebApp/commit/a5b7edfb7d2cd63f0174adf968fb6abe159a16a1)
* remove unmaintained vnu package and simply use vnu-jar [594136342](https://github.com/Edirom/WeGA-WebApp/commit/5941363422f4c2879a9471264bcdd824f90932d1)
* update biblio unit tests [50096ec26](https://github.com/Edirom/WeGA-WebApp/commit/50096ec263b2cd357b04c8e4b5b5e3a62eba29d1)
* fix `bibl:printIncollectionCitation()#3` to accept multiple `<biblScope>` [8069ac8e1](https://github.com/Edirom/WeGA-WebApp/commit/8069ac8e17d9c708f8edb5ee2dad9439a0acd6e0)
* remove csLink dependency [f5f7409d9](https://github.com/Edirom/WeGA-WebApp/commit/f5f7409d92ab8e15f76f8586fccffad07ba7ac09)
* Bump node from 20-bookworm to 25-bookworm [997790968](https://github.com/Edirom/WeGA-WebApp/commit/99779096811b6d34b65897810fdcf3d20e580e05)
* enable dependabot checks for docker and npm [f142ca17d](https://github.com/Edirom/WeGA-WebApp/commit/f142ca17df9091cd2072c4247032f4a1b32c7015)
* adjust attribute names to current usage [7e0069519](https://github.com/Edirom/WeGA-WebApp/commit/7e006951942c96817f8360dbcf71fac9ca6f0315)
* add example value [82bbbf94f](https://github.com/Edirom/WeGA-WebApp/commit/82bbbf94f92c89b8c75ecef746cdf795ec80cb10)
* remove copy/paste test annotations [e6b51ad49](https://github.com/Edirom/WeGA-WebApp/commit/e6b51ad491b497f071953015eb4624777b684d33)
* enforce string return type [f11a186a7](https://github.com/Edirom/WeGA-WebApp/commit/f11a186a7c223a625209653b48957d108e9c99f3)
* exclude new function `wdt:get-root-element` [6e29c2598](https://github.com/Edirom/WeGA-WebApp/commit/6e29c25985dc909b1815ea663acb8b81a512eda3)
* introduce new private function `wdt:get-root-element#1` [b4a96a0dc](https://github.com/Edirom/WeGA-WebApp/commit/b4a96a0dc64fb66acdffa4dc845b32948fc0ff2c)
* align `label-facets` function [12a4f8cbb](https://github.com/Edirom/WeGA-WebApp/commit/12a4f8cbb5da686a6a9daa26cd2113c9eeec42eb)
* add more tests [c1eff2544](https://github.com/Edirom/WeGA-WebApp/commit/c1eff25442dca2cb7dc184169c94184450ea14b2)
* improve all `title` functions [c13d19ea5](https://github.com/Edirom/WeGA-WebApp/commit/c13d19ea50d0512fb823e94b092d0df8791aa801)
* improve `title` functions for letters and diaries [10bab3d01](https://github.com/Edirom/WeGA-WebApp/commit/10bab3d0183e082e298082668af736e1f0aa1855)
* introduce tests for the wdt module [06261139f](https://github.com/Edirom/WeGA-WebApp/commit/06261139fcdac085322897cd55e6a997d48695c2)
* make `title` function more robust [012de9d4e](https://github.com/Edirom/WeGA-WebApp/commit/012de9d4e5da5563ba1cbd4127591fa27bb22895)
* make sure to only search in abs [edb4e6199](https://github.com/Edirom/WeGA-WebApp/commit/edb4e6199fde8e3ed6444aacb90f13353dbdc6f6)
* make `title` function more robust [c58d16ce7](https://github.com/Edirom/WeGA-WebApp/commit/c58d16ce7583dd3d5c56970e3019e113054ca4b5)
* update release version metadata [90f7a2ee2](https://github.com/Edirom/WeGA-WebApp/commit/90f7a2ee245052d1ef633e3ae1c6f211c152afe4)

## v4.13.1
Hot fix release which fixes some display issues with the carousel and calendar on the index page

* add hanging indent for context list items [ad52484b](https://github.com/Edirom/WeGA-WebApp/commit/ad52484b112a0927179c928d46af7a1f29e79662)
* let white-space break in context links [aa485bb4](https://github.com/Edirom/WeGA-WebApp/commit/aa485bb4978705c5460d58661fff44f219d8f3d8)
* right align calendar buttons [cba0532d](https://github.com/Edirom/WeGA-WebApp/commit/cba0532d0463516d49348cb893f9bcb5fc7c9be8)
* add breadcrump exception for Ikonographie Sonderband [b2eda26a](https://github.com/Edirom/WeGA-WebApp/commit/b2eda26a26399e12b133f138f2ee32c9ce2d2770)
* move calendar date restriction to point of rendering [6814ef77](https://github.com/Edirom/WeGA-WebApp/commit/6814ef7799956b355234c8ea404159f990231f67)
* set date boundaries to index calendar [ebc0aef5](https://github.com/Edirom/WeGA-WebApp/commit/ebc0aef5c72a7b5c06737043b112598bd9a0fe77)
* assign z-index to weekday rows [8498a3c1](https://github.com/Edirom/WeGA-WebApp/commit/8498a3c1a821c5519bbabdc7131905e76bfea9b7)
* keep left tc-image on full display [8af7d8a6](https://github.com/Edirom/WeGA-WebApp/commit/8af7d8a6ba0eceb525fbd544050eb90cebedb69f)
* fix spelling of Weber-Gesellschaft [9bd6a448](https://github.com/Edirom/WeGA-WebApp/commit/9bd6a44839192b3720cd2a997954d27fda6c6413)
* switch to full GitHub urls [1c60cd6d](https://github.com/Edirom/WeGA-WebApp/commit/1c60cd6d7aeaa8c377d2b50fc37c1e1728906752)

## v4.13.0

Main features:

* add an ical-based list of events on the start page [#540](https://github.com/Edirom/WeGA-WebApp/pull/540)
* implement a carousel on the index page that switches between the word-of-the-day and a new thematicCommentary-of-the-week [#536](https://github.com/Edirom/WeGA-WebApp/pull/536)
* set user agent string for HTTP requests initiated by the WeGA-WebApp [#528](https://github.com/Edirom/WeGA-WebApp/pull/528)
* apply standard sort order after date searches [#519](https://github.com/Edirom/WeGA-WebApp/pull/519)
* enable horizontal scrolling for tables if they are wider than their container [#489](https://github.com/Edirom/WeGA-WebApp/pull/489)

More changes:

* make `bibl:biblScope#2` robust to multiple titles [1a42d88](https://github.com/Edirom/WeGA-WebApp/commit/1a42d88ab4036c2f6e5043158bf96d38da57dfca)
* update scheme to https for www.tripota.uni-trier.de [d7693578](https://github.com/Edirom/WeGA-WebApp/commit/d7693578724999728934c80605529c89777ed1db)
* center images in Wikipedia articles [4a98ed3c](https://github.com/Edirom/WeGA-WebApp/commit/4a98ed3cc2d770696aa15d041d15ddaec8a78bf7)
* update wikipedia processing [ed1847e8](https://github.com/Edirom/WeGA-WebApp/commit/ed1847e823b71271237e20424ec692d959b21335)
* update adb/ndb xpaths [75bab5c4](https://github.com/Edirom/WeGA-WebApp/commit/75bab5c4cdee17964cb630436ad3c79340a619e4)
* surround date search string with double quotes [9d303215](https://github.com/Edirom/WeGA-WebApp/commit/9d3032152b218ff36f6e3c0cad40b55e6288f32e)
* silence sass deprecations [a9360008](https://github.com/Edirom/WeGA-WebApp/commit/a9360008246f1d08b5829c549b6d55b93848c4f0)
* update shelljs [c7bb3f52](https://github.com/Edirom/WeGA-WebApp/commit/c7bb3f52b646c26fccd50b91f2812ace2d07a118)
* open ical URLs in new window [bdaf86ea](https://github.com/Edirom/WeGA-WebApp/commit/bdaf86ea877896bca17ace068034fe811df4bf27)
* hide end-time, add fb link, open links in new tab [0ba2eab6](https://github.com/Edirom/WeGA-WebApp/commit/0ba2eab6c6904320bfb984da084d0d8e31a349ba)
* add fullcalendar as dependency [c6b6bcf6](https://github.com/Edirom/WeGA-WebApp/commit/c6b6bcf63c0f88a2899134caecd16dfbc94d343c)
* fix icon [af4dfa9a](https://github.com/Edirom/WeGA-WebApp/commit/af4dfa9a143c03b22b238ea60485a4be3e41e924)
* added translations [05e65de2](https://github.com/Edirom/WeGA-WebApp/commit/05e65de23e2ff395f1b1c427d65f485d8b44b2c9)
* make use of new "ajax-loader" class [b43e7d65](https://github.com/Edirom/WeGA-WebApp/commit/b43e7d65c70a2477a113c1c5e3b463d6dec90fdc)
* restructure HTML [c0d980c5](https://github.com/Edirom/WeGA-WebApp/commit/c0d980c52d23f4c615b81c8fb24c6d10657b9ef2)
* update styling of ical section [691b188b](https://github.com/Edirom/WeGA-WebApp/commit/691b188be8c9ed831b09be29ec393e0e06e27e8a)
* rework to cache xml structure [7d352416](https://github.com/Edirom/WeGA-WebApp/commit/7d3524166f4969f8e611c9a6d899bfa786851494)
* switch to FullCalendar [a9292c83](https://github.com/Edirom/WeGA-WebApp/commit/a9292c83bc8499052bb5eb1ed01f98f2de42e51a)
* add jubilee image for teaser carousel... [a93814db](https://github.com/Edirom/WeGA-WebApp/commit/a93814db58fac11c25ed8e5b7fe3c9c5c14e1334)
* Set trigger to 'click' for flip-cards on mobile devices [73828c71](https://github.com/Edirom/WeGA-WebApp/commit/73828c7168af0448ef813f4ca94c3ebb30480d01)
* remove `%templates:wrap` annotation [073d3337](https://github.com/Edirom/WeGA-WebApp/commit/073d333762c6c045de053f752d7dace3a8e35934)
* rework ajax-loader [70e38478](https://github.com/Edirom/WeGA-WebApp/commit/70e384785b524560d03a2e04ed539de4701d134b)
* align images towards center [8fefeba5](https://github.com/Edirom/WeGA-WebApp/commit/8fefeba59af1b664db3e130a883ef048bdacff35)
* move link out of button zone [b5e27123](https://github.com/Edirom/WeGA-WebApp/commit/b5e2712384bfbebd8f85a2e277bbcfcae7622390)
* keep padding on TC-of-the-week row for small screens [1e48de9e](https://github.com/Edirom/WeGA-WebApp/commit/1e48de9e0a438c9aecb8df76d5330d0f1802d618)
* add dynamic font sizes to carousel headers [da8d954e](https://github.com/Edirom/WeGA-WebApp/commit/da8d954ed1f87c0c42be40c0cb6c271560c5abdf)
* switch from css to xslt for text styling [ea20b5b6](https://github.com/Edirom/WeGA-WebApp/commit/ea20b5b6a4f26de6c6262f4397ee2bfc7e44d17e)
* improve link placement on flipcards [5ac223a9](https://github.com/Edirom/WeGA-WebApp/commit/5ac223a913b6e942f4201113e8b5f3a07b23fa77)
* display single quotes in flipcards [4031a026](https://github.com/Edirom/WeGA-WebApp/commit/4031a0265f21426fc743ac26a5d2af52722aa782)
* translate static teaser bits [f4093e5e](https://github.com/Edirom/WeGA-WebApp/commit/f4093e5e28e12b9cc69fae169c03f6c6275d67d4)
* enable highlighting and quotation for teasers [f7883a45](https://github.com/Edirom/WeGA-WebApp/commit/f7883a45165a6404f35b4ef50ed7cd70988193eb)
* refactor carousel to support AJAX loading and query params [9d47d688](https://github.com/Edirom/WeGA-WebApp/commit/9d47d6887768a33710eb4feed3dee88f0303e182)
* fix structure of wordOfTheDay template [b47d5e85](https://github.com/Edirom/WeGA-WebApp/commit/b47d5e85487bad7ae578658d5112f72dc363b28f)
* adjust carousel for different screen sizes [1aa25378](https://github.com/Edirom/WeGA-WebApp/commit/1aa25378b1bc2fd1339a43b8048a40a64692a8a2)
* improve alignment and and optical presentation [6663ef8c](https://github.com/Edirom/WeGA-WebApp/commit/6663ef8cb9932c0b2dfcae4effe8d1e74926b07c)
* improve rendering of changing graphics [2898df49](https://github.com/Edirom/WeGA-WebApp/commit/2898df49ab185cdac24d478bedc6f19da60e85c8)
* improve `wega-util:compute-image-url#2` [b2854343](https://github.com/Edirom/WeGA-WebApp/commit/b2854343996fdc43dc009a62086049d0efabc89b)
* improve text distribution on the flipcards [8f537868](https://github.com/Edirom/WeGA-WebApp/commit/8f537868791cfdc28e19eb8d9a40ae3f5cde8277)
* lower carousel indicators [0beec82c](https://github.com/Edirom/WeGA-WebApp/commit/0beec82c8891bb9978206a3f4d1811c2c6f75c2f)
* adjust image sizing and placing [70f6e787](https://github.com/Edirom/WeGA-WebApp/commit/70f6e7878d2a74476c8cd0a2af63f86c59374107)
* adjust positioning of carousel control buttons [b1d10150](https://github.com/Edirom/WeGA-WebApp/commit/b1d10150db43fc8d0a90285d16619190540d0400)
* improve `app:thematicCommentary-of-the-week#3` [ea7314fd](https://github.com/Edirom/WeGA-WebApp/commit/ea7314fd69a66d8ed5a931461ac6f7588f4f0a79)
* move HTML fragments into includes folder [982e70b3](https://github.com/Edirom/WeGA-WebApp/commit/982e70b309404ace7db4cf4d5c429eece0b745ab)
* improve `app:thematicCommentary-of-the-week#3` [a26df776](https://github.com/Edirom/WeGA-WebApp/commit/a26df776629cd73d4da8353f52a95365add33222)
* add new `function wega-util:compute-image-url#2` [6a56d7c6](https://github.com/Edirom/WeGA-WebApp/commit/6a56d7c6c3ad86049988fb616764edff819f4772)
* add function to retrieve commentary of the week... [baa01405](https://github.com/Edirom/WeGA-WebApp/commit/baa0140582cd7817b5e1b980b66373b167e6b43b)
* create html and css framework for weekly thematic commentary [42cede0a](https://github.com/Edirom/WeGA-WebApp/commit/42cede0a44ec67d584d70c250d69a2fd2b44fae9)
* properly set namespaces on element constructors [7b2f6227](https://github.com/Edirom/WeGA-WebApp/commit/7b2f62276ea56c608cf5bc062cb1507559c54728)
* fix bug with unwanted linebreaks in table-cell descriptions [31b81d92](https://github.com/Edirom/WeGA-WebApp/commit/31b81d924524c31a425cbd84ca95a5a807f38b0d)
* fix attribute prefix [7c3b061d](https://github.com/Edirom/WeGA-WebApp/commit/7c3b061d0bd890ae6fc5e64ec2cfe2b556a37641)
* add unit test for volume in incollection [ee11dd98](https://github.com/Edirom/WeGA-WebApp/commit/ee11dd987637d0ef2b459ab8cc48b9b2ed345731)
* fix unit test for jg in series [a545194b](https://github.com/Edirom/WeGA-WebApp/commit/a545194b750a26aa4dca4a591f112574656cafb2)
* add unit test for jg in series [a4e39767](https://github.com/Edirom/WeGA-WebApp/commit/a4e39767c6bb8093e24fa34f1b4ecd1d06ad01bc)
* delete redundant and troublesome test case [bdd74f57](https://github.com/Edirom/WeGA-WebApp/commit/bdd74f571f85ce71a20269838550a7c3c73efb84)
* updates for recent data changes [9daf5030](https://github.com/Edirom/WeGA-WebApp/commit/9daf503086ba18518699bd168cee6b755495c886)
* remove test for DOIs [d10379b9](https://github.com/Edirom/WeGA-WebApp/commit/d10379b9cf3bc2fc025a6c45d9775fea839b8cae)
* fix desired display for collapsed pubPlaces and add unit test [252b04d0](https://github.com/Edirom/WeGA-WebApp/commit/252b04d03b4294219f39979d9caf95c7eec7266e)
* add unit test for lexicon articles [91c097c7](https://github.com/Edirom/WeGA-WebApp/commit/91c097c702b13056fa03a5496759b26d1c5aa2cb)
* add unit test for NZfM [9b9487d8](https://github.com/Edirom/WeGA-WebApp/commit/9b9487d84ad11ae25f4862f18423eeab573c6b83)
* dispose of unnecessary exemplum_wrapper [6f9daf6c](https://github.com/Edirom/WeGA-WebApp/commit/6f9daf6caf02605df1f758b91970df0ac09323cc)
* also process text nodes which were omitted before [91cf014e](https://github.com/Edirom/WeGA-WebApp/commit/91cf014e4c8d3b59a6ee670b86f2882256b5af01)
* add some bottom margin to examples [3a586faa](https://github.com/Edirom/WeGA-WebApp/commit/3a586faaf491f20be1dae04966ebf6a77f7fdd48)
* add xslt handling of <exemplum> for attribute examples [4c12a216](https://github.com/Edirom/WeGA-WebApp/commit/4c12a216f7af96050d752f61cebda55d323b6be1)
* display tei:p from tei:exemplum in guideline specs [e7861e40](https://github.com/Edirom/WeGA-WebApp/commit/e7861e402a06882d5563e957b75f439c7ea6af6f)
* provide a validate function for keywords_biblio [54905c4e](https://github.com/Edirom/WeGA-WebApp/commit/54905c4e8bd5bf6d7f15ad23eb4475f5f88aece8)
* add filters to bibliography for keywords [daa00de3](https://github.com/Edirom/WeGA-WebApp/commit/daa00de35062908f9e7a3ab6340229833b55aee2)
* move makeshift sort function to include all filtered document types [87424a43](https://github.com/Edirom/WeGA-WebApp/commit/87424a4366fc7c775b3d76a18770fbd26633c1bd)
* shorten more than three pubPlaces to first [ffb68fe5](https://github.com/Edirom/WeGA-WebApp/commit/ffb68fe5104a1b8e5913c5d50f93c09b4dae10ef)
* show all biblScope units after incollection title [495fd17c](https://github.com/Edirom/WeGA-WebApp/commit/495fd17c629198817ed504113dc794adb5560d71)
* add volume for incollection-types (as per consultation with SS and FZ) [b064426f](https://github.com/Edirom/WeGA-WebApp/commit/b064426fe0c5f6e6658edb21daabe6a61c5bc7b6)
* fix malfunction in function structure [16211fef](https://github.com/Edirom/WeGA-WebApp/commit/16211fef031923df4c56f9d0485cb272dd31b645)
* let lexicon be handled as incollection-type [041fa1dd](https://github.com/Edirom/WeGA-WebApp/commit/041fa1ddb4fcf4322f53e4f6ac0ed61746d2175e)
* swap 'jg' and 'vol' for NZfM and update expected results [a31596de](https://github.com/Edirom/WeGA-WebApp/commit/a31596deaec2a2c05fff4fb1e45574f4949ceea0)
* add 'jg' to series [facccdd8](https://github.com/Edirom/WeGA-WebApp/commit/facccdd8d15b5ce40a3d4dba81001222c03b376e)
* add gloss handler to tagdocs.xsl and corresponding styling (#494) [64a06945](https://github.com/Edirom/WeGA-WebApp/commit/64a06945de287b565ec84d7bddca06d123d7b8ba)
* rename function and clean up element constructor [90c34d27](https://github.com/Edirom/WeGA-WebApp/commit/90c34d274a3e24bda375b27fa2c89200fcf97748)
* update creation of new ids for letters [ed4bc602](https://github.com/Edirom/WeGA-WebApp/commit/ed4bc602c72de693542001edca8028f057e67034)
* add exceptions for Ikonographie Sonderband [432d5c69](https://github.com/Edirom/WeGA-WebApp/commit/432d5c6947af45b27fd678856de8acac111b32bb)
* translate biblio types in preview and filter menu... [97b9b65b](https://github.com/Edirom/WeGA-WebApp/commit/97b9b65bf5b892b63f09599c25e569b763b75d9c)
* add publisher filter facet to sources [c4079082](https://github.com/Edirom/WeGA-WebApp/commit/c40790824ce8f3b50b8dd9919d77dc146dd14c4a)
* add chronology filter to sources [7f7942a7](https://github.com/Edirom/WeGA-WebApp/commit/7f7942a75982843291962ba993b927b9139781e6)
* move documents with unknown date to the end [6e98b9ea](https://github.com/Edirom/WeGA-WebApp/commit/6e98b9ea738a5e5b1482dabaf5efd3026226a97d)
* add sort index for sources [d5a852eb](https://github.com/Edirom/WeGA-WebApp/commit/d5a852eb80ac5a1a1b1e0cc5e6bb045e4013be26)
* update sources preview: creation [46ac3ccb](https://github.com/Edirom/WeGA-WebApp/commit/46ac3ccb6b26b0f51a589db56626075af2a9c768)
* add/replace facets for sources [028fde8e](https://github.com/Edirom/WeGA-WebApp/commit/028fde8e2cd4e7624cf0651cf8393a6ad294ca16)
* add icon for sources #486 [b2338585](https://github.com/Edirom/WeGA-WebApp/commit/b23385851b10baf7208b017f3a7b0ad830cdd6ba)
* top align h3 with preview icon [cdd26558](https://github.com/Edirom/WeGA-WebApp/commit/cdd265585e43b46d200c099083ee61edc7a8da2c)
* first shot at supporting sourcesTEI [b46c460a](https://github.com/Edirom/WeGA-WebApp/commit/b46c460a73f77f0b74e83c9180b849bc0ce9c7ce)
* provide german dictionary entry [9634a8d9](https://github.com/Edirom/WeGA-WebApp/commit/9634a8d9cb96da120bf4fd3b9bd8202ac59c198e)
* get language string for labels... [3685405d](https://github.com/Edirom/WeGA-WebApp/commit/3685405daca01dfccd3ff4ecd36e5c8252eff3f6)
* add error message via wega-util:log-to-file... [bd1dc3c8](https://github.com/Edirom/WeGA-WebApp/commit/bd1dc3c8a40c59dfd893e29cec01b173401f5452)
* Added try/catch expression... [8d019698](https://github.com/Edirom/WeGA-WebApp/commit/8d019698a6e7884c2953cc219c4d01de24559931)
* move display of idno out of title [67646927](https://github.com/Edirom/WeGA-WebApp/commit/6764692707a0483fd98c4bcdf5e70dfa48cba550)
* Allow bibl:idno function to support multiple WeGA-IDs [5b21c5db](https://github.com/Edirom/WeGA-WebApp/commit/5b21c5db6ab55d408e5783cedf7fe5e6e566e2b5)
* add additional facets [84184007](https://github.com/Edirom/WeGA-WebApp/commit/8418400755ef84d66a53bc2b20a784b1b1a084b9)
* update keyword translations [ea225aab](https://github.com/Edirom/WeGA-WebApp/commit/ea225aabc8f5bfec1dd222681b0f24309a439179)

## v4.12.0

Main features:

* add `/documents/otd` API endpoint and rework the on-this-day widget on 
  the landing page [#587](https://github.com/Edirom/WeGA-WebApp/pull/487)
* improve CMIF conformance [#483](https://github.com/Edirom/WeGA-WebApp/pull/483)

More changes:

* avoid column breaks within otd entries [553b267fb](https://github.com/Edirom/WeGA-WebApp/commit/553b267fba344ee69d5c583991699130c9f3eb13)
* Specify only one license [28a04482a](https://github.com/Edirom/WeGA-WebApp/commit/28a04482a301e3c199c4152c46bdd6d0c5c0f184)
* constrain correspActions [457a68a8d](https://github.com/Edirom/WeGA-WebApp/commit/457a68a8dc15b167d4b68d92cb8cee841e42af41)
* add otdTeaser along with other updates [82b24c778](https://github.com/Edirom/WeGA-WebApp/commit/82b24c778589359b180c0c46e4e8debba9b4cdb9)
* process tei choice elements [1343c5f77](https://github.com/Edirom/WeGA-WebApp/commit/1343c5f77768210194526108ee0b05faae6244e2)
* rework otd widget on index page [a4a5721c7](https://github.com/Edirom/WeGA-WebApp/commit/a4a5721c715d6d7474d69860c91b9c66d6cd0896)
* exclude workNames within notes [cc84348c9](https://github.com/Edirom/WeGA-WebApp/commit/cc84348c9f538e2aacfaa4efedce852f0920a3db)
* some refactoring and improvements [1a2e77eda](https://github.com/Edirom/WeGA-WebApp/commit/1a2e77eda10bd9250617ebed3935273142f3e35d)
* add relations to events [ba0af20a8](https://github.com/Edirom/WeGA-WebApp/commit/ba0af20a8748d98492abea01dec1b83a1c575649)
* make use of model composition [146dd3747](https://github.com/Edirom/WeGA-WebApp/commit/146dd3747ae9451b96c810677b8d0db851d1977e)
* introduce new events [0662590b5](https://github.com/Edirom/WeGA-WebApp/commit/0662590b54621dc640df33ed3b060b290c78aa41)
* add new otdEvent types [adda2177f](https://github.com/Edirom/WeGA-WebApp/commit/adda2177f4ced16a4bd87e81dc7c324970e68ac2)
* fix reference to response schema [ccca0893d](https://github.com/Edirom/WeGA-WebApp/commit/ccca0893d1cb6976293c29a6addbabf978736dc6)
* output only dates less or equal the provided date [e7c0d57df](https://github.com/Edirom/WeGA-WebApp/commit/e7c0d57dff614810db8a3120ddd6ca6e3b4601cd)
* add jubilee and persons query [5dc97b88d](https://github.com/Edirom/WeGA-WebApp/commit/5dc97b88d071b6d9c37747892f8e16a7358fff49)
* create dedicated API endpoint for on-this-day [8ee98e8a4](https://github.com/Edirom/WeGA-WebApp/commit/8ee98e8a46dfb833107ac0e528fc96f4688b6b46)
* fix sort issue of unpublished material [90d146e49](https://github.com/Edirom/WeGA-WebApp/commit/90d146e495ab83319b7ea65b3f90bcdc0abc22d2)
* fix addition of currency symbols [77db545e8](https://github.com/Edirom/WeGA-WebApp/commit/77db545e88fda4fc1961b3159092a99b66e9cd73)
* fix date slider [ab7677ff7](https://github.com/Edirom/WeGA-WebApp/commit/ab7677ff7a2b87ec270341f169df61274436558b)
* fix function to cope with multiple values [9dfc5be52](https://github.com/Edirom/WeGA-WebApp/commit/9dfc5be526c0c2d22f7f7480b2384902ebf4bd5c)
* fix function call [58236de29](https://github.com/Edirom/WeGA-WebApp/commit/58236de2924f2ad23eb3456c0b38142b4120b9d7)
* add styling for address within closer [5279c2ba9](https://github.com/Edirom/WeGA-WebApp/commit/5279c2ba9904d41deeeb3b4e2365e2862538e62e)
* replace deprecated label [a5ee38b48](https://github.com/Edirom/WeGA-WebApp/commit/a5ee38b48b1a93c2eb00c89391515a31f416b0cb)
* update JVM options for JRE 17 [090ca988c](https://github.com/Edirom/WeGA-WebApp/commit/090ca988c75dd3ccca126ad9b861ef2494394da8)
* suppress empty dates in the CMIF output [d619c96ff](https://github.com/Edirom/WeGA-WebApp/commit/d619c96ff8d38c7988e4ab734df8460923185d9f)
* add xquery documentation [2daba5bb6](https://github.com/Edirom/WeGA-WebApp/commit/2daba5bb653a63970ee849af632c4e0d5e1c613c)
* Create dependabot action [69228931c](https://github.com/Edirom/WeGA-WebApp/commit/69228931c5f581fa4e6607128f992b2a7bbbd241)
* avoid fail due to missing param value [28a960a91](https://github.com/Edirom/WeGA-WebApp/commit/28a960a91e754689287312f9a3691311110a5e1f)


## v4.11.0

Main features:

* some improvements to the rendering of bibliographic objects

More changes:

* process multiple editors as "dens." #470 [3ee23688](https://github.com/Edirom/WeGA-WebApp/commit/3ee236889ad4aacd6921e93287ae23683bb08bd4)
* process editors as "dies." #470 [32a395ec](https://github.com/Edirom/WeGA-WebApp/commit/32a395ec758026b437652a79a511a3be6ca5ce8b)
* fix conditional [7825a338](https://github.com/Edirom/WeGA-WebApp/commit/7825a338e531fbb7fa5145b014b760ae22b15771)
* add dedicated function `bibl:edited-by#2` [1602ea37](https://github.com/Edirom/WeGA-WebApp/commit/1602ea379fcb340ebe27c5c78f11da5ba6ab5485)
* fix missing orgName [0f2b52c9](https://github.com/Edirom/WeGA-WebApp/commit/0f2b52c993791585ab736d08208f5d99a857f6d4)
* allow title attribute to be removed [0063c0c1](https://github.com/Edirom/WeGA-WebApp/commit/0063c0c173709beb64d482ebe836ed32df14f10b)
* constrain `$docsAuthor` to "real" others [8c1f9f35](https://github.com/Edirom/WeGA-WebApp/commit/8c1f9f358fa046a1d3a7009923be6f6e8b9a8a7d)
* add case "WeGA" to processing of `<idno>` [f49ff0ce](https://github.com/Edirom/WeGA-WebApp/commit/f49ff0cea48c2c44042840632edd00eb5e2f52c3)
* output idno information [19778881](https://github.com/Edirom/WeGA-WebApp/commit/197788817cb37846544b0ff9c2a97c5d8853f81f)
* fix xml structure [721c6225](https://github.com/Edirom/WeGA-WebApp/commit/721c62257e4101260c7fa8906b91226aaeb46837)
* add initial tests for rendering of bibliography entries [36a87799](https://github.com/Edirom/WeGA-WebApp/commit/36a87799375fdfcc537eaa342ef11270d5952cbf)
* set nested hi within titles in normal font shape [166d25f3](https://github.com/Edirom/WeGA-WebApp/commit/166d25f335801be56ba6c0d7c786f1a927bea895)
* output edition [f2dc3b5e](https://github.com/Edirom/WeGA-WebApp/commit/f2dc3b5e46a2e4e574ec063ef337dffde5c8eb8b)
* process rendering information from biblScope, closes #460 [a1b526d9](https://github.com/Edirom/WeGA-WebApp/commit/a1b526d9e2b165e171e67acede3a2fd45d0f9400)
* add function bibl:print-single-biblScope-unit#3 [01cac40e](https://github.com/Edirom/WeGA-WebApp/commit/01cac40e2c5da90092e907e54f69313b8eb7d13b)
* add function bibl:normalize-hyphen#1 [df2b139c](https://github.com/Edirom/WeGA-WebApp/commit/df2b139ce6b1678d7e01d0a5104903562804a781)
* update WeGA Mirador [b2d542aa](https://github.com/Edirom/WeGA-WebApp/commit/b2d542aaae91c87059378251ac1c5bdceb9dd242)
* explicitly flatten to atomic type [4bb9a76f](https://github.com/Edirom/WeGA-WebApp/commit/4bb9a76fa8702cd20e900f699e5d07abeab9c748)


## v4.10.0

Dedicated release commemorating Frank Ziegler's 60th birthday.

* add some margin and max-height for figure.align-horizontally [3b7f03ef](https://github.com/Edirom/WeGA-WebApp/commit/3b7f03ef588e1a7bd5a7ae59f48d3b31f9714223)
* only add data-title if an n-attribute is present [6e407353](https://github.com/Edirom/WeGA-WebApp/commit/6e407353d55890b8162077738d51fe6dade2db5c)
* add flatten rule for data-ref attribute [ba8957a1](https://github.com/Edirom/WeGA-WebApp/commit/ba8957a16fa6e20793a71f5cc59cf1977a4ccb7e)
* fix class output [82f5d176](https://github.com/Edirom/WeGA-WebApp/commit/82f5d176bb69350c78947b82ce35ebafc0e08b1c)
* fix footnote marker [a87168f2](https://github.com/Edirom/WeGA-WebApp/commit/a87168f2ad923f339682c5b02a2f94d05f40c54c)
* replace position-function [76a7330c](https://github.com/Edirom/WeGA-WebApp/commit/76a7330c6d1bde938bf233ca8d7a9856ef055b02)
* add support for automatically numbered footnotes [8a36d79c](https://github.com/Edirom/WeGA-WebApp/commit/8a36d79c66db237e3028735b07d421986843a4ff)
* add new functions [1cef1863](https://github.com/Edirom/WeGA-WebApp/commit/1cef1863cbc2e101aea3adb3e582927b66c68000)
* check for xml:lang [c8cc57ec](https://github.com/Edirom/WeGA-WebApp/commit/c8cc57ece5a509679d0edba6577208452317e64e)
* treat notatedMusic a bit different [a877c4db](https://github.com/Edirom/WeGA-WebApp/commit/a877c4db3202589fbd4af8d76a71dc4e056648a0)
* inline graphics will be transformed to html:spans [a02c69cb](https://github.com/Edirom/WeGA-WebApp/commit/a02c69cba8b8c95bb388941b517f66e503953cba)
* improve CSS for figures [337b96c5](https://github.com/Edirom/WeGA-WebApp/commit/337b96c54e82077ce2ac157aa1e9aa57a1336871)
* move figures out of p elements [c51c85a5](https://github.com/Edirom/WeGA-WebApp/commit/c51c85a53173e7b51d32d708d7e8751731c7d696)
* adjust CSS for figures [1f07868d](https://github.com/Edirom/WeGA-WebApp/commit/1f07868dddcdc2cc1d31b8835fff1092f93298b6)
* add more size options for graphics [68a3a269](https://github.com/Edirom/WeGA-WebApp/commit/68a3a269f23fdd60a92cd842b36073c607ae63ae)
* do not check for exact match [90d5e156](https://github.com/Edirom/WeGA-WebApp/commit/90d5e156a03ef9210d4bfb5a44ed7be4dda9d5b5)
* fix ordering of items in generated guidelines [1eeae172](https://github.com/Edirom/WeGA-WebApp/commit/1eeae17244dd9f80f7cbd3c1528a81815f011e9f)


## v4.9.1

Hot fix release which fixes an issue with Wikipedia images and the csLink widget.
(By deactivating the widget due to incompatibilities, see [#453](https://github.com/Edirom/WeGA-WebApp/issues/453))

* deactivate csLink widget [ab8bd860](https://github.com/Edirom/WeGA-WebApp/commit/ab8bd860d4a0183b502c0201705552d1fa20ef43)
* support wega iconography images for orgs [cb93e79c](https://github.com/Edirom/WeGA-WebApp/commit/cb93e79cf06d921f863efe91d63f0b541d6b58ba)
* fix IIIF resource id for Wikipedia images [3a0111db](https://github.com/Edirom/WeGA-WebApp/commit/3a0111dbea4b97d03b3d37c892291652441aa0d9)


## v4.9.0

Main features:

* replace external Beacon service [#451](https://github.com/Edirom/WeGA-WebApp/issues/451)
* update csLink to version v2 [#450](https://github.com/Edirom/WeGA-WebApp/issues/450)

More changes:

* update base image for build stage [73c98b00](https://github.com/Edirom/WeGA-WebApp/commit/73c98b00c024c4d690efb7b8e1db318e76f4c4ab)
* update GitHub actions [934079aa](https://github.com/Edirom/WeGA-WebApp/commit/934079aa263d8b3d6b87686b4ad20f37c8488bb2)
* rewrite xpath to fix strange issue where 0 results would be returned if another filter facet was applied next to "occupation" for orgs. [9732ade9](https://github.com/Edirom/WeGA-WebApp/commit/9732ade90f99eae0342174bd5476add752efa36d)
* check summaries for works and persons, too [1bb2e80e](https://github.com/Edirom/WeGA-WebApp/commit/1bb2e80e4d0b1cf332c31c28689c113370b28f06)
* comment out GND Beacon tab for works [933231e7](https://github.com/Edirom/WeGA-WebApp/commit/933231e71e386df37d50f99a7fca24b8a6f82111)
* implements #445 [c1dda2dd](https://github.com/Edirom/WeGA-WebApp/commit/c1dda2dda1bf5ee4930f03448f5f95c998e84e4e)
* add image support for different themes [9ecafed6](https://github.com/Edirom/WeGA-WebApp/commit/9ecafed68f0337a95485a26b5d4caf70ac9db00f)
* fix xpath for updated GND RDF [cba62960](https://github.com/Edirom/WeGA-WebApp/commit/cba62960577231e268a596225d22a14a35d72a2c)
* update image description [424af432](https://github.com/Edirom/WeGA-WebApp/commit/424af432c6168c97bfc368576388179d84d26567)
* update logo png [8bbbd671](https://github.com/Edirom/WeGA-WebApp/commit/8bbbd67164b55561e4d293321cbd4cf955a79a22)
* update URL for organization [ccd16a6c](https://github.com/Edirom/WeGA-WebApp/commit/ccd16a6c247845be5e1c4bf58179b345451146b8)
* switch to svg logo [7baaecd9](https://github.com/Edirom/WeGA-WebApp/commit/7baaecd978aee1d764f51c537a213da59205e774)
* reduce logo size [08978cec](https://github.com/Edirom/WeGA-WebApp/commit/08978cecfb3c8b96588bbbd29021140065e2c222)
* switch permalink scheme to https [d9c2aa90](https://github.com/Edirom/WeGA-WebApp/commit/d9c2aa900900ca2a70c0f546f9291f01faa3ebee)
* update logos [6e69f285](https://github.com/Edirom/WeGA-WebApp/commit/6e69f2859ee600b7ef5c724e3d1330f0f53fcba4)
* suppress counter for biblioNotes [318d9acc](https://github.com/Edirom/WeGA-WebApp/commit/318d9acc259dc4e25d2ad2845be06da029cd1867)
* provide class and translation [ee0e3970](https://github.com/Edirom/WeGA-WebApp/commit/ee0e3970a291b6666e8b59475fd216252012d4bf)
* make HTML content accessible [6defa377](https://github.com/Edirom/WeGA-WebApp/commit/6defa3778c9ff43feea724677ec1b54eb179ebf4)
* provide placeholder image for empty image URLs, closes #435 [9f1a23ad](https://github.com/Edirom/WeGA-WebApp/commit/9f1a23ad8d6da0c83756d047f2e7ef16eb2bec86)
* update styling for iconography [dec82ebf](https://github.com/Edirom/WeGA-WebApp/commit/dec82ebfd52abf6a1b114cfa3aef3cc7aaa7869f)
* move iconography HTML to separate file [2e77aba0](https://github.com/Edirom/WeGA-WebApp/commit/2e77aba0a43eca9fafb8ade3f38b25ae5f0b1235)
* trigger page reload, fixes #202 [5bdd4891](https://github.com/Edirom/WeGA-WebApp/commit/5bdd4891c31a41c300d8da759de4bdc03b4169c0)
* add alt attribute for img tag [c4b5d628](https://github.com/Edirom/WeGA-WebApp/commit/c4b5d62837e5c52bfbc3789850c1ce5c01cb8a27)
* remove log output switch [37c1de45](https://github.com/Edirom/WeGA-WebApp/commit/37c1de45eeacfc8912b0d02855b394293f98645b)
* create dereferenced openapi bundle [83b52acf](https://github.com/Edirom/WeGA-WebApp/commit/83b52acff533a8803b695819de6001d6e1d413ec)
* replace deprecated apidevtools/swagger-cli with redocly/cli [8d85ffb2](https://github.com/Edirom/WeGA-WebApp/commit/8d85ffb2a965d442d0193381f41717d35f0ca2c7)
* display table head above table, closes #441 [9b26e095](https://github.com/Edirom/WeGA-WebApp/commit/9b26e09574d606a0a6baf2c7e92053603352b488)
* add `$useCache` parameter [a46beefc](https://github.com/Edirom/WeGA-WebApp/commit/a46beefc31ad8085f40e4296e37b0a38d1dddc52)
* use default languages from config module [de439102](https://github.com/Edirom/WeGA-WebApp/commit/de43910210e0ecb856c5abc1a2529e449a8d8196)
* refactor code to use dedicated cache module [25e08b12](https://github.com/Edirom/WeGA-WebApp/commit/25e08b12a7d7c7a82e5b0939805704cb38b4c097)
* replace local namespace prefix [a3cbd725](https://github.com/Edirom/WeGA-WebApp/commit/a3cbd725d198b65b98dc703abc7b00d49fdd6b93)
* replace deprecated serialization options [a0e0c6b2](https://github.com/Edirom/WeGA-WebApp/commit/a0e0c6b2c6e6231098d2e00b6e0b06b0583897d6)


## v4.8.0

Main features:

* Add dedicated page for special publications [PR 442](https://github.com/Edirom/WeGA-WebApp/pull/442)
* employ Mirador as facsimile viewer [PR 443](https://github.com/Edirom/WeGA-WebApp/pull/443)
* add support for draft version of CMIF v2 [#439](https://github.com/Edirom/WeGA-WebApp/issues/439)


More changes:

* add some role=button [bfdf65e0](https://github.com/Edirom/WeGA-WebApp/commit/bfdf65e05a3d163ddddf47133dbbf114603fad88)
* drive collapsibles by html [a29a9656](https://github.com/Edirom/WeGA-WebApp/commit/a29a9656b9088a3884a9f27c6bb76ac5baeede1d)
* showZoomControls per default [0bdd3043](https://github.com/Edirom/WeGA-WebApp/commit/0bdd3043304a06706cfda136026f6720212fbd46)
* support IIIF facsimiles for diaries [62d96bc1](https://github.com/Edirom/WeGA-WebApp/commit/62d96bc1640286c96a2c3af10dce04e9b5a1192f)
* set "single" as default view [00ad5645](https://github.com/Edirom/WeGA-WebApp/commit/00ad5645110f2362d73a25f2052499c80c5b3622)
* redo top nav for special publications [7d650e44](https://github.com/Edirom/WeGA-WebApp/commit/7d650e44d0d66070686d30bf14d9ee374f2be199)
* fix for nested figures [4b70bc84](https://github.com/Edirom/WeGA-WebApp/commit/4b70bc84bd8c4890877c22753f7a63295a837895)
* update img:wikipedia-images#2 [3102f56c](https://github.com/Edirom/WeGA-WebApp/commit/3102f56cecf866a7138f6dc5a4a3e98f63490886)
* update for Wikipedia text change [249262f8](https://github.com/Edirom/WeGA-WebApp/commit/249262f86aa817ad5f4064eaf45ab7c9edae769e)
* change tei:history for diaries [ea4f6c78](https://github.com/Edirom/WeGA-WebApp/commit/ea4f6c78d8d33c05097ef44d7b60eb8cf1fe5c29)
* Update history and respStmt for diaries [419341a2](https://github.com/Edirom/WeGA-WebApp/commit/419341a2d75aaa10688d7b118112ea6cc2e00584)
* add Houghton Library Harvard to facsimileGreenList [ac984a83](https://github.com/Edirom/WeGA-WebApp/commit/ac984a8316b51f1c6aa33ef62dd782b1ba7180e8)
* switch base image for builder to node:18-bullseye [48773807](https://github.com/Edirom/WeGA-WebApp/commit/48773807188564c9425c9034e07df06673b8ba0e)
* add extension for CMIF v2 #439 [b14f721c](https://github.com/Edirom/WeGA-WebApp/commit/b14f721c73df0bf22b729a7b28c9c84e80590b8f)
* update CMIF identifier, closes #440 [f1b25a12](https://github.com/Edirom/WeGA-WebApp/commit/f1b25a12861a00dd104e311019bd786a772a7790)
* rename correspDesc.xql to cmif.xql [16244792](https://github.com/Edirom/WeGA-WebApp/commit/16244792f846ee9e7f3fbdce3de172596ac29648)
* add new function query:group-collection-by-facsimiles [f434358e](https://github.com/Edirom/WeGA-WebApp/commit/f434358e9468289c0a3a185d8dfdc52389c82ee8)
* fix variable type [a73bc750](https://github.com/Edirom/WeGA-WebApp/commit/a73bc750061798828c8f81fa49c452dc40e15855)
* explicitly request "info.json" for images [5fdab853](https://github.com/Edirom/WeGA-WebApp/commit/5fdab853376792e8899dfc8242e7251daf836ce3)


## v4.7.0

Main features:

* update FontAwesome from v4 to v6 [PR 437](https://github.com/Edirom/WeGA-WebApp/pull/437)
* improve display of places [PR 433](https://github.com/Edirom/WeGA-WebApp/pull/433)

More changes:

* add referrer meta tag to page template [908a2ec9](https://github.com/Edirom/WeGA-WebApp/commit/908a2ec9699100d97ac7085b48f40f4d7ff12831)
* update top nav, closes #431 [cb821c44](https://github.com/Edirom/WeGA-WebApp/commit/cb821c44a55fb2c5260816c7d77ffc18170c47fe)
* fix computation of external and internal facsimiles [c9a50ff5](https://github.com/Edirom/WeGA-WebApp/commit/c9a50ff566b3a276fac1de56ef1c6df11eee1d66)
* update function signature [30e5e2ee](https://github.com/Edirom/WeGA-WebApp/commit/30e5e2ee5446d6aadb17a32cc7ed1f45721fb5c1)
* fix icons [6fe4ddd9](https://github.com/Edirom/WeGA-WebApp/commit/6fe4ddd9f1534eb666b76187daa131a4c164141c)
* replace exist idiosyncrasies with spec compliant format [6bb9cbcc](https://github.com/Edirom/WeGA-WebApp/commit/6bb9cbcc46c6f6a3cb437fde5cdf95dc9c157425)
* Merge pull request #437 from Edirom/update-fontawesome [91dadcfe](https://github.com/Edirom/WeGA-WebApp/commit/91dadcfec5f4f9fe9904688e22f88ae9a96902c2)
* add regular font and add font-weight where needed [0c9397e2](https://github.com/Edirom/WeGA-WebApp/commit/0c9397e2c4cca9d3293300c0735608f3126bbfe9)
* fixes some conditionals [e3a4780e](https://github.com/Edirom/WeGA-WebApp/commit/e3a4780eeae92464e7bc6fae1c9b62d2f3c8efe1)
* even better workaround for #436 [94d0c22d](https://github.com/Edirom/WeGA-WebApp/commit/94d0c22d011722bc760473178713baca5a21a3a2)
* workaround for #436 [d9c84c66](https://github.com/Edirom/WeGA-WebApp/commit/d9c84c665e950396aaa261d4f10effeeed712ea9)
* wrap division operator in a `calc()` [ea11da8e](https://github.com/Edirom/WeGA-WebApp/commit/ea11da8ea8f6c9c0c358b8f59d3d8b426c03ab4c)
* enforce return type of `label-facets` [b53a9935](https://github.com/Edirom/WeGA-WebApp/commit/b53a99356f9dcfb8fe5a3ca6c22d7fe0e83b5a32)
* css adjustments [7639f548](https://github.com/Edirom/WeGA-WebApp/commit/7639f548e3c522a0aeaac4b31169378cd4fb722b)
* remove duplicate combinator [5f5be210](https://github.com/Edirom/WeGA-WebApp/commit/5f5be2104dbc51d4d34168b5cb765d6f0ccc5ebc)
* fix function call [f43bd604](https://github.com/Edirom/WeGA-WebApp/commit/f43bd604713e581f462a65e85aa2013fad959285)
* refactor fetching of Wikipedia articles [5985d94b](https://github.com/Edirom/WeGA-WebApp/commit/5985d94b0a4abc39bc763d9b305fd99ee46591ff)
* refactor `er:grabExternalResource#4` [e01b8739](https://github.com/Edirom/WeGA-WebApp/commit/e01b8739839ec311cce421340b58fbf794786691)
* add Geonames feature class 'R' and update other [3aae8099](https://github.com/Edirom/WeGA-WebApp/commit/3aae8099cbd45a2a9244ca87a98a2a3dc5585652)
* support local images for places [b7df5b59](https://github.com/Edirom/WeGA-WebApp/commit/b7df5b599819ff4658f56f69d77e0dab7b551e95)
* properly use `$useCache` parameter [679bfeda](https://github.com/Edirom/WeGA-WebApp/commit/679bfedaebb745aadde9a3660ad4bb81fc378dbb)
* connect to Bildindex der Kunst und Architektur [88334842](https://github.com/Edirom/WeGA-WebApp/commit/8833484251b2ba0381db3916bb3ec0ffe9a216ee)
* include settlement info in place preview [088fe0d2](https://github.com/Edirom/WeGA-WebApp/commit/088fe0d2c1697794e53f13ab068aac040313539f)
* add category (geonamesFeatureCode) to place preview [bdc4aab2](https://github.com/Edirom/WeGA-WebApp/commit/bdc4aab2aaafb0196448bcfb1d333e03fc8a86c5)
* make placeNames clickable [b004eb28](https://github.com/Edirom/WeGA-WebApp/commit/b004eb2832b7074d6e0d990258391d78ae3d7574)
* output notes on places [a7afb8a4](https://github.com/Edirom/WeGA-WebApp/commit/a7afb8a41813cc46acb7a9c36a2cebfc42251719)
* output "residences" and "geonamesFeatureCode" [7851ed30](https://github.com/Edirom/WeGA-WebApp/commit/7851ed305337552c5dac4128979b1a30ba254ef5)
* add facet for geonamesFeatureClass [d96133b3](https://github.com/Edirom/WeGA-WebApp/commit/d96133b3822251f07a996545c79f5c4a3735b151)
* improve css for slim preview images [8f737391](https://github.com/Edirom/WeGA-WebApp/commit/8f73739125facc0080b6fa3580b3278e9d116811)
* abbreviate long word form [2c83a09e](https://github.com/Edirom/WeGA-WebApp/commit/2c83a09ec1369cc43276fa94b7a51027a5d78909)
* update GitHub actions [876138d3](https://github.com/Edirom/WeGA-WebApp/commit/876138d30ec3a47cbc97dff41c070e4583961611)
* update some citation references [7feadd16](https://github.com/Edirom/WeGA-WebApp/commit/7feadd1631a3ec3a34e53bfe83f9eeec720c92a6)


## v4.6.0

Main features:

* add new page "team" by @peterstadler in https://github.com/Edirom/WeGA-WebApp/pull/415
* improve cmif-export by @peterstadler in https://github.com/Edirom/WeGA-WebApp/pull/412
* convert openapi description to yaml  by @peterstadler in https://github.com/Edirom/WeGA-WebApp/pull/418
* introduce user setting switches by @peterstadler in https://github.com/Edirom/WeGA-WebApp/pull/419
* introduce new filter "workTitle" by @peterstadler in https://github.com/Edirom/WeGA-WebApp/pull/421
* support HEAD method for html output by @peterstadler in https://github.com/Edirom/WeGA-WebApp/pull/424
* improve processing of tei:damage by @peterstadler in https://github.com/Edirom/WeGA-WebApp/pull/425
* add `CITATION.cff` file to the repository

More changes:

* disable DE link, closes #390 [70d48780](https://github.com/Edirom/WeGA-WebApp/commit/70d4878074f3e096d08bdde4f4bf0fa40d6e5bd7)
* move datatables js to only where it's needed [21b3e171](https://github.com/Edirom/WeGA-WebApp/commit/21b3e171a2e13b351eb80c0d3ad6cb100842a5c1)
* enforce standard styling for note markers [9ac5e056](https://github.com/Edirom/WeGA-WebApp/commit/9ac5e056aa996f407e72caf32581f5d88fc3b213)
* update footer links [9cd85145](https://github.com/Edirom/WeGA-WebApp/commit/9cd8514567706a211c6404a9db1490919cce833a)
* introduce new filter "workTitle" [c584dede](https://github.com/Edirom/WeGA-WebApp/commit/c584dede192562ae94a42e569dc3058114d9b3cf)
* read defaults from openapi spec [ec440b72](https://github.com/Edirom/WeGA-WebApp/commit/ec440b726df6ef698302bbc2058693020793105b)
* align get/set of "line-wrap" [f1d9a711](https://github.com/Edirom/WeGA-WebApp/commit/f1d9a71124c56c0c517a99960708bfd08b255de4)
* update preferences by POSTing changes to the API endpoint [02910cc8](https://github.com/Edirom/WeGA-WebApp/commit/02910cc891ceb0580e05f92e02d702339255770e)
* add openapi specs [a9dd7312](https://github.com/Edirom/WeGA-WebApp/commit/a9dd7312e1e13ec791c04711f789a78ec2d96791)
* add setter and getter functions for user prefs [5c85bfdb](https://github.com/Edirom/WeGA-WebApp/commit/5c85bfdbe667c8aec70dea1922da9d6ca39b7b5e)
* add javascript and translations [50ca926c](https://github.com/Edirom/WeGA-WebApp/commit/50ca926c8abd6bd0eb3fa1aad66258033527f9a4)
* convert openapi description to yaml [95fa4e74](https://github.com/Edirom/WeGA-WebApp/commit/95fa4e749e1d7b4a4b7d0f70f4bde75196afcdf5)
* Bump terser from 4.8.0 to 4.8.1 [1f474611](https://github.com/Edirom/WeGA-WebApp/commit/1f474611ca5689b1d1a4cd7130ef99732ccbe0b6)
* suppress id for multiple participants [5a09a33e](https://github.com/Edirom/WeGA-WebApp/commit/5a09a33e9993930a2484df76125a75dc506e233a)
* map all senders/addressees to persName [97287cae](https://github.com/Edirom/WeGA-WebApp/commit/97287cae7877407e21b7c90063f8ed51ae73e7dc)
* Bump moment from 2.29.3 to 2.29.4 [bc45e174](https://github.com/Edirom/WeGA-WebApp/commit/bc45e1745b592746a77bd7abaa6c6ef7f1c8a471)
* Bump jquery-ui from 1.13.1 to 1.13.2 [5cdf7070](https://github.com/Edirom/WeGA-WebApp/commit/5cdf7070ba9592d1bc9deb2add37588c4a997aee)
* fix relative link to include the language path segment, fixes #411 [5071c73a](https://github.com/Edirom/WeGA-WebApp/commit/5071c73a192cbf9149d570f5ff361c6a60d639fe)
* yarn upgrade [54dfb4c7](https://github.com/Edirom/WeGA-WebApp/commit/54dfb4c75b5a7e70a6472217971e408405055505)
* add prefix for author sigla #407 [408af7fb](https://github.com/Edirom/WeGA-WebApp/commit/408af7fb15cdcf62ac7da50221b2ea2dee7715ef)
* try to employ more gender neutral wording, part 2 [2d8c11ff](https://github.com/Edirom/WeGA-WebApp/commit/2d8c11fff648eb52028e01ef6337d221652fe20b)
* Bump moment from 2.29.1 to 2.29.2 [9e8b0e8e](https://github.com/Edirom/WeGA-WebApp/commit/9e8b0e8e87dd455d5c9934bc7f4bd69463927f1a)
* fix order of carousel-indicators [f67ac23c](https://github.com/Edirom/WeGA-WebApp/commit/f67ac23c461f0c79dd962608362df4aadab5fe13)
* fix color of carousel controls [d0bdbf93](https://github.com/Edirom/WeGA-WebApp/commit/d0bdbf93cdc39a8eeca46ed3c614adf73acd0078)
* be not so picky about generated refs [6339c72e](https://github.com/Edirom/WeGA-WebApp/commit/6339c72e99b7003e16af622c71cb086830185282)
* switch to eXist6 for testing [bb7a2de6](https://github.com/Edirom/WeGA-WebApp/commit/bb7a2de65eccc1cfcc71324ce5166302e47fa56f)
* try to employ more gender neutral wording [e61b9773](https://github.com/Edirom/WeGA-WebApp/commit/e61b97734ee006515a2237c41bdcc2c854885051)
* add search for alternative identifiers [7eff26a5](https://github.com/Edirom/WeGA-WebApp/commit/7eff26a56f38b3add2233b3a6e906886b2a19307)
* add API support for Wikidata Q-Identifier [9df31444](https://github.com/Edirom/WeGA-WebApp/commit/9df3144455eac78536502b34f869d7930bce5d9f)
* merge composer and author into one facet, closes #400 [0ac6b496](https://github.com/Edirom/WeGA-WebApp/commit/0ac6b496e360c2da030790cefdad87dc1650a750)


## v4.5.0

Main features:

* update CMIF endpoint with Etag and Last-Modified headers [#392](https://github.com/Edirom/WeGA-WebApp/issues/392)
* id regex patterns [#393](https://github.com/Edirom/WeGA-WebApp/pulls/393)
* update OpenAPI to Version 3 [#397](https://github.com/Edirom/WeGA-WebApp/issues/397)
* new API endpoints `/api/v1/repositories` and `/api/v1/repositories/items`  
* switch to dedicated [eXist HTML Templating Library](https://github.com/eXist-db/templating) and remove dependency on eXist's "shared resources"

More changes:

* speed improvement [55d6f321](https://github.com/Edirom/WeGA-WebApp/commit/55d6f321f1e997c7ab1f2b7843837e2fe5e05b7d)
* align indentation under "Text Constitution" [20cc37e2](https://github.com/Edirom/WeGA-WebApp/commit/20cc37e2e53ce369ade86bf52cd4caf2506a3b10)
* update test xar [25dc0d36](https://github.com/Edirom/WeGA-WebApp/commit/25dc0d36060a77c6dc59fc2a7af33a0e6c7f376a)
* update tests [670d0aa4](https://github.com/Edirom/WeGA-WebApp/commit/670d0aa445bbc6d01f6732e7abf0ba8836bee664)
* print canonical name for relators, closes #379 [be9ebb14](https://github.com/Edirom/WeGA-WebApp/commit/be9ebb141a87e221155ac349a9ddcdbb644af177)
* speed improvements [a1a4a1b9](https://github.com/Edirom/WeGA-WebApp/commit/a1a4a1b93243979c32ed276f13bc95759a0b6494)
* improve index usage [6f04d191](https://github.com/Edirom/WeGA-WebApp/commit/6f04d191730656b37002e2ce8c0e239d207ac948)
* cosmetic refactoring [b4e58a8a](https://github.com/Edirom/WeGA-WebApp/commit/b4e58a8a1c6e08ea50280e73ca993503b6d82fc0)
* remove dependency on `wega:doc` [b45992e9](https://github.com/Edirom/WeGA-WebApp/commit/b45992e995ccfa627a413e035a39a043da93ccaa)
* be more specific with some XPaths [2a29ea09](https://github.com/Edirom/WeGA-WebApp/commit/2a29ea09ee1bff164072d32093440a48bb55fbe5)
* refactor Docker build [06b45068](https://github.com/Edirom/WeGA-WebApp/commit/06b450688b5ae0727872381330ec16999a0afc6a)
* remove outdated namespace and prefix [3eff4c98](https://github.com/Edirom/WeGA-WebApp/commit/3eff4c98e0ce1beb7c926d00d8a448888ba7479a)
* remove unnecessary js imports [cc78379a](https://github.com/Edirom/WeGA-WebApp/commit/cc78379a04c6a409d43f8d0d610e40cdb31b17a4)
* Bump swagger-ui-dist from 3.52.5 to 4.1.3 [0278133b](https://github.com/Edirom/WeGA-WebApp/commit/0278133bff43bc7af1198dd4c6f3ae6a8116fdfc)
* make If-Modified-Since check more robust, closes #392 [ce35f9b8](https://github.com/Edirom/WeGA-WebApp/commit/ce35f9b8cc16a9029204e037821ca9bea578eac1)
* make our CMIF-ID persistent [36fa52b3](https://github.com/Edirom/WeGA-WebApp/commit/36fa52b35d0783721a7cdab1cce479c4e8585479)
* tie prettydiff to version 99 [08105e24](https://github.com/Edirom/WeGA-WebApp/commit/08105e2418aafa287f4c72255408ac5f067afc11)
* update test files xar package [34983f29](https://github.com/Edirom/WeGA-WebApp/commit/34983f296db73a338a5b4ae9dcea6b5e37ade726)
* make prettydiff available via parameter [a3d7d14b](https://github.com/Edirom/WeGA-WebApp/commit/a3d7d14b2af747c17d4dec6f3c09dc0c3237dbca)
* improve some spacing [bbc50c47](https://github.com/Edirom/WeGA-WebApp/commit/bbc50c47948a2318c1f88e791d7d4ab8e89a2789)
* update templating namespace [811d996d](https://github.com/Edirom/WeGA-WebApp/commit/811d996d860e7e51649355ee76c4623fd9c3f414)
* be explicit about minimal version [858d863a](https://github.com/Edirom/WeGA-WebApp/commit/858d863a62bb2c4380bd4216e41d402d50ca24e7)
* switch to html-templating module [a477f992](https://github.com/Edirom/WeGA-WebApp/commit/a477f99239f3bd1ac9856a2fd7c13d5ac1190bb0)
* base image for testing on current eXist 5.3.1 [6c6fdff9](https://github.com/Edirom/WeGA-WebApp/commit/6c6fdff9dd0ac734e6dfbd41f131f16a840128e2)
* add datatables to dev pages [22bbeb27](https://github.com/Edirom/WeGA-WebApp/commit/22bbeb27f9d1e432a2a0033ab9a4466e6ae385e8)
* add CORS headers [6194c0c0](https://github.com/Edirom/WeGA-WebApp/commit/6194c0c041ad0d31cd122256b604cd3820cc80de)
* proper URL encoding for facets (part 2) [c5ea087a](https://github.com/Edirom/WeGA-WebApp/commit/c5ea087a4b45880c79d413723ec35f2e5fb5b15a)
* add support for linking from mei:corpName and mei:title [bffd22d9](https://github.com/Edirom/WeGA-WebApp/commit/bffd22d9e350729b6830f4fe236c6c987e996f82)
* extend caching period to 5 minutes [3d557883](https://github.com/Edirom/WeGA-WebApp/commit/3d5578832abc29a1ab2227a3db57169157c79364)
* Bump jquery-ui from 1.12.1 to 1.13.0 [68806981](https://github.com/Edirom/WeGA-WebApp/commit/6880698174a844e507d551df85b1b55726e1545d)



## v4.4.0

Main features:

* add keywords filter facet for docType "documents" [#384](https://github.com/Edirom/WeGA-WebApp/issues/384)
* add author filter facet to documents and writings [#385](https://github.com/Edirom/WeGA-WebApp/issues/385)
* add language filter facet to letters, documents, and writings [#386](https://github.com/Edirom/WeGA-WebApp/issues/386)
* add `/search/entity` endpoint to the API. This endpoint returns the search results for an entity's name or title.
* support glyphs declared by the [_The Medieval Unicode Font Initiative_ (MUFI)](https://mufi.info/) [#381](https://github.com/Edirom/WeGA-WebApp/issues/381)

More changes:

* improve citation style for books with volume number [ef3329c2](https://github.com/Edirom/WeGA-WebApp/commit/ef3329c26c5c9d0ff386b36cd54404530b86b23a)
* switch order [76968561](https://github.com/Edirom/WeGA-WebApp/commit/7696856156eefb6c24c813e673ab2c2e6a54916e)
* translate keywords for filter facet display [050ffa16](https://github.com/Edirom/WeGA-WebApp/commit/050ffa163e7391385393d715107cff6b27e92d44)
* fix for wrong frequencies [55a27493](https://github.com/Edirom/WeGA-WebApp/commit/55a274935f247dbaa0a28aec18e7a525bf2d826e)
* replace document (sub) type [97c42bbf](https://github.com/Edirom/WeGA-WebApp/commit/97c42bbff21ebf04358681fda267218e21af91c2)
* add tei:provenance and tei:acquisition to xsl-preserve-space [ec5d5809](https://github.com/Edirom/WeGA-WebApp/commit/ec5d5809a402830f86e11b63294e9707e8d293fb)
* loosen constraint [d6f94f08](https://github.com/Edirom/WeGA-WebApp/commit/d6f94f085d4edbdb23a29d0a0e144ad196595298)
* remove outdated stylesheet [cc11f331](https://github.com/Edirom/WeGA-WebApp/commit/cc11f3313dec4fcec0947edccb86268067d60b8c)
* update gitignore [088382cb](https://github.com/Edirom/WeGA-WebApp/commit/088382cb87953e18c786de4aeb55e0dc90366099)
* remove outdated font directories [63198011](https://github.com/Edirom/WeGA-WebApp/commit/631980115876e9ce828fdbb766cae553f2fe0d9e)
* more work on supporting sameAs references [deb2205e](https://github.com/Edirom/WeGA-WebApp/commit/deb2205e8ef30e886c18d0ad5fa31ffd14faedc3)
* switch from Travis to GitHub actions (#383) [2ac963d4](https://github.com/Edirom/WeGA-WebApp/commit/2ac963d403798786a077466a4f33e93c75949944)
* last piece for supporting MUFI, closing #381 [424afd62](https://github.com/Edirom/WeGA-WebApp/commit/424afd62ddd247ce8efe412f8ff58ae1c54ec9f7)
* provide Junicode-New font #381 [44079206](https://github.com/Edirom/WeGA-WebApp/commit/44079206f10af67f9928dd0f18a82afdc058fcf3)
* lower case some text constitutional localizations [882baefb](https://github.com/Edirom/WeGA-WebApp/commit/882baefbdc7942c7ec724be19b012bcecf073547)
* remove dev module [615a8e40](https://github.com/Edirom/WeGA-WebApp/commit/615a8e404f3c18d77b5a24fa823cf60fca40a803)



## v4.3.0

Main features:

* upgrade from eXist3.3.0 to eXist5.2
* improve display of the editorial sections "Responsibilities" and "Text Constitution"
* replace [yuicompress](http://yui.github.io/yuicompressor/) with [minify](http://coderaiser.github.io/minify) for the build process

More changes:

* suppress full stop for textConstitutionNodes, fixes #377 [89f7d028](https://github.com/Edirom/WeGA-WebApp/commit/89f7d028eaf37f49673b3825302470148613a100)
* fix display of nested additionalSources #371 [30c6d37a](https://github.com/Edirom/WeGA-WebApp/commit/30c6d37a83ea829cca720f02000756a1805f6a38)
* replace yuicompress with minify, fixes #370 [b0efe9da](https://github.com/Edirom/WeGA-WebApp/commit/b0efe9daad7decb167001bdc9306644c4744f12f)
* process tei:cb within `wega-util:txtFromTEI()` [fe3530ff](https://github.com/Edirom/WeGA-WebApp/commit/fe3530ffadb46d3e59ae8bfd625c6f38c5746f68)
* support `@break` attribute [5683299a](https://github.com/Edirom/WeGA-WebApp/commit/5683299a3e192bc071004b2f79d790fd9123bc22)
* add new work series filter to Weber page [417b34b6](https://github.com/Edirom/WeGA-WebApp/commit/417b34b6eb0f51d0961877e528500d8136510afe)
* improve regex for conditional full stops [2f442bd7](https://github.com/Edirom/WeGA-WebApp/commit/2f442bd7e51af3be752dcd8664ae0380a3d2dd54)
* add support for new text types [3b603b28](https://github.com/Edirom/WeGA-WebApp/commit/3b603b285f6c7d6d11051d7fea4335162773beb6)
* refactor some API endpoints [914136ea](https://github.com/Edirom/WeGA-WebApp/commit/914136eab226eb204854e77e597a7d2fe9fc3c57)
* add XSL support for mei:q [e6119cdf](https://github.com/Edirom/WeGA-WebApp/commit/e6119cdfa0817793ba7812a8b04cdb4458fa7642)
* normalize characterNames [231cb2c8](https://github.com/Edirom/WeGA-WebApp/commit/231cb2c8bd706bccca5344f0771eabad9c3f5ba3)
* try to reduce memory consumption [dff6de50](https://github.com/Edirom/WeGA-WebApp/commit/dff6de5052e7d1f7589b4baa2dd3981ec003c334)
* update Dockerfile to use eXist5.2.0 [c0f04b86](https://github.com/Edirom/WeGA-WebApp/commit/c0f04b86d6d5ed9e08b378ac0b87228e4797f50f)
* support sameAs references to IIIF resources on tei:graphic elements [96381f03](https://github.com/Edirom/WeGA-WebApp/commit/96381f039d89038b5b220b04bb9847ec9548e951)
* check for empty respStmts, closes #373 [f0b1458c](https://github.com/Edirom/WeGA-WebApp/commit/f0b1458c199c6435f1a083f281564522f6823612)
* move popover anchor after deleted span, closes #372 [fc43fe0d](https://github.com/Edirom/WeGA-WebApp/commit/fc43fe0d7eda84fdad225cc2027f91e0d3e70e3a)
* arrays for checkboxes, fixes #367 [2de2d75e](https://github.com/Edirom/WeGA-WebApp/commit/2de2d75e63874313baecabf6901a047b9485f87a)
* add margin to pb symbol, closes #368 [79fe3508](https://github.com/Edirom/WeGA-WebApp/commit/79fe3508d7159eca206208d1bf8f45d8adf59db0)
* fix parameter validation for biblioType [2de0b878](https://github.com/Edirom/WeGA-WebApp/commit/2de0b8785c7067c9e5897c84f4fd4cc73cc10b10)
* add 'work-review' to writings filter [3a9bd884](https://github.com/Edirom/WeGA-WebApp/commit/3a9bd8843b82a26d65467832aa521e388f552e52)
* process mei:annot [ae9adc2a](https://github.com/Edirom/WeGA-WebApp/commit/ae9adc2a9b16695e4a910593f40bdb0b38b2d112)
* output general information about "textConst" [312ffc73](https://github.com/Edirom/WeGA-WebApp/commit/312ffc7397d07fa3d84c8b3b52738427c38ee906)
* set semver-min [ec89ce46](https://github.com/Edirom/WeGA-WebApp/commit/ec89ce468a1136475b210b839711c0e7c27b9d35)
* add function `core:index-keys-for-field()` [5d40748b](https://github.com/Edirom/WeGA-WebApp/commit/5d40748b38e9c1fed97453b2ce20cd5b4a280781)
* get rid of norm module completely [21af8d54](https://github.com/Edirom/WeGA-WebApp/commit/21af8d541ced4f21471149ae8145ceb50ff861d4)
* move `strip-diacritics()` to WeGA-WebApp-lib str module [46eadb84](https://github.com/Edirom/WeGA-WebApp/commit/46eadb84f5947148bdd73a6681983f4d40099ed5)
* refactor to use eXist5 facets and fields instead of old `norm` module [f58fbbdf](https://github.com/Edirom/WeGA-WebApp/commit/f58fbbdfbb09e2bc37a196e3027d0316941cc368)
* fix API parameter check for placeNames [1ff553cd](https://github.com/Edirom/WeGA-WebApp/commit/1ff553cd381da31e48ca20dad10604dcd82f6932)
* move `link-to-current-app()` from core to config module [87a9ac4b](https://github.com/Edirom/WeGA-WebApp/commit/87a9ac4b4e8a430a07570e01017ddc0a2bbfd745)
* responsive images for notatedMusic [9e715646](https://github.com/Edirom/WeGA-WebApp/commit/9e7156469d8e232ca54b204852c87fb397cf6b61)
* add function `wega:get-doc-languages` [0275f554](https://github.com/Edirom/WeGA-WebApp/commit/0275f554c606375e4c290336b519908d2e4e08c4)
* improve processing of nested quoted passages [139ec326](https://github.com/Edirom/WeGA-WebApp/commit/139ec3263c986f67f9db8475ea890c6b0744c6bb)
* check for multiple values of `@target`, closes #362 [ad5c7648](https://github.com/Edirom/WeGA-WebApp/commit/ad5c76483b34ff8c2212560e4a01ead92e250dc5)
* add language detection by Accept-Language header [f9be9487](https://github.com/Edirom/WeGA-WebApp/commit/f9be9487d8826f2b9988f97a1d63d316990df7f3)



## v4.2.0

NB: The release 4.1.0 was intentionally skipped because of an unwanted pre-release of a development version which showed up as "4.1.0".

Main features: 

* replace "[selectize](https://selectize.github.io/selectize.js/)" plugin with "[select2](https://select2.org)" [#350](https://github.com/Edirom/WeGA-WebApp/issues/350)
* add new API endpoint 'facets' for use with the new select2 plugin
* apply filters recursively, making boolean AND the default for multiple options within one category  [#353](https://github.com/Edirom/WeGA-WebApp/issues/353)
* add filter option for "facsimile available" [#359](https://github.com/Edirom/WeGA-WebApp/issues/359)

More changes:

* normalize-space lemmata [102c9130](https://github.com/Edirom/WeGA-WebApp/commit/102c9130907a70fb6216eaff0fe2c1fe512dc182)
* preserve space for tei:add [e2d1e882](https://github.com/Edirom/WeGA-WebApp/commit/e2d1e88283919bda644f55197aca93eea862cd12)
* put more effort in guessing image attributions [8e715529](https://github.com/Edirom/WeGA-WebApp/commit/8e7155291b664911b3415f31bb87083bf3d4df73)
* make use of the `api:validate-*` functions for checking the sanity of parameter values [4b8974f5](https://github.com/Edirom/WeGA-WebApp/commit/4b8974f50d7efeabf557e3aca6711932385d19d2)
* check mei:ref for backlinks [b04cba40](https://github.com/Edirom/WeGA-WebApp/commit/b04cba4075fdf7036341397d0f15accaa0dc7a8a)
* support processing of mei:ref [c4d5a055](https://github.com/Edirom/WeGA-WebApp/commit/c4d5a055b7c012e1fbe50c34803b81a262f5ccb0)
* improve check for linebreaks, closes #342 [93c6a00a](https://github.com/Edirom/WeGA-WebApp/commit/93c6a00ae2ef09bb64dfc37ea67893b3404c0c5e)
* switch to node12 LTS for building [42b873ad](https://github.com/Edirom/WeGA-WebApp/commit/42b873ad3ffe2aae1c22e983811a10c26e6004bf)
* add link to all_thematicCommentaries from start page [89ccbdb8](https://github.com/Edirom/WeGA-WebApp/commit/89ccbdb8dc77561e214a4e11f95ba88f0a769ffd)
* add support for switching from master to main [bbe3c37c](https://github.com/Edirom/WeGA-WebApp/commit/bbe3c37c82ca3aaf8c605f7fc9e2816a73ae58fb)
* rename whitelists to greenlists [b7ab8f32](https://github.com/Edirom/WeGA-WebApp/commit/b7ab8f3264df1429041380c0432219291bdb0080)
* replace bootstrap4-toggle with native bootstrap custom-switch [78fda63b](https://github.com/Edirom/WeGA-WebApp/commit/78fda63b1d8200cb62deed49a9ac787f19fac858)
* refactor build log output on dev page [344aefe3](https://github.com/Edirom/WeGA-WebApp/commit/344aefe3b8d22eefa59c61a28bdf0cd608afbccd)
* add CORS to CMIF export [3cc84562](https://github.com/Edirom/WeGA-WebApp/commit/3cc84562af4ea9fec63e83fef0a56f344a234f40)
* move beacon to separate module [6970cd15](https://github.com/Edirom/WeGA-WebApp/commit/6970cd15691b1c8a0cb6bd5c3b8c48b9a55e2d6e)
* improve dev tools for fetching IDs [5bc4a350](https://github.com/Edirom/WeGA-WebApp/commit/5bc4a350a315bea6bae69887adb612b719f7836a)
* refactor select2 ajax requests [b5fc52be](https://github.com/Edirom/WeGA-WebApp/commit/b5fc52beaacd1adf3b8c07800b6b4649bcdf769b)
* refactor `active_facets()` [dcef2496](https://github.com/Edirom/WeGA-WebApp/commit/dcef2496c6f239c3622a3e708e96e5c2ebba2dee)
* add various parameters related to search and facets [18ad1020](https://github.com/Edirom/WeGA-WebApp/commit/18ad1020cbf5bdab4102c5713a9f990498407dbb)
* implement caching of facets [a19b9644](https://github.com/Edirom/WeGA-WebApp/commit/a19b964400a85a98bb2e40165bf3bf6c2542ef64)
* Merge pull request #345 from Edirom/update2MEI4 [c107611a](https://github.com/Edirom/WeGA-WebApp/commit/c107611a455056a50076f59ee939069e0d0f7be4)
* update test files location [517d58d4](https://github.com/Edirom/WeGA-WebApp/commit/517d58d47061bb6e39e8db564b13400c889f1302)
* process new relation information on sources [3f302ab9](https://github.com/Edirom/WeGA-WebApp/commit/3f302ab939b217fe1e43d51b9b33e8e75a0f75e7)
* replace `@classcode` with `@class` [f9b65107](https://github.com/Edirom/WeGA-WebApp/commit/f9b6510731b73dd764e6e87b8a7add78ffad1d13)
* replace `mei:source` with `mei:manifestation` [c6ad3801](https://github.com/Edirom/WeGA-WebApp/commit/c6ad3801cdfb7a40b406421ead66d9db84982fc6)
* replace `@dbkey` with `@codedval` [e4bcfd4c](https://github.com/Edirom/WeGA-WebApp/commit/e4bcfd4c48481bd26501f163e433458b1e3a768b)
* better support for multiple targets on thematicCommentary notes [33ba1234](https://github.com/Edirom/WeGA-WebApp/commit/33ba123452b521150c49ea5c86051581c6277713)
* add totalrecordcount http header to swagger config [fee4c6d8](https://github.com/Edirom/WeGA-WebApp/commit/fee4c6d8189503eeceabf418034afc284d9ff84c)
* fix some rare case linebreaks issue in diaries, closes #283 [25e7733b](https://github.com/Edirom/WeGA-WebApp/commit/25e7733be07a54f4bd11fb99ade6cb0e3305edf7)
* add output rendition to right diary column, closes #284 [17a6e421](https://github.com/Edirom/WeGA-WebApp/commit/17a6e421d1c6e1274cbfa2aad9c90a10bc0baee2)
* make functions more robust against unknown/wrong IDs, closes #344 [d77f4bf4](https://github.com/Edirom/WeGA-WebApp/commit/d77f4bf4f4678ea07cbc1914e261bc92c852c635)
* remove wrapper function `wdt:create-index-callback()` [4aa5ebbc](https://github.com/Edirom/WeGA-WebApp/commit/4aa5ebbc66e3dde49444e6ad9ba892ddaf39112a)



## v4.0.0

Main features:

* update to [Bootstrap 4](https://getbootstrap.com) framework – many thanks to @jakosch (Jakob Schmidt) for the migration! 
* improve search interface with quick filter options [#327](https://github.com/Edirom/WeGA-WebApp/issues/327)
* improve overall responsive design [#339](https://github.com/Edirom/WeGA-WebApp/issues/339)
* update to [SwaggerUI 3](https://swagger.io/tools/swagger-ui/) [#268](https://github.com/Edirom/WeGA-WebApp/issues/268)
* cross link apparatus entries with their corresponding note in the text [#310](https://github.com/Edirom/WeGA-WebApp/issues/310)

More changes: 

* some minor adjustments of sizes for smaller screens [f2763f4d](https://github.com/Edirom/WeGA-WebApp/commit/f2763f4d0c9f784b20cd8c44bd52bbc20bc1f04b)
* fix breadcrumb for multiple occurences of the same key [3aae9db0](https://github.com/Edirom/WeGA-WebApp/commit/3aae9db0a3f7b62d37de9019d9461e47becc5716)
* grab document ID from XML download link [7891a0e6](https://github.com/Edirom/WeGA-WebApp/commit/7891a0e6efb7090ec136c8d6b16463cc3c3fe947)
* adjust columns for various device sizes [cdb15fcb](https://github.com/Edirom/WeGA-WebApp/commit/cdb15fcbb13c5e3fe9ff2d73defa543b8e2db73c)
* back button only on md up [82866206](https://github.com/Edirom/WeGA-WebApp/commit/828662067b4cf6079ed7cc16bf0ffd7b898a6b48)
* scrolling breadcrumbs for smaller displays (#339) [2c30ab95](https://github.com/Edirom/WeGA-WebApp/commit/2c30ab95bd84dcb675d021874209fe9c77826d10)
* improve responsiveness of pagination [486bfd78](https://github.com/Edirom/WeGA-WebApp/commit/486bfd7832ea0866e9200901ac218fc151dec1be)
* enhance generation of incipits  (#340) [1565b26c](https://github.com/Edirom/WeGA-WebApp/commit/1565b26ca80b07310ba64a066ed68cb38e3ab529)
* catch multiple anonymous authors #316 [66d0e234](https://github.com/Edirom/WeGA-WebApp/commit/66d0e2344707344af5debcd9fff304cb3532b2b7)
* introducing aria-expanded for collapsibles, auto collapse on small displays, many small tweaks for small displays (#339) [f1d269b6](https://github.com/Edirom/WeGA-WebApp/commit/f1d269b64edb6c926a16087f9baad80f1e105598)
* output author names in editorial, closes #315 (#336) [1ca69cd3](https://github.com/Edirom/WeGA-WebApp/commit/1ca69cd388dbad2acf6694f72bec301b8546f0d8)
* restructure nav, some fixes for small screens (fix #335) [1ade7ab3](https://github.com/Edirom/WeGA-WebApp/commit/1ade7ab3fa600ce978625705a4c28290a1705aac)
* add disclaimer for external data [a3ed3989](https://github.com/Edirom/WeGA-WebApp/commit/a3ed3989530dad73baafedf5ca80566c8d3e03d9)
* fix date search [33795ce1](https://github.com/Edirom/WeGA-WebApp/commit/33795ce109557a638fdf21ac66646c05ff8ca261)
* fix toggling of highlighting of mentioned entitites [be796f1b](https://github.com/Edirom/WeGA-WebApp/commit/be796f1b122463e0172bce9519c728ffb199d908)
* rework search filters to allow for easy un-/checking of items, closes #327 (#331) [49c04fc2](https://github.com/Edirom/WeGA-WebApp/commit/49c04fc22b4d233605a5a3e77c8ca83c3c9468c8)
* allow for different authors in the URL, closes #316 (#333) [47b30084](https://github.com/Edirom/WeGA-WebApp/commit/47b300840dfb7310aca428866ba801a4554abe9d)
* rework the grabbing of manifest files to use promises, closing #277 [518412b9](https://github.com/Edirom/WeGA-WebApp/commit/518412b9d80b6ea0a2933e38c42f252547dfcac3)
* adding a search session and query parameter to singleViews, closes #282 (#329) [e0fd5901](https://github.com/Edirom/WeGA-WebApp/commit/e0fd5901a9b4e41169dfe37cf40e21a5226a92b1)
* fix gndo namespace declaration [b3767f96](https://github.com/Edirom/WeGA-WebApp/commit/b3767f96bdbb2a330288bf1d025f98aa7f20e72c)
* update error function signatures [b703bb62](https://github.com/Edirom/WeGA-WebApp/commit/b703bb625305abd0fee983d6a5b03fee03d6fb5e)
* add extra line with ellipsis, closes #322 [7b168738](https://github.com/Edirom/WeGA-WebApp/commit/7b168738511d59881b97a2c0970b1d9b2d2a34de)
* reduce default max lines to 6, #322 [18be4e84](https://github.com/Edirom/WeGA-WebApp/commit/18be4e841b71909fdb07960430282c8863aca9b4)
* add MEI download modal, closes #321 [6110e293](https://github.com/Edirom/WeGA-WebApp/commit/6110e293f8d12faabd60308f38e778ae827d95f3)
* constrain max lines for kwic output #322 [eb4bc82d](https://github.com/Edirom/WeGA-WebApp/commit/eb4bc82def3f82277297840721a2088e747f4e37)
* add zenodo link to page template [e241d258](https://github.com/Edirom/WeGA-WebApp/commit/e241d25802e7f41b961f1314a174eba2894d6f9b)
* split lib_components.dir into frontend and dev libs [8debce3b](https://github.com/Edirom/WeGA-WebApp/commit/8debce3b9a419ce40c9a49eb075b39bbdb6401c3)
* add trailing new line [725cf0e0](https://github.com/Edirom/WeGA-WebApp/commit/725cf0e002abfe250596678a82297919e33c7100)
* fix styling of loading spinners [7232c4ee](https://github.com/Edirom/WeGA-WebApp/commit/7232c4eebccfd372e688e3df70d0764bce97279d)
* replace less with sass [2362b4db](https://github.com/Edirom/WeGA-WebApp/commit/2362b4db4c78bc3f4d74137c36a9306f39f8ba99)
* fix hiding of "per page" buttons if few searchresults [1a7359aa](https://github.com/Edirom/WeGA-WebApp/commit/1a7359aaa30424c6654da33d123d0fef08cc606c)
* textsource `<ul>` instead of `<ol>` [e5c0d436](https://github.com/Edirom/WeGA-WebApp/commit/e5c0d436ed38d0f7e4f6625a3d57a8e1f195270c)
* change default libs dir [3d522ff8](https://github.com/Edirom/WeGA-WebApp/commit/3d522ff80ef8a009ad3da929f9ca387e4edcb38b)
* reduce number of packaged libs by using frontend-dependencies (requires lib_components.dir to be set to "libs") [827fb766](https://github.com/Edirom/WeGA-WebApp/commit/827fb766285d427f845c02d0637edb20ac056760)
* short mode in app:printCorrespondentName (with popover) and implementation in letter context [ef7376eb](https://github.com/Edirom/WeGA-WebApp/commit/ef7376eb2f3232208ac9955192a8c0cc89be383e)
* greedynav enhancement (active hidden-links, auto hide) [5620d2b7](https://github.com/Edirom/WeGA-WebApp/commit/5620d2b7899a8a7783d23bfc4af2a124da9aef3e)
* hide pagination if not needed [a51b6783](https://github.com/Edirom/WeGA-WebApp/commit/a51b67831d6a020fcd1c28b62f9b6dc224e02a48)



## v3.5.1

This is a hot fix release for the current version 3.5.

Fixes:

* invalid swagger.json file [#319](https://github.com/Edirom/WeGA-WebApp/issues/319)
* false positives in date search [#318](https://github.com/Edirom/WeGA-WebApp/issues/318)


## v3.5.0

Main features:

* restyling/reworking of the editorial section [#212](https://github.com/Edirom/WeGA-WebApp/issues/212), [#307](https://github.com/Edirom/WeGA-WebApp/issues/307)
* various fixes regarding current eXistdb5: fix map notation, remove/replace calls to deprecated functions and modules
* add repository facet for letters and documents
* make the 'sic' version the default for transcriptions
* remove dependency on Findbuch server as hub for authority files and employ Wikidata instead [#269](https://github.com/Edirom/WeGA-WebApp/issues/269)
* add healthcheck interface [#262](https://github.com/Edirom/WeGA-WebApp/issues/262)
* (re-)implement search for dates within texts

More changes:

* updates to verbalization of tei:add and tei:subst [3244f52b](https://github.com/Edirom/WeGA-WebApp/commit/3244f52bd95557aaca70bcf3bcb6c26a93b20426)
* improve translation of abbr popover titles [59ddaf85](https://github.com/Edirom/WeGA-WebApp/commit/59ddaf8535860ed28d2128121157dbd73229cb44)
* output textConst notes from notesStmt [08511365](https://github.com/Edirom/WeGA-WebApp/commit/0851136556dede31cdadf1fc0c1687008de82356)
* enquote incipits [5f7b7e45](https://github.com/Edirom/WeGA-WebApp/commit/5f7b7e4544ef3864b8599741db3593651267ab49)
* add some redirects for Weber-Studien [a6a9a5d1](https://github.com/Edirom/WeGA-WebApp/commit/a6a9a5d1387acbe2e15cbab6a7f8987448570b8f)
* align processing of var and addenda docTypes [5032bb61](https://github.com/Edirom/WeGA-WebApp/commit/5032bb61606144edbe0483d47f7340e4e5f011d8)
* suppress processing of footnotes in lemma mode [a05bcaaa](https://github.com/Edirom/WeGA-WebApp/commit/a05bcaaa1f42f39f5bf1a3471f7e88bbda2bdf9d)
* consider `lem/@wit` when printing witness text source [4d26a476](https://github.com/Edirom/WeGA-WebApp/commit/4d26a476d8c3c17e9f22401631b5f1c1c195440c)
* enhance verbalization of substitutions [96ce3345](https://github.com/Edirom/WeGA-WebApp/commit/96ce3345f74669a94d314296b1b9420142c8c938)
* add processing of `mei:geogName` [39a6612b](https://github.com/Edirom/WeGA-WebApp/commit/39a6612b9ee8f98b0c152a6932603e6ec3831b0c)
* fix computation of note lemmata [02273c15](https://github.com/Edirom/WeGA-WebApp/commit/02273c15c70b4a3055117c97c4bb91fe565ebebb)
* fix `query:summary()` for multilingual summaries [c1191227](https://github.com/Edirom/WeGA-WebApp/commit/c119122739bd2e026fd3854c827a8dbf0a0640ed)
* remove deprecated function map:new [c4ec255b](https://github.com/Edirom/WeGA-WebApp/commit/c4ec255b90316dfc9e6dfb22cbdb421f0a743be7)
* remove deprecated function `util:serialize()` [d6e06a0d](https://github.com/Edirom/WeGA-WebApp/commit/d6e06a0dc74ca52bdbb2b1e8679f55da51432dee)
* fix outdated ':=' notation in map expressions [61f5d6cd](https://github.com/Edirom/WeGA-WebApp/commit/61f5d6cd5cdca9c4df697debb3c340ab7c5b47ca)
* prevent unintended witness output [b1dfb602](https://github.com/Edirom/WeGA-WebApp/commit/b1dfb602662e2d07b39f0ad1373cceb9d4d9f4c7)
* remove empty subtitles [a0c986a0](https://github.com/Edirom/WeGA-WebApp/commit/a0c986a0573e1cc1002e5a88815dcb2104deea6d)
* improve work subtitles [1d052a57](https://github.com/Edirom/WeGA-WebApp/commit/1d052a57351d986d7d3c2f7191d74b8927585400)
* add `rend='erased'` to processing of tei:del [a7018452](https://github.com/Edirom/WeGA-WebApp/commit/a7018452fb88fd2db0d4b04e1a0e05fe88e7078a)
* display `tei:gap` in lemmata [27295a59](https://github.com/Edirom/WeGA-WebApp/commit/27295a5944da9edf20e344f79c77be9a688372b1)
* fix duplicate output of tei:gap in apparatus [d56cc033](https://github.com/Edirom/WeGA-WebApp/commit/d56cc033bbd02f2638c4e6cf420935978aacb2a9)
* suppress empty quotation marks [dddaf52e](https://github.com/Edirom/WeGA-WebApp/commit/dddaf52e42324424e96db639f015459297a4a064)
* process quotations etc. in every mode [3777509a](https://github.com/Edirom/WeGA-WebApp/commit/3777509abf8ea5c80ef64d65883857508962b988)
* make the 'sic' version the default [08062874](https://github.com/Edirom/WeGA-WebApp/commit/08062874057e6ef47f6c75ccc441556d0f253370)
* update mode for processing of lemmas [71a8a31e](https://github.com/Edirom/WeGA-WebApp/commit/71a8a31e402816237f668f36415dea88486c5d98)
* tei_lemma styling for popover and apparatus [5612dec9](https://github.com/Edirom/WeGA-WebApp/commit/5612dec979c1d79f3d317adaf2c183f2c6c1e3c3)
* updates regarding the new enquote policy [a4816cd4](https://github.com/Edirom/WeGA-WebApp/commit/a4816cd48e00774cd822ff6ef89e4c43696a3a01)
* force named template to stick to the current mode [73bfa053](https://github.com/Edirom/WeGA-WebApp/commit/73bfa053c9155ea50b5090be438f31b1737c7711)
* fix `wega:enquote()` to cope with arbitrary input [9318e261](https://github.com/Edirom/WeGA-WebApp/commit/9318e261cccf014bb140a9d9c716bc58272e6b40)
* add localization for note titles [7b8ec2a4](https://github.com/Edirom/WeGA-WebApp/commit/7b8ec2a43a0ff7459c1c2fc8449a609e1c873b9b)
* fix for multiple IDs of the same kind [be228632](https://github.com/Edirom/WeGA-WebApp/commit/be2286325fc5a2d3e5ac7ece58a65c085d9bc413)
* pointer for revealed letters [4b23edec](https://github.com/Edirom/WeGA-WebApp/commit/4b23edeca2031128b129db422cd251e086aedfa1)
* support grabbing wikipedia articles by VIAF ID [597add6d](https://github.com/Edirom/WeGA-WebApp/commit/597add6d3b170fb0e2b193ca375c1639ba076408)
* popover title localization [beb9d58f](https://github.com/Edirom/WeGA-WebApp/commit/beb9d58fbb63ed0f41b549b726ef6cd55bbd4ba2)
* add dedicated template rule for `tei:sic` within bibliographic contexts [d2fa6c32](https://github.com/Edirom/WeGA-WebApp/commit/d2fa6c32e2fce68bece29b9a8f9a335f2dfa3eaa)
* add support for nested `tei:supplied` [a6411ce8](https://github.com/Edirom/WeGA-WebApp/commit/a6411ce8525513c383f0209bf1a0b2389fdf6260)
* refactor `mg:wikipedia-images()` [328a4b31](https://github.com/Edirom/WeGA-WebApp/commit/328a4b318e4bb3ac5198dc01f2e804c2868d8b74)
* add comment [a6e61fae](https://github.com/Edirom/WeGA-WebApp/commit/a6e61faec896dacc003349c0c6a55a5ab7c1fb55)
* adjust function call to pass namespace [3914ef3d](https://github.com/Edirom/WeGA-WebApp/commit/3914ef3d036ba93d64d507647dade80fcd9f9d1e)
* fix sort key [6ba9a024](https://github.com/Edirom/WeGA-WebApp/commit/6ba9a024dd45f68a4ec1900225efb8347160dcb6)
* replace calls to deprecated functions [5ffe9fcb](https://github.com/Edirom/WeGA-WebApp/commit/5ffe9fcbd1a8824755b40a62b91465b111dbbdee)
* remove deprecated functions and modules [51e42b84](https://github.com/Edirom/WeGA-WebApp/commit/51e42b849b23ae124659dfafc1f7a630a204cef9)
* remove imports of deprecated httpclient modul [e39a39ef](https://github.com/Edirom/WeGA-WebApp/commit/e39a39ef1c3acb93f310af571f95943bbbd414d7)
* remove imports of modul datetime [d60081cf](https://github.com/Edirom/WeGA-WebApp/commit/d60081cf0874697ba33a219002e1f23639ada103)
* elaborate processing of `tei:msName` [031e85b9](https://github.com/Edirom/WeGA-WebApp/commit/031e85b97af3e529ab6c5406eda304b97812a758)
* move opus number into preview title [554b5739](https://github.com/Edirom/WeGA-WebApp/commit/554b5739da6fb8a74c1753b748819cc3c11da642)
* change function return values from `emtpy()` to `empty-sequence()` [7ee584bb](https://github.com/Edirom/WeGA-WebApp/commit/7ee584bbc072d86c7b3056e25873fa8ca13072d3)
* add Stiftsbiblioteket i Stadsbiblioteket Linköping to facsimile whitelist [528b88ce](https://github.com/Edirom/WeGA-WebApp/commit/528b88cefe3a42f9926becc971bdd6204036943b)
* move creation of new IDs to the proper API endpoint [80c8bd22](https://github.com/Edirom/WeGA-WebApp/commit/80c8bd22dda1b4c3c05ec9fc76268cc7135c04ed)
* add `/application/status` endpoint to API [d0b099f9](https://github.com/Edirom/WeGA-WebApp/commit/d0b099f972e2ca39ab25e16539b13249bf851684)
* add support for dynamically updating swagger.json [ddcca7a9](https://github.com/Edirom/WeGA-WebApp/commit/ddcca7a9329e9971fe7fbef25a5f95acabf179f8)
* remove dependency on Findbuch server as hub for authority files [65a7ff3b](https://github.com/Edirom/WeGA-WebApp/commit/65a7ff3b8c97a4be5770eb2754d531c00e98a307)
* minor aesthetic adjustments: removed document button bg gradient, use fa icon for breadcrumb [c4f2d8dc](https://github.com/Edirom/WeGA-WebApp/commit/c4f2d8dcc6d0aba45d4ad1a8bf6957abdd9948ad)
* adjust diaries processing for new `tei:seg/@type='accounting'` [c6f11f70](https://github.com/Edirom/WeGA-WebApp/commit/c6f11f701cdc624964dc9f36867cedac2296e351)
* add extra margin between writingSessions [4492a29f](https://github.com/Edirom/WeGA-WebApp/commit/4492a29fba6ef30b5c5f0f79926b8ff96bb91da2)
* remove whitespace before gap [f2aacc91](https://github.com/Edirom/WeGA-WebApp/commit/f2aacc9104b7c6b9a1ce00c549a649c82daa4a70)
* added more recursive processing for nested `tei:choice` [7ef1f4c0](https://github.com/Edirom/WeGA-WebApp/commit/7ef1f4c0ad6f78dbbdaacc95f0527b2f1abafc22)
* add tei:eg to paragraph separators [bd3ff59b](https://github.com/Edirom/WeGA-WebApp/commit/bd3ff59b0f50e415d48466c3e6498cda81637398)
* add dedicated rule for internal refs [376fafb2](https://github.com/Edirom/WeGA-WebApp/commit/376fafb2b4cf5033a9b6a25566ac37d86a8d93cf)
* fix links to places [259ad1e4](https://github.com/Edirom/WeGA-WebApp/commit/259ad1e4e210a157d03a43bc852305c5430f7592)
* exclude largish unnecessary lib directories from xar package [74ba062d](https://github.com/Edirom/WeGA-WebApp/commit/74ba062da864b092979148db542bb86b15d8e091)
* update SMuFL fonts and refactor build [7e1dd58e](https://github.com/Edirom/WeGA-WebApp/commit/7e1dd58eaf861b7463b561c57e31d04fc7f399f2)
* update charDecl.xml [4584e2b8](https://github.com/Edirom/WeGA-WebApp/commit/4584e2b8c27a79845aff6ce5b6512b5d9a5a5bcf)



## v3.4.0

Main features:

* added JSON-LD output
* added support for external images via IIIF manifests [11cab558](https://github.com/Edirom/WeGA-WebApp/commit/11cab558bbce538e664fa0d38744a593b3264468)
* added support for "addenda & corrigenda" of the printed volumes [#240](https://github.com/Edirom/WeGA-WebApp/issues/240)
* included csLink widget [#251](https://github.com/Edirom/WeGA-WebApp/issues/251)
* added Travis integration and automated tests
* switched from Leaflet to OpenSeaDragon as image viewer 

More changes:

* fix for display of related items [1a77556d](https://github.com/Edirom/WeGA-WebApp/commit/1a77556d5a31c85b4042ee051aa217f54e0661b6)
* use CSS features for handling overflow [be68a139](https://github.com/Edirom/WeGA-WebApp/commit/be68a13958ec7b4c86c401ad78aac0d34ec42379)
* remove duplicate entries of thematic commentaries from editorial [69dce702](https://github.com/Edirom/WeGA-WebApp/commit/69dce702cb3b6bcc1a423f51ada49137e76d71a8)
* some refactoring and improvements to the grabbing of place images [f4ea4c39](https://github.com/Edirom/WeGA-WebApp/commit/f4ea4c39910d2cc168ce79f1c8a0bfe2e43f7f63)
* process tests in parallel [883e08fe](https://github.com/Edirom/WeGA-WebApp/commit/883e08fe195f9c2df6189b6249612c94eb7cade0)
* translate download modal [#250](https://github.com/Edirom/WeGA-WebApp/issues/250)
* add english localization for range slider [17f9d248](https://github.com/Edirom/WeGA-WebApp/commit/17f9d24892ead43874755febd2aa047bc748f419)
* add date slider to documents list view [#247](https://github.com/Edirom/WeGA-WebApp/issues/247)
* add (new) subtypes for documents and letters [987ba505](https://github.com/Edirom/WeGA-WebApp/commit/987ba50596322eba9c89117d88bf3ab3cc598802)
* add styling for rend=smaller [#245](https://github.com/Edirom/WeGA-WebApp/issues/245)
* fix for nested html:a in the output [38d965d8](https://github.com/Edirom/WeGA-WebApp/commit/38d965d83f049078067c110ee037b1d56fea6178)
* fix computation of cell width [31143166](https://github.com/Edirom/WeGA-WebApp/commit/31143166ef8e77c023fdb9227d1a33be2382ce69)
* improve processing of `tei:g` [82f89f04](https://github.com/Edirom/WeGA-WebApp/commit/82f89f0479649a8a43aa3fa66116791f9788b614)
* move querying of licence information to the query module [d455528a](https://github.com/Edirom/WeGA-WebApp/commit/d455528a849e3ee5408d4ef9e94956a946ad1998)
* turn tei:workName and  tei:settlement into proper html:a links [8d335b91](https://github.com/Edirom/WeGA-WebApp/commit/8d335b915bac89571950bd6e8eeab3d03f440523)
* add processing of tei:accMat [#238](https://github.com/Edirom/WeGA-WebApp/issues/238)
* switched from Bower to Yarn as our package manager



## v3.3.1

This is a bug fix release for the current version 3.3.
Especially, it re-enables the Cross-Origin Resource Sharing (CORS) for the WeGA API.

* add CORS header to various output streams, closes #231 [9e4376f6](https://github.com/Edirom/WeGA-WebApp/commit/9e4376f618a85532fde92d42227e5a2f4d0bdc09)
* add animated highlighting of historic footnotes, closes #226 [27b323da](https://github.com/Edirom/WeGA-WebApp/commit/27b323da0ee288c66a6b73e8bfb50d986a7f656e)
* remove empty title from popovers, closes #229 [a825d53e](https://github.com/Edirom/WeGA-WebApp/commit/a825d53ef6ab5564b18083225535907ed6e22b9f)
* exclude mentions within mei:revisionDesc from backlinks, closes #228 [59fb8fe0](https://github.com/Edirom/WeGA-WebApp/commit/59fb8fe0c78ce9e257d80075f29b8cea33939303)


## v3.3.0

Main features:

* added work singleView [#169](https://github.com/Edirom/WeGA-WebApp/issues/169)
* aligned the display of summary and incipt for letters, documents and writings [#223](https://github.com/Edirom/WeGA-WebApp/issues/223)
* chronology filter now listens to other facets [#146](https://github.com/Edirom/WeGA-WebApp/issues/146)

More changes:

* add regression test for works, closes [#169](https://github.com/Edirom/WeGA-WebApp/issues/169) [3b0b0855](https://github.com/Edirom/WeGA-WebApp/commit/3b0b08553c5820caca514745367b3becc19d3312)
* correct spelling of WeGA expansion [dd0d3cee](https://github.com/Edirom/WeGA-WebApp/commit/dd0d3ceee21a7fe877793b149c1d0b7fe2e00aaf)
* add works to sitemap [#169](https://github.com/Edirom/WeGA-WebApp/issues/169) [4c3b3ce0](https://github.com/Edirom/WeGA-WebApp/commit/4c3b3ce0af88f21a47bf5d66ec3caa0cef91613d)
* add works BEACON file and redirections [#169](https://github.com/Edirom/WeGA-WebApp/issues/169) [8ede6222](https://github.com/Edirom/WeGA-WebApp/commit/8ede6222417eada28dde6aef3051e2b29fb9e2df)
* consolidate processing of nameLike elements [5fd139d4](https://github.com/Edirom/WeGA-WebApp/commit/5fd139d418abbdd59729aa03dac2a63b19c5fa73)
* fix display of breadcrumb for orgs [b0a505cc](https://github.com/Edirom/WeGA-WebApp/commit/b0a505ccbecb52b32e4e2687f95572aad9939166)
* remove display of dedicatees from the basic data [e6d6cb8c](https://github.com/Edirom/WeGA-WebApp/commit/e6d6cb8c93e1565dd0020a09c60fb5288cb9c751)
* fix some wikipedia styling [483c58a6](https://github.com/Edirom/WeGA-WebApp/commit/483c58a67335e1cf36b6c6e1ae4096ae4d8df499)
* add image URL to editorial for external images, closes [#164](https://github.com/Edirom/WeGA-WebApp/issues/164) [8ae721d9](https://github.com/Edirom/WeGA-WebApp/commit/8ae721d98796244686c2047c639617468c5cf3e3)
* center floatingTexts [#194](https://github.com/Edirom/WeGA-WebApp/issues/194) [58510e01](https://github.com/Edirom/WeGA-WebApp/commit/58510e01f94e3c15d2092d948696c386b8871f2f)
* fix diaries range filter [c4f084ff](https://github.com/Edirom/WeGA-WebApp/commit/c4f084ffa33e972963ff3de4e7aac7fd7e82ce52)
* fix for empty search results, closes [#146](https://github.com/Edirom/WeGA-WebApp/issues/146) [791414bc](https://github.com/Edirom/WeGA-WebApp/commit/791414bcd90c53a7f8119410d3e827a0636ea15d)
* keep old date range when sliding [988897db](https://github.com/Edirom/WeGA-WebApp/commit/988897dbf57eb9f700b9ca78df4850d47ec78520)
* date slider responds to other filters [b41aed4c](https://github.com/Edirom/WeGA-WebApp/commit/b41aed4c76650fb61416de1f984daab0c9fc1af3)
* make "what-happened-on-this-day" dynamic [3f3832c1](https://github.com/Edirom/WeGA-WebApp/commit/3f3832c1c42ee5850a4cc6cd3a6c793c74b3a4fc)
* fix computed display of forename-surname, closes [#225](https://github.com/Edirom/WeGA-WebApp/issues/225) [7d018234](https://github.com/Edirom/WeGA-WebApp/commit/7d01823476426e7c0cb608e4c24b9e0121073efc)
* fix display of tei:rs in tei:correspAction [c11ec985](https://github.com/Edirom/WeGA-WebApp/commit/c11ec98586cb7fc89399fc3501bf90287f35ad3c)
* summary takes precedence for revealed note [30198533](https://github.com/Edirom/WeGA-WebApp/commit/3019853317002666a53cae98fd23a31a6a17402f)
* fix for new(?) respStmt location, fixes [#222](https://github.com/Edirom/WeGA-WebApp/issues/222) [64841559](https://github.com/Edirom/WeGA-WebApp/commit/6484155945e2443ddba907bb415e3fa89e3239f2)
* some more ordering: drafts to come first [f4842d05](https://github.com/Edirom/WeGA-WebApp/commit/f4842d051697538a5e75407ca0650bab7d76d393)
* added support for correspondence subcategory 'dedication' [f3c4c32d](https://github.com/Edirom/WeGA-WebApp/commit/f3c4c32df2a27cf1cc47c6318e47513ae6d58492)
* fixed the display of names in the context box [#220](https://github.com/Edirom/WeGA-WebApp/issues/220) [34760cde](https://github.com/Edirom/WeGA-WebApp/commit/34760cdeb546a2774f552bce366d5b24183fbd64)
* fix: lang:get-language-string() may return the empty string [0efe1ea4](https://github.com/Edirom/WeGA-WebApp/commit/0efe1ea474ca363f4363ee537b6d0e1c68775e21)
* added translation for related documents in context box [eb0d2057](https://github.com/Edirom/WeGA-WebApp/commit/eb0d2057116f5d024811bcf1c4439e54186b0bc5)
* preventing log entries for 'indices' and 'home' [7c3e49ad](https://github.com/Edirom/WeGA-WebApp/commit/7c3e49ad280bd7e67aaaaf8ffd0a5b52624a9967)
* promoting creation date, closes [#219](https://github.com/Edirom/WeGA-WebApp/issues/219) [fa20cf76](https://github.com/Edirom/WeGA-WebApp/commit/fa20cf76aad8b48342f05105fd57c3abab1859bf)
* changed normalized date to latest possible date, closes [#218](https://github.com/Edirom/WeGA-WebApp/issues/218) [08e36357](https://github.com/Edirom/WeGA-WebApp/commit/08e36357d33df80be89bfe5abb5ff5559fc04a93)
* fixed the 'undated' filter [c686d3df](https://github.com/Edirom/WeGA-WebApp/commit/c686d3dfbde4c0fcef583fd00c52173e5e87c1cb)
* added UUID to `bibl/@source` and references to it [9162354a](https://github.com/Edirom/WeGA-WebApp/commit/9162354a587e78d69c29d2230d9289abd6dcedff)
* some fixes to the cmif export [338f3d0e](https://github.com/Edirom/WeGA-WebApp/commit/338f3d0e97419a35d7d4f3fef1c1599e25169708)
* currently not upgrading to version 5 [ed31b8c2](https://github.com/Edirom/WeGA-WebApp/commit/ed31b8c2116d9265edaf1766ab8c01085b8db395)
* more robustness for linking functions [9b0f5e32](https://github.com/Edirom/WeGA-WebApp/commit/9b0f5e32b01fdc2e1e28ecde029fba4fa4133a59)
* setting the variable `$config:data-collection-path` via options file. [b06dec5a](https://github.com/Edirom/WeGA-WebApp/commit/b06dec5a584a4f44f400d771128a3d2063997810)
* fixes toc when no `@xml:lang` is present [0ba1cd9e](https://github.com/Edirom/WeGA-WebApp/commit/0ba1cd9e11bafc88408052d96ade603aeb362732)
* added preview popovers for work relators [50deaa71](https://github.com/Edirom/WeGA-WebApp/commit/50deaa71dd2ff071b9784f21cae815bb1e70a7c2)
* reduced set of contributors to distinct values [7ba890f2](https://github.com/Edirom/WeGA-WebApp/commit/7ba890f2104e60a2df01d480609cd030f06df405)
* adding totalRecordCount to HTTP response headers for the API [14c78410](https://github.com/Edirom/WeGA-WebApp/commit/14c78410f0bc816eaa9cecef8afb883ec3d37cda)
* Update app.xqm [ca3bc152](https://github.com/Edirom/WeGA-WebApp/commit/ca3bc152a05d3befc94976ace825179444925a75)
* added Dockerfile for testing [c3bf8114](https://github.com/Edirom/WeGA-WebApp/commit/c3bf81146163be13ba504aa3783fb19ead9b2297)
* made `app:word-of-the-day()` more robust when failing to fetch letters [1e582c2e](https://github.com/Edirom/WeGA-WebApp/commit/1e582c2e5381e53c84588e9671e1bd1af4468c04)
* suppress external calls for empty filenames [67a71088](https://github.com/Edirom/WeGA-WebApp/commit/67a710882d46e7a0a036d602815099866dec3292)



## v3.2.1

This is a hot fix release for the current 3.2 version which fixes some issues with the NativeStructuralIndexWorker.java and addresses some Saxon warnings.

* transform work titles with a combination of TEI and MEI templates [6a50f404](https://github.com/Edirom/WeGA-WebApp/commit/6a50f404d16af42a1dd4699a68f456b5d8dfc88d)
* some replacements of `ancestor` with `ancestor-or-self` to avoid errors in the logs; error message was: "ERROR (NativeStructuralIndexWorker.java
[findAncestorsByTagName]:256) - Error while searching structural index:
null" [8f442a38](https://github.com/Edirom/WeGA-WebApp/commit/8f442a38cce90166864ff79d44998f181f7b6ddf) and  [1117f3f8](https://github.com/Edirom/WeGA-WebApp/commit/1117f3f80d7c834d7134ab8e308d078fda702e76)
* small css fix for popover, closes #214 [048a68a3](https://github.com/Edirom/WeGA-WebApp/commit/048a68a3a044d192e14c097187dd0de030c49388)


## v3.2.0

Main features:

* added places single and list view
* added more export formats: now supporting tei_all, tei_simplePrint, and plain text
* added related documents to the context box ([#208](https://github.com/Edirom/WeGA-WebApp/issues/208))
* moved various functions to the new [`WeGA-WebApp-lib` project](https://github.com/Edirom/WeGA-WebApp-lib). 
    This is an attempt to make these functions reusable by other projects 
* modified post-install trigger to set WeGA-WebApp preferences depending on environment variables

More changes:

* small fixes for grabbing resources by VIAF ID [13472ffd](https://github.com/Edirom/WeGA-WebApp/commit/13472ffd104eb35f9591e25fa5649a2b05cbf328)
* added filter function for var documents [7a0eba59](https://github.com/Edirom/WeGA-WebApp/commit/7a0eba595f29176b1ca93bb3aa07868591625f0d)
* added regression test for places [64e5da9d](https://github.com/Edirom/WeGA-WebApp/commit/64e5da9d8b7a8af3235e7f58f451fb3de5eb23e1)
* display damages and supplied within measures, closes #155 [6e9b6ab8](https://github.com/Edirom/WeGA-WebApp/commit/6e9b6ab81279a976e1b8866422052c118e684117)
* fixed breadcrumb for authors without key, closes #178 [ad2ec16c](https://github.com/Edirom/WeGA-WebApp/commit/ad2ec16c306aa7b9ab2cf9214b28949304f41bc9)
* fixed generation of duplicate ids [ed277dcd](https://github.com/Edirom/WeGA-WebApp/commit/ed277dcdd8d35ed2637725e0f74126609b5b4617)
* special treatment for `tei:p` in context of `tei:lg` [ee5e61b1](https://github.com/Edirom/WeGA-WebApp/commit/ee5e61b1c4bac93f151318e70f4d187c6c12a09d)
* special treatment for `tei:p` in context of `tei:rdg` [1ffda051](https://github.com/Edirom/WeGA-WebApp/commit/1ffda05159c336d0a30ee5d15b78835905d9307b)
* try to avoid overflowing lines, fixes #205 [eda20c27](https://github.com/Edirom/WeGA-WebApp/commit/eda20c27fcfdf5774b555251062bd0e03a8b3e40)
* adding display of volume no. for monographs, closes #210 [31d437ef](https://github.com/Edirom/WeGA-WebApp/commit/31d437ef5841b27d8abcf5847022fdd35ff60fd1)
* forcing journalTitles to be rendered in italics [901e4b4f](https://github.com/Edirom/WeGA-WebApp/commit/901e4b4f871bc7a312e809a20cc6daa6acee67fe)
* fixed an issue with duplicated results and consolidated filter-by-date function [9f5b6ae8](https://github.com/Edirom/WeGA-WebApp/commit/9f5b6ae845a53a79f9b6ba757cdd0a12926f42c9)
* added processing of unit=leaf in bibliographic references [ad7c0863](https://github.com/Edirom/WeGA-WebApp/commit/ad7c0863e6eab09f91ff2d0d25b60f16cab61dd6)
* setting WebApp options by reading env variables during installation, closes #187 [0cc0342c](https://github.com/Edirom/WeGA-WebApp/commit/0cc0342c498071fb4dcf89c1b0262326bea39ffb)
* removing restxq trigger on installation [cc57a67a](https://github.com/Edirom/WeGA-WebApp/commit/cc57a67a62873c657ac967a2cd9dc55a6b02509b)
* reordered external resources on person page, closes #211 [af9fa658](https://github.com/Edirom/WeGA-WebApp/commit/af9fa658f3bc565e0a7a21d7e0e88ec42fa67b0b)
* added related (letter) items in context box #208 [6b9aa06d](https://github.com/Edirom/WeGA-WebApp/commit/6b9aa06d5ea7a08ceb285b6c7021508a836cde0e)
* moved the caching of the collections to the shared library module [fbcb0cfc](https://github.com/Edirom/WeGA-WebApp/commit/fbcb0cfc232112343d44ba47142a1f8ec39281d2)
* moved `core:order-by-cert()` to the shared module [ab09294e](https://github.com/Edirom/WeGA-WebApp/commit/ab09294efadc2799f18bd86c2c8983e1a27b4eaf)
* added a modal for download options #149 [29b5902e](https://github.com/Edirom/WeGA-WebApp/commit/29b5902e691232c0b440a7564525fc78e78456ef)
* fixed a bug with multiple sameAs relations pointing at the GND [8db377cb](https://github.com/Edirom/WeGA-WebApp/commit/8db377cb0b38457e97110dd4933ebb0a3c4be09e)
* removed core:change-namespace() in favour of functx:change-element-ns-deep() [f663b36a](https://github.com/Edirom/WeGA-WebApp/commit/f663b36abdeb716ec1d1f74c5837c52455274e85)
* deleting modules that have been moved to WeGA-WebApp-lib [83c2cb0e](https://github.com/Edirom/WeGA-WebApp/commit/83c2cb0e25ca66ebe93e1b8886649d491e01f7eb)
* moved some functions to new WeGA-WebApp-lib [f85068fa](https://github.com/Edirom/WeGA-WebApp/commit/f85068fae7c537bf3da04068ad58e8e0e06a52be)
* adjustments for new keys on settlement [d89882c2](https://github.com/Edirom/WeGA-WebApp/commit/d89882c2bc3b060c008a7385a134ae94ee98778b)
* included xsl and xml files from the lib folder [cc243726](https://github.com/Edirom/WeGA-WebApp/commit/cc2437262bda5ec27ba29c24b1264481a94c1316)
* manual entries in `tei:correspContext` now override computed, closes #199 [6b1d13ce](https://github.com/Edirom/WeGA-WebApp/commit/6b1d13ce7fc69c3bbc689416bfe4e75b0e3fd09e)
* improved display of original footnotes, closes #156 [e53e2f5f](https://github.com/Edirom/WeGA-WebApp/commit/e53e2f5fa3fe959c4e1b19b82580ab134960a56b)
* updated XSL transformation to current deutsche-biographie HTML [768ada05](https://github.com/Edirom/WeGA-WebApp/commit/768ada056b1304d8489ed07805a923d0f6958242)
* added day of week to constructed letter heads [787d923c](https://github.com/Edirom/WeGA-WebApp/commit/787d923c997de17ff898e0940b7cec4cd5d3cfff)
* moved date range search into `wdt` module (step 2) [65e46af5](https://github.com/Edirom/WeGA-WebApp/commit/65e46af5afc012e70146b7e214abe571729e88e3)
* providing filter for date range in api (step 1) [292ead5f](https://github.com/Edirom/WeGA-WebApp/commit/292ead5fe107e01d8ee534feafc7aea58d5b400e)
* reworked various functions to remove dependencies for module `date` [e73f80fc](https://github.com/Edirom/WeGA-WebApp/commit/e73f80fcf08131b8960b513114a6d1fba1b78de6)
* added `tei:ab/@where` to backlinks [0cb57ee9](https://github.com/Edirom/WeGA-WebApp/commit/0cb57ee96123ca7ea6a70fd58b8e88ed7f092dfd)
* only process child elements (no other (whitespace) nodes) of `tei:subst` when outputting plain text [a9925f64](https://github.com/Edirom/WeGA-WebApp/commit/a9925f644a5f8d1443c71ab4f3fc7fa3649521f9)
* adding Julian date information, closes #185 [9ee0931c](https://github.com/Edirom/WeGA-WebApp/commit/9ee0931c97cb886327df6698059819eb0ab7f31a)
* adding a facet for revealed letters, closes #177 [5f31f2dd](https://github.com/Edirom/WeGA-WebApp/commit/5f31f2dd919501353380a95ba376434ab0af506b)
* transforming nested markup in portrait captions, e.g. tei:ref in A001018 [ad00d0ee](https://github.com/Edirom/WeGA-WebApp/commit/ad00d0ee9f4321ebde45c95e2429bd730ed550a0)
* clean up and new TOC for wikipedia [2604da37](https://github.com/Edirom/WeGA-WebApp/commit/2604da375a0dd69138d76dba7f1977a4e44c9eb2)
* added works to backlinks, closes #198 [aab3ed53](https://github.com/Edirom/WeGA-WebApp/commit/aab3ed53e66196e359477bb805143c14a9e0b7e5)
* added support for `tei:msFrag` and `tei:altIdentifier` [7a40020c](https://github.com/Edirom/WeGA-WebApp/commit/7a40020cb5ba082465888951a0e2762f446c7fa8)
* fixed numbering for ordered lists, closes #200 [34ecd9eb](https://github.com/Edirom/WeGA-WebApp/commit/34ecd9eb3009b2eb449d04d0dad06a71b0d36104)
* reading $api:max-limit from swagger.conf [315f8e4b](https://github.com/Edirom/WeGA-WebApp/commit/315f8e4b3b6136796af0b8a7703977f3c2ba5a22)
* Prevent the grabbing of external resources from web crawlers [b8a1f260](https://github.com/Edirom/WeGA-WebApp/commit/b8a1f2604ee7fb6c38221bd0c6257bd62643cd2b)
* added search in notes to writings [a7ec75f4](https://github.com/Edirom/WeGA-WebApp/commit/a7ec75f403623f2a444554eab4f91ff56a52c205)
* added search within notes for documents [ddad7119](https://github.com/Edirom/WeGA-WebApp/commit/ddad7119f556d9af68bce0801d5b6dec1acfa8dc)
* added display of figures for news [4d733840](https://github.com/Edirom/WeGA-WebApp/commit/4d7338400ac08c6c4324389729622fc4f1830640)


## v3.1.0

Main features:

* reworked popover-previews: we integrated a carousel into the bootstrap popovers so now we can have multiple previews in one popover; see e.g. "Liebichs" in [https://weber-gesamtausgabe.de/en/A062301](https://weber-gesamtausgabe.de/en/A062301)
* diacritic-insensitive search: we changed to the lucene NoDiacriticsStandardAnalyzer (see [Filtering accents from Lucene index in eXist 2.0](http://exist.2174344.n4.nabble.com/Filtering-accents-from-Lucene-index-in-eXist-2-0-td4659845.html#a4660022)) and added extra mappings for historic orthography, e.g. "Carl/Karl" or "Feyer/Feier" 
* added selection of entries per page for list views ([issue #37](https://github.com/Edirom/WeGA-WebApp/issues/37)) 
* added a line wrap toggle for XML previews ([issue #171](https://github.com/Edirom/WeGA-WebApp/issues/171)) 
* adding version information to downloaded files 

More changes:

* added display of `tei:creation` on documents [6d9f316](https://github.com/Edirom/WeGA-WebApp/commit/6d9f3162f143047d852aa1c6cbdcb54f784996e9)
* new docTypes for the API [957d590](https://github.com/Edirom/WeGA-WebApp/commit/957d590222b490c43f1c2b534ed9f2d5da2eadab)
* improved the DNB tab [da269f7](https://github.com/Edirom/WeGA-WebApp/commit/da269f710c933838d99ad93c4dadb4cac6201833)
* added new category "concert_announcements" to writings class [a871f89](https://github.com/Edirom/WeGA-WebApp/commit/a871f893c9b550e8c072b310b2a257368d4c8247)
* added docTypeSubClass facet to writings listView [bb30813](https://github.com/Edirom/WeGA-WebApp/commit/bb308139b3ae4f1f3403e4f54de0ef8a9534da12)
* Adding author information to documents preview [ea1c281](https://github.com/Edirom/WeGA-WebApp/commit/ea1c2817afdbbe98617628f795e700b7fa383a2c)
* changed to chronological ordering for documents. closes #191 [312f6f7](https://github.com/Edirom/WeGA-WebApp/commit/312f6f7768ca5ed820fec891e7e3eafa50919c76)
* added shortcuts to documents to navigation and frontpage [a224f31](https://github.com/Edirom/WeGA-WebApp/commit/a224f31ff992bafd68ad63791afc8b2ec9fea51f)
* added HTTP header for Connection=Close to the eXist native httpclient [c35989c](https://github.com/Edirom/WeGA-WebApp/commit/c35989c0d6824321de68d3536899e4b5e120deb4)
* added a set-option() function, #187 [be06f80](https://github.com/Edirom/WeGA-WebApp/commit/be06f801fcaacfc0e8a3730f8f2bf1ebcf7c17fc)
* fix for scrambled person tabs display, closes #159 [ffff477](https://github.com/Edirom/WeGA-WebApp/commit/ffff477dd3f99d91ac48d99bce55437ce470c43f)
* make the first tab "wegaText" active by default [74fa6e4](https://github.com/Edirom/WeGA-WebApp/commit/74fa6e455fd059fb649f84b152dbd103b16ccf72)
* added filter facet for document type and status, closes #182 [74384c0](https://github.com/Edirom/WeGA-WebApp/commit/74384c02ff3699549e545fd4074844bc2c48c5e8)
* text alignment of dateline should be inherited from closer [ee6c0d2](https://github.com/Edirom/WeGA-WebApp/commit/ee6c0d25dc6d8564628d87e4cffa43b152619802)
* searching `var` for backlinks, closes #180 [3f6aeb7](https://github.com/Edirom/WeGA-WebApp/commit/3f6aeb7e9755668b70471f3f0eab614b1b766323)
* adding var to searched docTypes, closes #166 [9a89b2a](https://github.com/Edirom/WeGA-WebApp/commit/9a89b2af2b3865473d633dbf70d72ce074ceb455)
* more robustness for REST requests when working without sessions [42b2b5e](https://github.com/Edirom/WeGA-WebApp/commit/42b2b5e3818fecb607f73146b328fd6f563f3b51)
* fixed URL translations [86aac20](https://github.com/Edirom/WeGA-WebApp/commit/86aac20430466630c33ab5f131ff869f97209945)
* better processing of `tei:bibl` in source descriptions [43472fe](https://github.com/Edirom/WeGA-WebApp/commit/43472fe30c27498ccf5e696b2466e1f59254f25f)
* some styling fixes for portraits, closes #158 [38e5ef2](https://github.com/Edirom/WeGA-WebApp/commit/38e5ef2189b253a25da1da6c22d87e41f6999c38)
* display notes for biblStructs in source descriptions, closes #11 [6f84c95](https://github.com/Edirom/WeGA-WebApp/commit/6f84c9575aa8e2339a23a806fe1731cfca80d620)
* language of datePicker widget now picks up the app language, closes #99 [7d6efc3](https://github.com/Edirom/WeGA-WebApp/commit/7d6efc38364511c19a5839633c7c7334cd7fedae)
* processing `@cert` on forenames, closes #29 [dc4b34f](https://github.com/Edirom/WeGA-WebApp/commit/dc4b34fcf0fb9f2804fc9327a9ce4ec9832069e9)
* exclude abbreviated forenames from facets [ed1e683](https://github.com/Edirom/WeGA-WebApp/commit/ed1e68359057690e36af87693172f9a0e7fc07bc)
* updated writings creation/filter [9ebe1a1](https://github.com/Edirom/WeGA-WebApp/commit/9ebe1a14f158e7c7acddb0eef84697fa6755e33b)
* moving notes of type=textConst to section "Text Constitution" [0d53fe7](https://github.com/Edirom/WeGA-WebApp/commit/0d53fe7af785ef7e8c201438618d49c13db133f3)
* fixed some styling issues and added display of jubilees on start page, closes #46 [b546023](https://github.com/Edirom/WeGA-WebApp/commit/b546023136fda6d83444016deb761cf56123660f)
* merging thematic commentaries with regular notes [9673c0f](https://github.com/Edirom/WeGA-WebApp/commit/9673c0f33ce270d168efd926577ec93a13e266ca)
* new surnames and forenames filter for persons, closes #144 [e6db1ca](https://github.com/Edirom/WeGA-WebApp/commit/e6db1caa61f21f441331aa0718c4d0b9dbf45219)
* some updates and fixes to Wikipedia pages, closes #19 [170c3d6](https://github.com/Edirom/WeGA-WebApp/commit/170c3d6e14d717cc160bb0a6c5843db181d49648)
* fixed numbering of sections, closes #168 [24bc303](https://github.com/Edirom/WeGA-WebApp/commit/24bc30348ebbc926cf6aad20727c5b9cbdfa8f30)
* added function wega-util:strip-diacritics() [264883a](https://github.com/Edirom/WeGA-WebApp/commit/264883a91796d5a9a42c045d0033236351bf71e1)
* fixed sorting of persons and personsPlus collection [9c76bd4](https://github.com/Edirom/WeGA-WebApp/commit/9c76bd47ef11f2d667b8d8d25fb72983ab0e9af8)
* fixed some issues with display of birth and death [191c9ad](https://github.com/Edirom/WeGA-WebApp/commit/191c9ad15c61a17b4edb5ab1e838b264f5942240)
* suppressing list of persons and works for unapproved diary years, fixes #173 [a5e1094](https://github.com/Edirom/WeGA-WebApp/commit/a5e1094bda38014d0efdb7299fec939059e31501)
* suppressed portraits only effect Wikipedia images, fixes #161 [223eaca](https://github.com/Edirom/WeGA-WebApp/commit/223eaca958c6df56f1134fdd09cdda392291ba08)
* Display original search string, fixes #172 [d40146a](https://github.com/Edirom/WeGA-WebApp/commit/d40146af33fa43232c1c5bf0df7fa1b34a1fabad)
* fixed usage of map wildcard lookups [b65682c](https://github.com/Edirom/WeGA-WebApp/commit/b65682ccffbcba54b1e8c623028675c3709088d0)



## v3.0.1

Bug fix release

* fixed a newly introduced error in the attribute name [f5871fa](https://github.com/Edirom/WeGA-WebApp/commit/f5871fa352b3be77b0ccd2e50232fd7ee136c0d3)
* updates to page break titles [28d2dca](https://github.com/Edirom/WeGA-WebApp/commit/28d2dcabc49a04a7fa4f85b53a37f81e4f63be06)
* reading API base from Swagger config [789747c](https://github.com/Edirom/WeGA-WebApp/commit/789747cfac6b584548e92ca82be37820519a2f88)
* some prose additions to page breaks [f37ff64](https://github.com/Edirom/WeGA-WebApp/commit/f37ff64363ddbc43338b85f925cce37782593bd0)
* added Prague to whitelist [e8d61e7](https://github.com/Edirom/WeGA-WebApp/commit/e8d61e7a593702d8491b15da22c36e920984f0f0)
* added tei:note to xsl:preserve-space (once more) [7a18e64](https://github.com/Edirom/WeGA-WebApp/commit/7a18e646a2abf7d076e06771b491912bebcf036b)
* only set data-url attribute when there is a facsimile [0c6b631](https://github.com/Edirom/WeGA-WebApp/commit/0c6b631d4507057d253a317d933f17944b8a56f9)
* more verbose output for page and column breaks [3cbbb21](https://github.com/Edirom/WeGA-WebApp/commit/3cbbb2112e096096ce933c23f47365791fe5f199)
* more responsiveness for images [7354c4d](https://github.com/Edirom/WeGA-WebApp/commit/7354c4df8de3dd265fc044cff1c14f5a15ea8516)
* adding organizations to sidebar filters, fixes #167 [2f10b46](https://github.com/Edirom/WeGA-WebApp/commit/2f10b460e298beee6739f95d882bb57d0a14b737)
* hide docType filter on index page, closes #143 [93acb77](https://github.com/Edirom/WeGA-WebApp/commit/93acb7778f7d84b155b21a54a9af9b020829aff2)
* fixes for processing of tei:rs, closes #162 [62c873e](https://github.com/Edirom/WeGA-WebApp/commit/62c873eada38b9c06546597d0e792e3bd2a18ec8)
* fixes for processing of settlements, closes #163 [d8e0046](https://github.com/Edirom/WeGA-WebApp/commit/d8e0046a28327559b7e545e237d09dae6ddad632)
* making the heading level for footnotes section dynamic [0119945](https://github.com/Edirom/WeGA-WebApp/commit/0119945626365a4f78d5f546df2137fcaf6c7552)
* added language parameter to facets, fixes #165 [4827679](https://github.com/Edirom/WeGA-WebApp/commit/4827679a30351481b71c1eede987767c41a828da)
* changing from `biblScope/@type` to `@unit` [9c5b3d0](https://github.com/Edirom/WeGA-WebApp/commit/9c5b3d018e46b8bb3769ad90b937211f1131aa2a)
* added processing of wega-prefixed URLs [f0cc143](https://github.com/Edirom/WeGA-WebApp/commit/f0cc1433fbbbf4fce6df23e68570079a2b9d621c)
* preserving space for quote elements in transformations [a70305e](https://github.com/Edirom/WeGA-WebApp/commit/a70305eb79eca429be41f482476dea7248edb963)
* add fffi-db alias [49dfd7f](https://github.com/Edirom/WeGA-WebApp/commit/49dfd7f30522781fdd74169eedb6995ec68fb269)
* reducing file size of the xar package [0f7a346](https://github.com/Edirom/WeGA-WebApp/commit/0f7a3460f4debba7e4175cb89139bf278581fcad)
* fix for duplicate wikipedia entries in PND beacon [c2594e6](https://github.com/Edirom/WeGA-WebApp/commit/c2594e697b7eb9ec172806e850f36a2c166ed99a)
* added HTML title and description for error page [620b87d](https://github.com/Edirom/WeGA-WebApp/commit/620b87dc8e2b2e51c57302e9869c64e65b461c24)


## v3.0.0

Main features:

* support for new entities _documents_, _organizations_, and _thematicCommentaries_
* a new RESTful Swagger OpenAPI: https://weber-gesamtausgabe.de/api/v1/
* backlinks for all document types
* added the _wdt_ (wega document types) module to define objects (maps) and respective methods in an object oriented manner
* added regression tests and HTML validity checks to ANT build file

More changes:

* added hreflang attributes, closes [#121](https://github.com/Edirom/WeGA-WebApp/issues/121), [#122](https://github.com/Edirom/WeGA-WebApp/issues/122) [17315e7](https://github.com/Edirom/WeGA-WebApp/commit/17315e737916df3ec6d1d9eb96fefe72824a0a09)
* removing `www` from the canonical URL [0bc84ff](https://github.com/Edirom/WeGA-WebApp/commit/0bc84ffe7c74cd1ee2763db77436f8c958ab8a3c)
* forked bootstrap-remote-data; now using my own [fb29be5](https://github.com/Edirom/WeGA-WebApp/commit/fb29be5037e4db0da45a4d23f14b059e062a0ea4)
* fix popovers on touch devices, closes [#139](https://github.com/Edirom/WeGA-WebApp/issues/139) [7be0c14](https://github.com/Edirom/WeGA-WebApp/commit/7be0c1463b9f6cbc2a56ed986b1649df3cd2d493)
* added support for collapsible tables [a51b653](https://github.com/Edirom/WeGA-WebApp/commit/a51b653dd6e38b02c2bb27781ad94d63f84427a8)
* added processing of wega:ID format URIs on tei:ref [3521ec7](https://github.com/Edirom/WeGA-WebApp/commit/3521ec779205492896576c9c786a6571e9121510)
* added portraits from Münchner Stadtmuseum, closes [#152](https://github.com/Edirom/WeGA-WebApp/issues/152) [9693d3f](https://github.com/Edirom/WeGA-WebApp/commit/9693d3fdc4c8e4f976df8b9c263f777e53c513b4)
* implemented query for gndo:professionOrOccupation, closes [#117](https://github.com/Edirom/WeGA-WebApp/issues/117) [e7382d4](https://github.com/Edirom/WeGA-WebApp/commit/e7382d4b6d0eb34533d202e3dc51c0790e110574)
* more effort on typographic quotes [b54078b](https://github.com/Edirom/WeGA-WebApp/commit/b54078b3d7904e1c0995a442ce507e7e8ed10827)
* boosting date search [1c155e6](https://github.com/Edirom/WeGA-WebApp/commit/1c155e63998416f3855fab088a28dff2c7d47a16)
* fixed display of correspondents without key attribute [b220e49](https://github.com/Edirom/WeGA-WebApp/commit/b220e4928cd73bb0abdfdfd8b531e7f68d81ba91)
* preview-title now in analogy to document-title [4f32946](https://github.com/Edirom/WeGA-WebApp/commit/4f3294662a1ea0aa683b5b764d186f4b111ab091)
* directing readers to the editorial for non-existing transcriptions, closes [#151](https://github.com/Edirom/WeGA-WebApp/issues/151) [7f5187e](https://github.com/Edirom/WeGA-WebApp/commit/7f5187ede6bde64272c7afa6305be8ecad050dfe)
* added display of page range to monographs [7cb33fc](https://github.com/Edirom/WeGA-WebApp/commit/7cb33fc1eba9231a84bfe18c97ad7c1dbfeee109)
* fixing navbar for iOS devices, closes [#138](https://github.com/Edirom/WeGA-WebApp/issues/138) [6b1d716](https://github.com/Edirom/WeGA-WebApp/commit/6b1d71615e3c51fc037811383166c4ee119a372d)
* some refactoring of tei:closer processing, fixes [#137](https://github.com/Edirom/WeGA-WebApp/issues/137) [aa3e7b9](https://github.com/Edirom/WeGA-WebApp/commit/aa3e7b97886c67683651ed38977202b3aec07b57)
* html fixes: added tei:app to list of linkableElements [2ab9803](https://github.com/Edirom/WeGA-WebApp/commit/2ab9803b0be2ffca04f78dc5c3ebf33520bfa5cc)
* html fixes: added template for tei:ab [a490807](https://github.com/Edirom/WeGA-WebApp/commit/a490807e8b6e5f22bd061400f0dc425302e9e8db)
* more sophisticated processing of paragraphs, fixes [#136](https://github.com/Edirom/WeGA-WebApp/issues/136) [a35cd21](https://github.com/Edirom/WeGA-WebApp/commit/a35cd21d3147bad0eb87b9c30a8417cd9fb26d7c)
* html fixes: moved ref attribute to a, see 77085eb73d7bbfbc64864fd5c847814773ca1a66 [492d70b](https://github.com/Edirom/WeGA-WebApp/commit/492d70b678d913ccc35756a6f448fa996e7a6a46)
* html fixes: missing alt tag for images [e67f85b](https://github.com/Edirom/WeGA-WebApp/commit/e67f85bfddfe6c561c6a11a69b9d131f0511e544)
* rewrote computation of correspondence context, fixes [#125](https://github.com/Edirom/WeGA-WebApp/issues/125) [6b6b36c](https://github.com/Edirom/WeGA-WebApp/commit/6b6b36cacfe3e10ff85084238682ae39d3057b2a)
* added processing of tei:egXML elements [d7bcdff](https://github.com/Edirom/WeGA-WebApp/commit/d7bcdff9d42f9b9efd486c9492f92d1d9950d475)
* html fixes: create plain text lemmas and prevent duplicate ids in apparatus entries [c18b08d](https://github.com/Edirom/WeGA-WebApp/commit/c18b08da6b1e9639abd5fbbd27fa10baa05e0404)
* html fixes: headings within tei:lg are turned into spans [5b6f0ca](https://github.com/Edirom/WeGA-WebApp/commit/5b6f0cabafff97797a893c7d21f34707e69b717f)
* updated expected results [2c5bab9](https://github.com/Edirom/WeGA-WebApp/commit/2c5bab995acf987f5b51cf492883513d407a3d3a)
* html fixes: new notation for Dublin Core tags, closes [#127](https://github.com/Edirom/WeGA-WebApp/issues/127) [d2d94a0](https://github.com/Edirom/WeGA-WebApp/commit/d2d94a07cb3b5c32c4807652f8f112369313eac9)
* html fixes: more alt tags for images [7a98dd4](https://github.com/Edirom/WeGA-WebApp/commit/7a98dd49dd90ea3ebd06bf844ce34c49ad3f968e)
* html fixes: escaping of invalid characters in URLs [23c54d0](https://github.com/Edirom/WeGA-WebApp/commit/23c54d0755efdcc8f7f5b93db10b65739a9597e7)
* html fixes: moved caption one level up [4bca43f](https://github.com/Edirom/WeGA-WebApp/commit/4bca43f1385d650dbe675e437169d03c24fc23f6)
* html fixes: breaks within lists are turned into list items [738f450](https://github.com/Edirom/WeGA-WebApp/commit/738f4502c1d0018526bfc84d3d2a2aa7e570a8f1)
* html fixes: added alt tag for images [c01578e](https://github.com/Edirom/WeGA-WebApp/commit/c01578edb85f38525f9753e98c6d8a3a26153a31)
* html fixes: moved ref attribute to a [77085eb](https://github.com/Edirom/WeGA-WebApp/commit/77085eb73d7bbfbc64864fd5c847814773ca1a66)
* fixed toggling of highlighted spans, closes [#108](https://github.com/Edirom/WeGA-WebApp/issues/108) [e5f10c8](https://github.com/Edirom/WeGA-WebApp/commit/e5f10c8277a1def9bbbbe273e34a52657fa02dde)
* removed W3C validator logo [b8233af](https://github.com/Edirom/WeGA-WebApp/commit/b8233af01b544b69676d78d8d5dc0220d9e83b49)
* truncating HTML descriptions at 150 chars [289ab71](https://github.com/Edirom/WeGA-WebApp/commit/289ab717cfc0015ba94a41d7e40f0f88fac53d5a)
* added processing of relatedItem, closes [#131](https://github.com/Edirom/WeGA-WebApp/issues/131) [b08b964](https://github.com/Edirom/WeGA-WebApp/commit/b08b964aabf4d93a3bfb8cdd25e9ee8879347187)
* Added description of msDesc taxonomy to output: draft, copy, etc. [dc60f85](https://github.com/Edirom/WeGA-WebApp/commit/dc60f85b294268c85856b018afc2b720fe2131f0)
* added new facet for sex and orgs, closes [#119](https://github.com/Edirom/WeGA-WebApp/issues/119) [f0c4fa4](https://github.com/Edirom/WeGA-WebApp/commit/f0c4fa41d99be44672e6060913ae841b1c84da30)
* fixed redirection of deprecated IDs for MEI documents [e94348a](https://github.com/Edirom/WeGA-WebApp/commit/e94348a61b450c49c5ecaf3bd48b86486d8a9219)
* added tab for Neue Deutsche Biographie, closes [#40](https://github.com/Edirom/WeGA-WebApp/issues/40) [12a4745](https://github.com/Edirom/WeGA-WebApp/commit/12a47455d58af6c5d132288cffc724bd64c894b7)
* updated date picker to v1.12.1 [e24b7f1](https://github.com/Edirom/WeGA-WebApp/commit/e24b7f1a63c31037c764af745541b2546495ce89)
* changed FitText.js location for bower [dee45c0](https://github.com/Edirom/WeGA-WebApp/commit/dee45c07016e4b9592c73ff2152eff0fa8a75692)
* now looking in infobox for images, closes [#124](https://github.com/Edirom/WeGA-WebApp/issues/124) [6925f4d](https://github.com/Edirom/WeGA-WebApp/commit/6925f4dc9ed1ef40d84c4e455328fe6ee12458e6)
* added transcriptional elements to the list of linkableElements [3e9fdcd](https://github.com/Edirom/WeGA-WebApp/commit/3e9fdcda9f369cc6b53423fed403d878ac236013)
* fixed some bugs in the CMIF output [15af421](https://github.com/Edirom/WeGA-WebApp/commit/15af42121ceb23cfef8968716712eddbe9e1950b)
* more rewrites to use new range index [770e2ab](https://github.com/Edirom/WeGA-WebApp/commit/770e2ab6e7d2d25cdcf38a010abd51086c23d16b)
* making use of new range index [9a4975c](https://github.com/Edirom/WeGA-WebApp/commit/9a4975ca1329f439dd096f67ed36561e8b8558a8)
* implemented sort indexes [5d34d9d](https://github.com/Edirom/WeGA-WebApp/commit/5d34d9d71794d52a84990b1c449561050c6cd31c)
* bugfixes for search [a92d149](https://github.com/Edirom/WeGA-WebApp/commit/a92d1499191e9b5f359edfe7b1b938ef5ed0cec5)
* now searching whole TEI document, fixes [#106](https://github.com/Edirom/WeGA-WebApp/issues/106) [1100a09](https://github.com/Edirom/WeGA-WebApp/commit/1100a09bee4dd8cb48fc297c5290f03ea45a2021)
* return 404 when media type is missing, fixes [#113](https://github.com/Edirom/WeGA-WebApp/issues/113) [9a0b39a](https://github.com/Edirom/WeGA-WebApp/commit/9a0b39a12d2b8c8dad38586ebe56a5d54accd19c)
* fixes an issue with wrong image credits [7872823](https://github.com/Edirom/WeGA-WebApp/commit/7872823785230c350e8636f89a6aafc20cca82f4)
* small fix for place prepositions [39edbc3](https://github.com/Edirom/WeGA-WebApp/commit/39edbc38d872aff86cd6baf627c5ae507960ddfd)
* more name changes from PND to GND, [#6](https://github.com/Edirom/WeGA-WebApp/issues/6) [54e5816](https://github.com/Edirom/WeGA-WebApp/commit/54e581676508db2423f4f5f171205311c9ca67da)
* made date filter for letters more specific [d554084](https://github.com/Edirom/WeGA-WebApp/commit/d554084866f729267f35effa7c62ad282e2d9615)
* added unicode normalization to str:normalize-space(), fixes [#116](https://github.com/Edirom/WeGA-WebApp/issues/116) [31d26cd](https://github.com/Edirom/WeGA-WebApp/commit/31d26cd6f9a4ae9a4db39217992745d2fe27d8b5)





## v2.0.0

Version 2.0 is a complete redesign, published for the 5th anniversary of the WeGA-WebApp.

Main features:

* responsive design
* HTML templating
* Content Negotiation
* API (first steps)
* back links at person pages
* changed to [Leaflet](http://leafletjs.com) and [IIIF](http://iiif.io) for display of facsimiles

More changes:

* finished implementing greedy nav (for now), closes [#65](https://github.com/Edirom/WeGA-WebApp/issues/65) [7bcf5fc](https://github.com/Edirom/WeGA-WebApp/commit/7bcf5fccbf3f81d68be3047bb8bdcccd1fdd55cf)
* make image credits available on hover, closes [#52](https://github.com/Edirom/WeGA-WebApp/issues/52) [7973363](https://github.com/Edirom/WeGA-WebApp/commit/7973363f3929c0e29703e0feac0ac14fce05262d)
* updated CMI output, closes [#44](https://github.com/Edirom/WeGA-WebApp/issues/44) [e61b45e](https://github.com/Edirom/WeGA-WebApp/commit/e61b45e33a7b5c7c3d0d5efd5be3035b604c6071)
* updated license information in HTML metadata, closes [#107](https://github.com/Edirom/WeGA-WebApp/issues/107) [cfc92ca](https://github.com/Edirom/WeGA-WebApp/commit/cfc92ca5eb2babc84729270d560ce17f41f6e8e9)
* adjustments for new correspDesc [421ae01](https://github.com/Edirom/WeGA-WebApp/commit/421ae01b968cf3305d321fe80feedbbc4743c2a0)
* added information for revealed letters to summary, closes [#102](https://github.com/Edirom/WeGA-WebApp/issues/102) [c2031aa](https://github.com/Edirom/WeGA-WebApp/commit/c2031aacc7a4c39345b3704428d7d21245d5cd0d)
* added piwik tracking code and opt-out [2792dc9](https://github.com/Edirom/WeGA-WebApp/commit/2792dc9260c7901aaf195a2cbbdb5ab69ed9a9fd)
* added yuicompress minification of css and js [8473506](https://github.com/Edirom/WeGA-WebApp/commit/84735063529ed4954dbe08bd1a55dc0f046e7ca0)
* added new page API documentation [5bab2d9](https://github.com/Edirom/WeGA-WebApp/commit/5bab2d9dc1eaf125fb1c7270f7fcda704d677aff)
* added XML download of files, closes [#80](https://github.com/Edirom/WeGA-WebApp/issues/80) [33c17f8](https://github.com/Edirom/WeGA-WebApp/commit/33c17f8a417e6126c19481e088afb9d1432904c8)
* changed media type to application/tei+xml for TEI files, closes [#32](https://github.com/Edirom/WeGA-WebApp/issues/32) [3f395bb](https://github.com/Edirom/WeGA-WebApp/commit/3f395bb8301f82deb16260450ffa2b30827675c0)
* added date picker to the list of diary entries, [#78](https://github.com/Edirom/WeGA-WebApp/issues/78) [761ab93](https://github.com/Edirom/WeGA-WebApp/commit/761ab93d8ed0b6cee4f3bd568cb8671296edbda9)
* adding HTTP headers ETag and Cache-Control [8c04e06](https://github.com/Edirom/WeGA-WebApp/commit/8c04e06ce03ab467e23c9082d13f66d4775af4ee)
* changed from BravuraText to Bravura [70dd0fc](https://github.com/Edirom/WeGA-WebApp/commit/70dd0fc8e604bc26dfd4e15e21c363b7e12d7194)
* grouped apparatus entries [beab856](https://github.com/Edirom/WeGA-WebApp/commit/beab85669aba36ac5481f85386db7eeab4ab4d2b)
* added link to Bach digital, closes [#24](https://github.com/Edirom/WeGA-WebApp/issues/24) [21fb39e](https://github.com/Edirom/WeGA-WebApp/commit/21fb39ea6ce46fd689436489886fc0a47650b327)
* sorting beacon links for display [8251013](https://github.com/Edirom/WeGA-WebApp/commit/82510139dc7982788a17e0cd0ef353b21e7fe190)
* removed dependency on xqjson [eb75579](https://github.com/Edirom/WeGA-WebApp/commit/eb75579187645b6a6a56b5543d5dccd3517a845a)
* fixed display of diary places [fc865fa](https://github.com/Edirom/WeGA-WebApp/commit/fc865fa76cfcafaea2ac03c0837d0f54182fd83a)
* added display of tei:creation and renamed some XSLs; closes [#60](https://github.com/Edirom/WeGA-WebApp/issues/60) [f2d19cd](https://github.com/Edirom/WeGA-WebApp/commit/f2d19cdee8a52cabfd1de0d5ae7374aba6324110)
* added processing of note/@type=editorial ([#61](https://github.com/Edirom/WeGA-WebApp/issues/61)) [a259e33](https://github.com/Edirom/WeGA-WebApp/commit/a259e33c5d4b25b5ca359dcde35f300f72cc90bf)
* fixed display of postscripts, closes [#31](https://github.com/Edirom/WeGA-WebApp/issues/31) [47faf7a](https://github.com/Edirom/WeGA-WebApp/commit/47faf7ab9c93aeedc4802d501d55ccbb0d1fd304)
* fixed display of tei:note block level children, closes [#27](https://github.com/Edirom/WeGA-WebApp/issues/27) [66441bc](https://github.com/Edirom/WeGA-WebApp/commit/66441bc9fcb77c086f95d5120c4731b874ccc940)
* polished the display of text sources [b619a2b](https://github.com/Edirom/WeGA-WebApp/commit/b619a2b76d28fd9e0f1bc2048abeb158fec509cd)
* added telephone links [60088d6](https://github.com/Edirom/WeGA-WebApp/commit/60088d62ee99d018e025e1afdaa1337a28845279)
* made lease duration of cache adjustable [111ba27](https://github.com/Edirom/WeGA-WebApp/commit/111ba27cfd634a75a01026d00afa034390252a3c)
* added Tripota images to iconography [de258f7](https://github.com/Edirom/WeGA-WebApp/commit/de258f7e89d88696700415da92cd20e240b0d024)
* added biblio objects to backlinks [83d45b7](https://github.com/Edirom/WeGA-WebApp/commit/83d45b754c4a25d4f3f7660bf538015897a382fc)
* added images from portraitindex.de [d0bd037](https://github.com/Edirom/WeGA-WebApp/commit/d0bd0376d7adb49e7e2d966c8b9d1bb8c17b91d2)
* moved functions out and added wega:doc() as a new wrapper for doc() [a4e2e6e](https://github.com/Edirom/WeGA-WebApp/commit/a4e2e6e0d3a4b8e37de02c294bc0d52bcae4b5b0)
* updated to SMuFL and Bravura 1.18 [5d435f6](https://github.com/Edirom/WeGA-WebApp/commit/5d435f6afee935d0ab5d58d758b49a1e4081d84d)


## v1.4.0

* added special rule for displaying textual source of writings [8d7405b](https://github.com/Edirom/WeGA-WebApp/commit/8d7405b5cda589bb0a419782d564add157cccfba)
* prevent extra spaces before/after tei:workNames [850db43](https://github.com/Edirom/WeGA-WebApp/commit/850db43fa528aa47450561616bc9ad6e525e5661)
* updated to SMuFL 1.18 [997064a](https://github.com/Edirom/WeGA-WebApp/commit/997064a284aa73a61028129706296a2b6eb9c3cc)
* created fallback for notatedMusic without graphic [8aab21d](https://github.com/Edirom/WeGA-WebApp/commit/8aab21d5c8a05ad657a9b2a45c6d05c3596d1a19)
* suppress addition of class (and a help pointer) for unknown works [a730017](https://github.com/Edirom/WeGA-WebApp/commit/a730017eef6d2df609a5448ea5b4028e1448ce68)
* added display of sic! [6d5c503](https://github.com/Edirom/WeGA-WebApp/commit/6d5c503ec1b6aabbadb7ce4acd606da2604aef63)
* fixed display of tei:biblStruct within tei:additional of the source description [f273438](https://github.com/Edirom/WeGA-WebApp/commit/f27343831413582b95893d9de8ff57649f0e8a99)
* hardcoded values for diary editorial [ac71c75](https://github.com/Edirom/WeGA-WebApp/commit/ac71c75fa7c254deae45780ee8a5bd93da242265)
* suppressed display of GND ID for work previews, closes [#42](https://github.com/Edirom/WeGA-WebApp/issues/42) [3756feb](https://github.com/Edirom/WeGA-WebApp/commit/3756feba2dc1a9b9940a952b9e2d910e4d00046a)
* changed display of not-available prosopographic data, closes [#34](https://github.com/Edirom/WeGA-WebApp/issues/34) [05c8ea7](https://github.com/Edirom/WeGA-WebApp/commit/05c8ea73bfa44e4b60f0f91da261d1024b629eb7)
* added editorialGuidelinesMusic to navigation and changed wording, closes [#35](https://github.com/Edirom/WeGA-WebApp/issues/35) [4c9c782](https://github.com/Edirom/WeGA-WebApp/commit/4c9c7827046b52e903c15de2998ccdc0912c901c)
* fix for change on dnb site, [#41](https://github.com/Edirom/WeGA-WebApp/issues/41) [10fde3e](https://github.com/Edirom/WeGA-WebApp/commit/10fde3eafb32a380e41622dbd4db5e7018df0e16)
* adjustments for Wikipedias move to HTTPS only [3743ec7](https://github.com/Edirom/WeGA-WebApp/commit/3743ec790b16a1b5d35ad687d95ebb3200eaac15)
* preserve space for tei:note [560dded](https://github.com/Edirom/WeGA-WebApp/commit/560dded41dd46bbec0bd61bc56d1113390d80c25)
* prepared for switching person IDs to hexadecimal [e374199](https://github.com/Edirom/WeGA-WebApp/commit/e374199d3ee495d95ebe25f450f5166c8c4762ba)
* new template for tei:notatedMusic [e6c4a13](https://github.com/Edirom/WeGA-WebApp/commit/e6c4a1347a7ddcd510d8b244d0da0ab0a9844fd9)


## v1.3.0

* added method to infer biblio type from biblStruct [bc8ef34](https://github.com/Edirom/WeGA-WebApp/commit/bc8ef3432c98d8784156ee2899a1bd20ac9e48ab)
* adding space before inline closers [50de3e5](https://github.com/Edirom/WeGA-WebApp/commit/50de3e553f48b2bff81e902538210d1aabcf10d6)
* added support for highlighting in titles [6529150](https://github.com/Edirom/WeGA-WebApp/commit/65291507910d70b04e638408316e7ec9ae7d9760)
* updated to Bravura 1.02 [98bcc93](https://github.com/Edirom/WeGA-WebApp/commit/98bcc93c986fa8a70d72b952a48c7a2e5c9ee8c3)
* updates and fixes to the display of diary records [f83a4d6](https://github.com/Edirom/WeGA-WebApp/commit/f83a4d674b0e2347ff9328da17f9ea2403e70a28)
* made the news footer optional [74c5575](https://github.com/Edirom/WeGA-WebApp/commit/74c55751bcd1020478ebf7ff1486f8aa143ec4e5)
* fixed display of biblStructs without author [eed723c](https://github.com/Edirom/WeGA-WebApp/commit/eed723c72b75c8458dd48e2568738115d07ab206)
* fixed display of biblStruct within witness [435877e](https://github.com/Edirom/WeGA-WebApp/commit/435877e8cdae4cb3f271a9c9ce636d1de68f4a02)
* updated path to eXist-db badge [5eeae20](https://github.com/Edirom/WeGA-WebApp/commit/5eeae2024ef2e2a2cd430394423c2b7f4f27d781)
* fixed sorting of writings [a03a93d](https://github.com/Edirom/WeGA-WebApp/commit/a03a93d1ed07376a5f981f8d3d38503a8b2f3ee3)
* added support for text alignment in datelines [f6b1fd6](https://github.com/Edirom/WeGA-WebApp/commit/f6b1fd637a5d07c3294edf49508101ba7ba4ef16)
* added [codesharing](http://codesharing.sourceforge.net) link to dev box [77504b9](https://github.com/Edirom/WeGA-WebApp/commit/77504b9dd0059c5862254dfc3681ec4dd2ad2605)
* added svn commit status to dev box [6922414](https://github.com/Edirom/WeGA-WebApp/commit/692241454b8b1525208cb413e86c315de0f2fbbd)
* some streamlining of tei:figure transformations [b204891](https://github.com/Edirom/WeGA-WebApp/commit/b204891da39f30afd15f11682b54a4daff900525)
* added xsl template for tei:quote [279b8da](https://github.com/Edirom/WeGA-WebApp/commit/279b8dae08ea7dd945b3f221af6328f0eaa79394)
* now creating png images per default [e785d30](https://github.com/Edirom/WeGA-WebApp/commit/e785d300c42d33ae276af207c02976178cfa18e3)
* renaming of classes [6898403](https://github.com/Edirom/WeGA-WebApp/commit/6898403fa852fa7d17078c0918c8370f40cef258)
* some tweaks to the display of lists [64a1e67](https://github.com/Edirom/WeGA-WebApp/commit/64a1e670e0bdb61e2a35e5b4df5ac0b30667dfe7)
* added template for tei:q [09a5fa4](https://github.com/Edirom/WeGA-WebApp/commit/09a5fa41063e2ce5279e528b4ed853718d887749)
* fix for multiple senders/addressees [8170e0c](https://github.com/Edirom/WeGA-WebApp/commit/8170e0c600fb63fe586bf57e5cb27e3712e785a7)
* fixed duplicate display of currency symbols [e3d6e03](https://github.com/Edirom/WeGA-WebApp/commit/e3d6e03f2b81dc7dfe8bdb651355422a2d117617)


## v1.2.1

Version 1.2.1 is a hot fix release for the current 1.2 version which fixes a severe memory issue. 
It includes also some controller rewriting fixes as well as an updated version of the correspBeacon.

* fixed redirect of news [dcd1ebc](https://github.com/Edirom/WeGA-WebApp/commit/dcd1ebc7e8045f8bbc03e911cf43d3e62af5745a)
* fixed creation of diary collections [d2a0b35](https://github.com/Edirom/WeGA-WebApp/commit/d2a0b353a6fbd129419dca659d9fb7cbcd5bef44)
* fixed display of only one title line [24479b6](https://github.com/Edirom/WeGA-WebApp/commit/24479b61cdfa893a9e02c08d6bfd45fdd8aecafa)
* updated corresp-beacon header [2a50229](https://github.com/Edirom/WeGA-WebApp/commit/2a502293fa4a5ad9a5607daa72f22fc1a60cc091)
* fixed memory leak [2cc7478](https://github.com/Edirom/WeGA-WebApp/commit/2cc74782674f2249763e3b728a706e24797d7f98)

## v1.2.0

This is the first release of the WeGA-WebApp as an eXist compatible EXPATH package. Therefore, the whole source code repository needed to be restructured and a lot of code was rewritten to separate functions into corresponding modules. ANT build files are now maintained for creating the app package. 

* removed example-data dir and updated README [30db8a0](https://github.com/Edirom/WeGA-WebApp/commit/30db8a0d4c61de170dcdb3a7d8d4b129f53d81b4)
* hard coded piwik URLs [faf0537](https://github.com/Edirom/WeGA-WebApp/commit/faf053708dc331ab6d5beb7c974afea51fa322d2)
* updated dependency information [efc09c8](https://github.com/Edirom/WeGA-WebApp/commit/efc09c8924244fbe5589b6c8c09e19b1ab755094)
* updated charDecl to SMuFL 0.99 [284c3d7](https://github.com/Edirom/WeGA-WebApp/commit/284c3d7d0e1ebba6a43c568f20b7d8666e5ee582)
* speed up for display of musical symbols [dc92b57](https://github.com/Edirom/WeGA-WebApp/commit/dc92b57f6c76302e5c7d780a8d0187571d4c2f1a)
* fixed some newly introduced rewriting issues [f82a8e0](https://github.com/Edirom/WeGA-WebApp/commit/f82a8e0e9e172ab0745bfdc9f37e2ce9ebc9811e)
* set version identifier for the 1.2 release [b24dafa](https://github.com/Edirom/WeGA-WebApp/commit/b24dafa0f7e0ab66a91589f9dc32a40bb3b189d9)
* added styling for tables [871df80](https://github.com/Edirom/WeGA-WebApp/commit/871df80218e8bd18f183f80ba522e6e621ceff96)
* unknown authors will be printed "Anonymus" [d48457e](https://github.com/Edirom/WeGA-WebApp/commit/d48457ee40e8f4f672a0d646dd64387790c757c0)
* fixed creation of tmp IDs [8c775fa](https://github.com/Edirom/WeGA-WebApp/commit/8c775fadf112629c4d2bd6a8b19394cc5951c5bd)
* some updates to the selenium test [db741c0](https://github.com/Edirom/WeGA-WebApp/commit/db741c0623b64fc79ae3710ebc82edf5fba873d5)
* some fixes and rewriting of controller rules [8ce2a66](https://github.com/Edirom/WeGA-WebApp/commit/8ce2a66b4108f63f9cbda98093cf90b338bb55f5)
* made the core:doc() function deduplicate documents [1a9cac0](https://github.com/Edirom/WeGA-WebApp/commit/1a9cac0d5e8ecc1e38081749eea1131ac42c1a95)
* fixed some loader image issues [21ecddf](https://github.com/Edirom/WeGA-WebApp/commit/21ecddfc5f48f03c6c9b6ed02c81110c670d119c)
* added  bibl:biblScope() [0b6240d](https://github.com/Edirom/WeGA-WebApp/commit/0b6240d9c24ca5efbf473c3e2e82577be088a72b)
* added an api module [df19ba5](https://github.com/Edirom/WeGA-WebApp/commit/df19ba5f1bb7acbde1182e37d3025949b161d127)
* removed error handler for dev environment [702ab5b](https://github.com/Edirom/WeGA-WebApp/commit/702ab5ba19bfbe4e782333113e91479d33c9976e)
* added iconography to docTypes [15e70b1](https://github.com/Edirom/WeGA-WebApp/commit/15e70b1e1bdb370f6711380a94af560ded8cc6d1)
* added icon to hyperlinks [acd9da1](https://github.com/Edirom/WeGA-WebApp/commit/acd9da1dc03694c0cf83ddb611e0ad350b79c762)
* added 'Bandübersicht' [2744d47](https://github.com/Edirom/WeGA-WebApp/commit/2744d477e8d2d1da906fb614bb88ec7124adb685)
* restructured repo [581c25b](https://github.com/Edirom/WeGA-WebApp/commit/581c25b3d1856f8dbe0366510db6d26f57271f7e)
* made suppression of diary years consistent [ed1586c](https://github.com/Edirom/WeGA-WebApp/commit/ed1586c793b6ed07294df098c21d414153cbd8ae)
* added correspDesc module [665c6d8](https://github.com/Edirom/WeGA-WebApp/commit/665c6d8609896a22dc083949aa44a22bc6530ce1)
* implemented a simple caching function [eba4b05](https://github.com/Edirom/WeGA-WebApp/commit/eba4b05b99cdf12062d009a022788f9cd263e829)
* added ediarum functions for the oXygen framework [d4939cb](https://github.com/Edirom/WeGA-WebApp/commit/d4939cb83d4ad068a932a644623bd11fe8335dfd)
* moved dev modules to extra dev collection [7d8da79](https://github.com/Edirom/WeGA-WebApp/commit/7d8da794ccd46af92472c3dd54aaebf886c4f005)
* added permaLink function [51143b5](https://github.com/Edirom/WeGA-WebApp/commit/51143b51afef083591c115ac87f7dc86d0f7e06e)
* fixed an issue with the creation of HTML metatdata [d7e0b97](https://github.com/Edirom/WeGA-WebApp/commit/d7e0b97a94c7d094d2dc5680f5f67fb0a5525338)
* adds processing of `<app>` to writings [540a5ec](https://github.com/Edirom/WeGA-WebApp/commit/540a5ec92da0b1c2b25970bc7c5aee4184a6f7a4)
* fixes portrait captions [61080ab](https://github.com/Edirom/WeGA-WebApp/commit/61080abe29cef92801ef825901ca17724ba09b01)
* switched from toolserver.org to tools.wmflabs.org, closes [#30](https://github.com/Edirom/WeGA-WebApp/issues/30) [eb80306](https://github.com/Edirom/WeGA-WebApp/commit/eb80306e92857e6bdbfd5b5fb4dbba5069884c90)
* fixed creation of links in XSL transformations [545aed6](https://github.com/Edirom/WeGA-WebApp/commit/545aed63563a8a730e4ea42291c455fbd0f8cf4d)
* fixed pnd-beacon [ba75b88](https://github.com/Edirom/WeGA-WebApp/commit/ba75b884be5aaab95f3df08d4e004454623a672e)
* adjustments to current MEI data [bdb1c23](https://github.com/Edirom/WeGA-WebApp/commit/bdb1c23072ce17e998f6473741a4b4dbe395e35a)
* added support for smufl 0.9 [6002f07](https://github.com/Edirom/WeGA-WebApp/commit/6002f07104bb0b5173990371db7aa09a5a911cf6)
* some normalization of whitespace [cf47363](https://github.com/Edirom/WeGA-WebApp/commit/cf47363d0442a5166fc15096c523a84b4049e280)
* reviews: now printing 'review' in front of titles [d0a364b](https://github.com/Edirom/WeGA-WebApp/commit/d0a364bd2b231f617394f9624320ee3becc02d5e)
* rendering of journalTitle now in italics [2b23ee4](https://github.com/Edirom/WeGA-WebApp/commit/2b23ee48fa9614f38caed8ca58781dd10b6bf5b4)
* added new docType 'sources' [376c71d](https://github.com/Edirom/WeGA-WebApp/commit/376c71d9289e4268cd5e06047fb5fa1202ea09dd)
* creating the head of letters from the data rather than the normalized date; fixes [#25](https://github.com/Edirom/WeGA-WebApp/issues/25) [c7cbb97](https://github.com/Edirom/WeGA-WebApp/commit/c7cbb97b47fd4c49a14a83375d5e01fc1faa0b77)
* moved and reworked some date functions from wega.xqm to date.xqm [1556de9](https://github.com/Edirom/WeGA-WebApp/commit/1556de9e9939242ee9ba492968c3837067484efb)
* added PDR Dates-Tool to search for parsing dates [2ea5179](https://github.com/Edirom/WeGA-WebApp/commit/2ea51790105aa0336db52b3d315762895057c891)
* deactivated advanced search [7082c17](https://github.com/Edirom/WeGA-WebApp/commit/7082c17ad439775fda1441fc5575ec330516f594)
* enhanced search speed [e21065d](https://github.com/Edirom/WeGA-WebApp/commit/e21065da800e9d5502f7b637f70851d4d9dd6663)
* added reindex to post-install [6842276](https://github.com/Edirom/WeGA-WebApp/commit/68422763c019064c4997d26f1299cf599541e629)
* fixed config:getDateTimeOfLastDBUpdate() [e832c89](https://github.com/Edirom/WeGA-WebApp/commit/e832c8901564e7fed816305d5400678b3ee0b3a9)
* added $permaLinkPrefix [4e24862](https://github.com/Edirom/WeGA-WebApp/commit/4e248628edbe68fd7fd1c87c74acc946704bced2)
* added author and editor to facets [cdf6a20](https://github.com/Edirom/WeGA-WebApp/commit/cdf6a201f9aa69fb13bc46fbfe7c52f1cb8620e4)
* added docTypes "Albumblatt" and "Letter" to facets [c27a8d3](https://github.com/Edirom/WeGA-WebApp/commit/c27a8d3d56e3befca6fe6418e7fc90ec974a6635)
* fixed bread crumb for Albumblätter [1f08fcf](https://github.com/Edirom/WeGA-WebApp/commit/1f08fcf8abf2c4438e4f71fcc534b67338e3bda3)
* added function joinPathElements() to javascript [d3c0701](https://github.com/Edirom/WeGA-WebApp/commit/d3c07013799951802e5cec54bc0074da88054206)
* added wega:join-path-elements() to xsl functions [669320e](https://github.com/Edirom/WeGA-WebApp/commit/669320eb363a66aaca86ca9dc994ea827323c99a)
* replaced simple string-joins with core:join-path-elements() [6461240](https://github.com/Edirom/WeGA-WebApp/commit/646124004c715afcd8d814523142fdf65804fab6)
* added module for ant calls [79544a8](https://github.com/Edirom/WeGA-WebApp/commit/79544a82601f1c57395afd8990dffdfbcd4165ea)
* added Icon [1812b9e](https://github.com/Edirom/WeGA-WebApp/commit/1812b9ed109880e24a0fe9dc099b70053d178443)
* updated readme and added dual license [5f5aeb8](https://github.com/Edirom/WeGA-WebApp/commit/5f5aeb8469d2445c0e510ccff093b8b6ba518eaa)
* a little rework of the subversion history integration [6b268da](https://github.com/Edirom/WeGA-WebApp/commit/6b268dab80bce27873f9d05814e668ca1cd38ead)
* excluding build.xml from xar [596c337](https://github.com/Edirom/WeGA-WebApp/commit/596c337594f716a607d90e9df723e5266cf4de7a)
* added template rule for tei:gap[@reason='outOfScope'] [3c2d929](https://github.com/Edirom/WeGA-WebApp/commit/3c2d929f661e808ca8d4a6f4f38964ce8f261593)
* switched last functions from util:catch to XQuery 3 try/catch [a3a01fa](https://github.com/Edirom/WeGA-WebApp/commit/a3a01fa73fae7735fd6682870dcbef7666e8a365)
* made the app more robust against missing svnChangeFile [c88b2f2](https://github.com/Edirom/WeGA-WebApp/commit/c88b2f28df8a8fe7ef74db3cf04afacbc2a67074)
* reworked the creation of sort names for persons [13576e5](https://github.com/Edirom/WeGA-WebApp/commit/13576e5a476359b51f58ae6d87ad44dc29908eff)
* added case "biblio" to facets:get-IDs() [ab1150a](https://github.com/Edirom/WeGA-WebApp/commit/ab1150a5bbc587e4c735b66a19c2a20044f91f2a)
* baseHref is a global variable now! [8c1331a](https://github.com/Edirom/WeGA-WebApp/commit/8c1331a08aa3ba545ab8a219755eb08d5ff54eb1)
* creating baseHref via core:link-to-current-app(()) [3ee26c1](https://github.com/Edirom/WeGA-WebApp/commit/3ee26c16b1b18c0539f9073d88d36f579d8b3a3a)
* created config:get-xsl-params() and changed the creation of xsl parameters accordingly [34cdf04](https://github.com/Edirom/WeGA-WebApp/commit/34cdf045b8628fe4e280d7c582080debbbf446aa)
* removed functx module (now depending on the expath module) [34c7a30](https://github.com/Edirom/WeGA-WebApp/commit/34c7a3091fa37f8c503b3a27cffca923a35a825d)
* rewrote facets:getFacetCategories() for better index usage [3406832](https://github.com/Edirom/WeGA-WebApp/commit/3406832d88a5a75d575d69fa015b6c4b0a2786c2)
* using query 3.0 try-catch [694e6f5](https://github.com/Edirom/WeGA-WebApp/commit/694e6f506f5023bede8472dfdd2a0926a4e53ea8)
* make use of variable $config:isDevelopment [96baefc](https://github.com/Edirom/WeGA-WebApp/commit/96baefcc72683086fa54ceb63840882af87a85ca)
* added sortName (= surname) to person norm doc and fixed sort orders with collations [ac928b5](https://github.com/Edirom/WeGA-WebApp/commit/ac928b55e4eda2c23af89282079487f14c5de6df)
* added namespace for new norm module [0cae462](https://github.com/Edirom/WeGA-WebApp/commit/0cae4626ce2eba0e0c269fcd2264a4877c7d99c4)
* removed index configuration files for data [1f813e0](https://github.com/Edirom/WeGA-WebApp/commit/1f813e08e78fbe1ce8e43de11840b5618d3a3d91)
* moved the creation of normdates into its own module [cd21fac](https://github.com/Edirom/WeGA-WebApp/commit/cd21facabd6cb77dd3bbf918f3a826c90509d34a)
* fixed image issues for unknown people and removed some unused logging [e7659ca](https://github.com/Edirom/WeGA-WebApp/commit/e7659ca34b1fac1db196c9eacd66c6659124a846)
* fixed hard coded collection paths [42a4b1d](https://github.com/Edirom/WeGA-WebApp/commit/42a4b1d0c83faf657164a1f427e5dc9338e4441e)
* created image module and relocated module imports [27e1207](https://github.com/Edirom/WeGA-WebApp/commit/27e1207506001438c97de8f6ae446136d87fc8bf)
* fix for upper case user names [2cf2fb5](https://github.com/Edirom/WeGA-WebApp/commit/2cf2fb5a72ff31f2e13ad34f0fff48fda4ba2144)
* added index configuration to post-install [848e219](https://github.com/Edirom/WeGA-WebApp/commit/848e219c25ce1e88eb6b831ecf7e8289619fbb0a)
* added post-install-hook for creating tmp collection [9b8b75a](https://github.com/Edirom/WeGA-WebApp/commit/9b8b75ab665140b8bee453656e6c4c6da0921801)
* replaced baseHref with function call [90fcb74](https://github.com/Edirom/WeGA-WebApp/commit/90fcb74527b8253525618e19a3fbd63698516c31)
* added core:link-to-current-app [9c61d01](https://github.com/Edirom/WeGA-WebApp/commit/9c61d01e4c3123596177c2fd8afc7c67ee6308be)
* added imports for non standard modules [7f8ce82](https://github.com/Edirom/WeGA-WebApp/commit/7f8ce820b77f9fb244d5cb26d5c0ab96d05f5e2e)
* added optionsFile as param to xsl transformations [576b235](https://github.com/Edirom/WeGA-WebApp/commit/576b235837cb38843b37da41ae0f7d4783971663)
* added date and lang module [b7a967f](https://github.com/Edirom/WeGA-WebApp/commit/b7a967f05c6370ce2700c89815d3f1ba15231f7d)
* modified repo for eXist app structure [23cd5b1](https://github.com/Edirom/WeGA-WebApp/commit/23cd5b17af6a1c68d246ac386f3416bceed3edf9)
* changed maiden name to birth name [bf01926](https://github.com/Edirom/WeGA-WebApp/commit/bf01926b46a85b5aed7c293342eda3ed1b10eb5c)
* fix for non-existing elements [3030640](https://github.com/Edirom/WeGA-WebApp/commit/30306403079943df539c5faf88fdc2546d82bc07)
* forwarding docID to xslt styleshets [197dfb8](https://github.com/Edirom/WeGA-WebApp/commit/197dfb8721f96190e34bcb8e9855b7219989329c)
* modified the transformation of tables [8ba7915](https://github.com/Edirom/WeGA-WebApp/commit/8ba7915f737de4e1b5a21fd788f460007c4994ae)
* modified the creation of section numbers [20ad067](https://github.com/Edirom/WeGA-WebApp/commit/20ad06741a82402939c01c6ec64cc5da88254e8f)
* added release date to footer [17b529d](https://github.com/Edirom/WeGA-WebApp/commit/17b529d9a9dc40d879bcf5c97cd97c5782a2d6ce)
* added proposed citation and persistent url to footer [1bd38be](https://github.com/Edirom/WeGA-WebApp/commit/1bd38be4bb5732a6fec86c215eacc2ccb174b6fc)
* small fix for output of baptism instead of birth, closes [#26](https://github.com/Edirom/WeGA-WebApp/issues/26) [510e412](https://github.com/Edirom/WeGA-WebApp/commit/510e41296c816f9f9e44ec52642623bac89ad6ef)
* constrained getTodaysEvents() to only show people once even when there are more matching dates [5703d64](https://github.com/Edirom/WeGA-WebApp/commit/5703d6483531f7c4ac323c6bee9b5ad46546f9b4)
* constrained getTodaysEvents() to WeGA-people [9ed6fec](https://github.com/Edirom/WeGA-WebApp/commit/9ed6fec173803521cf4d51379b63a3fb348b5b27)
* added packaging files [ea67ebe](https://github.com/Edirom/WeGA-WebApp/commit/ea67ebe5618a906c1eedf33475105c91672a9315)
* ENH: added connection close to http requests and switched back to the EXPath module [7a82059](https://github.com/Edirom/WeGA-WebApp/commit/7a820593a7ae97677194bc8e4fed48b75b9327c3)
* ENH: switched back to the httpclient module for http requests [b7c084d](https://github.com/Edirom/WeGA-WebApp/commit/b7c084ddb17d8c99424a25888ddcff4ef81e1e73)
* ENH: made the compression type optional [91aef2c](https://github.com/Edirom/WeGA-WebApp/commit/91aef2c42a0afa526342146eed9eaa0bf3bf1d27)
* FIX: removed call to removed todaysEventsFile [74bfae5](https://github.com/Edirom/WeGA-WebApp/commit/74bfae5f84b8226b033bb2321c3899af3a82ff01)
* FIX: added encodeURIComponent() to log function [a3e6ad3](https://github.com/Edirom/WeGA-WebApp/commit/a3e6ad3c697c1f0a604631a1c1cdfc1644d0bb9c)
* ENH: some URL rewriting fixes and additions [30d17d5](https://github.com/Edirom/WeGA-WebApp/commit/30d17d509a7a08afe70a6810588f3be6e4b0ef28)
* FIX: fixed XPath for bibliographic entry types [6156ad1](https://github.com/Edirom/WeGA-WebApp/commit/6156ad19e8afdba27212750efcff5e7d82d2074c)
* ENH: speedup for emtpy searches [d072a27](https://github.com/Edirom/WeGA-WebApp/commit/d072a27a855b26e84b89ff54b95bbd66650b0baa)



## v1.1.8

Release 1.1.8 is the first WeGA-WebApp to run with eXist 2.1.
Along with the overall performance improvements that come with this new eXist version, we again tried to make things faster as well. 

Additionally, we are now using the expath package xqjson instead of our own json parser and switched form the httpclient xquery module to the expath http client.

Detailed changelog (in chronological order):

* fixed collection predicate for diaries [aa97778](https://github.com/Edirom/WeGA-WebApp/commit/aa97778c66a0eda1278f846c64dd210d230feb58)
* deactivated(?) full text index [2349526](https://github.com/Edirom/WeGA-WebApp/commit/2349526b42377881ca9b04010cbf8b48a239ea6b)
* modified some log priorities [ec82023](https://github.com/Edirom/WeGA-WebApp/commit/ec8202388b36974d48b04c487313a7a15d8fc4e3)
* changed sitemap compression from gzip to zip due to malfunction [d13de58](https://github.com/Edirom/WeGA-WebApp/commit/d13de58ec234dccf68103722d0c2010345b61b7d)
* added controller rule for zipped sitemap [93ddd60](https://github.com/Edirom/WeGA-WebApp/commit/93ddd60306f70bc857d0adf8b294c22b801c57a6)
* adds leading and trailing whitespace to pb and cb separator sign [455e066](https://github.com/Edirom/WeGA-WebApp/commit/455e0667cd6ca1d89d2aa70218d6ae39898ec742)
* changed log level to WARN for failed http requests [462e66f](https://github.com/Edirom/WeGA-WebApp/commit/462e66fa45e37e56280e06029a2cd8c6aff606c9)
* made the retrieval of wikimedia images more robust [0133759](https://github.com/Edirom/WeGA-WebApp/commit/0133759f946fbcbc67482e20219229a83c156887)
* augmented http request timeout slightly due to increased errors [e78f389](https://github.com/Edirom/WeGA-WebApp/commit/e78f389ec16e73acf7723cb7e9bfe71cb489a657)
* added default rule for tei:date to avoid trailing whitespace [be34d33](https://github.com/Edirom/WeGA-WebApp/commit/be34d33e0e5bcaccf1987a8f117601f821b8b699)
* fixes issue with missing whitespace [f398460](https://github.com/Edirom/WeGA-WebApp/commit/f398460f6652192887a5d3cd93512d65a7de35e6)
* changed from httpclient xquery module to the expath http client [13e819c](https://github.com/Edirom/WeGA-WebApp/commit/13e819cf495d692995b6fc3bbdb0c581499247c0)
* removed another RSH component, cf. 718a72604d0d9b79c6db2c1c2b0dc7a3667f76bf [5c1ed3c](https://github.com/Edirom/WeGA-WebApp/commit/5c1ed3c11642259d7c8157c70e496944c143070f)
* fix for diary ids not showing up [f7628d7](https://github.com/Edirom/WeGA-WebApp/commit/f7628d7dd3d92b720b3e959abc355b99f4222af9)
* deactivated rsh for register.xql [718a726](https://github.com/Edirom/WeGA-WebApp/commit/718a72604d0d9b79c6db2c1c2b0dc7a3667f76bf)
* fixed and improved search for invalid ids and duplicate pnds [06924e9](https://github.com/Edirom/WeGA-WebApp/commit/06924e9cf5e25dc70c17ce272b9345edce661131)
* revised wega:getTodaysEvents() [1602a33](https://github.com/Edirom/WeGA-WebApp/commit/1602a3376810c6d17af70f9955a1d01b571c64d0)
* added template for headlines; closes [#14](https://github.com/Edirom/WeGA-WebApp/issues/14) [d24f8f0](https://github.com/Edirom/WeGA-WebApp/commit/d24f8f057d900ca7ebd76dd8983d6cbd2fee2f92)
* fix for wrong wikipedia url [2de2024](https://github.com/Edirom/WeGA-WebApp/commit/2de20241fdcf0ff92aa21029afe91899633b3076)
* added branches information to README [4907a28](https://github.com/Edirom/WeGA-WebApp/commit/4907a28272647ff3f445ee0f44600878f7e3a059)
* news teaser now cut off at word boundary [b3a6025](https://github.com/Edirom/WeGA-WebApp/commit/b3a6025b9a174b4e662b4d2b73c83797af1e3ab8)
* small fix to supress our own beacon link [a590ecf](https://github.com/Edirom/WeGA-WebApp/commit/a590ecf1b60e406b089adf86e3125ec5dd0181c4)
* bypassed sorting and creation of new caches for facets:getOrCreateColl() [f6a3ae2](https://github.com/Edirom/WeGA-WebApp/commit/f6a3ae206f91971345f6227d444480e25a02a902)
* fixed XPaths (part 2) [76a5850](https://github.com/Edirom/WeGA-WebApp/commit/76a58506a8d3a531c48ee0df168b171f7d5ecc5b)
* changed facets:getOrCreateColl to return document-node()* and modified other funcs accordingly [f7f4e8a](https://github.com/Edirom/WeGA-WebApp/commit/f7f4e8a0456201d7ce48eed5e0bff42bc7408b81)
* corrected creation of news context [9139d8a](https://github.com/Edirom/WeGA-WebApp/commit/9139d8aff3881f8f6323c64329fe5cd239d4f4e6)
* fixed wrong XPaths; closes [#16](https://github.com/Edirom/WeGA-WebApp/issues/16) [6d40171](https://github.com/Edirom/WeGA-WebApp/commit/6d401715144c053f3dc1170122e6b7e15f3c722d)
* some code tidying [cd01461](https://github.com/Edirom/WeGA-WebApp/commit/cd01461085b4a8186b0a490842b8e5bba649690b)
* unused index entries removed [f64d71d](https://github.com/Edirom/WeGA-WebApp/commit/f64d71d9dea27687f7c03bd8dda4df1b5d4c9da6)
* some rewriting for better index use [3408bfb](https://github.com/Edirom/WeGA-WebApp/commit/3408bfbc666a12df32566846c99e581d903adbe1)
* set cache-control header for getJavaScriptOptions.xql [0f4dd7d](https://github.com/Edirom/WeGA-WebApp/commit/0f4dd7d1eecd4690502a099c8c3631b00c699576)
* performance improvements [55f27b5](https://github.com/Edirom/WeGA-WebApp/commit/55f27b53f83f93492a012724a6dbcb6066e20e79)
* workaround for bug in the image module, fixes [#15](https://github.com/Edirom/WeGA-WebApp/issues/15) [c551178](https://github.com/Edirom/WeGA-WebApp/commit/c55117895ace843c2942caff4e118ccc1e51ace2)
* eliminated superfluous whitespace [2d8c7bf](https://github.com/Edirom/WeGA-WebApp/commit/2d8c7bf3deab4a312e81674bdf9bcf39ef20996c)
* suppressed processing of text nodes [1504cae](https://github.com/Edirom/WeGA-WebApp/commit/1504caedb93720de052c6d45292010a1823fc872)
* added missing namespace prefixes [e4fb711](https://github.com/Edirom/WeGA-WebApp/commit/e4fb711a910545ede46e82ef0e0a299834e6c8cd)
* fixed context links for diaries [2fbc938](https://github.com/Edirom/WeGA-WebApp/commit/2fbc938afb74bc7a67392a5e11bd53961c1a5a5f)
* permissions again … [d8203ae](https://github.com/Edirom/WeGA-WebApp/commit/d8203ae8a144686ad7fcf429e9c9cc42d9db7199)
* made collections 'executable' [f26345a](https://github.com/Edirom/WeGA-WebApp/commit/f26345a480ad8ea8267e8e3397679f7205c99af0)
* made use of new securitymanager functions [e4bee4e](https://github.com/Edirom/WeGA-WebApp/commit/e4bee4e1b13e2fefedd48f088fcb4385f7eec530)
* improved permissions script [c83e3da](https://github.com/Edirom/WeGA-WebApp/commit/c83e3da600ed6924de6fc659123dc3cbdaab5912)
* added index for @class [12cdd4c](https://github.com/Edirom/WeGA-WebApp/commit/12cdd4c93b635495de041cc3b70c5c28e60c2382)
* outsourced parsing of JSON to the expath package xqjson [73d4a6e](https://github.com/Edirom/WeGA-WebApp/commit/73d4a6e58241f0feae676aed1dbc3db354115383)
* fixed the creation of writings normdates (part 2) [762b64e](https://github.com/Edirom/WeGA-WebApp/commit/762b64e516d84f00e3a6db9a151581cea7a5d76e)
* applied patch 0a1cb79ef2034b82d4b5987ed3580388139f3ba8 [1eb35b3](https://github.com/Edirom/WeGA-WebApp/commit/1eb35b3d5f5f2c3a25c463cc059b9085e9514289)
* fixed the creation of writings normdates [a479940](https://github.com/Edirom/WeGA-WebApp/commit/a479940daf1b72a885e5af07f0e748b1907efe1d)
* some redirect modifications [b86ecd5](https://github.com/Edirom/WeGA-WebApp/commit/b86ecd585007c7a1688c1d12b4d206a3e75497f9)
* added support for biblScope@type={jg|nr} [d3dc3bb](https://github.com/Edirom/WeGA-WebApp/commit/d3dc3bb23d5dc4aa851cf073e6035e3808201120)
* excluded subttitles from filter facet [afcd629](https://github.com/Edirom/WeGA-WebApp/commit/afcd6291e93f85e11c44f7ada516a0f4e8c28193)
* deleted external pics from repository [d3bdc93](https://github.com/Edirom/WeGA-WebApp/commit/d3bdc93afde2fe2c6284446dcdfcc1b68052ef13)
* made the processing of $date consistent within index.xql [013432b](https://github.com/Edirom/WeGA-WebApp/commit/013432bf5e8112374ddbaab541900bb438966626)