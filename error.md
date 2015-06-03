Welcome to the phantomjs wiki!
npm 安装 grunt-contrib-qunit出现问题，问题描述如下，求解！
问题描述：
Please report this full log at https://github.com/Medium/phantomjs
npm ERR! Windows_NT 6.1.7601
npm ERR! argv "C:\\software\\nodejs\\\\node.exe" "C:\\software\\nodejs\\node_mod
ules\\npm\\bin\\npm-cli.js" "install" "grunt-contrib-qunit"
npm ERR! node v0.12.0
npm ERR! npm  v2.5.1
npm ERR! code ELIFECYCLE

npm ERR! phantomjs@1.9.17 install: `node install.js`
npm ERR! Exit status 1
npm ERR!
npm ERR! Failed at the phantomjs@1.9.17 install script 'node install.js'.
npm ERR! This is most likely a problem with the phantomjs package,
npm ERR! not with npm itself.
npm ERR! Tell the author that this fails on your system:
npm ERR!     node install.js
npm ERR! You can get their info via:
npm ERR!     npm owner ls phantomjs
npm ERR! There is likely additional logging output above.

npm ERR! Please include the following file with any support request:
npm ERR!     C:\software\npm-debug.log

npm-debug.log
0 info it worked if it ends with ok
1 verbose cli [ 'C:\\software\\nodejs\\\\node.exe',
1 verbose cli   'C:\\software\\nodejs\\node_modules\\npm\\bin\\npm-cli.js',
1 verbose cli   'install',
1 verbose cli   'grunt-contrib-qunit' ]
2 info using npm@2.5.1
3 info using node@v0.12.0
4 verbose node symlink C:\software\nodejs\\node.exe
5 silly cache add args [ 'grunt-contrib-qunit', null ]
6 verbose cache add spec grunt-contrib-qunit
7 silly cache add parsed spec { raw: 'grunt-contrib-qunit',
7 silly cache add   scope: null,
7 silly cache add   name: 'grunt-contrib-qunit',
7 silly cache add   rawSpec: '',
7 silly cache add   spec: '*',
7 silly cache add   type: 'range' }
8 verbose addNamed grunt-contrib-qunit@*
9 silly addNamed semver.valid null
10 silly addNamed semver.validRange *
11 silly addNameRange { name: 'grunt-contrib-qunit', range: '*', hasData: false }
12 silly mapToRegistry name grunt-contrib-qunit
13 silly mapToRegistry using default registry
14 silly mapToRegistry registry https://registry.npmjs.org/
15 silly mapToRegistry uri https://registry.npmjs.org/grunt-contrib-qunit
16 verbose addNameRange registry:https://registry.npmjs.org/grunt-contrib-qunit not in flight; fetching
17 verbose request uri https://registry.npmjs.org/grunt-contrib-qunit
18 verbose request no auth needed
19 info attempt registry request try #1 at 21:51:18
20 verbose request id 5feeb7762b10c771
21 http request GET https://registry.npmjs.org/grunt-contrib-qunit
22 http 200 https://registry.npmjs.org/grunt-contrib-qunit
23 silly get cb [ 200,
23 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
23 silly get     etag: '"3UWE19OH6IPDEBE4JXF3KZPWX"',
23 silly get     'content-type': 'application/json',
23 silly get     'cache-control': 'max-age=60',
23 silly get     'content-length': '35554',
23 silly get     'accept-ranges': 'bytes',
23 silly get     date: 'Wed, 03 Jun 2015 13:52:38 GMT',
23 silly get     via: '1.1 varnish',
23 silly get     age: '30',
23 silly get     connection: 'keep-alive',
23 silly get     'x-served-by': 'cache-lax1429-LAX',
23 silly get     'x-cache': 'HIT',
23 silly get     'x-cache-hits': '1',
23 silly get     'x-timer': 'S1433339558.445925,VS0,VE0',
23 silly get     vary: 'Accept' } ]
24 verbose get saving grunt-contrib-qunit to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\grunt-contrib-qunit\.cache.json
25 silly addNameRange number 2 { name: 'grunt-contrib-qunit', range: '*', hasData: true }
26 silly addNameRange versions [ 'grunt-contrib-qunit',
26 silly addNameRange   [ '0.1.0',
26 silly addNameRange     '0.1.1',
26 silly addNameRange     '0.2.0',
26 silly addNameRange     '0.2.1',
26 silly addNameRange     '0.2.2',
26 silly addNameRange     '0.3.0',
26 silly addNameRange     '0.4.0',
26 silly addNameRange     '0.5.0',
26 silly addNameRange     '0.5.1',
26 silly addNameRange     '0.5.2',
26 silly addNameRange     '0.6.0',
26 silly addNameRange     '0.7.0',
26 silly addNameRange     '0.1.1-rc5',
26 silly addNameRange     '0.1.1-rc6' ] ]
27 verbose addNamed grunt-contrib-qunit@0.7.0
28 silly addNamed semver.valid 0.7.0
29 silly addNamed semver.validRange 0.7.0
30 silly mapToRegistry name grunt-contrib-qunit
31 silly mapToRegistry using default registry
32 silly mapToRegistry registry https://registry.npmjs.org/
33 silly mapToRegistry uri https://registry.npmjs.org/grunt-contrib-qunit
34 verbose addRemoteTarball https://registry.npmjs.org/grunt-contrib-qunit/-/grunt-contrib-qunit-0.7.0.tgz not in flight; adding
35 verbose addRemoteTarball [ 'https://registry.npmjs.org/grunt-contrib-qunit/-/grunt-contrib-qunit-0.7.0.tgz',
35 verbose addRemoteTarball   '62a69a36ff0d11e1ca8712090b9e50b775b8f825' ]
36 info retry fetch attempt 1 at 21:51:20
37 info attempt registry request try #1 at 21:51:20
38 http fetch GET https://registry.npmjs.org/grunt-contrib-qunit/-/grunt-contrib-qunit-0.7.0.tgz
39 http fetch 200 https://registry.npmjs.org/grunt-contrib-qunit/-/grunt-contrib-qunit-0.7.0.tgz
40 silly fetchAndShaCheck shasum 62a69a36ff0d11e1ca8712090b9e50b775b8f825
41 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\grunt-contrib-qunit\-\grunt-contrib-qunit-0.7.0.tgz not in flight; adding
42 verbose addTmpTarball already have metadata; skipping unpack for grunt-contrib-qunit@0.7.0
43 silly cache afterAdd grunt-contrib-qunit@0.7.0
44 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\grunt-contrib-qunit\0.7.0\package\package.json not in flight; writing
45 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\grunt-contrib-qunit\0.7.0\package\package.json written
46 silly install resolved [ { name: 'grunt-contrib-qunit',
46 silly install resolved     description: 'Run QUnit unit tests in a headless PhantomJS instance',
46 silly install resolved     version: '0.7.0',
46 silly install resolved     author: { name: 'Grunt Team', url: 'http://gruntjs.com/' },
46 silly install resolved     repository:
46 silly install resolved      { type: 'git',
46 silly install resolved        url: 'https://github.com/gruntjs/grunt-contrib-qunit' },
46 silly install resolved     licenses: [ [Object] ],
46 silly install resolved     engines: { node: '>=0.10.0' },
46 silly install resolved     scripts: { test: 'grunt test' },
46 silly install resolved     dependencies: { 'grunt-lib-phantomjs': '^0.6.0' },
46 silly install resolved     devDependencies:
46 silly install resolved      { difflet: '^0.2.3',
46 silly install resolved        grunt: '^0.4.5',
46 silly install resolved        'grunt-cli': '^0.1.13',
46 silly install resolved        'grunt-contrib-connect': '^0.9.0',
46 silly install resolved        'grunt-contrib-internal': '^0.4.5',
46 silly install resolved        'grunt-contrib-jshint': '^0.11.0',
46 silly install resolved        qunitjs: '^1.17.1' },
46 silly install resolved     peerDependencies: { grunt: '>=0.4.0' },
46 silly install resolved     keywords: [ 'gruntplugin' ],
46 silly install resolved     files: [ 'tasks', 'phantomjs' ],
46 silly install resolved     appveyor_id: '3vd43779joyj6qji',
46 silly install resolved     contributors:
46 silly install resolved      [ [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object] ],
46 silly install resolved     gitHead: '60edc3fe3fb2fcf66f449be649a5739eb6a8447d',
46 silly install resolved     bugs: { url: 'https://github.com/gruntjs/grunt-contrib-qunit/issues' },
46 silly install resolved     homepage: 'https://github.com/gruntjs/grunt-contrib-qunit',
46 silly install resolved     _id: 'grunt-contrib-qunit@0.7.0',
46 silly install resolved     _shasum: '62a69a36ff0d11e1ca8712090b9e50b775b8f825',
46 silly install resolved     _from: 'grunt-contrib-qunit@*',
46 silly install resolved     _npmVersion: '2.7.1',
46 silly install resolved     _nodeVersion: '0.10.36',
46 silly install resolved     _npmUser: { name: 'jzaefferer', email: 'joern.zaefferer@gmail.com' },
46 silly install resolved     maintainers:
46 silly install resolved      [ [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object],
46 silly install resolved        [Object] ],
46 silly install resolved     dist:
46 silly install resolved      { shasum: '62a69a36ff0d11e1ca8712090b9e50b775b8f825',
46 silly install resolved        tarball: 'http://registry.npmjs.org/grunt-contrib-qunit/-/grunt-contrib-qunit-0.7.0.tgz' },
46 silly install resolved     directories: {},
46 silly install resolved     _resolved: 'https://registry.npmjs.org/grunt-contrib-qunit/-/grunt-contrib-qunit-0.7.0.tgz' } ]
47 info install grunt-contrib-qunit@0.7.0 into C:\software
48 info installOne grunt-contrib-qunit@0.7.0
49 verbose installOne of grunt-contrib-qunit to C:\software not in flight; installing
50 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\grunt-contrib-qunit-eca42748d8416839.lock for C:\software\node_modules\grunt-contrib-qunit
51 silly install write writing grunt-contrib-qunit 0.7.0 to C:\software\node_modules\grunt-contrib-qunit
52 silly cache addNamed cb grunt-contrib-qunit@0.7.0
53 verbose unbuild node_modules\grunt-contrib-qunit
54 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit
55 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\grunt-contrib-qunit\0.7.0\package.tgz
56 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit
57 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit
58 silly gunzTarPerm modes [ '777', '666' ]
59 silly gunzTarPerm extractEntry package.json
60 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
61 silly gunzTarPerm extractEntry README.md
62 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
63 silly gunzTarPerm extractEntry CHANGELOG
64 silly gunzTarPerm modified mode [ 'CHANGELOG', 420, 438 ]
65 silly gunzTarPerm extractEntry tasks/qunit.js
66 silly gunzTarPerm modified mode [ 'tasks/qunit.js', 420, 438 ]
67 silly gunzTarPerm extractEntry phantomjs/bridge.js
68 silly gunzTarPerm modified mode [ 'phantomjs/bridge.js', 420, 438 ]
69 info preinstall grunt-contrib-qunit@0.7.0
70 silly prepareForInstallMany adding grunt-lib-phantomjs@^0.6.0 from grunt-contrib-qunit dependencies
71 silly cache add args [ 'grunt-lib-phantomjs@^0.6.0', null ]
72 verbose cache add spec grunt-lib-phantomjs@^0.6.0
73 silly cache add parsed spec { raw: 'grunt-lib-phantomjs@^0.6.0',
73 silly cache add   scope: null,
73 silly cache add   name: 'grunt-lib-phantomjs',
73 silly cache add   rawSpec: '^0.6.0',
73 silly cache add   spec: '>=0.6.0 <0.7.0',
73 silly cache add   type: 'range' }
74 verbose addNamed grunt-lib-phantomjs@>=0.6.0 <0.7.0
75 silly addNamed semver.valid null
76 silly addNamed semver.validRange >=0.6.0 <0.7.0
77 silly addNameRange { name: 'grunt-lib-phantomjs',
77 silly addNameRange   range: '>=0.6.0 <0.7.0',
77 silly addNameRange   hasData: false }
78 silly mapToRegistry name grunt-lib-phantomjs
79 silly mapToRegistry using default registry
80 silly mapToRegistry registry https://registry.npmjs.org/
81 silly mapToRegistry uri https://registry.npmjs.org/grunt-lib-phantomjs
82 verbose addNameRange registry:https://registry.npmjs.org/grunt-lib-phantomjs not in flight; fetching
83 verbose request uri https://registry.npmjs.org/grunt-lib-phantomjs
84 verbose request no auth needed
85 info attempt registry request try #1 at 21:51:22
86 http request GET https://registry.npmjs.org/grunt-lib-phantomjs
87 http 200 https://registry.npmjs.org/grunt-lib-phantomjs
88 silly get cb [ 200,
88 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
88 silly get     etag: '"3I1FJYXR3CIZ3KAM1II17NXT2"',
88 silly get     'content-type': 'application/json',
88 silly get     'cache-control': 'max-age=60',
88 silly get     'content-length': '16724',
88 silly get     'accept-ranges': 'bytes',
88 silly get     date: 'Wed, 03 Jun 2015 13:52:41 GMT',
88 silly get     via: '1.1 varnish',
88 silly get     age: '0',
88 silly get     connection: 'keep-alive',
88 silly get     'x-served-by': 'cache-lax1420-LAX',
88 silly get     'x-cache': 'HIT',
88 silly get     'x-cache-hits': '1',
88 silly get     'x-timer': 'S1433339561.644606,VS0,VE327',
88 silly get     vary: 'Accept' } ]
89 verbose get saving grunt-lib-phantomjs to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\grunt-lib-phantomjs\.cache.json
90 silly addNameRange number 2 { name: 'grunt-lib-phantomjs',
90 silly addNameRange   range: '>=0.6.0 <0.7.0',
90 silly addNameRange   hasData: true }
91 silly addNameRange versions [ 'grunt-lib-phantomjs',
91 silly addNameRange   [ '0.1.0',
91 silly addNameRange     '0.2.0',
91 silly addNameRange     '0.3.0',
91 silly addNameRange     '0.3.1',
91 silly addNameRange     '0.4.0',
91 silly addNameRange     '0.5.0',
91 silly addNameRange     '0.6.0',
91 silly addNameRange     '0.7.0' ] ]
92 verbose addNamed grunt-lib-phantomjs@0.6.0
93 silly addNamed semver.valid 0.6.0
94 silly addNamed semver.validRange 0.6.0
95 silly mapToRegistry name grunt-lib-phantomjs
96 silly mapToRegistry using default registry
97 silly mapToRegistry registry https://registry.npmjs.org/
98 silly mapToRegistry uri https://registry.npmjs.org/grunt-lib-phantomjs
99 verbose addRemoteTarball https://registry.npmjs.org/grunt-lib-phantomjs/-/grunt-lib-phantomjs-0.6.0.tgz not in flight; adding
100 verbose addRemoteTarball [ 'https://registry.npmjs.org/grunt-lib-phantomjs/-/grunt-lib-phantomjs-0.6.0.tgz',
100 verbose addRemoteTarball   'ad1f7f212fc4a2325f32fcd49c6a0da3687c1fb4' ]
101 info retry fetch attempt 1 at 21:51:24
102 info attempt registry request try #1 at 21:51:24
103 http fetch GET https://registry.npmjs.org/grunt-lib-phantomjs/-/grunt-lib-phantomjs-0.6.0.tgz
104 http fetch 200 https://registry.npmjs.org/grunt-lib-phantomjs/-/grunt-lib-phantomjs-0.6.0.tgz
105 silly fetchAndShaCheck shasum ad1f7f212fc4a2325f32fcd49c6a0da3687c1fb4
106 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\grunt-lib-phantomjs\-\grunt-lib-phantomjs-0.6.0.tgz not in flight; adding
107 verbose addTmpTarball already have metadata; skipping unpack for grunt-lib-phantomjs@0.6.0
108 silly cache afterAdd grunt-lib-phantomjs@0.6.0
109 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\grunt-lib-phantomjs\0.6.0\package\package.json not in flight; writing
110 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\grunt-lib-phantomjs\0.6.0\package\package.json written
111 silly install resolved [ { name: 'grunt-lib-phantomjs',
111 silly install resolved     description: 'Grunt and PhantomJS, sitting in a tree.',
111 silly install resolved     version: '0.6.0',
111 silly install resolved     homepage: 'http://github.com/gruntjs/grunt-lib-phantomjs',
111 silly install resolved     author: { name: 'Grunt Team', url: 'http://gruntjs.com/' },
111 silly install resolved     repository:
111 silly install resolved      { type: 'git',
111 silly install resolved        url: 'git://github.com/gruntjs/grunt-lib-phantomjs.git' },
111 silly install resolved     bugs: { url: 'https://github.com/gruntjs/grunt-lib-phantomjs/issues' },
111 silly install resolved     licenses: [ [Object] ],
111 silly install resolved     engines: { node: '>= 0.8.0' },
111 silly install resolved     scripts: { test: 'grunt jshint test' },
111 silly install resolved     dependencies:
111 silly install resolved      { eventemitter2: '~0.4.9',
111 silly install resolved        semver: '~1.0.14',
111 silly install resolved        temporary: '~0.0.4',
111 silly install resolved        phantomjs: '~1.9.0-1' },
111 silly install resolved     devDependencies:
111 silly install resolved      { 'grunt-contrib-jshint': '~0.6.2',
111 silly install resolved        grunt: '~0.4.0',
111 silly install resolved        difflet: '~0.2.3',
111 silly install resolved        express: '~3.1.1',
111 silly install resolved        'grunt-cli': '~0.1.13' },
111 silly install resolved     main: 'lib/phantomjs',
111 silly install resolved     files: [ 'lib', 'phantomjs' ],
111 silly install resolved     _id: 'grunt-lib-phantomjs@0.6.0',
111 silly install resolved     dist:
111 silly install resolved      { shasum: 'ad1f7f212fc4a2325f32fcd49c6a0da3687c1fb4',
111 silly install resolved        tarball: 'http://registry.npmjs.org/grunt-lib-phantomjs/-/grunt-lib-phantomjs-0.6.0.tgz' },
111 silly install resolved     _from: 'grunt-lib-phantomjs@>=0.6.0 <0.7.0',
111 silly install resolved     _npmVersion: '1.4.3',
111 silly install resolved     _npmUser: { name: 'vladikoff', email: 'vlad@vladikoff.com' },
111 silly install resolved     maintainers: [ [Object], [Object], [Object], [Object], [Object], [Object] ],
111 silly install resolved     directories: {},
111 silly install resolved     _shasum: 'ad1f7f212fc4a2325f32fcd49c6a0da3687c1fb4',
111 silly install resolved     _resolved: 'https://registry.npmjs.org/grunt-lib-phantomjs/-/grunt-lib-phantomjs-0.6.0.tgz' } ]
112 info install grunt-lib-phantomjs@0.6.0 into C:\software\node_modules\grunt-contrib-qunit
113 info installOne grunt-lib-phantomjs@0.6.0
114 verbose installOne of grunt-lib-phantomjs to C:\software\node_modules\grunt-contrib-qunit not in flight; installing
115 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\grunt-lib-phantomjs-215212905239f468.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs
116 silly install write writing grunt-lib-phantomjs 0.6.0 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs
117 silly cache addNamed cb grunt-lib-phantomjs@0.6.0
118 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs
119 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs
120 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\grunt-lib-phantomjs\0.6.0\package.tgz
121 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs
122 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs
123 silly gunzTarPerm modes [ '777', '666' ]
124 silly gunzTarPerm extractEntry package.json
125 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
126 silly gunzTarPerm extractEntry README.md
127 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
128 silly gunzTarPerm extractEntry lib/phantomjs.js
129 silly gunzTarPerm modified mode [ 'lib/phantomjs.js', 420, 438 ]
130 silly gunzTarPerm extractEntry phantomjs/main.js
131 silly gunzTarPerm modified mode [ 'phantomjs/main.js', 420, 438 ]
132 info preinstall grunt-lib-phantomjs@0.6.0
133 silly prepareForInstallMany adding eventemitter2@~0.4.9 from grunt-lib-phantomjs dependencies
134 silly prepareForInstallMany adding semver@~1.0.14 from grunt-lib-phantomjs dependencies
135 silly prepareForInstallMany adding temporary@~0.0.4 from grunt-lib-phantomjs dependencies
136 silly prepareForInstallMany adding phantomjs@~1.9.0-1 from grunt-lib-phantomjs dependencies
137 silly cache add args [ 'eventemitter2@~0.4.9', null ]
138 verbose cache add spec eventemitter2@~0.4.9
139 silly cache add args [ 'semver@~1.0.14', null ]
140 verbose cache add spec semver@~1.0.14
141 silly cache add parsed spec { raw: 'eventemitter2@~0.4.9',
141 silly cache add   scope: null,
141 silly cache add   name: 'eventemitter2',
141 silly cache add   rawSpec: '~0.4.9',
141 silly cache add   spec: '>=0.4.9 <0.5.0',
141 silly cache add   type: 'range' }
142 verbose addNamed eventemitter2@>=0.4.9 <0.5.0
143 silly addNamed semver.valid null
144 silly addNamed semver.validRange >=0.4.9 <0.5.0
145 silly addNameRange { name: 'eventemitter2',
145 silly addNameRange   range: '>=0.4.9 <0.5.0',
145 silly addNameRange   hasData: false }
146 silly mapToRegistry name eventemitter2
147 silly mapToRegistry using default registry
148 silly mapToRegistry registry https://registry.npmjs.org/
149 silly mapToRegistry uri https://registry.npmjs.org/eventemitter2
150 verbose addNameRange registry:https://registry.npmjs.org/eventemitter2 not in flight; fetching
151 silly cache add parsed spec { raw: 'semver@~1.0.14',
151 silly cache add   scope: null,
151 silly cache add   name: 'semver',
151 silly cache add   rawSpec: '~1.0.14',
151 silly cache add   spec: '>=1.0.14 <1.1.0',
151 silly cache add   type: 'range' }
152 verbose addNamed semver@>=1.0.14 <1.1.0
153 silly addNamed semver.valid null
154 silly addNamed semver.validRange >=1.0.14 <1.1.0
155 silly addNameRange { name: 'semver', range: '>=1.0.14 <1.1.0', hasData: false }
156 silly mapToRegistry name semver
157 silly mapToRegistry using default registry
158 silly mapToRegistry registry https://registry.npmjs.org/
159 silly mapToRegistry uri https://registry.npmjs.org/semver
160 verbose addNameRange registry:https://registry.npmjs.org/semver not in flight; fetching
161 silly cache add args [ 'temporary@~0.0.4', null ]
162 verbose cache add spec temporary@~0.0.4
163 silly cache add parsed spec { raw: 'temporary@~0.0.4',
163 silly cache add   scope: null,
163 silly cache add   name: 'temporary',
163 silly cache add   rawSpec: '~0.0.4',
163 silly cache add   spec: '>=0.0.4 <0.1.0',
163 silly cache add   type: 'range' }
164 verbose addNamed temporary@>=0.0.4 <0.1.0
165 silly addNamed semver.valid null
166 silly addNamed semver.validRange >=0.0.4 <0.1.0
167 silly addNameRange { name: 'temporary', range: '>=0.0.4 <0.1.0', hasData: false }
168 silly mapToRegistry name temporary
169 silly mapToRegistry using default registry
170 silly mapToRegistry registry https://registry.npmjs.org/
171 silly mapToRegistry uri https://registry.npmjs.org/temporary
172 verbose addNameRange registry:https://registry.npmjs.org/temporary not in flight; fetching
173 silly cache add args [ 'phantomjs@~1.9.0-1', null ]
174 verbose cache add spec phantomjs@~1.9.0-1
175 silly cache add parsed spec { raw: 'phantomjs@~1.9.0-1',
175 silly cache add   scope: null,
175 silly cache add   name: 'phantomjs',
175 silly cache add   rawSpec: '~1.9.0-1',
175 silly cache add   spec: '>=1.9.0-1 <1.10.0',
175 silly cache add   type: 'range' }
176 verbose addNamed phantomjs@>=1.9.0-1 <1.10.0
177 silly addNamed semver.valid null
178 silly addNamed semver.validRange >=1.9.0-1 <1.10.0
179 silly addNameRange { name: 'phantomjs', range: '>=1.9.0-1 <1.10.0', hasData: false }
180 silly mapToRegistry name phantomjs
181 silly mapToRegistry using default registry
182 silly mapToRegistry registry https://registry.npmjs.org/
183 silly mapToRegistry uri https://registry.npmjs.org/phantomjs
184 verbose addNameRange registry:https://registry.npmjs.org/phantomjs not in flight; fetching
185 verbose request uri https://registry.npmjs.org/temporary
186 verbose request no auth needed
187 info attempt registry request try #1 at 21:51:25
188 http request GET https://registry.npmjs.org/temporary
189 verbose request uri https://registry.npmjs.org/phantomjs
190 verbose request no auth needed
191 info attempt registry request try #1 at 21:51:25
192 http request GET https://registry.npmjs.org/phantomjs
193 verbose request uri https://registry.npmjs.org/eventemitter2
194 verbose request no auth needed
195 info attempt registry request try #1 at 21:51:25
196 verbose etag "E516A2ZEXUAZ7Z78UP5227W2S"
197 http request GET https://registry.npmjs.org/eventemitter2
198 verbose request uri https://registry.npmjs.org/semver
199 verbose request no auth needed
200 info attempt registry request try #1 at 21:51:25
201 verbose etag "5C9VESNUPK4Y7FYXV8FOJK5II"
202 http request GET https://registry.npmjs.org/semver
203 http 304 https://registry.npmjs.org/eventemitter2
204 silly get cb [ 304,
204 silly get   { date: 'Wed, 03 Jun 2015 13:52:44 GMT',
204 silly get     via: '1.1 varnish',
204 silly get     'cache-control': 'max-age=60',
204 silly get     etag: '"E516A2ZEXUAZ7Z78UP5227W2S"',
204 silly get     age: '0',
204 silly get     connection: 'keep-alive',
204 silly get     'x-served-by': 'cache-lax1434-LAX',
204 silly get     'x-cache': 'HIT',
204 silly get     'x-cache-hits': '1',
204 silly get     'x-timer': 'S1433339564.535913,VS0,VE82',
204 silly get     vary: 'Accept' } ]
205 verbose etag https://registry.npmjs.org/eventemitter2 from cache
206 verbose get saving eventemitter2 to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\eventemitter2\.cache.json
207 silly addNameRange number 2 { name: 'eventemitter2', range: '>=0.4.9 <0.5.0', hasData: true }
208 silly addNameRange versions [ 'eventemitter2',
208 silly addNameRange   [ '0.0.1',
208 silly addNameRange     '0.1.0',
208 silly addNameRange     '0.1.1',
208 silly addNameRange     '0.1.3',
208 silly addNameRange     '0.2.5',
208 silly addNameRange     '0.2.6',
208 silly addNameRange     '0.2.7',
208 silly addNameRange     '0.3.5',
208 silly addNameRange     '0.3.6',
208 silly addNameRange     '0.3.7',
208 silly addNameRange     '0.4.0',
208 silly addNameRange     '0.4.1',
208 silly addNameRange     '0.4.3',
208 silly addNameRange     '0.4.6',
208 silly addNameRange     '0.4.7',
208 silly addNameRange     '0.4.8',
208 silly addNameRange     '0.4.9',
208 silly addNameRange     '0.4.10',
208 silly addNameRange     '0.4.11',
208 silly addNameRange     '0.4.12',
208 silly addNameRange     '0.4.13',
208 silly addNameRange     '0.4.14' ] ]
209 verbose addNamed eventemitter2@0.4.14
210 silly addNamed semver.valid 0.4.14
211 silly addNamed semver.validRange 0.4.14
212 silly cache afterAdd eventemitter2@0.4.14
213 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\eventemitter2\0.4.14\package\package.json not in flight; writing
214 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\eventemitter2\0.4.14\package\package.json written
215 http 200 https://registry.npmjs.org/temporary
216 silly get cb [ 200,
216 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
216 silly get     etag: '"4A9FG70B8KFVAITUL363CSODN"',
216 silly get     'content-type': 'application/json',
216 silly get     'cache-control': 'max-age=60',
216 silly get     'content-length': '18044',
216 silly get     'accept-ranges': 'bytes',
216 silly get     date: 'Wed, 03 Jun 2015 13:52:44 GMT',
216 silly get     via: '1.1 varnish',
216 silly get     age: '0',
216 silly get     connection: 'keep-alive',
216 silly get     'x-served-by': 'cache-lax1425-LAX',
216 silly get     'x-cache': 'HIT',
216 silly get     'x-cache-hits': '1',
216 silly get     'x-timer': 'S1433339564.522795,VS0,VE46',
216 silly get     vary: 'Accept' } ]
217 verbose get saving temporary to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\temporary\.cache.json
218 silly addNameRange number 2 { name: 'temporary', range: '>=0.0.4 <0.1.0', hasData: true }
219 silly addNameRange versions [ 'temporary',
219 silly addNameRange   [ '0.0.1',
219 silly addNameRange     '0.0.2',
219 silly addNameRange     '0.0.3',
219 silly addNameRange     '0.0.4',
219 silly addNameRange     '0.0.5',
219 silly addNameRange     '0.0.6',
219 silly addNameRange     '0.0.7',
219 silly addNameRange     '0.0.8' ] ]
220 verbose addNamed temporary@0.0.8
221 silly addNamed semver.valid 0.0.8
222 silly addNamed semver.validRange 0.0.8
223 silly mapToRegistry name temporary
224 silly mapToRegistry using default registry
225 silly mapToRegistry registry https://registry.npmjs.org/
226 silly mapToRegistry uri https://registry.npmjs.org/temporary
227 verbose addRemoteTarball https://registry.npmjs.org/temporary/-/temporary-0.0.8.tgz not in flight; adding
228 verbose addRemoteTarball [ 'https://registry.npmjs.org/temporary/-/temporary-0.0.8.tgz',
228 verbose addRemoteTarball   'a18a981d28ba8ca36027fb3c30538c3ecb740ac0' ]
229 info retry fetch attempt 1 at 21:51:26
230 info attempt registry request try #1 at 21:51:26
231 http fetch GET https://registry.npmjs.org/temporary/-/temporary-0.0.8.tgz
232 http 200 https://registry.npmjs.org/phantomjs
233 silly get cb [ 200,
233 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
233 silly get     etag: '"7X7MV58PT8ZWIV4HEL27IZALN"',
233 silly get     'content-type': 'application/json',
233 silly get     'cache-control': 'max-age=60',
233 silly get     'content-length': '97038',
233 silly get     'accept-ranges': 'bytes',
233 silly get     date: 'Wed, 03 Jun 2015 13:52:44 GMT',
233 silly get     via: '1.1 varnish',
233 silly get     age: '0',
233 silly get     connection: 'keep-alive',
233 silly get     'x-served-by': 'cache-lax1432-LAX',
233 silly get     'x-cache': 'HIT',
233 silly get     'x-cache-hits': '1',
233 silly get     'x-timer': 'S1433339564.524445,VS0,VE81',
233 silly get     vary: 'Accept' } ]
234 verbose get saving phantomjs to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\phantomjs\.cache.json
235 http 200 https://registry.npmjs.org/semver
236 silly get cb [ 200,
236 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
236 silly get     etag: '"CX6SBIBAR8CNCC9FRV7RVDYPR"',
236 silly get     'content-type': 'application/json',
236 silly get     'cache-control': 'max-age=60',
236 silly get     'content-length': '61523',
236 silly get     'accept-ranges': 'bytes',
236 silly get     date: 'Wed, 03 Jun 2015 13:52:44 GMT',
236 silly get     via: '1.1 varnish',
236 silly get     age: '32',
236 silly get     connection: 'keep-alive',
236 silly get     'x-served-by': 'cache-lax1429-LAX',
236 silly get     'x-cache': 'HIT',
236 silly get     'x-cache-hits': '1',
236 silly get     'x-timer': 'S1433339564.542043,VS0,VE0',
236 silly get     vary: 'Accept' } ]
237 verbose get saving semver to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\semver\.cache.json
238 silly addNameRange number 2 { name: 'phantomjs', range: '>=1.9.0-1 <1.10.0', hasData: true }
239 silly addNameRange versions [ 'phantomjs',
239 silly addNameRange   [ '0.0.1',
239 silly addNameRange     '0.0.2',
239 silly addNameRange     '0.0.3',
239 silly addNameRange     '0.0.4',
239 silly addNameRange     '0.0.5',
239 silly addNameRange     '0.0.6',
239 silly addNameRange     '0.0.7',
239 silly addNameRange     '0.0.8',
239 silly addNameRange     '0.0.9',
239 silly addNameRange     '0.1.0',
239 silly addNameRange     '0.1.1',
239 silly addNameRange     '0.2.0',
239 silly addNameRange     '0.2.1',
239 silly addNameRange     '0.2.2',
239 silly addNameRange     '0.2.3',
239 silly addNameRange     '0.2.4',
239 silly addNameRange     '0.2.5',
239 silly addNameRange     '0.2.6',
239 silly addNameRange     '1.8.0-1',
239 silly addNameRange     '1.8.1-1',
239 silly addNameRange     '1.8.1-2',
239 silly addNameRange     '1.8.1-3',
239 silly addNameRange     '1.8.2-0',
239 silly addNameRange     '1.8.2-1',
239 silly addNameRange     '1.8.2-2',
239 silly addNameRange     '1.9.0-0',
239 silly addNameRange     '1.9.0-1',
239 silly addNameRange     '1.9.0-2',
239 silly addNameRange     '1.9.0-3',
239 silly addNameRange     '1.9.0-4',
239 silly addNameRange     '1.9.0-5',
239 silly addNameRange     '1.9.0-6',
239 silly addNameRange     '1.9.1-0',
239 silly addNameRange     '1.9.1-2',
239 silly addNameRange     '1.9.1-3',
239 silly addNameRange     '1.9.1-4',
239 silly addNameRange     '1.9.1-5',
239 silly addNameRange     '1.9.1-6',
239 silly addNameRange     '1.9.1-7',
239 silly addNameRange     '1.9.1-8',
239 silly addNameRange     '1.9.1-9',
239 silly addNameRange     '1.9.2-0',
239 silly addNameRange     '1.9.2-1',
239 silly addNameRange     '1.9.2-2',
239 silly addNameRange     '1.9.2-3',
239 silly addNameRange     '1.9.2-4',
239 silly addNameRange     '1.9.2-5',
239 silly addNameRange     '1.9.2-6',
239 silly addNameRange     '1.9.6-0',
239 silly addNameRange     '1.9.7-1',
239 silly addNameRange     '1.9.7-3',
239 silly addNameRange     '1.9.7-4',
239 silly addNameRange     '1.9.7-5',
239 silly addNameRange     '1.9.7-6',
239 silly addNameRange     '1.9.7-7',
239 silly addNameRange     '1.9.7-8',
239 silly addNameRange     '1.9.7-9',
239 silly addNameRange     '1.9.7-10',
239 silly addNameRange     '1.9.7-11',
239 silly addNameRange     '1.9.7-12',
239 silly addNameRange     '1.9.7-13',
239 silly addNameRange     '1.9.7-14',
239 silly addNameRange     '1.9.7-15',
239 silly addNameRange     '1.8.2-3',
239 silly addNameRange     '1.9.8',
239 silly addNameRange     '1.9.9',
239 silly addNameRange     '1.9.10',
239 silly addNameRange     '1.9.11',
239 silly addNameRange     '1.9.12',
239 silly addNameRange     '1.9.13',
239 silly addNameRange     '1.9.15',
239 silly addNameRange     '1.9.16',
239 silly addNameRange     '1.9.17' ] ]
240 verbose addNamed phantomjs@1.9.17
241 silly addNamed semver.valid 1.9.17
242 silly addNamed semver.validRange 1.9.17
243 silly mapToRegistry name phantomjs
244 silly mapToRegistry using default registry
245 silly mapToRegistry registry https://registry.npmjs.org/
246 silly mapToRegistry uri https://registry.npmjs.org/phantomjs
247 verbose addRemoteTarball https://registry.npmjs.org/phantomjs/-/phantomjs-1.9.17.tgz not in flight; adding
248 verbose addRemoteTarball [ 'https://registry.npmjs.org/phantomjs/-/phantomjs-1.9.17.tgz',
248 verbose addRemoteTarball   '80e18e6a6270230456197e8a23416e687140cdc0' ]
249 silly addNameRange number 2 { name: 'semver', range: '>=1.0.14 <1.1.0', hasData: true }
250 silly addNameRange versions [ 'semver',
250 silly addNameRange   [ '1.0.0',
250 silly addNameRange     '1.0.1',
250 silly addNameRange     '1.0.2',
250 silly addNameRange     '1.0.3',
250 silly addNameRange     '1.0.4',
250 silly addNameRange     '1.0.5',
250 silly addNameRange     '1.0.6',
250 silly addNameRange     '1.0.7',
250 silly addNameRange     '1.0.8',
250 silly addNameRange     '1.0.9',
250 silly addNameRange     '1.0.10',
250 silly addNameRange     '1.0.11',
250 silly addNameRange     '1.0.12',
250 silly addNameRange     '1.0.13',
250 silly addNameRange     '1.0.14',
250 silly addNameRange     '1.1.0',
250 silly addNameRange     '1.1.1',
250 silly addNameRange     '1.1.2',
250 silly addNameRange     '1.1.3',
250 silly addNameRange     '1.1.4',
250 silly addNameRange     '2.0.0-alpha',
250 silly addNameRange     '2.0.0-beta',
250 silly addNameRange     '2.0.1',
250 silly addNameRange     '2.0.2',
250 silly addNameRange     '2.0.3',
250 silly addNameRange     '2.0.4',
250 silly addNameRange     '2.0.5',
250 silly addNameRange     '2.0.6',
250 silly addNameRange     '2.0.7',
250 silly addNameRange     '2.0.8',
250 silly addNameRange     '2.0.9',
250 silly addNameRange     '2.0.10',
250 silly addNameRange     '2.0.11',
250 silly addNameRange     '2.1.0',
250 silly addNameRange     '2.2.0',
250 silly addNameRange     '2.2.1',
250 silly addNameRange     '2.3.0',
250 silly addNameRange     '2.3.1',
250 silly addNameRange     '2.3.2',
250 silly addNameRange     '3.0.0',
250 silly addNameRange     '3.0.1',
250 silly addNameRange     '4.0.0',
250 silly addNameRange     '4.0.2',
250 silly addNameRange     '4.0.3',
250 silly addNameRange     '4.1.0',
250 silly addNameRange     '4.1.1',
250 silly addNameRange     '4.2.0',
250 silly addNameRange     '4.2.1',
250 silly addNameRange     '4.2.2',
250 silly addNameRange     '4.3.0',
250 silly addNameRange     '4.3.1',
250 silly addNameRange     '4.3.2',
250 silly addNameRange     '4.3.3',
250 silly addNameRange     '4.3.4',
250 silly addNameRange     '4.3.5',
250 silly addNameRange     '4.3.6' ] ]
251 verbose addNamed semver@1.0.14
252 silly addNamed semver.valid 1.0.14
253 silly addNamed semver.validRange 1.0.14
254 silly mapToRegistry name semver
255 silly mapToRegistry using default registry
256 silly mapToRegistry registry https://registry.npmjs.org/
257 silly mapToRegistry uri https://registry.npmjs.org/semver
258 verbose addRemoteTarball https://registry.npmjs.org/semver/-/semver-1.0.14.tgz not in flight; adding
259 verbose addRemoteTarball [ 'https://registry.npmjs.org/semver/-/semver-1.0.14.tgz',
259 verbose addRemoteTarball   'cac5e2d55a6fbf958cb220ae844045071c78f676' ]
260 info retry fetch attempt 1 at 21:51:27
261 info attempt registry request try #1 at 21:51:27
262 http fetch GET https://registry.npmjs.org/phantomjs/-/phantomjs-1.9.17.tgz
263 info retry fetch attempt 1 at 21:51:27
264 info attempt registry request try #1 at 21:51:27
265 http fetch GET https://registry.npmjs.org/semver/-/semver-1.0.14.tgz
266 http fetch 200 https://registry.npmjs.org/phantomjs/-/phantomjs-1.9.17.tgz
267 http fetch 200 https://registry.npmjs.org/temporary/-/temporary-0.0.8.tgz
268 silly fetchAndShaCheck shasum a18a981d28ba8ca36027fb3c30538c3ecb740ac0
269 silly fetchAndShaCheck shasum 80e18e6a6270230456197e8a23416e687140cdc0
270 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\temporary\-\temporary-0.0.8.tgz not in flight; adding
271 verbose addTmpTarball already have metadata; skipping unpack for temporary@0.0.8
272 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\phantomjs\-\phantomjs-1.9.17.tgz not in flight; adding
273 verbose addTmpTarball already have metadata; skipping unpack for phantomjs@1.9.17
274 silly cache afterAdd temporary@0.0.8
275 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\temporary\0.0.8\package\package.json not in flight; writing
276 silly cache afterAdd phantomjs@1.9.17
277 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\phantomjs\1.9.17\package\package.json not in flight; writing
278 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\temporary\0.0.8\package\package.json written
279 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\phantomjs\1.9.17\package\package.json written
280 http fetch 200 https://registry.npmjs.org/semver/-/semver-1.0.14.tgz
281 silly fetchAndShaCheck shasum cac5e2d55a6fbf958cb220ae844045071c78f676
282 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\semver\-\semver-1.0.14.tgz not in flight; adding
283 verbose addTmpTarball already have metadata; skipping unpack for semver@1.0.14
284 silly cache afterAdd semver@1.0.14
285 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\semver\1.0.14\package\package.json not in flight; writing
286 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\semver\1.0.14\package\package.json written
287 silly install resolved [ { name: 'eventemitter2',
287 silly install resolved     version: '0.4.14',
287 silly install resolved     description: 'A Node.js event emitter implementation with namespaces, wildcards, TTL and browser support.',
287 silly install resolved     keywords: [ 'event', 'events', 'emitter', 'eventemitter' ],
287 silly install resolved     author: { name: 'hij1nx', email: 'paolo@async.ly' },
287 silly install resolved     contributors: [ [Object], [Object], [Object], [Object], [Object] ],
287 silly install resolved     license: 'MIT',
287 silly install resolved     repository:
287 silly install resolved      { type: 'git',
287 silly install resolved        url: 'git://github.com/hij1nx/EventEmitter2.git' },
287 silly install resolved     devDependencies: { nodeunit: '*', benchmark: '>= 0.2.2' },
287 silly install resolved     main: './lib/eventemitter2.js',
287 silly install resolved     scripts:
287 silly install resolved      { test: 'nodeunit test/simple/ && nodeunit test/wildcardEvents/',
287 silly install resolved        benchmark: 'node test/perf/benchmark.js' },
287 silly install resolved     files: [ 'lib/eventemitter2.js', 'index.js' ],
287 silly install resolved     bugs: { url: 'https://github.com/hij1nx/EventEmitter2/issues' },
287 silly install resolved     homepage: 'https://github.com/hij1nx/EventEmitter2',
287 silly install resolved     _id: 'eventemitter2@0.4.14',
287 silly install resolved     _shasum: '8f61b75cde012b2e9eb284d4545583b5643b61ab',
287 silly install resolved     _from: 'eventemitter2@>=0.4.9 <0.5.0',
287 silly install resolved     _npmVersion: '1.4.7',
287 silly install resolved     _npmUser: { name: 'jasonkuhrt', email: 'jasonkuhrt@me.com' },
287 silly install resolved     maintainers: [ [Object], [Object] ],
287 silly install resolved     dist:
287 silly install resolved      { shasum: '8f61b75cde012b2e9eb284d4545583b5643b61ab',
287 silly install resolved        tarball: 'http://registry.npmjs.org/eventemitter2/-/eventemitter2-0.4.14.tgz' },
287 silly install resolved     directories: {},
287 silly install resolved     _resolved: 'https://registry.npmjs.org/eventemitter2/-/eventemitter2-0.4.14.tgz',
287 silly install resolved     readme: 'ERROR: No README data found!' },
287 silly install resolved   { name: 'temporary',
287 silly install resolved     version: '0.0.8',
287 silly install resolved     description: 'The lord of tmp.',
287 silly install resolved     keywords: [ 'tmp', 'temp', 'tempfile', 'tempdirectory' ],
287 silly install resolved     author: { name: 'Veselin Todorov', email: 'hi@vesln.com' },
287 silly install resolved     dependencies: { package: '>= 1.0.0 < 1.2.0' },
287 silly install resolved     devDependencies: { mocha: '1.2.x', chai: '*', sinon: '1.2.0' },
287 silly install resolved     repository: { type: 'git', url: 'http://github.com/vesln/temporary.git' },
287 silly install resolved     homepage: 'http://github.com/vesln/temporary',
287 silly install resolved     scripts: { test: 'make test' },
287 silly install resolved     main: 'index',
287 silly install resolved     engines: { node: '>= 0.6.0' },
287 silly install resolved     readme: '[![Build Status](https://secure.travis-ci.org/vesln/temporary.png)](http://travis-ci.org/vesln/temporary)\n\n# temporary - The lord of tmp.\n\n## Intro\n\nTemporary provides an easy way to create temporary files and directories.\nIt will create a temporary file/directory with a unique name.\n\n## Features\n\n- Generates unique name.\n- Auto-discovers tmp dir.\n\n## Installation\n\n\t$ npm install temporary\n\n## Usage\n\n\tvar tmp = require(\'temporary\');\n\tvar file = new tmp.File();\n\tvar dir = new tmp.Dir();\n\t\n\tconsole.log(file.path); // path.\n\tconsole.log(dir.path); // path.\n\t\n\tfile.unlink();\n\tdir.rmdir();\n\n## Methods\n\n### File\n\n- File.readFile\n- File.readFileSync\n- File.writeFile\n- File.writeFileSync\n- File.open\n- File.openSync\n- File.close\n- File.closeSync\n- File.unlink\n- File.unlinkSync\n\n### Dir\n\n- Dir.rmdir\n- Dir.rmdirSync\n\n## Tests\n\n\t$ make test\n\n## Contribution\n\nBug fixes and features are welcomed.\n\n## License\n\nMIT License\n\nCopyright (C) 2012 Veselin Todorov\n\nPermission is hereby granted, free of charge, to any person obtaining a copy of\nthis software and associated documentation files (the "Software"), to deal in\nthe Software without restriction, including without limitation the rights to\nuse, copy, modify, merge, publish, distribute, sublicense, and/or sell copies\nof the Software, and to permit persons to whom the Software is furnished to do\nso, subject to the following conditions:\n\nThe above copyright notice and this permission notice shall be included in all\ncopies or substantial portions of the Software.\n\nTHE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR\nIMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,\nFITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE\nAUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER\nLIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,\nOUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE\nSOFTWARE.\n',
287 silly install resolved     readmeFilename: 'Readme.md',
287 silly install resolved     bugs: { url: 'https://github.com/vesln/temporary/issues' },
287 silly install resolved     _id: 'temporary@0.0.8',
287 silly install resolved     dist:
287 silly install resolved      { shasum: 'a18a981d28ba8ca36027fb3c30538c3ecb740ac0',
287 silly install resolved        tarball: 'http://registry.npmjs.org/temporary/-/temporary-0.0.8.tgz' },
287 silly install resolved     _from: 'temporary@>=0.0.4 <0.1.0',
287 silly install resolved     _npmVersion: '1.2.30',
287 silly install resolved     _npmUser: { name: 'vesln', email: 'hi@vesln.com' },
287 silly install resolved     maintainers: [ [Object] ],
287 silly install resolved     directories: {},
287 silly install resolved     _shasum: 'a18a981d28ba8ca36027fb3c30538c3ecb740ac0',
287 silly install resolved     _resolved: 'https://registry.npmjs.org/temporary/-/temporary-0.0.8.tgz' },
287 silly install resolved   { name: 'phantomjs',
287 silly install resolved     version: '1.9.17',
287 silly install resolved     keywords: [ 'phantomjs', 'headless', 'webkit' ],
287 silly install resolved     description: 'Headless WebKit with JS API',
287 silly install resolved     homepage: 'https://github.com/Medium/phantomjs',
287 silly install resolved     repository: { type: 'git', url: 'git://github.com/Medium/phantomjs.git' },
287 silly install resolved     licenses: [ [Object] ],
287 silly install resolved     author:
287 silly install resolved      { name: 'Dan Pupius',
287 silly install resolved        email: 'dan@obvious.com',
287 silly install resolved        url: 'http://pupius.co.uk' },
287 silly install resolved     maintainers: [ [Object], [Object], [Object] ],
287 silly install resolved     main: 'lib/phantomjs',
287 silly install resolved     bin: { phantomjs: './bin/phantomjs' },
287 silly install resolved     scripts:
287 silly install resolved      { install: 'node install.js',
287 silly install resolved        test: 'nodeunit --reporter=minimal test/tests.js' },
287 silly install resolved     dependencies:
287 silly install resolved      { 'adm-zip': '0.4.4',
287 silly install resolved        'fs-extra': '~0.18',
287 silly install resolved        kew: '0.4.0',
287 silly install resolved        npmconf: '2.1.1',
287 silly install resolved        progress: '1.1.8',
287 silly install resolved        request: '2.42.0',
287 silly install resolved        'request-progress': '0.3.1',
287 silly install resolved        which: '~1.0.5' },
287 silly install resolved     devDependencies: { nodeunit: '0.9.0' },
287 silly install resolved     gitHead: '0d8bea7405694884717c59a286252a81c9f11d90',
287 silly install resolved     bugs: { url: 'https://github.com/Medium/phantomjs/issues' },
287 silly install resolved     _id: 'phantomjs@1.9.17',
287 silly install resolved     _shasum: '80e18e6a6270230456197e8a23416e687140cdc0',
287 silly install resolved     _from: 'phantomjs@>=1.9.0-1 <1.10.0',
287 silly install resolved     _npmVersion: '2.5.1',
287 silly install resolved     _nodeVersion: '0.12.0',
287 silly install resolved     _npmUser: { name: 'nicks', email: 'nicholas.j.santos@gmail.com' },
287 silly install resolved     dist:
287 silly install resolved      { shasum: '80e18e6a6270230456197e8a23416e687140cdc0',
287 silly install resolved        tarball: 'http://registry.npmjs.org/phantomjs/-/phantomjs-1.9.17.tgz' },
287 silly install resolved     directories: {},
287 silly install resolved     _resolved: 'https://registry.npmjs.org/phantomjs/-/phantomjs-1.9.17.tgz' },
287 silly install resolved   { name: 'semver',
287 silly install resolved     version: '1.0.14',
287 silly install resolved     description: 'The semantic version parser used by npm.',
287 silly install resolved     main: 'semver.js',
287 silly install resolved     scripts: { test: 'tap test.js' },
287 silly install resolved     devDependencies: { tap: '0.x >=0.0.4' },
287 silly install resolved     license:
287 silly install resolved      { type: 'MIT',
287 silly install resolved        url: 'https://github.com/isaacs/semver/raw/master/LICENSE' },
287 silly install resolved     repository: { type: 'git', url: 'git://github.com/isaacs/node-semver.git' },
287 silly install resolved     bin: { semver: './bin/semver' },
287 silly install resolved     _npmUser: { name: 'isaacs', email: 'i@izs.me' },
287 silly install resolved     _id: 'semver@1.0.14',
287 silly install resolved     dependencies: {},
287 silly install resolved     optionalDependencies: {},
287 silly install resolved     engines: { node: '*' },
287 silly install resolved     _engineSupported: true,
287 silly install resolved     _npmVersion: '1.1.22',
287 silly install resolved     _nodeVersion: 'v0.7.9',
287 silly install resolved     _defaultsLoaded: true,
287 silly install resolved     dist:
287 silly install resolved      { shasum: 'cac5e2d55a6fbf958cb220ae844045071c78f676',
287 silly install resolved        tarball: 'http://registry.npmjs.org/semver/-/semver-1.0.14.tgz' },
287 silly install resolved     maintainers: [ [Object] ],
287 silly install resolved     directories: {},
287 silly install resolved     _shasum: 'cac5e2d55a6fbf958cb220ae844045071c78f676',
287 silly install resolved     _resolved: 'https://registry.npmjs.org/semver/-/semver-1.0.14.tgz',
287 silly install resolved     _from: 'semver@>=1.0.14 <1.1.0' } ]
288 info install eventemitter2@0.4.14 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs
289 info install temporary@0.0.8 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs
290 info install phantomjs@1.9.17 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs
291 info install semver@1.0.14 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs
292 info installOne eventemitter2@0.4.14
293 verbose installOne of eventemitter2 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs not in flight; installing
294 info installOne temporary@0.0.8
295 verbose installOne of temporary to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs not in flight; installing
296 info installOne phantomjs@1.9.17
297 verbose installOne of phantomjs to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs not in flight; installing
298 info installOne semver@1.0.14
299 verbose installOne of semver to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs not in flight; installing
300 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\phantomjs-384642f799066993.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
301 silly install write writing phantomjs 1.9.17 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
302 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\semver-210189ca0443d364.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\semver
303 silly install write writing semver 1.0.14 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\semver
304 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\temporary-076aa4d1c80d08fb.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary
305 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\eventemitter2-5546a9642dac36de.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\eventemitter2
306 silly install write writing temporary 0.0.8 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary
307 silly install write writing eventemitter2 0.4.14 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\eventemitter2
308 silly cache addNamed cb eventemitter2@0.4.14
309 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\eventemitter2
310 silly cache addNamed cb phantomjs@1.9.17
311 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
312 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\eventemitter2
313 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
314 silly cache addNamed cb semver@1.0.14
315 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\semver
316 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\eventemitter2\0.4.14\package.tgz
317 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\eventemitter2
318 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\eventemitter2
319 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\phantomjs\1.9.17\package.tgz
320 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
321 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
322 silly cache addNamed cb temporary@0.0.8
323 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary
324 silly gunzTarPerm modes [ '777', '666' ]
325 silly gunzTarPerm modes [ '777', '666' ]
326 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\semver
327 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary
328 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\semver\1.0.14\package.tgz
329 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\semver
330 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\semver
331 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\temporary\0.0.8\package.tgz
332 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary
333 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary
334 silly gunzTarPerm modes [ '777', '666' ]
335 silly gunzTarPerm modes [ '777', '666' ]
336 silly gunzTarPerm extractEntry package.json
337 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
338 silly gunzTarPerm extractEntry package.json
339 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
340 silly gunzTarPerm extractEntry .npmignore
341 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
342 silly gunzTarPerm extractEntry README.md
343 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
344 silly gunzTarPerm extractEntry README.md
345 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
346 silly gunzTarPerm extractEntry index.js
347 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
348 silly gunzTarPerm extractEntry package.json
349 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
350 silly gunzTarPerm extractEntry package.json
351 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
352 silly gunzTarPerm extractEntry README.md
353 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
354 silly gunzTarPerm extractEntry LICENSE
355 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
356 silly gunzTarPerm extractEntry .npmignore
357 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
358 silly gunzTarPerm extractEntry index.js
359 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
360 silly gunzTarPerm extractEntry lib/eventemitter2.js
361 silly gunzTarPerm modified mode [ 'lib/eventemitter2.js', 420, 438 ]
362 silly gunzTarPerm extractEntry install.js
363 silly gunzTarPerm modified mode [ 'install.js', 420, 438 ]
364 silly gunzTarPerm extractEntry .jshintrc
365 silly gunzTarPerm modified mode [ '.jshintrc', 420, 438 ]
366 silly gunzTarPerm extractEntry .travis.yml
367 silly gunzTarPerm modified mode [ '.travis.yml', 420, 438 ]
368 silly gunzTarPerm extractEntry LICENSE.txt
369 silly gunzTarPerm modified mode [ 'LICENSE.txt', 420, 438 ]
370 silly gunzTarPerm extractEntry bin/phantomjs
371 silly gunzTarPerm modified mode [ 'bin/phantomjs', 493, 511 ]
372 silly gunzTarPerm extractEntry lib/phantomjs.js
373 silly gunzTarPerm modified mode [ 'lib/phantomjs.js', 420, 438 ]
374 silly gunzTarPerm extractEntry test/exit.js
375 silly gunzTarPerm modified mode [ 'test/exit.js', 420, 438 ]
376 silly gunzTarPerm extractEntry test/loadspeed.js
377 silly gunzTarPerm modified mode [ 'test/loadspeed.js', 420, 438 ]
378 silly gunzTarPerm extractEntry test/tests.js
379 silly gunzTarPerm modified mode [ 'test/tests.js', 420, 438 ]
380 silly gunzTarPerm extractEntry semver.js
381 silly gunzTarPerm modified mode [ 'semver.js', 420, 438 ]
382 silly gunzTarPerm extractEntry test.js
383 silly gunzTarPerm modified mode [ 'test.js', 420, 438 ]
384 silly gunzTarPerm extractEntry bin/semver
385 silly gunzTarPerm modified mode [ 'bin/semver', 493, 511 ]
386 silly gunzTarPerm extractEntry .travis.yml
387 silly gunzTarPerm modified mode [ '.travis.yml', 420, 438 ]
388 silly gunzTarPerm extractEntry examples/dir.js
389 silly gunzTarPerm modified mode [ 'examples/dir.js', 420, 438 ]
390 silly gunzTarPerm extractEntry examples/file.js
391 silly gunzTarPerm modified mode [ 'examples/file.js', 420, 438 ]
392 silly gunzTarPerm extractEntry History.md
393 silly gunzTarPerm modified mode [ 'History.md', 420, 438 ]
394 silly gunzTarPerm extractEntry lib/base.js
395 silly gunzTarPerm modified mode [ 'lib/base.js', 420, 438 ]
396 silly gunzTarPerm extractEntry lib/detector.js
397 silly gunzTarPerm modified mode [ 'lib/detector.js', 420, 438 ]
398 silly gunzTarPerm extractEntry lib/dir.js
399 silly gunzTarPerm modified mode [ 'lib/dir.js', 420, 438 ]
400 silly gunzTarPerm extractEntry lib/file.js
401 silly gunzTarPerm modified mode [ 'lib/file.js', 420, 438 ]
402 info preinstall eventemitter2@0.4.14
403 silly install resolved []
404 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\eventemitter2
405 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\eventemitter2
406 verbose linkStuff [ false,
406 verbose linkStuff   false,
406 verbose linkStuff   false,
406 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules' ]
407 info linkStuff eventemitter2@0.4.14
408 silly gunzTarPerm extractEntry lib/generator.js
409 silly gunzTarPerm modified mode [ 'lib/generator.js', 420, 438 ]
410 verbose linkBins eventemitter2@0.4.14
411 verbose linkMans eventemitter2@0.4.14
412 verbose rebuildBundles eventemitter2@0.4.14
413 info install eventemitter2@0.4.14
414 info postinstall eventemitter2@0.4.14
415 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\eventemitter2-5546a9642dac36de.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\eventemitter2
416 silly gunzTarPerm extractEntry Makefile
417 silly gunzTarPerm modified mode [ 'Makefile', 420, 438 ]
418 silly gunzTarPerm extractEntry Readme.md
419 silly gunzTarPerm modified mode [ 'Readme.md', 420, 438 ]
420 silly gunzTarPerm extractEntry test/base.test.js
421 silly gunzTarPerm modified mode [ 'test/base.test.js', 420, 438 ]
422 silly gunzTarPerm extractEntry test/detector.test.js
423 silly gunzTarPerm modified mode [ 'test/detector.test.js', 420, 438 ]
424 silly gunzTarPerm extractEntry test/dir.test.js
425 silly gunzTarPerm modified mode [ 'test/dir.test.js', 420, 438 ]
426 silly gunzTarPerm extractEntry test/file.test.js
427 silly gunzTarPerm modified mode [ 'test/file.test.js', 420, 438 ]
428 info preinstall semver@1.0.14
429 silly gunzTarPerm extractEntry test/generator.test.js
430 silly gunzTarPerm modified mode [ 'test/generator.test.js', 420, 438 ]
431 silly install resolved []
432 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\semver
433 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\semver
434 verbose linkStuff [ false,
434 verbose linkStuff   false,
434 verbose linkStuff   false,
434 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules' ]
435 info linkStuff semver@1.0.14
436 verbose linkBins semver@1.0.14
437 verbose link bins [ { semver: './bin/semver' },
437 verbose link bins   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\.bin',
437 verbose link bins   false ]
438 verbose linkMans semver@1.0.14
439 verbose rebuildBundles semver@1.0.14
440 info install semver@1.0.14
441 info postinstall semver@1.0.14
442 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\semver-210189ca0443d364.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\semver
443 info preinstall phantomjs@1.9.17
444 silly prepareForInstallMany adding adm-zip@0.4.4 from phantomjs dependencies
445 silly prepareForInstallMany adding fs-extra@~0.18 from phantomjs dependencies
446 silly prepareForInstallMany adding kew@0.4.0 from phantomjs dependencies
447 silly prepareForInstallMany adding npmconf@2.1.1 from phantomjs dependencies
448 silly prepareForInstallMany adding progress@1.1.8 from phantomjs dependencies
449 silly prepareForInstallMany adding request@2.42.0 from phantomjs dependencies
450 silly prepareForInstallMany adding request-progress@0.3.1 from phantomjs dependencies
451 silly prepareForInstallMany adding which@~1.0.5 from phantomjs dependencies
452 silly cache add args [ 'adm-zip@0.4.4', null ]
453 verbose cache add spec adm-zip@0.4.4
454 silly cache add args [ 'fs-extra@~0.18', null ]
455 verbose cache add spec fs-extra@~0.18
456 silly cache add parsed spec { raw: 'adm-zip@0.4.4',
456 silly cache add   scope: null,
456 silly cache add   name: 'adm-zip',
456 silly cache add   rawSpec: '0.4.4',
456 silly cache add   spec: '0.4.4',
456 silly cache add   type: 'version' }
457 verbose addNamed adm-zip@0.4.4
458 silly addNamed semver.valid 0.4.4
459 silly addNamed semver.validRange 0.4.4
460 silly mapToRegistry name adm-zip
461 silly mapToRegistry using default registry
462 silly mapToRegistry registry https://registry.npmjs.org/
463 silly mapToRegistry uri https://registry.npmjs.org/adm-zip
464 verbose addNameVersion registry:https://registry.npmjs.org/adm-zip not in flight; fetching
465 silly cache add parsed spec { raw: 'fs-extra@~0.18',
465 silly cache add   scope: null,
465 silly cache add   name: 'fs-extra',
465 silly cache add   rawSpec: '~0.18',
465 silly cache add   spec: '>=0.18.0 <0.19.0',
465 silly cache add   type: 'range' }
466 verbose addNamed fs-extra@>=0.18.0 <0.19.0
467 silly addNamed semver.valid null
468 silly addNamed semver.validRange >=0.18.0 <0.19.0
469 silly addNameRange { name: 'fs-extra', range: '>=0.18.0 <0.19.0', hasData: false }
470 silly mapToRegistry name fs-extra
471 silly mapToRegistry using default registry
472 silly mapToRegistry registry https://registry.npmjs.org/
473 silly mapToRegistry uri https://registry.npmjs.org/fs-extra
474 verbose addNameRange registry:https://registry.npmjs.org/fs-extra not in flight; fetching
475 silly cache add args [ 'kew@0.4.0', null ]
476 verbose cache add spec kew@0.4.0
477 silly cache add parsed spec { raw: 'kew@0.4.0',
477 silly cache add   scope: null,
477 silly cache add   name: 'kew',
477 silly cache add   rawSpec: '0.4.0',
477 silly cache add   spec: '0.4.0',
477 silly cache add   type: 'version' }
478 verbose addNamed kew@0.4.0
479 silly addNamed semver.valid 0.4.0
480 silly addNamed semver.validRange 0.4.0
481 silly mapToRegistry name kew
482 silly mapToRegistry using default registry
483 silly mapToRegistry registry https://registry.npmjs.org/
484 silly mapToRegistry uri https://registry.npmjs.org/kew
485 verbose addNameVersion registry:https://registry.npmjs.org/kew not in flight; fetching
486 silly cache add args [ 'npmconf@2.1.1', null ]
487 verbose cache add spec npmconf@2.1.1
488 silly cache add parsed spec { raw: 'npmconf@2.1.1',
488 silly cache add   scope: null,
488 silly cache add   name: 'npmconf',
488 silly cache add   rawSpec: '2.1.1',
488 silly cache add   spec: '2.1.1',
488 silly cache add   type: 'version' }
489 verbose addNamed npmconf@2.1.1
490 silly addNamed semver.valid 2.1.1
491 silly addNamed semver.validRange 2.1.1
492 silly mapToRegistry name npmconf
493 silly mapToRegistry using default registry
494 silly mapToRegistry registry https://registry.npmjs.org/
495 silly mapToRegistry uri https://registry.npmjs.org/npmconf
496 verbose addNameVersion registry:https://registry.npmjs.org/npmconf not in flight; fetching
497 silly cache add args [ 'progress@1.1.8', null ]
498 verbose cache add spec progress@1.1.8
499 silly cache add parsed spec { raw: 'progress@1.1.8',
499 silly cache add   scope: null,
499 silly cache add   name: 'progress',
499 silly cache add   rawSpec: '1.1.8',
499 silly cache add   spec: '1.1.8',
499 silly cache add   type: 'version' }
500 verbose addNamed progress@1.1.8
501 silly addNamed semver.valid 1.1.8
502 silly addNamed semver.validRange 1.1.8
503 silly mapToRegistry name progress
504 silly mapToRegistry using default registry
505 silly mapToRegistry registry https://registry.npmjs.org/
506 silly mapToRegistry uri https://registry.npmjs.org/progress
507 verbose addNameVersion registry:https://registry.npmjs.org/progress not in flight; fetching
508 silly cache add args [ 'request@2.42.0', null ]
509 verbose cache add spec request@2.42.0
510 silly cache add parsed spec { raw: 'request@2.42.0',
510 silly cache add   scope: null,
510 silly cache add   name: 'request',
510 silly cache add   rawSpec: '2.42.0',
510 silly cache add   spec: '2.42.0',
510 silly cache add   type: 'version' }
511 verbose addNamed request@2.42.0
512 silly addNamed semver.valid 2.42.0
513 silly addNamed semver.validRange 2.42.0
514 silly mapToRegistry name request
515 silly mapToRegistry using default registry
516 silly mapToRegistry registry https://registry.npmjs.org/
517 silly mapToRegistry uri https://registry.npmjs.org/request
518 verbose addNameVersion registry:https://registry.npmjs.org/request not in flight; fetching
519 silly cache add args [ 'request-progress@0.3.1', null ]
520 verbose cache add spec request-progress@0.3.1
521 silly cache add parsed spec { raw: 'request-progress@0.3.1',
521 silly cache add   scope: null,
521 silly cache add   name: 'request-progress',
521 silly cache add   rawSpec: '0.3.1',
521 silly cache add   spec: '0.3.1',
521 silly cache add   type: 'version' }
522 verbose addNamed request-progress@0.3.1
523 silly addNamed semver.valid 0.3.1
524 silly addNamed semver.validRange 0.3.1
525 silly mapToRegistry name request-progress
526 silly mapToRegistry using default registry
527 silly mapToRegistry registry https://registry.npmjs.org/
528 silly mapToRegistry uri https://registry.npmjs.org/request-progress
529 verbose addNameVersion registry:https://registry.npmjs.org/request-progress not in flight; fetching
530 silly cache add args [ 'which@~1.0.5', null ]
531 verbose cache add spec which@~1.0.5
532 silly cache add parsed spec { raw: 'which@~1.0.5',
532 silly cache add   scope: null,
532 silly cache add   name: 'which',
532 silly cache add   rawSpec: '~1.0.5',
532 silly cache add   spec: '>=1.0.5 <1.1.0',
532 silly cache add   type: 'range' }
533 verbose addNamed which@>=1.0.5 <1.1.0
534 silly addNamed semver.valid null
535 silly addNamed semver.validRange >=1.0.5 <1.1.0
536 silly addNameRange { name: 'which', range: '>=1.0.5 <1.1.0', hasData: false }
537 silly mapToRegistry name which
538 silly mapToRegistry using default registry
539 silly mapToRegistry registry https://registry.npmjs.org/
540 silly mapToRegistry uri https://registry.npmjs.org/which
541 verbose addNameRange registry:https://registry.npmjs.org/which not in flight; fetching
542 verbose request uri https://registry.npmjs.org/fs-extra
543 verbose request no auth needed
544 info attempt registry request try #1 at 21:51:31
545 http request GET https://registry.npmjs.org/fs-extra
546 verbose request uri https://registry.npmjs.org/kew
547 verbose request no auth needed
548 info attempt registry request try #1 at 21:51:31
549 http request GET https://registry.npmjs.org/kew
550 verbose request uri https://registry.npmjs.org/npmconf
551 verbose request no auth needed
552 info attempt registry request try #1 at 21:51:31
553 http request GET https://registry.npmjs.org/npmconf
554 verbose request uri https://registry.npmjs.org/request-progress
555 verbose request no auth needed
556 info attempt registry request try #1 at 21:51:31
557 http request GET https://registry.npmjs.org/request-progress
558 verbose request uri https://registry.npmjs.org/which
559 verbose request no auth needed
560 info attempt registry request try #1 at 21:51:31
561 verbose etag "96S32KNGR7RC2G6UDCTQWOHI9"
562 http request GET https://registry.npmjs.org/which
563 verbose request uri https://registry.npmjs.org/progress
564 verbose request no auth needed
565 info attempt registry request try #1 at 21:51:31
566 verbose etag "EHJ94QBI8POMIN1U32Z5ENQ1H"
567 http request GET https://registry.npmjs.org/progress
568 verbose request uri https://registry.npmjs.org/adm-zip
569 verbose request no auth needed
570 info attempt registry request try #1 at 21:51:31
571 verbose etag "2H01DETXZL4WZRRU16W018UD0"
572 http request GET https://registry.npmjs.org/adm-zip
573 verbose request uri https://registry.npmjs.org/request
574 verbose request no auth needed
575 info attempt registry request try #1 at 21:51:31
576 verbose etag "CGQ4P142QW30LWZM474AIPBLD"
577 http request GET https://registry.npmjs.org/request
578 info preinstall temporary@0.0.8
579 silly prepareForInstallMany adding package@>= 1.0.0 < 1.2.0 from temporary dependencies
580 silly cache add args [ 'package@>= 1.0.0 < 1.2.0', null ]
581 verbose cache add spec package@>= 1.0.0 < 1.2.0
582 silly cache add parsed spec { raw: 'package@>= 1.0.0 < 1.2.0',
582 silly cache add   scope: null,
582 silly cache add   name: 'package',
582 silly cache add   rawSpec: '>= 1.0.0 < 1.2.0',
582 silly cache add   spec: '>=1.0.0 <1.2.0',
582 silly cache add   type: 'range' }
583 verbose addNamed package@>=1.0.0 <1.2.0
584 silly addNamed semver.valid null
585 silly addNamed semver.validRange >=1.0.0 <1.2.0
586 silly addNameRange { name: 'package', range: '>=1.0.0 <1.2.0', hasData: false }
587 silly mapToRegistry name package
588 silly mapToRegistry using default registry
589 silly mapToRegistry registry https://registry.npmjs.org/
590 silly mapToRegistry uri https://registry.npmjs.org/package
591 verbose addNameRange registry:https://registry.npmjs.org/package not in flight; fetching
592 verbose request uri https://registry.npmjs.org/package
593 verbose request no auth needed
594 info attempt registry request try #1 at 21:51:31
595 http request GET https://registry.npmjs.org/package
596 http 304 https://registry.npmjs.org/which
597 silly get cb [ 304,
597 silly get   { date: 'Wed, 03 Jun 2015 13:52:50 GMT',
597 silly get     via: '1.1 varnish',
597 silly get     'cache-control': 'max-age=60',
597 silly get     etag: '"96S32KNGR7RC2G6UDCTQWOHI9"',
597 silly get     age: '39',
597 silly get     connection: 'keep-alive',
597 silly get     'x-served-by': 'cache-lax1428-LAX',
597 silly get     'x-cache': 'HIT',
597 silly get     'x-cache-hits': '1',
597 silly get     'x-timer': 'S1433339570.666873,VS0,VE0',
597 silly get     vary: 'Accept' } ]
598 verbose etag https://registry.npmjs.org/which from cache
599 verbose get saving which to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\which\.cache.json
600 http 304 https://registry.npmjs.org/progress
601 silly get cb [ 304,
601 silly get   { date: 'Wed, 03 Jun 2015 13:52:50 GMT',
601 silly get     via: '1.1 varnish',
601 silly get     'cache-control': 'max-age=60',
601 silly get     etag: '"EHJ94QBI8POMIN1U32Z5ENQ1H"',
601 silly get     age: '21',
601 silly get     connection: 'keep-alive',
601 silly get     'x-served-by': 'cache-lax1434-LAX',
601 silly get     'x-cache': 'HIT',
601 silly get     'x-cache-hits': '1',
601 silly get     'x-timer': 'S1433339570.667700,VS0,VE0',
601 silly get     vary: 'Accept' } ]
602 verbose etag https://registry.npmjs.org/progress from cache
603 verbose get saving progress to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\progress\.cache.json
604 silly addNameRange number 2 { name: 'which', range: '>=1.0.5 <1.1.0', hasData: true }
605 silly addNameRange versions [ 'which',
605 silly addNameRange   [ '1.0.0',
605 silly addNameRange     '1.0.1',
605 silly addNameRange     '1.0.2',
605 silly addNameRange     '1.0.3',
605 silly addNameRange     '1.0.5',
605 silly addNameRange     '1.0.6',
605 silly addNameRange     '1.0.7',
605 silly addNameRange     '1.0.8',
605 silly addNameRange     '1.0.9',
605 silly addNameRange     '1.1.0',
605 silly addNameRange     '1.1.1' ] ]
606 verbose addNamed which@1.0.9
607 silly addNamed semver.valid 1.0.9
608 silly addNamed semver.validRange 1.0.9
609 silly cache afterAdd which@1.0.9
610 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\which\1.0.9\package\package.json not in flight; writing
611 silly cache afterAdd progress@1.1.8
612 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\progress\1.1.8\package\package.json not in flight; writing
613 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\which\1.0.9\package\package.json written
614 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\progress\1.1.8\package\package.json written
615 http 200 https://registry.npmjs.org/request-progress
616 silly get cb [ 200,
616 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
616 silly get     etag: '"45Z3LXVQC1VF2WIHD73CKTE0J"',
616 silly get     'content-type': 'application/json',
616 silly get     'cache-control': 'max-age=60',
616 silly get     'content-length': '22067',
616 silly get     'accept-ranges': 'bytes',
616 silly get     date: 'Wed, 03 Jun 2015 13:52:50 GMT',
616 silly get     via: '1.1 varnish',
616 silly get     age: '36',
616 silly get     connection: 'keep-alive',
616 silly get     'x-served-by': 'cache-lax1422-LAX',
616 silly get     'x-cache': 'HIT',
616 silly get     'x-cache-hits': '1',
616 silly get     'x-timer': 'S1433339570.643046,VS0,VE0',
616 silly get     vary: 'Accept' } ]
617 verbose get saving request-progress to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\request-progress\.cache.json
618 silly mapToRegistry name request-progress
619 silly mapToRegistry using default registry
620 silly mapToRegistry registry https://registry.npmjs.org/
621 silly mapToRegistry uri https://registry.npmjs.org/request-progress
622 verbose addRemoteTarball https://registry.npmjs.org/request-progress/-/request-progress-0.3.1.tgz not in flight; adding
623 verbose addRemoteTarball [ 'https://registry.npmjs.org/request-progress/-/request-progress-0.3.1.tgz',
623 verbose addRemoteTarball   '0721c105d8a96ac6b2ce8b2c89ae2d5ecfcf6b3a' ]
624 info retry fetch attempt 1 at 21:51:33
625 info attempt registry request try #1 at 21:51:33
626 http fetch GET https://registry.npmjs.org/request-progress/-/request-progress-0.3.1.tgz
627 http 200 https://registry.npmjs.org/package
628 silly get cb [ 200,
628 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
628 silly get     etag: '"A8WMWYG9K0BSNIAMG3AHIAHJH"',
628 silly get     'content-type': 'application/json',
628 silly get     'cache-control': 'max-age=60',
628 silly get     'content-length': '5689',
628 silly get     'accept-ranges': 'bytes',
628 silly get     date: 'Wed, 03 Jun 2015 13:52:51 GMT',
628 silly get     via: '1.1 varnish',
628 silly get     age: '0',
628 silly get     connection: 'keep-alive',
628 silly get     'x-served-by': 'cache-lax1428-LAX',
628 silly get     'x-cache': 'HIT',
628 silly get     'x-cache-hits': '1',
628 silly get     'x-timer': 'S1433339571.301764,VS0,VE326',
628 silly get     vary: 'Accept' } ]
629 verbose get saving package to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\package\.cache.json
630 silly addNameRange number 2 { name: 'package', range: '>=1.0.0 <1.2.0', hasData: true }
631 silly addNameRange versions [ 'package', [ '0.0.1', '0.0.3', '1.0.0', '1.0.1' ] ]
632 verbose addNamed package@1.0.1
633 silly addNamed semver.valid 1.0.1
634 silly addNamed semver.validRange 1.0.1
635 silly mapToRegistry name package
636 silly mapToRegistry using default registry
637 silly mapToRegistry registry https://registry.npmjs.org/
638 silly mapToRegistry uri https://registry.npmjs.org/package
639 verbose addRemoteTarball https://registry.npmjs.org/package/-/package-1.0.1.tgz not in flight; adding
640 verbose addRemoteTarball [ 'https://registry.npmjs.org/package/-/package-1.0.1.tgz',
640 verbose addRemoteTarball   'd25a1f99e2506dcb27d6704b83dca8a312e4edcc' ]
641 info retry fetch attempt 1 at 21:51:33
642 info attempt registry request try #1 at 21:51:33
643 http fetch GET https://registry.npmjs.org/package/-/package-1.0.1.tgz
644 http 200 https://registry.npmjs.org/kew
645 silly get cb [ 200,
645 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
645 silly get     etag: '"A49JBILC62EWHXAPGVNCHWAYF"',
645 silly get     'content-type': 'application/json',
645 silly get     'cache-control': 'max-age=60',
645 silly get     'content-length': '33777',
645 silly get     'accept-ranges': 'bytes',
645 silly get     date: 'Wed, 03 Jun 2015 13:52:50 GMT',
645 silly get     via: '1.1 varnish',
645 silly get     age: '0',
645 silly get     connection: 'keep-alive',
645 silly get     'x-served-by': 'cache-lax1434-LAX',
645 silly get     'x-cache': 'HIT',
645 silly get     'x-cache-hits': '1',
645 silly get     'x-timer': 'S1433339570.634650,VS0,VE82',
645 silly get     vary: 'Accept' } ]
646 verbose get saving kew to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\kew\.cache.json
647 silly mapToRegistry name kew
648 silly mapToRegistry using default registry
649 silly mapToRegistry registry https://registry.npmjs.org/
650 silly mapToRegistry uri https://registry.npmjs.org/kew
651 verbose addRemoteTarball https://registry.npmjs.org/kew/-/kew-0.4.0.tgz not in flight; adding
652 verbose addRemoteTarball [ 'https://registry.npmjs.org/kew/-/kew-0.4.0.tgz',
652 verbose addRemoteTarball   'da97484f1b06502146f3c60cec05ac6012cd993f' ]
653 info retry fetch attempt 1 at 21:51:33
654 info attempt registry request try #1 at 21:51:33
655 http fetch GET https://registry.npmjs.org/kew/-/kew-0.4.0.tgz
656 http 200 https://registry.npmjs.org/adm-zip
657 silly get cb [ 200,
657 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
657 silly get     etag: '"4PM0IMN2J4WPSJ1V0E956HU4Q"',
657 silly get     'content-type': 'application/json',
657 silly get     'cache-control': 'max-age=60',
657 silly get     'content-length': '21382',
657 silly get     'accept-ranges': 'bytes',
657 silly get     date: 'Wed, 03 Jun 2015 13:52:50 GMT',
657 silly get     via: '1.1 varnish',
657 silly get     age: '0',
657 silly get     connection: 'keep-alive',
657 silly get     'x-served-by': 'cache-lax1432-LAX',
657 silly get     'x-cache': 'HIT',
657 silly get     'x-cache-hits': '1',
657 silly get     'x-timer': 'S1433339570.674297,VS0,VE251',
657 silly get     vary: 'Accept' } ]
658 verbose get saving adm-zip to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\adm-zip\.cache.json
659 silly mapToRegistry name adm-zip
660 silly mapToRegistry using default registry
661 silly mapToRegistry registry https://registry.npmjs.org/
662 silly mapToRegistry uri https://registry.npmjs.org/adm-zip
663 verbose addRemoteTarball https://registry.npmjs.org/adm-zip/-/adm-zip-0.4.4.tgz not in flight; adding
664 verbose addRemoteTarball [ 'https://registry.npmjs.org/adm-zip/-/adm-zip-0.4.4.tgz',
664 verbose addRemoteTarball   'a61ed5ae6905c3aea58b3a657d25033091052736' ]
665 info retry fetch attempt 1 at 21:51:33
666 info attempt registry request try #1 at 21:51:33
667 http fetch GET https://registry.npmjs.org/adm-zip/-/adm-zip-0.4.4.tgz
668 http 200 https://registry.npmjs.org/request
669 silly get cb [ 200,
669 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
669 silly get     etag: '"5KYWC9OPW57H7RUCICZBZYSSK"',
669 silly get     'content-type': 'application/json',
669 silly get     'cache-control': 'max-age=60',
669 silly get     'content-length': '152512',
669 silly get     'accept-ranges': 'bytes',
669 silly get     date: 'Wed, 03 Jun 2015 13:52:50 GMT',
669 silly get     via: '1.1 varnish',
669 silly get     age: '47',
669 silly get     connection: 'keep-alive',
669 silly get     'x-served-by': 'cache-lax1422-LAX',
669 silly get     'x-cache': 'HIT',
669 silly get     'x-cache-hits': '2',
669 silly get     'x-timer': 'S1433339570.676863,VS0,VE0',
669 silly get     vary: 'Accept' } ]
670 verbose get saving request to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\request\.cache.json
671 silly mapToRegistry name request
672 silly mapToRegistry using default registry
673 silly mapToRegistry registry https://registry.npmjs.org/
674 silly mapToRegistry uri https://registry.npmjs.org/request
675 verbose addRemoteTarball https://registry.npmjs.org/request/-/request-2.42.0.tgz not in flight; adding
676 verbose addRemoteTarball [ 'https://registry.npmjs.org/request/-/request-2.42.0.tgz',
676 verbose addRemoteTarball   '572bd0148938564040ac7ab148b96423a063304a' ]
677 http 200 https://registry.npmjs.org/npmconf
678 silly get cb [ 200,
678 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
678 silly get     etag: '"3W713A5B19AS7LUMV9DWD0DMV"',
678 silly get     'content-type': 'application/json',
678 silly get     'cache-control': 'max-age=60',
678 silly get     'content-length': '75565',
678 silly get     'accept-ranges': 'bytes',
678 silly get     date: 'Wed, 03 Jun 2015 13:52:50 GMT',
678 silly get     via: '1.1 varnish',
678 silly get     age: '0',
678 silly get     connection: 'keep-alive',
678 silly get     'x-served-by': 'cache-lax1432-LAX',
678 silly get     'x-cache': 'HIT',
678 silly get     'x-cache-hits': '1',
678 silly get     'x-timer': 'S1433339570.639608,VS0,VE82',
678 silly get     vary: 'Accept' } ]
679 verbose get saving npmconf to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\npmconf\.cache.json
680 http fetch 200 https://registry.npmjs.org/request-progress/-/request-progress-0.3.1.tgz
681 info retry fetch attempt 1 at 21:51:34
682 info attempt registry request try #1 at 21:51:34
683 http fetch GET https://registry.npmjs.org/request/-/request-2.42.0.tgz
684 silly fetchAndShaCheck shasum 0721c105d8a96ac6b2ce8b2c89ae2d5ecfcf6b3a
685 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\request-progress\-\request-progress-0.3.1.tgz not in flight; adding
686 verbose addTmpTarball already have metadata; skipping unpack for request-progress@0.3.1
687 silly mapToRegistry name npmconf
688 silly mapToRegistry using default registry
689 silly mapToRegistry registry https://registry.npmjs.org/
690 silly mapToRegistry uri https://registry.npmjs.org/npmconf
691 verbose addRemoteTarball https://registry.npmjs.org/npmconf/-/npmconf-2.1.1.tgz not in flight; adding
692 verbose addRemoteTarball [ 'https://registry.npmjs.org/npmconf/-/npmconf-2.1.1.tgz',
692 verbose addRemoteTarball   'a266c7e5c56695eb7f55caf3a5a7328f24510dae' ]
693 info retry fetch attempt 1 at 21:51:34
694 info attempt registry request try #1 at 21:51:34
695 http fetch GET https://registry.npmjs.org/npmconf/-/npmconf-2.1.1.tgz
696 silly cache afterAdd request-progress@0.3.1
697 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\request-progress\0.3.1\package\package.json not in flight; writing
698 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\request-progress\0.3.1\package\package.json written
699 http fetch 200 https://registry.npmjs.org/package/-/package-1.0.1.tgz
700 silly fetchAndShaCheck shasum d25a1f99e2506dcb27d6704b83dca8a312e4edcc
701 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\package\-\package-1.0.1.tgz not in flight; adding
702 verbose addTmpTarball already have metadata; skipping unpack for package@1.0.1
703 silly cache afterAdd package@1.0.1
704 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\package\1.0.1\package\package.json not in flight; writing
705 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\package\1.0.1\package\package.json written
706 silly install resolved [ { name: 'package',
706 silly install resolved     version: '1.0.1',
706 silly install resolved     description: 'Easy package.json exports.',
706 silly install resolved     keywords: [ 'package.json' ],
706 silly install resolved     author: { name: 'Veselin Todorov', email: 'hi@vesln.com' },
706 silly install resolved     devDependencies: { mocha: '0.3.3', should: '0.3.2' },
706 silly install resolved     repository: { type: 'git', url: 'git://github.com/vesln/package.git' },
706 silly install resolved     homepage: 'http://github.com/vesln/package',
706 silly install resolved     scripts: { test: 'make test' },
706 silly install resolved     main: './lib/package',
706 silly install resolved     engines: { node: '>= 0.6.0' },
706 silly install resolved     _npmUser: { name: 'vesln', email: 'hi@vesln.com' },
706 silly install resolved     _id: 'package@1.0.1',
706 silly install resolved     dependencies: {},
706 silly install resolved     optionalDependencies: {},
706 silly install resolved     _engineSupported: true,
706 silly install resolved     _npmVersion: '1.1.4',
706 silly install resolved     _nodeVersion: 'v0.6.12',
706 silly install resolved     _defaultsLoaded: true,
706 silly install resolved     dist:
706 silly install resolved      { shasum: 'd25a1f99e2506dcb27d6704b83dca8a312e4edcc',
706 silly install resolved        tarball: 'http://registry.npmjs.org/package/-/package-1.0.1.tgz' },
706 silly install resolved     maintainers: [ [Object] ],
706 silly install resolved     directories: {},
706 silly install resolved     _shasum: 'd25a1f99e2506dcb27d6704b83dca8a312e4edcc',
706 silly install resolved     _resolved: 'https://registry.npmjs.org/package/-/package-1.0.1.tgz',
706 silly install resolved     _from: 'package@>=1.0.0 <1.2.0' } ]
707 info install package@1.0.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary
708 info installOne package@1.0.1
709 verbose installOne of package to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary not in flight; installing
710 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\package-8ae4a76a9368e360.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary\node_modules\package
711 silly install write writing package 1.0.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary\node_modules\package
712 silly cache addNamed cb package@1.0.1
713 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary\node_modules\package
714 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary\node_modules\package
715 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\package\1.0.1\package.tgz
716 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary\node_modules\package
717 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary\node_modules\package
718 silly gunzTarPerm modes [ '777', '666' ]
719 silly gunzTarPerm extractEntry .npmignore
720 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
721 silly gunzTarPerm extractEntry .travis.yml
722 silly gunzTarPerm modified mode [ '.travis.yml', 420, 438 ]
723 silly gunzTarPerm extractEntry examples/
724 silly gunzTarPerm modified mode [ 'examples/', 493, 511 ]
725 silly gunzTarPerm extractEntry examples/custom_path.js
726 silly gunzTarPerm modified mode [ 'examples/custom_path.js', 420, 438 ]
727 silly gunzTarPerm extractEntry examples/module.js
728 silly gunzTarPerm modified mode [ 'examples/module.js', 420, 438 ]
729 silly gunzTarPerm extractEntry History.md
730 silly gunzTarPerm modified mode [ 'History.md', 420, 438 ]
731 silly gunzTarPerm extractEntry lib/
732 silly gunzTarPerm modified mode [ 'lib/', 493, 511 ]
733 silly gunzTarPerm extractEntry lib/package.js
734 silly gunzTarPerm modified mode [ 'lib/package.js', 420, 438 ]
735 silly gunzTarPerm extractEntry Makefile
736 silly gunzTarPerm modified mode [ 'Makefile', 420, 438 ]
737 silly gunzTarPerm extractEntry package.json
738 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
739 silly gunzTarPerm extractEntry Readme.md
740 silly gunzTarPerm modified mode [ 'Readme.md', 420, 438 ]
741 silly gunzTarPerm extractEntry test/
742 silly gunzTarPerm modified mode [ 'test/', 493, 511 ]
743 silly gunzTarPerm extractEntry test/index.test.js
744 silly gunzTarPerm modified mode [ 'test/index.test.js', 420, 438 ]
745 silly gunzTarPerm extractEntry test/nested/
746 silly gunzTarPerm modified mode [ 'test/nested/', 493, 511 ]
747 silly gunzTarPerm extractEntry test/nested/two/
748 silly gunzTarPerm modified mode [ 'test/nested/two/', 493, 511 ]
749 silly gunzTarPerm extractEntry test/nested/two/nested.test.js
750 silly gunzTarPerm modified mode [ 'test/nested/two/nested.test.js', 420, 438 ]
751 silly gunzTarPerm extractEntry test/package.json
752 silly gunzTarPerm modified mode [ 'test/package.json', 420, 438 ]
753 silly gunzTarPerm extractEntry test/support/
754 silly gunzTarPerm modified mode [ 'test/support/', 493, 511 ]
755 silly gunzTarPerm extractEntry test/support/package.json
756 silly gunzTarPerm modified mode [ 'test/support/package.json', 420, 438 ]
757 info preinstall package@1.0.1
758 silly install resolved []
759 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary\node_modules\package
760 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary\node_modules\package
761 verbose linkStuff [ false,
761 verbose linkStuff   false,
761 verbose linkStuff   false,
761 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\temporary\\node_modules' ]
762 info linkStuff package@1.0.1
763 verbose linkBins package@1.0.1
764 verbose linkMans package@1.0.1
765 verbose rebuildBundles package@1.0.1
766 info install package@1.0.1
767 info postinstall package@1.0.1
768 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\package-8ae4a76a9368e360.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary\node_modules\package
769 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary
770 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary
771 verbose linkStuff [ false,
771 verbose linkStuff   false,
771 verbose linkStuff   false,
771 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules' ]
772 info linkStuff temporary@0.0.8
773 verbose linkBins temporary@0.0.8
774 verbose linkMans temporary@0.0.8
775 verbose rebuildBundles temporary@0.0.8
776 verbose rebuildBundles [ 'package' ]
777 info install temporary@0.0.8
778 info postinstall temporary@0.0.8
779 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\temporary-076aa4d1c80d08fb.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\temporary
780 http 200 https://registry.npmjs.org/fs-extra
781 silly get cb [ 200,
781 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
781 silly get     etag: '"75LEKRLM2KK02YZ7DHYERSR6Q"',
781 silly get     'content-type': 'application/json',
781 silly get     'cache-control': 'max-age=60',
781 silly get     'content-length': '76882',
781 silly get     'accept-ranges': 'bytes',
781 silly get     date: 'Wed, 03 Jun 2015 13:52:50 GMT',
781 silly get     via: '1.1 varnish',
781 silly get     age: '52',
781 silly get     connection: 'keep-alive',
781 silly get     'x-served-by': 'cache-lax1421-LAX',
781 silly get     'x-cache': 'HIT',
781 silly get     'x-cache-hits': '2',
781 silly get     'x-timer': 'S1433339570.634880,VS0,VE0',
781 silly get     vary: 'Accept' } ]
782 verbose get saving fs-extra to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\fs-extra\.cache.json
783 silly addNameRange number 2 { name: 'fs-extra', range: '>=0.18.0 <0.19.0', hasData: true }
784 silly addNameRange versions [ 'fs-extra',
784 silly addNameRange   [ '0.0.1',
784 silly addNameRange     '0.0.11',
784 silly addNameRange     '0.0.3',
784 silly addNameRange     '0.0.4',
784 silly addNameRange     '0.1.0',
784 silly addNameRange     '0.1.1',
784 silly addNameRange     '0.1.2',
784 silly addNameRange     '0.1.3',
784 silly addNameRange     '0.2.0',
784 silly addNameRange     '0.2.1',
784 silly addNameRange     '0.3.0',
784 silly addNameRange     '0.3.1',
784 silly addNameRange     '0.3.2',
784 silly addNameRange     '0.4.0',
784 silly addNameRange     '0.5.0',
784 silly addNameRange     '0.6.0',
784 silly addNameRange     '0.6.1',
784 silly addNameRange     '0.6.2',
784 silly addNameRange     '0.6.3',
784 silly addNameRange     '0.6.4',
784 silly addNameRange     '0.7.0',
784 silly addNameRange     '0.7.1',
784 silly addNameRange     '0.8.0',
784 silly addNameRange     '0.8.1',
784 silly addNameRange     '0.9.0',
784 silly addNameRange     '0.9.1',
784 silly addNameRange     '0.10.0',
784 silly addNameRange     '0.11.0',
784 silly addNameRange     '0.11.1',
784 silly addNameRange     '0.12.0',
784 silly addNameRange     '0.13.0',
784 silly addNameRange     '0.14.0',
784 silly addNameRange     '0.15.0',
784 silly addNameRange     '0.16.0',
784 silly addNameRange     '0.16.1',
784 silly addNameRange     '0.16.2',
784 silly addNameRange     '0.16.3',
784 silly addNameRange     '0.16.4',
784 silly addNameRange     '0.16.5',
784 silly addNameRange     '0.17.0',
784 silly addNameRange     '0.18.0',
784 silly addNameRange     '0.18.1',
784 silly addNameRange     '0.18.2',
784 silly addNameRange     '0.18.3',
784 silly addNameRange     '0.18.4' ] ]
785 verbose addNamed fs-extra@0.18.4
786 silly addNamed semver.valid 0.18.4
787 silly addNamed semver.validRange 0.18.4
788 silly mapToRegistry name fs-extra
789 silly mapToRegistry using default registry
790 silly mapToRegistry registry https://registry.npmjs.org/
791 silly mapToRegistry uri https://registry.npmjs.org/fs-extra
792 verbose addRemoteTarball https://registry.npmjs.org/fs-extra/-/fs-extra-0.18.4.tgz not in flight; adding
793 verbose addRemoteTarball [ 'https://registry.npmjs.org/fs-extra/-/fs-extra-0.18.4.tgz',
793 verbose addRemoteTarball   '7f205752d6d3959c967533e34540161a7b38dc36' ]
794 info retry fetch attempt 1 at 21:51:35
795 info attempt registry request try #1 at 21:51:35
796 http fetch GET https://registry.npmjs.org/fs-extra/-/fs-extra-0.18.4.tgz
797 http fetch 200 https://registry.npmjs.org/request/-/request-2.42.0.tgz
798 http fetch 200 https://registry.npmjs.org/kew/-/kew-0.4.0.tgz
799 silly fetchAndShaCheck shasum da97484f1b06502146f3c60cec05ac6012cd993f
800 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\kew\-\kew-0.4.0.tgz not in flight; adding
801 verbose addTmpTarball already have metadata; skipping unpack for kew@0.4.0
802 silly cache afterAdd kew@0.4.0
803 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\kew\0.4.0\package\package.json not in flight; writing
804 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\kew\0.4.0\package\package.json written
805 silly fetchAndShaCheck shasum 572bd0148938564040ac7ab148b96423a063304a
806 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\request\-\request-2.42.0.tgz not in flight; adding
807 verbose addTmpTarball already have metadata; skipping unpack for request@2.42.0
808 silly cache afterAdd request@2.42.0
809 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\request\2.42.0\package\package.json not in flight; writing
810 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\request\2.42.0\package\package.json written
811 http fetch 200 https://registry.npmjs.org/adm-zip/-/adm-zip-0.4.4.tgz
812 http fetch 200 https://registry.npmjs.org/fs-extra/-/fs-extra-0.18.4.tgz
813 silly fetchAndShaCheck shasum 7f205752d6d3959c967533e34540161a7b38dc36
814 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\fs-extra\-\fs-extra-0.18.4.tgz not in flight; adding
815 verbose addTmpTarball already have metadata; skipping unpack for fs-extra@0.18.4
816 silly cache afterAdd fs-extra@0.18.4
817 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\fs-extra\0.18.4\package\package.json not in flight; writing
818 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\fs-extra\0.18.4\package\package.json written
819 http fetch 200 https://registry.npmjs.org/npmconf/-/npmconf-2.1.1.tgz
820 silly fetchAndShaCheck shasum a266c7e5c56695eb7f55caf3a5a7328f24510dae
821 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\npmconf\-\npmconf-2.1.1.tgz not in flight; adding
822 verbose addTmpTarball already have metadata; skipping unpack for npmconf@2.1.1
823 silly cache afterAdd npmconf@2.1.1
824 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\npmconf\2.1.1\package\package.json not in flight; writing
825 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\npmconf\2.1.1\package\package.json written
826 silly fetchAndShaCheck shasum a61ed5ae6905c3aea58b3a657d25033091052736
827 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\adm-zip\-\adm-zip-0.4.4.tgz not in flight; adding
828 verbose addTmpTarball already have metadata; skipping unpack for adm-zip@0.4.4
829 silly cache afterAdd adm-zip@0.4.4
830 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\adm-zip\0.4.4\package\package.json not in flight; writing
831 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\adm-zip\0.4.4\package\package.json written
832 silly install resolved [ { author:
832 silly install resolved      { name: 'Isaac Z. Schlueter',
832 silly install resolved        email: 'i@izs.me',
832 silly install resolved        url: 'http://blog.izs.me' },
832 silly install resolved     name: 'which',
832 silly install resolved     description: 'Like which(1) unix command. Find the first instance of an executable in the PATH.',
832 silly install resolved     version: '1.0.9',
832 silly install resolved     repository: { type: 'git', url: 'git://github.com/isaacs/node-which.git' },
832 silly install resolved     main: 'which.js',
832 silly install resolved     bin: { which: './bin/which' },
832 silly install resolved     license: 'ISC',
832 silly install resolved     gitHead: 'df3d52a0ecd5f366d550e0f14d67ca4d5e621bad',
832 silly install resolved     bugs: { url: 'https://github.com/isaacs/node-which/issues' },
832 silly install resolved     homepage: 'https://github.com/isaacs/node-which',
832 silly install resolved     _id: 'which@1.0.9',
832 silly install resolved     scripts: {},
832 silly install resolved     _shasum: '460c1da0f810103d0321a9b633af9e575e64486f',
832 silly install resolved     _from: 'which@>=1.0.5 <1.1.0',
832 silly install resolved     _npmVersion: '2.6.0',
832 silly install resolved     _nodeVersion: '1.1.0',
832 silly install resolved     _npmUser: { name: 'isaacs', email: 'i@izs.me' },
832 silly install resolved     maintainers: [ [Object] ],
832 silly install resolved     dist:
832 silly install resolved      { shasum: '460c1da0f810103d0321a9b633af9e575e64486f',
832 silly install resolved        tarball: 'http://registry.npmjs.org/which/-/which-1.0.9.tgz' },
832 silly install resolved     directories: {},
832 silly install resolved     _resolved: 'https://registry.npmjs.org/which/-/which-1.0.9.tgz',
832 silly install resolved     readme: 'ERROR: No README data found!' },
832 silly install resolved   { name: 'progress',
832 silly install resolved     version: '1.1.8',
832 silly install resolved     description: 'Flexible ascii progress bar',
832 silly install resolved     keywords: [ 'cli', 'progress' ],
832 silly install resolved     author: { name: 'TJ Holowaychuk', email: 'tj@vision-media.ca' },
832 silly install resolved     contributors: [ [Object], [Object] ],
832 silly install resolved     dependencies: {},
832 silly install resolved     main: 'index',
832 silly install resolved     engines: { node: '>=0.4.0' },
832 silly install resolved     repository:
832 silly install resolved      { type: 'git',
832 silly install resolved        url: 'git://github.com/visionmedia/node-progress' },
832 silly install resolved     gitHead: '6b9524c0d07df9555d20ae95c65918020c50e3e2',
832 silly install resolved     bugs: { url: 'https://github.com/visionmedia/node-progress/issues' },
832 silly install resolved     homepage: 'https://github.com/visionmedia/node-progress',
832 silly install resolved     _id: 'progress@1.1.8',
832 silly install resolved     scripts: {},
832 silly install resolved     _shasum: 'e260c78f6161cdd9b0e56cc3e0a85de17c7a57be',
832 silly install resolved     _from: 'progress@1.1.8',
832 silly install resolved     _npmVersion: '1.4.14',
832 silly install resolved     _npmUser: { name: 'prezjordan', email: 'scalesjordan@gmail.com' },
832 silly install resolved     maintainers: [ [Object], [Object], [Object] ],
832 silly install resolved     dist:
832 silly install resolved      { shasum: 'e260c78f6161cdd9b0e56cc3e0a85de17c7a57be',
832 silly install resolved        tarball: 'http://registry.npmjs.org/progress/-/progress-1.1.8.tgz' },
832 silly install resolved     directories: {},
832 silly install resolved     _resolved: 'https://registry.npmjs.org/progress/-/progress-1.1.8.tgz',
832 silly install resolved     readme: 'ERROR: No README data found!' },
832 silly install resolved   { name: 'request-progress',
832 silly install resolved     version: '0.3.1',
832 silly install resolved     description: 'Tracks the download progress of a request made with mikeal/request',
832 silly install resolved     main: 'index.js',
832 silly install resolved     dependencies: { throttleit: '~0.0.2' },
832 silly install resolved     devDependencies: { mocha: '~1.12.0', 'expect.js': '~0.2.0' },
832 silly install resolved     scripts: { test: 'mocha -R spec' },
832 silly install resolved     repository:
832 silly install resolved      { type: 'git',
832 silly install resolved        url: 'git://github.com/IndigoUnited/node-request-progress' },
832 silly install resolved     bugs: { url: 'http://github.com/IndigoUnited/node-request-progress/issues' },
832 silly install resolved     keywords:
832 silly install resolved      [ 'progress',
832 silly install resolved        'request',
832 silly install resolved        'mikeal',
832 silly install resolved        'size',
832 silly install resolved        'bytes',
832 silly install resolved        'percent',
832 silly install resolved        'percentage' ],
832 silly install resolved     author:
832 silly install resolved      { name: 'IndigoUnited',
832 silly install resolved        email: 'hello@indigounited.com',
832 silly install resolved        url: 'http://indigounited.com' },
832 silly install resolved     license: 'MIT',
832 silly install resolved     readme: '# request-progress [![Build Status](https://secure.travis-ci.org/IndigoUnited/node-request-progress.png)](http://travis-ci.org/IndigoUnited/node-request-progress.png)\n\nTracks the download progress of a request made with [request](https://github.com/mikeal/request).\n\n\n## Installation\n\n`$ npm install request-progress`\n\n\n## Usage\n\n```js\nvar fs = require(\'fs\');\nvar request = require(\'request\');\nvar progress = require(\'request-progress\');\n\n// Note that the options argument is optional\nprogress(request(\'http://google.com/doodle.png\'), {\n    throttle: 2000,  // Throttle the progress event to 2000ms, defaults to 1000ms\n    delay: 1000      // Only start to emit after 1000ms delay, defaults to 0ms\n})\n.on(\'progress\', function (state) {\n    console.log(\'received size in bytes\', state.received);\n    // The properties bellow can be null if response does not contain\n    // the content-length header\n    console.log(\'total size in bytes\', state.total);\n    console.log(\'percent\', state.percent);\n})\n.on(\'error\', function (err) {\n    // Do something with err\n})\n.pipe(fs.createWriteStream(\'doodle.png\'))\n.on(\'error\', function (err) {\n    // Do something with err\n})\n.on(\'close\', function (err) {\n    // Saved to doogle.png!\n})\n```\n\nNote that the `state` object emitted in the `progress` event is reused to avoid creating a new object for each event.\n\n\n## License\n\nReleased under the [MIT License](http://www.opensource.org/licenses/mit-license.php).\n',
832 silly install resolved     readmeFilename: 'README.md',
832 silly install resolved     _id: 'request-progress@0.3.1',
832 silly install resolved     dist:
832 silly install resolved      { shasum: '0721c105d8a96ac6b2ce8b2c89ae2d5ecfcf6b3a',
832 silly install resolved        tarball: 'http://registry.npmjs.org/request-progress/-/request-progress-0.3.1.tgz' },
832 silly install resolved     _from: 'request-progress@0.3.1',
832 silly install resolved     _npmVersion: '1.3.8',
832 silly install resolved     _npmUser: { name: 'satazor', email: 'andremiguelcruz@msn.com' },
832 silly install resolved     maintainers: [ [Object] ],
832 silly install resolved     directories: {},
832 silly install resolved     _shasum: '0721c105d8a96ac6b2ce8b2c89ae2d5ecfcf6b3a',
832 silly install resolved     _resolved: 'https://registry.npmjs.org/request-progress/-/request-progress-0.3.1.tgz' },
832 silly install resolved   { name: 'kew',
832 silly install resolved     description: 'a lightweight promise library for node',
832 silly install resolved     version: '0.4.0',
832 silly install resolved     homepage: 'https://github.com/Obvious/kew',
832 silly install resolved     authors:
832 silly install resolved      [ 'Jeremy Stanley <github@azulus.com> (https://github.com/azulus)',
832 silly install resolved        'Nick Santos <nick@medium.com>',
832 silly install resolved        'Xiao Ma <x@medium.com>' ],
832 silly install resolved     contributors: [],
832 silly install resolved     keywords: [ 'kew', 'promises' ],
832 silly install resolved     main: './kew.js',
832 silly install resolved     repository: { type: 'git', url: 'https://github.com/Obvious/kew.git' },
832 silly install resolved     dependencies: {},
832 silly install resolved     devDependencies: { q: '0.9.7', nodeunit: '0.8.1', 'closure-npc': '0.1.3' },
832 silly install resolved     scripts: { test: 'nodeunit test && closure-npc ./test/closure_test.js --jscomp_error=checkTypes' },
832 silly install resolved     bugs: { url: 'https://github.com/Obvious/kew/issues' },
832 silly install resolved     _id: 'kew@0.4.0',
832 silly install resolved     dist:
832 silly install resolved      { shasum: 'da97484f1b06502146f3c60cec05ac6012cd993f',
832 silly install resolved        tarball: 'http://registry.npmjs.org/kew/-/kew-0.4.0.tgz' },
832 silly install resolved     _from: 'kew@0.4.0',
832 silly install resolved     _npmVersion: '1.3.24',
832 silly install resolved     _npmUser: { name: 'nicks', email: 'nicholas.j.santos@gmail.com' },
832 silly install resolved     maintainers: [ [Object], [Object], [Object], [Object], [Object] ],
832 silly install resolved     directories: {},
832 silly install resolved     _shasum: 'da97484f1b06502146f3c60cec05ac6012cd993f',
832 silly install resolved     _resolved: 'https://registry.npmjs.org/kew/-/kew-0.4.0.tgz' },
832 silly install resolved   { name: 'request',
832 silly install resolved     description: 'Simplified HTTP request client.',
832 silly install resolved     tags: [ 'http', 'simple', 'util', 'utility' ],
832 silly install resolved     version: '2.42.0',
832 silly install resolved     author: { name: 'Mikeal Rogers', email: 'mikeal.rogers@gmail.com' },
832 silly install resolved     repository: { type: 'git', url: 'https://github.com/mikeal/request.git' },
832 silly install resolved     bugs: { url: 'http://github.com/mikeal/request/issues' },
832 silly install resolved     license: 'Apache-2.0',
832 silly install resolved     engines: [ 'node >= 0.8.0' ],
832 silly install resolved     main: 'index.js',
832 silly install resolved     dependencies:
832 silly install resolved      { bl: '~0.9.0',
832 silly install resolved        caseless: '~0.6.0',
832 silly install resolved        'forever-agent': '~0.5.0',
832 silly install resolved        qs: '~1.2.0',
832 silly install resolved        'json-stringify-safe': '~5.0.0',
832 silly install resolved        'mime-types': '~1.0.1',
832 silly install resolved        'node-uuid': '~1.4.0',
832 silly install resolved        'tunnel-agent': '~0.4.0',
832 silly install resolved        'tough-cookie': '>=0.12.0',
832 silly install resolved        'form-data': '~0.1.0',
832 silly install resolved        'http-signature': '~0.10.0',
832 silly install resolved        'oauth-sign': '~0.4.0',
832 silly install resolved        hawk: '1.1.1',
832 silly install resolved        'aws-sign2': '~0.5.0',
832 silly install resolved        stringstream: '~0.0.4' },
832 silly install resolved     optionalDependencies:
832 silly install resolved      { 'tough-cookie': '>=0.12.0',
832 silly install resolved        'form-data': '~0.1.0',
832 silly install resolved        'http-signature': '~0.10.0',
832 silly install resolved        'oauth-sign': '~0.4.0',
832 silly install resolved        hawk: '1.1.1',
832 silly install resolved        'aws-sign2': '~0.5.0',
832 silly install resolved        stringstream: '~0.0.4' },
832 silly install resolved     scripts: { test: 'node tests/run.js' },
832 silly install resolved     devDependencies: { rimraf: '~2.2.8' },
832 silly install resolved     homepage: 'https://github.com/mikeal/request',
832 silly install resolved     _id: 'request@2.42.0',
832 silly install resolved     _shasum: '572bd0148938564040ac7ab148b96423a063304a',
832 silly install resolved     _from: 'request@2.42.0',
832 silly install resolved     _npmVersion: '1.4.9',
832 silly install resolved     _npmUser: { name: 'mikeal', email: 'mikeal.rogers@gmail.com' },
832 silly install resolved     maintainers: [ [Object] ],
832 silly install resolved     dist:
832 silly install resolved      { shasum: '572bd0148938564040ac7ab148b96423a063304a',
832 silly install resolved        tarball: 'http://registry.npmjs.org/request/-/request-2.42.0.tgz' },
832 silly install resolved     directories: {},
832 silly install resolved     _resolved: 'https://registry.npmjs.org/request/-/request-2.42.0.tgz' },
832 silly install resolved   { name: 'fs-extra',
832 silly install resolved     version: '0.18.4',
832 silly install resolved     description: 'fs-extra contains methods that aren\'t included in the vanilla Node.js fs package. Such as mkdir -p, cp -r, and rm -rf.',
832 silly install resolved     homepage: 'https://github.com/jprichardson/node-fs-extra',
832 silly install resolved     repository:
832 silly install resolved      { type: 'git',
832 silly install resolved        url: 'https://github.com/jprichardson/node-fs-extra' },
832 silly install resolved     keywords:
832 silly install resolved      [ 'fs',
832 silly install resolved        'file',
832 silly install resolved        'file system',
832 silly install resolved        'copy',
832 silly install resolved        'directory',
832 silly install resolved        'extra',
832 silly install resolved        'mkdirp',
832 silly install resolved        'mkdir',
832 silly install resolved        'mkdirs',
832 silly install resolved        'recursive',
832 silly install resolved        'json',
832 silly install resolved        'read',
832 silly install resolved        'write',
832 silly install resolved        'extra',
832 silly install resolved        'delete',
832 silly install resolved        'remove',
832 silly install resolved        'touch',
832 silly install resolved        'create',
832 silly install resolved        'text',
832 silly install resolved        'output',
832 silly install resolved        'move' ],
832 silly install resolved     author: { name: 'JP Richardson', email: 'jprichardson@gmail.com' },
832 silly install resolved     license: 'MIT',
832 silly install resolved     dependencies: { 'graceful-fs': '^3.0.5', jsonfile: '^2.0.0', rimraf: '^2.2.8' },
832 silly install resolved     devDependencies:
832 silly install resolved      { coveralls: '^2.11.2',
832 silly install resolved        istanbul: '^0.3.5',
832 silly install resolved        mocha: '^2.1.0',
832 silly install resolved        'read-dir-files': '^0.1.1',
832 silly install resolved        'secure-random': '^1.1.1',
832 silly install resolved        standard: '^3.3.1',
832 silly install resolved        testutil: '^0.7.0' },
832 silly install resolved     main: './lib/index',
832 silly install resolved     scripts:
832 silly install resolved      { coverage: 'istanbul cover ./node_modules/.bin/_mocha --recursive -- --reporter list',
832 silly install resolved        coveralls: 'npm run coverage && coveralls < coverage/lcov.info',
832 silly install resolved        test: 'standard && mocha test' },
832 silly install resolved     gitHead: '11bfb27b5630b204ed83aa1c144093bda4b3b687',
832 silly install resolved     bugs: { url: 'https://github.com/jprichardson/node-fs-extra/issues' },
832 silly install resolved     _id: 'fs-extra@0.18.4',
832 silly install resolved     _shasum: '7f205752d6d3959c967533e34540161a7b38dc36',
832 silly install resolved     _from: 'fs-extra@>=0.18.0 <0.19.0',
832 silly install resolved     _npmVersion: '2.3.0',
832 silly install resolved     _nodeVersion: '0.10.32',
832 silly install resolved     _npmUser: { name: 'jprichardson', email: 'jprichardson@gmail.com' },
832 silly install resolved     maintainers: [ [Object] ],
832 silly install resolved     dist:
832 silly install resolved      { shasum: '7f205752d6d3959c967533e34540161a7b38dc36',
832 silly install resolved        tarball: 'http://registry.npmjs.org/fs-extra/-/fs-extra-0.18.4.tgz' },
832 silly install resolved     directories: {},
832 silly install resolved     _resolved: 'https://registry.npmjs.org/fs-extra/-/fs-extra-0.18.4.tgz' },
832 silly install resolved   { name: 'npmconf',
832 silly install resolved     version: '2.1.1',
832 silly install resolved     description: 'The config thing npm uses',
832 silly install resolved     main: 'npmconf.js',
832 silly install resolved     directories: { test: 'test' },
832 silly install resolved     dependencies:
832 silly install resolved      { 'config-chain': '~1.1.8',
832 silly install resolved        inherits: '~2.0.0',
832 silly install resolved        ini: '^1.2.0',
832 silly install resolved        mkdirp: '^0.5.0',
832 silly install resolved        nopt: '~3.0.1',
832 silly install resolved        once: '~1.3.0',
832 silly install resolved        osenv: '^0.1.0',
832 silly install resolved        semver: '2 || 3 || 4',
832 silly install resolved        'uid-number': '0.0.5' },
832 silly install resolved     devDependencies: { tap: '~0.4.0' },
832 silly install resolved     scripts: { test: 'tap test/*.js' },
832 silly install resolved     repository: { type: 'git', url: 'git://github.com/npm/npmconf' },
832 silly install resolved     keywords: [ 'npm', 'config', 'config-chain', 'conf', 'ini' ],
832 silly install resolved     author:
832 silly install resolved      { name: 'Isaac Z. Schlueter',
832 silly install resolved        email: 'i@izs.me',
832 silly install resolved        url: 'http://blog.izs.me' },
832 silly install resolved     license: 'BSD',
832 silly install resolved     gitHead: '8dfc7f62fe68d339248b2269ee8d2bbb4070d233',
832 silly install resolved     bugs: { url: 'https://github.com/npm/npmconf/issues' },
832 silly install resolved     homepage: 'https://github.com/npm/npmconf',
832 silly install resolved     _id: 'npmconf@2.1.1',
832 silly install resolved     _shasum: 'a266c7e5c56695eb7f55caf3a5a7328f24510dae',
832 silly install resolved     _from: 'npmconf@2.1.1',
832 silly install resolved     _npmVersion: '2.1.2',
832 silly install resolved     _nodeVersion: '0.10.31',
832 silly install resolved     _npmUser: { name: 'isaacs', email: 'i@izs.me' },
832 silly install resolved     maintainers: [ [Object], [Object] ],
832 silly install resolved     dist:
832 silly install resolved      { shasum: 'a266c7e5c56695eb7f55caf3a5a7328f24510dae',
832 silly install resolved        tarball: 'http://registry.npmjs.org/npmconf/-/npmconf-2.1.1.tgz' },
832 silly install resolved     _resolved: 'https://registry.npmjs.org/npmconf/-/npmconf-2.1.1.tgz' },
832 silly install resolved   { name: 'adm-zip',
832 silly install resolved     version: '0.4.4',
832 silly install resolved     description: 'A Javascript implementation of zip for nodejs. Allows user to create or extract zip files both in memory or to/from disk',
832 silly install resolved     keywords: [ 'zip', 'methods', 'archive', 'unzip' ],
832 silly install resolved     homepage: 'http://github.com/cthackers/adm-zip',
832 silly install resolved     author:
832 silly install resolved      { name: 'Nasca Iacob',
832 silly install resolved        email: 'sy@another-d-mention.ro',
832 silly install resolved        url: 'https://github.com/cthackers' },
832 silly install resolved     bugs:
832 silly install resolved      { url: 'https://github.com/cthackers/adm-zip/issues',
832 silly install resolved        email: 'sy@another-d-mention.ro' },
832 silly install resolved     licenses: [ [Object] ],
832 silly install resolved     main: 'adm-zip.js',
832 silly install resolved     repository: { type: 'git', url: 'https://github.com/cthackers/adm-zip.git' },
832 silly install resolved     engines: { node: '>=0.3.0' },
832 silly install resolved     _id: 'adm-zip@0.4.4',
832 silly install resolved     dist:
832 silly install resolved      { shasum: 'a61ed5ae6905c3aea58b3a657d25033091052736',
832 silly install resolved        tarball: 'http://registry.npmjs.org/adm-zip/-/adm-zip-0.4.4.tgz' },
832 silly install resolved     _from: 'adm-zip@0.4.4',
832 silly install resolved     _npmVersion: '1.3.24',
832 silly install resolved     _npmUser: { name: 'cthackers', email: 'iacob.campia@gmail.com' },
832 silly install resolved     maintainers: [ [Object] ],
832 silly install resolved     directories: {},
832 silly install resolved     _shasum: 'a61ed5ae6905c3aea58b3a657d25033091052736',
832 silly install resolved     _resolved: 'https://registry.npmjs.org/adm-zip/-/adm-zip-0.4.4.tgz' } ]
833 info install which@1.0.9 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
834 info install progress@1.1.8 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
835 info install request-progress@0.3.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
836 info install kew@0.4.0 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
837 info install request@2.42.0 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
838 info install fs-extra@0.18.4 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
839 info install npmconf@2.1.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
840 info install adm-zip@0.4.4 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
841 info installOne which@1.0.9
842 verbose installOne of which to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs not in flight; installing
843 info installOne progress@1.1.8
844 verbose installOne of progress to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs not in flight; installing
845 info installOne request-progress@0.3.1
846 verbose installOne of request-progress to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs not in flight; installing
847 info installOne kew@0.4.0
848 verbose installOne of kew to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs not in flight; installing
849 info installOne request@2.42.0
850 verbose installOne of request to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs not in flight; installing
851 info installOne fs-extra@0.18.4
852 verbose installOne of fs-extra to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs not in flight; installing
853 info installOne npmconf@2.1.1
854 verbose installOne of npmconf to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs not in flight; installing
855 info installOne adm-zip@0.4.4
856 verbose installOne of adm-zip to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs not in flight; installing
857 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\which-42d1e5b330e4b6a0.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\which
858 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\request-progress-f87e25f82df9faa0.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress
859 silly install write writing which 1.0.9 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\which
860 silly cache addNamed cb which@1.0.9
861 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\which
862 silly install write writing request-progress 0.3.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress
863 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\kew-d4b281864a0d2f8d.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\kew
864 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\fs-extra-7495bf3a3b58a141.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra
865 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\request-a12d0c014bbd1eae.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
866 silly install write writing kew 0.4.0 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\kew
867 silly install write writing fs-extra 0.18.4 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra
868 silly install write writing request 2.42.0 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
869 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\npmconf-dcd6972620c215a2.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
870 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\which
871 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\adm-zip-c5bfd19945dfc1b7.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\adm-zip
872 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\progress-b0a790837287774e.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\progress
873 silly install write writing npmconf 2.1.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
874 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\which\1.0.9\package.tgz
875 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\which
876 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\which
877 silly install write writing adm-zip 0.4.4 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\adm-zip
878 silly install write writing progress 1.1.8 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\progress
879 silly cache addNamed cb progress@1.1.8
880 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\progress
881 silly gunzTarPerm modes [ '777', '666' ]
882 silly cache addNamed cb request-progress@0.3.1
883 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress
884 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\progress
885 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\progress\1.1.8\package.tgz
886 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\progress
887 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\progress
888 silly cache addNamed cb request@2.42.0
889 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
890 silly cache addNamed cb kew@0.4.0
891 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\kew
892 silly cache addNamed cb fs-extra@0.18.4
893 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra
894 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress
895 silly gunzTarPerm modes [ '777', '666' ]
896 silly cache addNamed cb npmconf@2.1.1
897 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
898 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\request-progress\0.3.1\package.tgz
899 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress
900 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress
901 silly cache addNamed cb adm-zip@0.4.4
902 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\adm-zip
903 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
904 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\kew
905 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra
906 silly gunzTarPerm modes [ '777', '666' ]
907 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\request\2.42.0\package.tgz
908 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
909 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
910 silly gunzTarPerm extractEntry package.json
911 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
912 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\kew\0.4.0\package.tgz
913 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\kew
914 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\kew
915 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\fs-extra\0.18.4\package.tgz
916 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra
917 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra
918 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
919 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\adm-zip
920 silly gunzTarPerm modes [ '777', '666' ]
921 silly gunzTarPerm modes [ '777', '666' ]
922 silly gunzTarPerm modes [ '777', '666' ]
923 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\npmconf\2.1.1\package.tgz
924 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
925 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
926 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\adm-zip\0.4.4\package.tgz
927 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\adm-zip
928 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\adm-zip
929 silly gunzTarPerm modes [ '777', '666' ]
930 silly gunzTarPerm modes [ '777', '666' ]
931 silly gunzTarPerm extractEntry README.md
932 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
933 silly gunzTarPerm extractEntry LICENSE
934 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
935 silly gunzTarPerm extractEntry package.json
936 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
937 silly gunzTarPerm extractEntry package.json
938 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
939 silly gunzTarPerm extractEntry package.json
940 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
941 silly gunzTarPerm extractEntry package.json
942 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
943 silly gunzTarPerm extractEntry package.json
944 silly gunzTarPerm modified mode [ 'package.json', 493, 511 ]
945 silly gunzTarPerm extractEntry package.json
946 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
947 silly gunzTarPerm extractEntry package.json
948 silly gunzTarPerm extractEntry .npmignore
949 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
950 silly gunzTarPerm extractEntry LICENSE
951 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
952 silly gunzTarPerm extractEntry .npmignore
953 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
954 silly gunzTarPerm extractEntry README.md
955 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
956 silly gunzTarPerm extractEntry .npmignore
957 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
958 silly gunzTarPerm extractEntry README.md
959 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
960 silly gunzTarPerm extractEntry .npmignore
961 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
962 silly gunzTarPerm extractEntry README.md
963 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
964 silly gunzTarPerm extractEntry .npmignore
965 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
966 silly gunzTarPerm extractEntry README.md
967 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
968 silly gunzTarPerm extractEntry which.js
969 silly gunzTarPerm modified mode [ 'which.js', 420, 438 ]
970 silly gunzTarPerm extractEntry bin/which
971 silly gunzTarPerm modified mode [ 'bin/which', 493, 511 ]
972 silly gunzTarPerm extractEntry README.md
973 silly gunzTarPerm extractEntry zipEntry.js
974 silly gunzTarPerm extractEntry .npmignore
975 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
976 silly gunzTarPerm extractEntry README.md
977 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
978 silly gunzTarPerm extractEntry index.js
979 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
980 silly gunzTarPerm extractEntry History.md
981 silly gunzTarPerm modified mode [ 'History.md', 420, 438 ]
982 silly gunzTarPerm extractEntry LICENSE
983 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
984 silly gunzTarPerm extractEntry index.js
985 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
986 silly gunzTarPerm extractEntry kew.js
987 silly gunzTarPerm modified mode [ 'kew.js', 420, 438 ]
988 silly gunzTarPerm extractEntry LICENSE.TXT
989 silly gunzTarPerm modified mode [ 'LICENSE.TXT', 420, 438 ]
990 silly gunzTarPerm extractEntry test/chain.js
991 silly gunzTarPerm modified mode [ 'test/chain.js', 420, 438 ]
992 silly gunzTarPerm extractEntry test/closure_test.js
993 silly gunzTarPerm modified mode [ 'test/closure_test.js', 420, 438 ]
994 silly gunzTarPerm extractEntry test/context.js
995 silly gunzTarPerm modified mode [ 'test/context.js', 420, 438 ]
996 silly gunzTarPerm extractEntry test/defer.js
997 silly gunzTarPerm modified mode [ 'test/defer.js', 420, 438 ]
998 silly gunzTarPerm extractEntry test/externs_node.js
999 silly gunzTarPerm modified mode [ 'test/externs_node.js', 420, 438 ]
1000 silly gunzTarPerm extractEntry test/scopes.js
1001 silly gunzTarPerm modified mode [ 'test/scopes.js', 420, 438 ]
1002 silly gunzTarPerm extractEntry test/static.js
1003 silly gunzTarPerm modified mode [ 'test/static.js', 420, 438 ]
1004 silly gunzTarPerm extractEntry LICENSE
1005 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
1006 silly gunzTarPerm extractEntry adm-zip.js
1007 silly gunzTarPerm extractEntry zipFile.js
1008 silly gunzTarPerm extractEntry .idea/scopes/scope_settings.xml
1009 silly gunzTarPerm extractEntry methods/deflater.js
1010 silly gunzTarPerm extractEntry methods/index.js
1011 silly gunzTarPerm extractEntry methods/inflater.js
1012 silly gunzTarPerm extractEntry test/index.js
1013 silly gunzTarPerm extractEntry test/assets/attributes_test/asd/New Text Document.txt
1014 silly gunzTarPerm extractEntry test/assets/attributes_test/blank file.txt
1015 silly gunzTarPerm extractEntry test/assets/attributes_test/New folder/hidden.txt
1016 silly gunzTarPerm extractEntry test/assets/attributes_test/New folder/hidden_readonly.txt
1017 silly gunzTarPerm extractEntry test/assets/attributes_test/New folder/readonly.txt
1018 silly gunzTarPerm extractEntry test/assets/attributes_test/New folder/somefile.txt
1019 silly gunzTarPerm extractEntry test/assets/attributes_test.zip
1020 silly gunzTarPerm extractEntry test/assets/fast.zip
1021 silly gunzTarPerm extractEntry test/assets/fastest.zip
1022 silly gunzTarPerm extractEntry test/assets/linux_arc.zip
1023 silly gunzTarPerm extractEntry test/assets/maximum.zip
1024 silly gunzTarPerm extractEntry test/assets/normal.zip
1025 silly gunzTarPerm extractEntry test/assets/store.zip
1026 silly gunzTarPerm extractEntry test/assets/ultra.zip
1027 silly gunzTarPerm extractEntry util/constants.js
1028 silly gunzTarPerm extractEntry util/errors.js
1029 silly gunzTarPerm extractEntry util/fattr.js
1030 silly gunzTarPerm extractEntry util/index.js
1031 silly gunzTarPerm extractEntry util/utils.js
1032 silly gunzTarPerm extractEntry headers/entryHeader.js
1033 silly gunzTarPerm extractEntry headers/index.js
1034 silly gunzTarPerm extractEntry headers/mainHeader.js
1035 silly gunzTarPerm extractEntry MIT-LICENSE.txt
1036 silly gunzTarPerm extractEntry LICENSE
1037 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
1038 silly gunzTarPerm extractEntry LICENSE
1039 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
1040 silly gunzTarPerm extractEntry config-defs.js
1041 silly gunzTarPerm modified mode [ 'config-defs.js', 420, 438 ]
1042 silly gunzTarPerm extractEntry Makefile
1043 silly gunzTarPerm modified mode [ 'Makefile', 420, 438 ]
1044 silly gunzTarPerm extractEntry Readme.md
1045 silly gunzTarPerm modified mode [ 'Readme.md', 420, 438 ]
1046 silly gunzTarPerm extractEntry .editorconfig
1047 silly gunzTarPerm modified mode [ '.editorconfig', 420, 438 ]
1048 silly gunzTarPerm extractEntry .jshintrc
1049 silly gunzTarPerm modified mode [ '.jshintrc', 420, 438 ]
1050 silly gunzTarPerm extractEntry CHANGELOG.md
1051 silly gunzTarPerm modified mode [ 'CHANGELOG.md', 420, 438 ]
1052 silly gunzTarPerm extractEntry lib/_copy.js
1053 silly gunzTarPerm modified mode [ 'lib/_copy.js', 420, 438 ]
1054 silly gunzTarPerm extractEntry npmconf.js
1055 silly gunzTarPerm modified mode [ 'npmconf.js', 420, 438 ]
1056 silly gunzTarPerm extractEntry index.js
1057 silly gunzTarPerm modified mode [ 'index.js', 493, 511 ]
1058 silly gunzTarPerm extractEntry request.js
1059 silly gunzTarPerm modified mode [ 'request.js', 420, 438 ]
1060 silly gunzTarPerm extractEntry .travis.yml
1061 silly gunzTarPerm modified mode [ '.travis.yml', 420, 438 ]
1062 silly gunzTarPerm extractEntry lib/node-progress.js
1063 silly gunzTarPerm modified mode [ 'lib/node-progress.js', 420, 438 ]
1064 silly gunzTarPerm extractEntry lib/find-prefix.js
1065 silly gunzTarPerm modified mode [ 'lib/find-prefix.js', 420, 438 ]
1066 silly gunzTarPerm extractEntry lib/get-credentials-by-uri.js
1067 silly gunzTarPerm modified mode [ 'lib/get-credentials-by-uri.js', 420, 438 ]
1068 silly gunzTarPerm extractEntry .travis.yml
1069 silly gunzTarPerm modified mode [ '.travis.yml', 420, 438 ]
1070 silly gunzTarPerm extractEntry test/test.js
1071 silly gunzTarPerm modified mode [ 'test/test.js', 420, 438 ]
1072 silly gunzTarPerm extractEntry lib/load-cafile.js
1073 silly gunzTarPerm modified mode [ 'lib/load-cafile.js', 420, 438 ]
1074 silly gunzTarPerm extractEntry lib/load-prefix.js
1075 silly gunzTarPerm modified mode [ 'lib/load-prefix.js', 420, 438 ]
1076 silly gunzTarPerm extractEntry lib/create-output-stream.js
1077 silly gunzTarPerm modified mode [ 'lib/create-output-stream.js', 420, 438 ]
1078 silly gunzTarPerm extractEntry lib/create.js
1079 silly gunzTarPerm modified mode [ 'lib/create.js', 420, 438 ]
1080 silly gunzTarPerm extractEntry CONTRIBUTING.md
1081 silly gunzTarPerm modified mode [ 'CONTRIBUTING.md', 420, 438 ]
1082 info preinstall which@1.0.9
1083 silly gunzTarPerm extractEntry lib/empty-dir.js
1084 silly gunzTarPerm modified mode [ 'lib/empty-dir.js', 420, 438 ]
1085 silly gunzTarPerm extractEntry lib/copy.js
1086 silly gunzTarPerm modified mode [ 'lib/copy.js', 420, 438 ]
1087 silly install resolved []
1088 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\which
1089 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\which
1090 verbose linkStuff [ false,
1090 verbose linkStuff   false,
1090 verbose linkStuff   false,
1090 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules' ]
1091 info linkStuff which@1.0.9
1092 silly gunzTarPerm extractEntry lib/cookies.js
1093 silly gunzTarPerm modified mode [ 'lib/cookies.js', 420, 438 ]
1094 silly gunzTarPerm extractEntry lib/copy.js
1095 silly gunzTarPerm modified mode [ 'lib/copy.js', 420, 438 ]
1096 verbose linkBins which@1.0.9
1097 verbose link bins [ { which: './bin/which' },
1097 verbose link bins   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\.bin',
1097 verbose link bins   false ]
1098 verbose linkMans which@1.0.9
1099 verbose rebuildBundles which@1.0.9
1100 silly gunzTarPerm extractEntry lib/load-uid.js
1101 silly gunzTarPerm modified mode [ 'lib/load-uid.js', 420, 438 ]
1102 silly gunzTarPerm extractEntry lib/nerf-dart.js
1103 silly gunzTarPerm modified mode [ 'lib/nerf-dart.js', 420, 438 ]
1104 silly gunzTarPerm extractEntry lib/json.js
1105 silly gunzTarPerm modified mode [ 'lib/json.js', 420, 438 ]
1106 silly gunzTarPerm extractEntry lib/mkdir.js
1107 silly gunzTarPerm modified mode [ 'lib/mkdir.js', 420, 438 ]
1108 info install which@1.0.9
1109 info postinstall which@1.0.9
1110 silly gunzTarPerm extractEntry lib/debug.js
1111 silly gunzTarPerm modified mode [ 'lib/debug.js', 420, 438 ]
1112 silly gunzTarPerm extractEntry lib/helpers.js
1113 silly gunzTarPerm modified mode [ 'lib/helpers.js', 420, 438 ]
1114 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\which-42d1e5b330e4b6a0.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\which
1115 silly gunzTarPerm extractEntry lib/set-credentials-by-uri.js
1116 silly gunzTarPerm modified mode [ 'lib/set-credentials-by-uri.js', 420, 438 ]
1117 silly gunzTarPerm extractEntry lib/set-user.js
1118 silly gunzTarPerm modified mode [ 'lib/set-user.js', 420, 438 ]
1119 info preinstall progress@1.1.8
1120 silly install resolved []
1121 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\progress
1122 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\progress
1123 verbose linkStuff [ false,
1123 verbose linkStuff   false,
1123 verbose linkStuff   false,
1123 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules' ]
1124 info linkStuff progress@1.1.8
1125 silly gunzTarPerm extractEntry lib/move.js
1126 silly gunzTarPerm modified mode [ 'lib/move.js', 420, 438 ]
1127 silly gunzTarPerm extractEntry lib/output.js
1128 silly gunzTarPerm modified mode [ 'lib/output.js', 420, 438 ]
1129 verbose linkBins progress@1.1.8
1130 verbose linkMans progress@1.1.8
1131 verbose rebuildBundles progress@1.1.8
1132 info preinstall request-progress@0.3.1
1133 info install progress@1.1.8
1134 silly gunzTarPerm extractEntry lib/optional.js
1135 silly gunzTarPerm modified mode [ 'lib/optional.js', 420, 438 ]
1136 silly gunzTarPerm extractEntry CHANGELOG.md
1137 silly gunzTarPerm modified mode [ 'CHANGELOG.md', 420, 438 ]
1138 silly gunzTarPerm extractEntry disabled.appveyor.yml
1139 silly gunzTarPerm modified mode [ 'disabled.appveyor.yml', 420, 438 ]
1140 info postinstall progress@1.1.8
1141 silly gunzTarPerm extractEntry test/00-setup.js
1142 silly gunzTarPerm modified mode [ 'test/00-setup.js', 420, 438 ]
1143 silly gunzTarPerm extractEntry test/basic.js
1144 silly gunzTarPerm modified mode [ 'test/basic.js', 420, 438 ]
1145 silly prepareForInstallMany adding throttleit@~0.0.2 from request-progress dependencies
1146 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\progress-b0a790837287774e.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\progress
1147 silly cache add args [ 'throttleit@~0.0.2', null ]
1148 verbose cache add spec throttleit@~0.0.2
1149 silly cache add parsed spec { raw: 'throttleit@~0.0.2',
1149 silly cache add   scope: null,
1149 silly cache add   name: 'throttleit',
1149 silly cache add   rawSpec: '~0.0.2',
1149 silly cache add   spec: '>=0.0.2 <0.1.0',
1149 silly cache add   type: 'range' }
1150 verbose addNamed throttleit@>=0.0.2 <0.1.0
1151 silly addNamed semver.valid null
1152 silly addNamed semver.validRange >=0.0.2 <0.1.0
1153 silly addNameRange { name: 'throttleit', range: '>=0.0.2 <0.1.0', hasData: false }
1154 silly mapToRegistry name throttleit
1155 silly mapToRegistry using default registry
1156 silly mapToRegistry registry https://registry.npmjs.org/
1157 silly mapToRegistry uri https://registry.npmjs.org/throttleit
1158 verbose addNameRange registry:https://registry.npmjs.org/throttleit not in flight; fetching
1159 silly gunzTarPerm extractEntry lib/remove.js
1160 silly gunzTarPerm modified mode [ 'lib/remove.js', 420, 438 ]
1161 silly gunzTarPerm extractEntry lib/index.js
1162 silly gunzTarPerm modified mode [ 'lib/index.js', 420, 438 ]
1163 verbose request uri https://registry.npmjs.org/throttleit
1164 verbose request no auth needed
1165 info attempt registry request try #1 at 21:51:37
1166 http request GET https://registry.npmjs.org/throttleit
1167 silly gunzTarPerm extractEntry test/builtin.js
1168 silly gunzTarPerm modified mode [ 'test/builtin.js', 420, 438 ]
1169 silly gunzTarPerm extractEntry test/certfile.js
1170 silly gunzTarPerm modified mode [ 'test/certfile.js', 420, 438 ]
1171 silly gunzTarPerm extractEntry test/credentials.js
1172 silly gunzTarPerm modified mode [ 'test/credentials.js', 420, 438 ]
1173 silly gunzTarPerm extractEntry test/project.js
1174 silly gunzTarPerm modified mode [ 'test/project.js', 420, 438 ]
1175 silly gunzTarPerm extractEntry test/save.js
1176 silly gunzTarPerm modified mode [ 'test/save.js', 420, 438 ]
1177 silly gunzTarPerm extractEntry test/semver-tag.js
1178 silly gunzTarPerm modified mode [ 'test/semver-tag.js', 420, 438 ]
1179 silly gunzTarPerm extractEntry test/fixtures/package.json
1180 silly gunzTarPerm modified mode [ 'test/fixtures/package.json', 420, 438 ]
1181 silly gunzTarPerm extractEntry test/fixtures/.npmrc
1182 silly gunzTarPerm modified mode [ 'test/fixtures/.npmrc', 420, 438 ]
1183 silly gunzTarPerm extractEntry test/fixtures/builtin
1184 silly gunzTarPerm modified mode [ 'test/fixtures/builtin', 420, 438 ]
1185 silly gunzTarPerm extractEntry test/fixtures/globalconfig
1186 silly gunzTarPerm modified mode [ 'test/fixtures/globalconfig', 384, 438 ]
1187 silly gunzTarPerm extractEntry test/fixtures/multi-ca
1188 silly gunzTarPerm modified mode [ 'test/fixtures/multi-ca', 420, 438 ]
1189 silly gunzTarPerm extractEntry test/fixtures/userconfig
1190 silly gunzTarPerm modified mode [ 'test/fixtures/userconfig', 420, 438 ]
1191 info preinstall kew@0.4.0
1192 silly install resolved []
1193 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\kew
1194 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\kew
1195 verbose linkStuff [ false,
1195 verbose linkStuff   false,
1195 verbose linkStuff   false,
1195 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules' ]
1196 info linkStuff kew@0.4.0
1197 verbose linkBins kew@0.4.0
1198 verbose linkMans kew@0.4.0
1199 verbose rebuildBundles kew@0.4.0
1200 info install kew@0.4.0
1201 info preinstall fs-extra@0.18.4
1202 info postinstall kew@0.4.0
1203 silly prepareForInstallMany adding graceful-fs@^3.0.5 from fs-extra dependencies
1204 silly prepareForInstallMany adding jsonfile@^2.0.0 from fs-extra dependencies
1205 silly prepareForInstallMany adding rimraf@^2.2.8 from fs-extra dependencies
1206 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\kew-d4b281864a0d2f8d.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\kew
1207 silly cache add args [ 'graceful-fs@^3.0.5', null ]
1208 verbose cache add spec graceful-fs@^3.0.5
1209 silly cache add args [ 'jsonfile@^2.0.0', null ]
1210 verbose cache add spec jsonfile@^2.0.0
1211 silly cache add parsed spec { raw: 'graceful-fs@^3.0.5',
1211 silly cache add   scope: null,
1211 silly cache add   name: 'graceful-fs',
1211 silly cache add   rawSpec: '^3.0.5',
1211 silly cache add   spec: '>=3.0.5 <4.0.0',
1211 silly cache add   type: 'range' }
1212 verbose addNamed graceful-fs@>=3.0.5 <4.0.0
1213 silly addNamed semver.valid null
1214 silly addNamed semver.validRange >=3.0.5 <4.0.0
1215 silly addNameRange { name: 'graceful-fs', range: '>=3.0.5 <4.0.0', hasData: false }
1216 silly mapToRegistry name graceful-fs
1217 silly mapToRegistry using default registry
1218 silly mapToRegistry registry https://registry.npmjs.org/
1219 silly mapToRegistry uri https://registry.npmjs.org/graceful-fs
1220 verbose addNameRange registry:https://registry.npmjs.org/graceful-fs not in flight; fetching
1221 silly cache add parsed spec { raw: 'jsonfile@^2.0.0',
1221 silly cache add   scope: null,
1221 silly cache add   name: 'jsonfile',
1221 silly cache add   rawSpec: '^2.0.0',
1221 silly cache add   spec: '>=2.0.0 <3.0.0',
1221 silly cache add   type: 'range' }
1222 verbose addNamed jsonfile@>=2.0.0 <3.0.0
1223 silly addNamed semver.valid null
1224 silly addNamed semver.validRange >=2.0.0 <3.0.0
1225 silly addNameRange { name: 'jsonfile', range: '>=2.0.0 <3.0.0', hasData: false }
1226 silly mapToRegistry name jsonfile
1227 silly mapToRegistry using default registry
1228 silly mapToRegistry registry https://registry.npmjs.org/
1229 silly mapToRegistry uri https://registry.npmjs.org/jsonfile
1230 verbose addNameRange registry:https://registry.npmjs.org/jsonfile not in flight; fetching
1231 silly cache add args [ 'rimraf@^2.2.8', null ]
1232 verbose cache add spec rimraf@^2.2.8
1233 silly cache add parsed spec { raw: 'rimraf@^2.2.8',
1233 silly cache add   scope: null,
1233 silly cache add   name: 'rimraf',
1233 silly cache add   rawSpec: '^2.2.8',
1233 silly cache add   spec: '>=2.2.8 <3.0.0',
1233 silly cache add   type: 'range' }
1234 verbose addNamed rimraf@>=2.2.8 <3.0.0
1235 silly addNamed semver.valid null
1236 silly addNamed semver.validRange >=2.2.8 <3.0.0
1237 silly addNameRange { name: 'rimraf', range: '>=2.2.8 <3.0.0', hasData: false }
1238 silly mapToRegistry name rimraf
1239 silly mapToRegistry using default registry
1240 silly mapToRegistry registry https://registry.npmjs.org/
1241 silly mapToRegistry uri https://registry.npmjs.org/rimraf
1242 verbose addNameRange registry:https://registry.npmjs.org/rimraf not in flight; fetching
1243 verbose request uri https://registry.npmjs.org/jsonfile
1244 verbose request no auth needed
1245 info attempt registry request try #1 at 21:51:38
1246 http request GET https://registry.npmjs.org/jsonfile
1247 verbose request uri https://registry.npmjs.org/graceful-fs
1248 verbose request no auth needed
1249 info attempt registry request try #1 at 21:51:38
1250 verbose etag "79PV2W4UL4S424NKXQZ52WCWN"
1251 http request GET https://registry.npmjs.org/graceful-fs
1252 verbose request uri https://registry.npmjs.org/rimraf
1253 verbose request no auth needed
1254 info attempt registry request try #1 at 21:51:38
1255 verbose etag "AEMHRD55MXS2JBC52QMY3ETNY"
1256 http request GET https://registry.npmjs.org/rimraf
1257 info preinstall request@2.42.0
1258 silly prepareForInstallMany adding bl@~0.9.0 from request dependencies
1259 silly prepareForInstallMany adding caseless@~0.6.0 from request dependencies
1260 silly prepareForInstallMany adding forever-agent@~0.5.0 from request dependencies
1261 silly prepareForInstallMany adding qs@~1.2.0 from request dependencies
1262 silly prepareForInstallMany adding json-stringify-safe@~5.0.0 from request dependencies
1263 silly prepareForInstallMany adding mime-types@~1.0.1 from request dependencies
1264 silly prepareForInstallMany adding node-uuid@~1.4.0 from request dependencies
1265 silly prepareForInstallMany adding tunnel-agent@~0.4.0 from request dependencies
1266 silly prepareForInstallMany adding tough-cookie@>=0.12.0 from request dependencies
1267 silly prepareForInstallMany adding form-data@~0.1.0 from request dependencies
1268 silly prepareForInstallMany adding http-signature@~0.10.0 from request dependencies
1269 silly prepareForInstallMany adding oauth-sign@~0.4.0 from request dependencies
1270 silly prepareForInstallMany adding hawk@1.1.1 from request dependencies
1271 silly prepareForInstallMany adding aws-sign2@~0.5.0 from request dependencies
1272 silly prepareForInstallMany adding stringstream@~0.0.4 from request dependencies
1273 info preinstall npmconf@2.1.1
1274 silly cache add args [ 'forever-agent@~0.5.0', null ]
1275 verbose cache add spec forever-agent@~0.5.0
1276 silly cache add parsed spec { raw: 'forever-agent@~0.5.0',
1276 silly cache add   scope: null,
1276 silly cache add   name: 'forever-agent',
1276 silly cache add   rawSpec: '~0.5.0',
1276 silly cache add   spec: '>=0.5.0 <0.6.0',
1276 silly cache add   type: 'range' }
1277 verbose addNamed forever-agent@>=0.5.0 <0.6.0
1278 silly addNamed semver.valid null
1279 silly addNamed semver.validRange >=0.5.0 <0.6.0
1280 silly addNameRange { name: 'forever-agent',
1280 silly addNameRange   range: '>=0.5.0 <0.6.0',
1280 silly addNameRange   hasData: false }
1281 silly mapToRegistry name forever-agent
1282 silly mapToRegistry using default registry
1283 silly mapToRegistry registry https://registry.npmjs.org/
1284 silly mapToRegistry uri https://registry.npmjs.org/forever-agent
1285 verbose addNameRange registry:https://registry.npmjs.org/forever-agent not in flight; fetching
1286 silly cache add args [ 'qs@~1.2.0', null ]
1287 verbose cache add spec qs@~1.2.0
1288 silly cache add parsed spec { raw: 'qs@~1.2.0',
1288 silly cache add   scope: null,
1288 silly cache add   name: 'qs',
1288 silly cache add   rawSpec: '~1.2.0',
1288 silly cache add   spec: '>=1.2.0 <1.3.0',
1288 silly cache add   type: 'range' }
1289 verbose addNamed qs@>=1.2.0 <1.3.0
1290 silly addNamed semver.valid null
1291 silly addNamed semver.validRange >=1.2.0 <1.3.0
1292 silly addNameRange { name: 'qs', range: '>=1.2.0 <1.3.0', hasData: false }
1293 silly mapToRegistry name qs
1294 silly mapToRegistry using default registry
1295 silly mapToRegistry registry https://registry.npmjs.org/
1296 silly mapToRegistry uri https://registry.npmjs.org/qs
1297 verbose addNameRange registry:https://registry.npmjs.org/qs not in flight; fetching
1298 silly cache add args [ 'json-stringify-safe@~5.0.0', null ]
1299 verbose cache add spec json-stringify-safe@~5.0.0
1300 silly cache add parsed spec { raw: 'json-stringify-safe@~5.0.0',
1300 silly cache add   scope: null,
1300 silly cache add   name: 'json-stringify-safe',
1300 silly cache add   rawSpec: '~5.0.0',
1300 silly cache add   spec: '>=5.0.0 <5.1.0',
1300 silly cache add   type: 'range' }
1301 verbose addNamed json-stringify-safe@>=5.0.0 <5.1.0
1302 silly addNamed semver.valid null
1303 silly addNamed semver.validRange >=5.0.0 <5.1.0
1304 silly addNameRange { name: 'json-stringify-safe',
1304 silly addNameRange   range: '>=5.0.0 <5.1.0',
1304 silly addNameRange   hasData: false }
1305 silly mapToRegistry name json-stringify-safe
1306 silly mapToRegistry using default registry
1307 silly mapToRegistry registry https://registry.npmjs.org/
1308 silly mapToRegistry uri https://registry.npmjs.org/json-stringify-safe
1309 verbose addNameRange registry:https://registry.npmjs.org/json-stringify-safe not in flight; fetching
1310 silly cache add args [ 'mime-types@~1.0.1', null ]
1311 verbose cache add spec mime-types@~1.0.1
1312 silly cache add parsed spec { raw: 'mime-types@~1.0.1',
1312 silly cache add   scope: null,
1312 silly cache add   name: 'mime-types',
1312 silly cache add   rawSpec: '~1.0.1',
1312 silly cache add   spec: '>=1.0.1 <1.1.0',
1312 silly cache add   type: 'range' }
1313 verbose addNamed mime-types@>=1.0.1 <1.1.0
1314 silly addNamed semver.valid null
1315 silly addNamed semver.validRange >=1.0.1 <1.1.0
1316 silly addNameRange { name: 'mime-types', range: '>=1.0.1 <1.1.0', hasData: false }
1317 silly mapToRegistry name mime-types
1318 silly mapToRegistry using default registry
1319 silly mapToRegistry registry https://registry.npmjs.org/
1320 silly mapToRegistry uri https://registry.npmjs.org/mime-types
1321 verbose addNameRange registry:https://registry.npmjs.org/mime-types not in flight; fetching
1322 silly cache add args [ 'node-uuid@~1.4.0', null ]
1323 verbose cache add spec node-uuid@~1.4.0
1324 silly cache add parsed spec { raw: 'node-uuid@~1.4.0',
1324 silly cache add   scope: null,
1324 silly cache add   name: 'node-uuid',
1324 silly cache add   rawSpec: '~1.4.0',
1324 silly cache add   spec: '>=1.4.0 <1.5.0',
1324 silly cache add   type: 'range' }
1325 verbose addNamed node-uuid@>=1.4.0 <1.5.0
1326 silly addNamed semver.valid null
1327 silly addNamed semver.validRange >=1.4.0 <1.5.0
1328 silly addNameRange { name: 'node-uuid', range: '>=1.4.0 <1.5.0', hasData: false }
1329 silly mapToRegistry name node-uuid
1330 silly mapToRegistry using default registry
1331 silly mapToRegistry registry https://registry.npmjs.org/
1332 silly mapToRegistry uri https://registry.npmjs.org/node-uuid
1333 verbose addNameRange registry:https://registry.npmjs.org/node-uuid not in flight; fetching
1334 silly cache add args [ 'tunnel-agent@~0.4.0', null ]
1335 verbose cache add spec tunnel-agent@~0.4.0
1336 silly cache add parsed spec { raw: 'tunnel-agent@~0.4.0',
1336 silly cache add   scope: null,
1336 silly cache add   name: 'tunnel-agent',
1336 silly cache add   rawSpec: '~0.4.0',
1336 silly cache add   spec: '>=0.4.0 <0.5.0',
1336 silly cache add   type: 'range' }
1337 verbose addNamed tunnel-agent@>=0.4.0 <0.5.0
1338 silly addNamed semver.valid null
1339 silly addNamed semver.validRange >=0.4.0 <0.5.0
1340 silly addNameRange { name: 'tunnel-agent', range: '>=0.4.0 <0.5.0', hasData: false }
1341 silly mapToRegistry name tunnel-agent
1342 silly mapToRegistry using default registry
1343 silly mapToRegistry registry https://registry.npmjs.org/
1344 silly mapToRegistry uri https://registry.npmjs.org/tunnel-agent
1345 verbose addNameRange registry:https://registry.npmjs.org/tunnel-agent not in flight; fetching
1346 silly cache add args [ 'tough-cookie@>=0.12.0', null ]
1347 verbose cache add spec tough-cookie@>=0.12.0
1348 silly cache add parsed spec { raw: 'tough-cookie@>=0.12.0',
1348 silly cache add   scope: null,
1348 silly cache add   name: 'tough-cookie',
1348 silly cache add   rawSpec: '>=0.12.0',
1348 silly cache add   spec: '>=0.12.0',
1348 silly cache add   type: 'range' }
1349 verbose addNamed tough-cookie@>=0.12.0
1350 silly addNamed semver.valid null
1351 silly addNamed semver.validRange >=0.12.0
1352 silly addNameRange { name: 'tough-cookie', range: '>=0.12.0', hasData: false }
1353 silly mapToRegistry name tough-cookie
1354 silly mapToRegistry using default registry
1355 silly mapToRegistry registry https://registry.npmjs.org/
1356 silly mapToRegistry uri https://registry.npmjs.org/tough-cookie
1357 verbose addNameRange registry:https://registry.npmjs.org/tough-cookie not in flight; fetching
1358 silly cache add args [ 'form-data@~0.1.0', null ]
1359 verbose cache add spec form-data@~0.1.0
1360 silly cache add parsed spec { raw: 'form-data@~0.1.0',
1360 silly cache add   scope: null,
1360 silly cache add   name: 'form-data',
1360 silly cache add   rawSpec: '~0.1.0',
1360 silly cache add   spec: '>=0.1.0 <0.2.0',
1360 silly cache add   type: 'range' }
1361 verbose addNamed form-data@>=0.1.0 <0.2.0
1362 silly addNamed semver.valid null
1363 silly addNamed semver.validRange >=0.1.0 <0.2.0
1364 silly addNameRange { name: 'form-data', range: '>=0.1.0 <0.2.0', hasData: false }
1365 silly mapToRegistry name form-data
1366 silly mapToRegistry using default registry
1367 silly mapToRegistry registry https://registry.npmjs.org/
1368 silly mapToRegistry uri https://registry.npmjs.org/form-data
1369 verbose addNameRange registry:https://registry.npmjs.org/form-data not in flight; fetching
1370 silly cache add args [ 'http-signature@~0.10.0', null ]
1371 verbose cache add spec http-signature@~0.10.0
1372 silly cache add parsed spec { raw: 'http-signature@~0.10.0',
1372 silly cache add   scope: null,
1372 silly cache add   name: 'http-signature',
1372 silly cache add   rawSpec: '~0.10.0',
1372 silly cache add   spec: '>=0.10.0 <0.11.0',
1372 silly cache add   type: 'range' }
1373 verbose addNamed http-signature@>=0.10.0 <0.11.0
1374 silly addNamed semver.valid null
1375 silly addNamed semver.validRange >=0.10.0 <0.11.0
1376 silly addNameRange { name: 'http-signature',
1376 silly addNameRange   range: '>=0.10.0 <0.11.0',
1376 silly addNameRange   hasData: false }
1377 silly mapToRegistry name http-signature
1378 silly mapToRegistry using default registry
1379 silly mapToRegistry registry https://registry.npmjs.org/
1380 silly mapToRegistry uri https://registry.npmjs.org/http-signature
1381 verbose addNameRange registry:https://registry.npmjs.org/http-signature not in flight; fetching
1382 silly cache add args [ 'oauth-sign@~0.4.0', null ]
1383 verbose cache add spec oauth-sign@~0.4.0
1384 silly cache add parsed spec { raw: 'oauth-sign@~0.4.0',
1384 silly cache add   scope: null,
1384 silly cache add   name: 'oauth-sign',
1384 silly cache add   rawSpec: '~0.4.0',
1384 silly cache add   spec: '>=0.4.0 <0.5.0',
1384 silly cache add   type: 'range' }
1385 verbose addNamed oauth-sign@>=0.4.0 <0.5.0
1386 silly addNamed semver.valid null
1387 silly addNamed semver.validRange >=0.4.0 <0.5.0
1388 silly addNameRange { name: 'oauth-sign', range: '>=0.4.0 <0.5.0', hasData: false }
1389 silly mapToRegistry name oauth-sign
1390 silly mapToRegistry using default registry
1391 silly mapToRegistry registry https://registry.npmjs.org/
1392 silly mapToRegistry uri https://registry.npmjs.org/oauth-sign
1393 verbose addNameRange registry:https://registry.npmjs.org/oauth-sign not in flight; fetching
1394 silly cache add args [ 'hawk@1.1.1', null ]
1395 verbose cache add spec hawk@1.1.1
1396 silly cache add parsed spec { raw: 'hawk@1.1.1',
1396 silly cache add   scope: null,
1396 silly cache add   name: 'hawk',
1396 silly cache add   rawSpec: '1.1.1',
1396 silly cache add   spec: '1.1.1',
1396 silly cache add   type: 'version' }
1397 verbose addNamed hawk@1.1.1
1398 silly addNamed semver.valid 1.1.1
1399 silly addNamed semver.validRange 1.1.1
1400 silly mapToRegistry name hawk
1401 silly mapToRegistry using default registry
1402 silly mapToRegistry registry https://registry.npmjs.org/
1403 silly mapToRegistry uri https://registry.npmjs.org/hawk
1404 verbose addNameVersion registry:https://registry.npmjs.org/hawk not in flight; fetching
1405 silly cache add args [ 'aws-sign2@~0.5.0', null ]
1406 verbose cache add spec aws-sign2@~0.5.0
1407 silly cache add parsed spec { raw: 'aws-sign2@~0.5.0',
1407 silly cache add   scope: null,
1407 silly cache add   name: 'aws-sign2',
1407 silly cache add   rawSpec: '~0.5.0',
1407 silly cache add   spec: '>=0.5.0 <0.6.0',
1407 silly cache add   type: 'range' }
1408 verbose addNamed aws-sign2@>=0.5.0 <0.6.0
1409 silly addNamed semver.valid null
1410 silly addNamed semver.validRange >=0.5.0 <0.6.0
1411 silly addNameRange { name: 'aws-sign2', range: '>=0.5.0 <0.6.0', hasData: false }
1412 silly mapToRegistry name aws-sign2
1413 silly mapToRegistry using default registry
1414 silly mapToRegistry registry https://registry.npmjs.org/
1415 silly mapToRegistry uri https://registry.npmjs.org/aws-sign2
1416 verbose addNameRange registry:https://registry.npmjs.org/aws-sign2 not in flight; fetching
1417 silly cache add args [ 'stringstream@~0.0.4', null ]
1418 verbose cache add spec stringstream@~0.0.4
1419 silly cache add parsed spec { raw: 'stringstream@~0.0.4',
1419 silly cache add   scope: null,
1419 silly cache add   name: 'stringstream',
1419 silly cache add   rawSpec: '~0.0.4',
1419 silly cache add   spec: '>=0.0.4 <0.1.0',
1419 silly cache add   type: 'range' }
1420 verbose addNamed stringstream@>=0.0.4 <0.1.0
1421 silly addNamed semver.valid null
1422 silly addNamed semver.validRange >=0.0.4 <0.1.0
1423 silly addNameRange { name: 'stringstream', range: '>=0.0.4 <0.1.0', hasData: false }
1424 silly mapToRegistry name stringstream
1425 silly mapToRegistry using default registry
1426 silly mapToRegistry registry https://registry.npmjs.org/
1427 silly mapToRegistry uri https://registry.npmjs.org/stringstream
1428 verbose addNameRange registry:https://registry.npmjs.org/stringstream not in flight; fetching
1429 silly cache add args [ 'bl@~0.9.0', null ]
1430 verbose cache add spec bl@~0.9.0
1431 silly cache add parsed spec { raw: 'bl@~0.9.0',
1431 silly cache add   scope: null,
1431 silly cache add   name: 'bl',
1431 silly cache add   rawSpec: '~0.9.0',
1431 silly cache add   spec: '>=0.9.0 <0.10.0',
1431 silly cache add   type: 'range' }
1432 verbose addNamed bl@>=0.9.0 <0.10.0
1433 silly addNamed semver.valid null
1434 silly addNamed semver.validRange >=0.9.0 <0.10.0
1435 silly addNameRange { name: 'bl', range: '>=0.9.0 <0.10.0', hasData: false }
1436 silly mapToRegistry name bl
1437 silly mapToRegistry using default registry
1438 silly mapToRegistry registry https://registry.npmjs.org/
1439 silly mapToRegistry uri https://registry.npmjs.org/bl
1440 verbose addNameRange registry:https://registry.npmjs.org/bl not in flight; fetching
1441 silly cache add args [ 'caseless@~0.6.0', null ]
1442 verbose cache add spec caseless@~0.6.0
1443 silly cache add parsed spec { raw: 'caseless@~0.6.0',
1443 silly cache add   scope: null,
1443 silly cache add   name: 'caseless',
1443 silly cache add   rawSpec: '~0.6.0',
1443 silly cache add   spec: '>=0.6.0 <0.7.0',
1443 silly cache add   type: 'range' }
1444 verbose addNamed caseless@>=0.6.0 <0.7.0
1445 silly addNamed semver.valid null
1446 silly addNamed semver.validRange >=0.6.0 <0.7.0
1447 silly addNameRange { name: 'caseless', range: '>=0.6.0 <0.7.0', hasData: false }
1448 silly mapToRegistry name caseless
1449 silly mapToRegistry using default registry
1450 silly mapToRegistry registry https://registry.npmjs.org/
1451 silly mapToRegistry uri https://registry.npmjs.org/caseless
1452 verbose addNameRange registry:https://registry.npmjs.org/caseless not in flight; fetching
1453 silly prepareForInstallMany adding config-chain@~1.1.8 from npmconf dependencies
1454 silly prepareForInstallMany adding inherits@~2.0.0 from npmconf dependencies
1455 silly prepareForInstallMany adding ini@^1.2.0 from npmconf dependencies
1456 silly prepareForInstallMany adding mkdirp@^0.5.0 from npmconf dependencies
1457 silly prepareForInstallMany adding nopt@~3.0.1 from npmconf dependencies
1458 silly prepareForInstallMany adding once@~1.3.0 from npmconf dependencies
1459 silly prepareForInstallMany adding osenv@^0.1.0 from npmconf dependencies
1460 silly prepareForInstallMany adding semver@2 || 3 || 4 from npmconf dependencies
1461 silly prepareForInstallMany adding uid-number@0.0.5 from npmconf dependencies
1462 verbose request uri https://registry.npmjs.org/mime-types
1463 verbose request no auth needed
1464 info attempt registry request try #1 at 21:51:38
1465 verbose etag "E14MLEALJAQYW93VZPW2R2OW4"
1466 http request GET https://registry.npmjs.org/mime-types
1467 verbose request uri https://registry.npmjs.org/forever-agent
1468 verbose request no auth needed
1469 info attempt registry request try #1 at 21:51:38
1470 verbose etag "CWCRJ4EQTE7B8DNSNMGZFPBBZ"
1471 http request GET https://registry.npmjs.org/forever-agent
1472 verbose request uri https://registry.npmjs.org/json-stringify-safe
1473 verbose request no auth needed
1474 info attempt registry request try #1 at 21:51:38
1475 verbose etag "4YZGEE6H8OESB1MW3244HGKI8"
1476 http request GET https://registry.npmjs.org/json-stringify-safe
1477 verbose request uri https://registry.npmjs.org/qs
1478 verbose request no auth needed
1479 info attempt registry request try #1 at 21:51:38
1480 verbose etag "2QBZS07NL35YFWRQA4OMHFA3M"
1481 http request GET https://registry.npmjs.org/qs
1482 verbose request uri https://registry.npmjs.org/tunnel-agent
1483 verbose request no auth needed
1484 info attempt registry request try #1 at 21:51:38
1485 verbose etag "7SIM5W8BAAIUSJ8JB9NACJEQ1"
1486 http request GET https://registry.npmjs.org/tunnel-agent
1487 verbose request uri https://registry.npmjs.org/tough-cookie
1488 verbose request no auth needed
1489 info attempt registry request try #1 at 21:51:38
1490 verbose etag "4XR9J7JN6FJH9G7JU2SU7Q8HB"
1491 http request GET https://registry.npmjs.org/tough-cookie
1492 verbose request uri https://registry.npmjs.org/form-data
1493 verbose request no auth needed
1494 info attempt registry request try #1 at 21:51:38
1495 verbose etag "67GT2Y0C10Y4B0Z10S15YEGZB"
1496 http request GET https://registry.npmjs.org/form-data
1497 verbose request uri https://registry.npmjs.org/node-uuid
1498 verbose request no auth needed
1499 info attempt registry request try #1 at 21:51:38
1500 verbose etag "AUYXWWS9843EOTDMPPEHN0E9X"
1501 http request GET https://registry.npmjs.org/node-uuid
1502 verbose request uri https://registry.npmjs.org/stringstream
1503 verbose request no auth needed
1504 info attempt registry request try #1 at 21:51:38
1505 verbose etag "94592EEG2SF9H78JE4ETM0S7W"
1506 http request GET https://registry.npmjs.org/stringstream
1507 verbose request uri https://registry.npmjs.org/http-signature
1508 verbose request no auth needed
1509 info attempt registry request try #1 at 21:51:38
1510 verbose etag "6X2EFJAJVCHY73LZ2MHUQ1TCT"
1511 http request GET https://registry.npmjs.org/http-signature
1512 verbose request uri https://registry.npmjs.org/hawk
1513 verbose request no auth needed
1514 info attempt registry request try #1 at 21:51:38
1515 verbose etag "1Y2WJ6SJ4IUSJL6WFP4AXZU5T"
1516 http request GET https://registry.npmjs.org/hawk
1517 verbose request uri https://registry.npmjs.org/oauth-sign
1518 verbose request no auth needed
1519 info attempt registry request try #1 at 21:51:38
1520 verbose etag "A3V12J9G2GT7R1Z7JE52QL1GX"
1521 http request GET https://registry.npmjs.org/oauth-sign
1522 silly cache add args [ 'uid-number@0.0.5', null ]
1523 verbose cache add spec uid-number@0.0.5
1524 silly cache add parsed spec { raw: 'uid-number@0.0.5',
1524 silly cache add   scope: null,
1524 silly cache add   name: 'uid-number',
1524 silly cache add   rawSpec: '0.0.5',
1524 silly cache add   spec: '0.0.5',
1524 silly cache add   type: 'version' }
1525 verbose addNamed uid-number@0.0.5
1526 silly addNamed semver.valid 0.0.5
1527 silly addNamed semver.validRange 0.0.5
1528 silly mapToRegistry name uid-number
1529 silly mapToRegistry using default registry
1530 silly mapToRegistry registry https://registry.npmjs.org/
1531 silly mapToRegistry uri https://registry.npmjs.org/uid-number
1532 verbose addNameVersion registry:https://registry.npmjs.org/uid-number not in flight; fetching
1533 silly cache add args [ 'config-chain@~1.1.8', null ]
1534 verbose cache add spec config-chain@~1.1.8
1535 silly cache add parsed spec { raw: 'config-chain@~1.1.8',
1535 silly cache add   scope: null,
1535 silly cache add   name: 'config-chain',
1535 silly cache add   rawSpec: '~1.1.8',
1535 silly cache add   spec: '>=1.1.8 <1.2.0',
1535 silly cache add   type: 'range' }
1536 verbose addNamed config-chain@>=1.1.8 <1.2.0
1537 silly addNamed semver.valid null
1538 silly addNamed semver.validRange >=1.1.8 <1.2.0
1539 silly addNameRange { name: 'config-chain', range: '>=1.1.8 <1.2.0', hasData: false }
1540 silly mapToRegistry name config-chain
1541 silly mapToRegistry using default registry
1542 silly mapToRegistry registry https://registry.npmjs.org/
1543 silly mapToRegistry uri https://registry.npmjs.org/config-chain
1544 verbose addNameRange registry:https://registry.npmjs.org/config-chain not in flight; fetching
1545 silly cache add args [ 'inherits@~2.0.0', null ]
1546 verbose cache add spec inherits@~2.0.0
1547 silly cache add parsed spec { raw: 'inherits@~2.0.0',
1547 silly cache add   scope: null,
1547 silly cache add   name: 'inherits',
1547 silly cache add   rawSpec: '~2.0.0',
1547 silly cache add   spec: '>=2.0.0 <2.1.0',
1547 silly cache add   type: 'range' }
1548 verbose addNamed inherits@>=2.0.0 <2.1.0
1549 silly addNamed semver.valid null
1550 silly addNamed semver.validRange >=2.0.0 <2.1.0
1551 silly addNameRange { name: 'inherits', range: '>=2.0.0 <2.1.0', hasData: false }
1552 silly mapToRegistry name inherits
1553 silly mapToRegistry using default registry
1554 silly mapToRegistry registry https://registry.npmjs.org/
1555 silly mapToRegistry uri https://registry.npmjs.org/inherits
1556 verbose addNameRange registry:https://registry.npmjs.org/inherits not in flight; fetching
1557 silly cache add args [ 'ini@^1.2.0', null ]
1558 verbose cache add spec ini@^1.2.0
1559 silly cache add parsed spec { raw: 'ini@^1.2.0',
1559 silly cache add   scope: null,
1559 silly cache add   name: 'ini',
1559 silly cache add   rawSpec: '^1.2.0',
1559 silly cache add   spec: '>=1.2.0 <2.0.0',
1559 silly cache add   type: 'range' }
1560 verbose addNamed ini@>=1.2.0 <2.0.0
1561 silly addNamed semver.valid null
1562 silly addNamed semver.validRange >=1.2.0 <2.0.0
1563 silly addNameRange { name: 'ini', range: '>=1.2.0 <2.0.0', hasData: false }
1564 silly mapToRegistry name ini
1565 silly mapToRegistry using default registry
1566 silly mapToRegistry registry https://registry.npmjs.org/
1567 silly mapToRegistry uri https://registry.npmjs.org/ini
1568 verbose addNameRange registry:https://registry.npmjs.org/ini not in flight; fetching
1569 silly cache add args [ 'mkdirp@^0.5.0', null ]
1570 verbose cache add spec mkdirp@^0.5.0
1571 silly cache add parsed spec { raw: 'mkdirp@^0.5.0',
1571 silly cache add   scope: null,
1571 silly cache add   name: 'mkdirp',
1571 silly cache add   rawSpec: '^0.5.0',
1571 silly cache add   spec: '>=0.5.0 <0.6.0',
1571 silly cache add   type: 'range' }
1572 verbose addNamed mkdirp@>=0.5.0 <0.6.0
1573 silly addNamed semver.valid null
1574 silly addNamed semver.validRange >=0.5.0 <0.6.0
1575 silly addNameRange { name: 'mkdirp', range: '>=0.5.0 <0.6.0', hasData: false }
1576 silly mapToRegistry name mkdirp
1577 silly mapToRegistry using default registry
1578 silly mapToRegistry registry https://registry.npmjs.org/
1579 silly mapToRegistry uri https://registry.npmjs.org/mkdirp
1580 verbose addNameRange registry:https://registry.npmjs.org/mkdirp not in flight; fetching
1581 silly cache add args [ 'nopt@~3.0.1', null ]
1582 verbose cache add spec nopt@~3.0.1
1583 silly cache add parsed spec { raw: 'nopt@~3.0.1',
1583 silly cache add   scope: null,
1583 silly cache add   name: 'nopt',
1583 silly cache add   rawSpec: '~3.0.1',
1583 silly cache add   spec: '>=3.0.1 <3.1.0',
1583 silly cache add   type: 'range' }
1584 verbose addNamed nopt@>=3.0.1 <3.1.0
1585 silly addNamed semver.valid null
1586 silly addNamed semver.validRange >=3.0.1 <3.1.0
1587 silly addNameRange { name: 'nopt', range: '>=3.0.1 <3.1.0', hasData: false }
1588 silly mapToRegistry name nopt
1589 silly mapToRegistry using default registry
1590 silly mapToRegistry registry https://registry.npmjs.org/
1591 silly mapToRegistry uri https://registry.npmjs.org/nopt
1592 verbose addNameRange registry:https://registry.npmjs.org/nopt not in flight; fetching
1593 silly cache add args [ 'once@~1.3.0', null ]
1594 verbose cache add spec once@~1.3.0
1595 silly cache add parsed spec { raw: 'once@~1.3.0',
1595 silly cache add   scope: null,
1595 silly cache add   name: 'once',
1595 silly cache add   rawSpec: '~1.3.0',
1595 silly cache add   spec: '>=1.3.0 <1.4.0',
1595 silly cache add   type: 'range' }
1596 verbose addNamed once@>=1.3.0 <1.4.0
1597 silly addNamed semver.valid null
1598 silly addNamed semver.validRange >=1.3.0 <1.4.0
1599 silly addNameRange { name: 'once', range: '>=1.3.0 <1.4.0', hasData: false }
1600 silly mapToRegistry name once
1601 silly mapToRegistry using default registry
1602 silly mapToRegistry registry https://registry.npmjs.org/
1603 silly mapToRegistry uri https://registry.npmjs.org/once
1604 verbose addNameRange registry:https://registry.npmjs.org/once not in flight; fetching
1605 silly cache add args [ 'osenv@^0.1.0', null ]
1606 verbose cache add spec osenv@^0.1.0
1607 silly cache add parsed spec { raw: 'osenv@^0.1.0',
1607 silly cache add   scope: null,
1607 silly cache add   name: 'osenv',
1607 silly cache add   rawSpec: '^0.1.0',
1607 silly cache add   spec: '>=0.1.0 <0.2.0',
1607 silly cache add   type: 'range' }
1608 verbose addNamed osenv@>=0.1.0 <0.2.0
1609 silly addNamed semver.valid null
1610 silly addNamed semver.validRange >=0.1.0 <0.2.0
1611 silly addNameRange { name: 'osenv', range: '>=0.1.0 <0.2.0', hasData: false }
1612 silly mapToRegistry name osenv
1613 silly mapToRegistry using default registry
1614 silly mapToRegistry registry https://registry.npmjs.org/
1615 silly mapToRegistry uri https://registry.npmjs.org/osenv
1616 verbose addNameRange registry:https://registry.npmjs.org/osenv not in flight; fetching
1617 silly cache add args [ 'semver@2 || 3 || 4', null ]
1618 verbose cache add spec semver@2 || 3 || 4
1619 silly cache add parsed spec { raw: 'semver@2 || 3 || 4',
1619 silly cache add   scope: null,
1619 silly cache add   name: 'semver',
1619 silly cache add   rawSpec: '2 || 3 || 4',
1619 silly cache add   spec: '>=2.0.0 <3.0.0||>=3.0.0 <4.0.0||>=4.0.0 <5.0.0',
1619 silly cache add   type: 'range' }
1620 verbose addNamed semver@>=2.0.0 <3.0.0||>=3.0.0 <4.0.0||>=4.0.0 <5.0.0
1621 silly addNamed semver.valid null
1622 silly addNamed semver.validRange >=2.0.0 <3.0.0||>=3.0.0 <4.0.0||>=4.0.0 <5.0.0
1623 silly addNameRange { name: 'semver',
1623 silly addNameRange   range: '>=2.0.0 <3.0.0||>=3.0.0 <4.0.0||>=4.0.0 <5.0.0',
1623 silly addNameRange   hasData: false }
1624 silly mapToRegistry name semver
1625 silly mapToRegistry using default registry
1626 silly mapToRegistry registry https://registry.npmjs.org/
1627 silly mapToRegistry uri https://registry.npmjs.org/semver
1628 verbose addNameRange registry:https://registry.npmjs.org/semver not in flight; fetching
1629 verbose request uri https://registry.npmjs.org/aws-sign2
1630 verbose request no auth needed
1631 info attempt registry request try #1 at 21:51:38
1632 verbose etag "77UTUEWZP9JOTXY7N5GC34AZF"
1633 http request GET https://registry.npmjs.org/aws-sign2
1634 verbose request uri https://registry.npmjs.org/caseless
1635 verbose request no auth needed
1636 info attempt registry request try #1 at 21:51:38
1637 verbose etag "BENJ3TBXFWPW6LYUZGHI9QOMY"
1638 http request GET https://registry.npmjs.org/caseless
1639 verbose request uri https://registry.npmjs.org/bl
1640 verbose request no auth needed
1641 info attempt registry request try #1 at 21:51:38
1642 verbose etag "E43E0UEMRAJ5E8L1UOJR9Q769"
1643 http request GET https://registry.npmjs.org/bl
1644 verbose request uri https://registry.npmjs.org/uid-number
1645 verbose request no auth needed
1646 info attempt registry request try #1 at 21:51:38
1647 http request GET https://registry.npmjs.org/uid-number
1648 verbose request uri https://registry.npmjs.org/config-chain
1649 verbose request no auth needed
1650 info attempt registry request try #1 at 21:51:38
1651 http request GET https://registry.npmjs.org/config-chain
1652 verbose request uri https://registry.npmjs.org/osenv
1653 verbose request no auth needed
1654 info attempt registry request try #1 at 21:51:38
1655 http request GET https://registry.npmjs.org/osenv
1656 verbose request uri https://registry.npmjs.org/inherits
1657 verbose request no auth needed
1658 info attempt registry request try #1 at 21:51:38
1659 verbose etag "24DC2YNIGTAXPVOCGH3WF1GW6"
1660 http request GET https://registry.npmjs.org/inherits
1661 verbose request uri https://registry.npmjs.org/nopt
1662 verbose request no auth needed
1663 info attempt registry request try #1 at 21:51:38
1664 verbose etag "A8CBK40782AWTJ20USTOGAD1T"
1665 http request GET https://registry.npmjs.org/nopt
1666 verbose request uri https://registry.npmjs.org/semver
1667 verbose request no auth needed
1668 info attempt registry request try #1 at 21:51:38
1669 verbose etag "CX6SBIBAR8CNCC9FRV7RVDYPR"
1670 http request GET https://registry.npmjs.org/semver
1671 verbose request uri https://registry.npmjs.org/ini
1672 verbose request no auth needed
1673 info attempt registry request try #1 at 21:51:38
1674 verbose etag "C8SRA3I1RA969YHBD3W9WA881"
1675 http request GET https://registry.npmjs.org/ini
1676 verbose request uri https://registry.npmjs.org/once
1677 verbose request no auth needed
1678 info attempt registry request try #1 at 21:51:38
1679 verbose etag "31E761SQYSANL7L9YN3KL4RTO"
1680 http request GET https://registry.npmjs.org/once
1681 verbose request uri https://registry.npmjs.org/mkdirp
1682 verbose request no auth needed
1683 info attempt registry request try #1 at 21:51:38
1684 verbose etag "DVU4TQRBEWM15827A3WRU9GTV"
1685 http request GET https://registry.npmjs.org/mkdirp
1686 info preinstall adm-zip@0.4.4
1687 silly install resolved []
1688 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\adm-zip
1689 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\adm-zip
1690 verbose linkStuff [ false,
1690 verbose linkStuff   false,
1690 verbose linkStuff   false,
1690 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules' ]
1691 info linkStuff adm-zip@0.4.4
1692 verbose linkBins adm-zip@0.4.4
1693 verbose linkMans adm-zip@0.4.4
1694 verbose rebuildBundles adm-zip@0.4.4
1695 info install adm-zip@0.4.4
1696 info postinstall adm-zip@0.4.4
1697 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\adm-zip-c5bfd19945dfc1b7.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\adm-zip
1698 http 200 https://registry.npmjs.org/throttleit
1699 silly get cb [ 200,
1699 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
1699 silly get     etag: '"UMK4VPH5LL1TEYXMN61ZEAGL"',
1699 silly get     'content-type': 'application/json',
1699 silly get     'cache-control': 'max-age=60',
1699 silly get     'content-length': '6044',
1699 silly get     'accept-ranges': 'bytes',
1699 silly get     date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1699 silly get     via: '1.1 varnish',
1699 silly get     age: '0',
1699 silly get     connection: 'keep-alive',
1699 silly get     'x-served-by': 'cache-lax1432-LAX',
1699 silly get     'x-cache': 'HIT',
1699 silly get     'x-cache-hits': '1',
1699 silly get     'x-timer': 'S1433339577.156496,VS0,VE46',
1699 silly get     vary: 'Accept' } ]
1700 verbose get saving throttleit to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\throttleit\.cache.json
1701 silly addNameRange number 2 { name: 'throttleit', range: '>=0.0.2 <0.1.0', hasData: true }
1702 silly addNameRange versions [ 'throttleit', [ '0.0.1', '0.0.2', '1.0.0' ] ]
1703 verbose addNamed throttleit@0.0.2
1704 silly addNamed semver.valid 0.0.2
1705 silly addNamed semver.validRange 0.0.2
1706 silly mapToRegistry name throttleit
1707 silly mapToRegistry using default registry
1708 silly mapToRegistry registry https://registry.npmjs.org/
1709 silly mapToRegistry uri https://registry.npmjs.org/throttleit
1710 verbose addRemoteTarball https://registry.npmjs.org/throttleit/-/throttleit-0.0.2.tgz not in flight; adding
1711 verbose addRemoteTarball [ 'https://registry.npmjs.org/throttleit/-/throttleit-0.0.2.tgz',
1711 verbose addRemoteTarball   'cfedf88e60c00dd9697b61fdd2a8343a9b680eaf' ]
1712 info retry fetch attempt 1 at 21:51:39
1713 info attempt registry request try #1 at 21:51:39
1714 http fetch GET https://registry.npmjs.org/throttleit/-/throttleit-0.0.2.tgz
1715 http 200 https://registry.npmjs.org/jsonfile
1716 silly get cb [ 200,
1716 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
1716 silly get     etag: '"9RABJQYQFOAIHDBXQGDYKGNEQ"',
1716 silly get     'content-type': 'application/json',
1716 silly get     'cache-control': 'max-age=60',
1716 silly get     'content-length': '10448',
1716 silly get     'accept-ranges': 'bytes',
1716 silly get     date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1716 silly get     via: '1.1 varnish',
1716 silly get     age: '60',
1716 silly get     connection: 'keep-alive',
1716 silly get     'x-served-by': 'cache-lax1425-LAX',
1716 silly get     'x-cache': 'HIT',
1716 silly get     'x-cache-hits': '1',
1716 silly get     'x-timer': 'S1433339577.306306,VS0,VE0',
1716 silly get     vary: 'Accept' } ]
1717 verbose get saving jsonfile to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\jsonfile\.cache.json
1718 http 304 https://registry.npmjs.org/graceful-fs
1719 silly get cb [ 304,
1719 silly get   { date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1719 silly get     via: '1.1 varnish',
1719 silly get     'cache-control': 'max-age=60',
1719 silly get     etag: '"79PV2W4UL4S424NKXQZ52WCWN"',
1719 silly get     age: '37',
1719 silly get     connection: 'keep-alive',
1719 silly get     'x-served-by': 'cache-lax1434-LAX',
1719 silly get     'x-cache': 'HIT',
1719 silly get     'x-cache-hits': '2',
1719 silly get     'x-timer': 'S1433339577.312623,VS0,VE0',
1719 silly get     vary: 'Accept' } ]
1720 verbose etag https://registry.npmjs.org/graceful-fs from cache
1721 verbose get saving graceful-fs to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\graceful-fs\.cache.json
1722 http 304 https://registry.npmjs.org/rimraf
1723 silly get cb [ 304,
1723 silly get   { date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1723 silly get     via: '1.1 varnish',
1723 silly get     'cache-control': 'max-age=60',
1723 silly get     etag: '"AEMHRD55MXS2JBC52QMY3ETNY"',
1723 silly get     age: '46',
1723 silly get     connection: 'keep-alive',
1723 silly get     'x-served-by': 'cache-lax1435-LAX',
1723 silly get     'x-cache': 'HIT',
1723 silly get     'x-cache-hits': '2',
1723 silly get     'x-timer': 'S1433339577.317867,VS0,VE0',
1723 silly get     vary: 'Accept' } ]
1724 verbose etag https://registry.npmjs.org/rimraf from cache
1725 verbose get saving rimraf to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\rimraf\.cache.json
1726 silly addNameRange number 2 { name: 'graceful-fs', range: '>=3.0.5 <4.0.0', hasData: true }
1727 silly addNameRange versions [ 'graceful-fs',
1727 silly addNameRange   [ '1.0.0',
1727 silly addNameRange     '1.0.1',
1727 silly addNameRange     '1.0.2',
1727 silly addNameRange     '1.1.0',
1727 silly addNameRange     '1.1.1',
1727 silly addNameRange     '1.1.2',
1727 silly addNameRange     '1.1.3',
1727 silly addNameRange     '1.1.4',
1727 silly addNameRange     '1.1.5',
1727 silly addNameRange     '1.1.6',
1727 silly addNameRange     '1.1.7',
1727 silly addNameRange     '1.1.8',
1727 silly addNameRange     '1.1.9',
1727 silly addNameRange     '1.1.10',
1727 silly addNameRange     '1.1.11',
1727 silly addNameRange     '1.1.12',
1727 silly addNameRange     '1.1.13',
1727 silly addNameRange     '1.1.14',
1727 silly addNameRange     '1.2.0',
1727 silly addNameRange     '1.2.1',
1727 silly addNameRange     '1.2.2',
1727 silly addNameRange     '1.2.3',
1727 silly addNameRange     '2.0.0',
1727 silly addNameRange     '2.0.1',
1727 silly addNameRange     '2.0.2',
1727 silly addNameRange     '2.0.3',
1727 silly addNameRange     '3.0.0',
1727 silly addNameRange     '3.0.1',
1727 silly addNameRange     '3.0.2',
1727 silly addNameRange     '3.0.3',
1727 silly addNameRange     '3.0.4',
1727 silly addNameRange     '3.0.5',
1727 silly addNameRange     '3.0.6',
1727 silly addNameRange     '3.0.7',
1727 silly addNameRange     '3.0.8' ] ]
1728 verbose addNamed graceful-fs@3.0.8
1729 silly addNamed semver.valid 3.0.8
1730 silly addNamed semver.validRange 3.0.8
1731 silly mapToRegistry name graceful-fs
1732 silly mapToRegistry using default registry
1733 silly mapToRegistry registry https://registry.npmjs.org/
1734 silly mapToRegistry uri https://registry.npmjs.org/graceful-fs
1735 verbose addRemoteTarball https://registry.npmjs.org/graceful-fs/-/graceful-fs-3.0.8.tgz not in flight; adding
1736 verbose addRemoteTarball [ 'https://registry.npmjs.org/graceful-fs/-/graceful-fs-3.0.8.tgz',
1736 verbose addRemoteTarball   'ce813e725fa82f7e6147d51c9a5ca68270551c22' ]
1737 silly addNameRange number 2 { name: 'jsonfile', range: '>=2.0.0 <3.0.0', hasData: true }
1738 silly addNameRange versions [ 'jsonfile',
1738 silly addNameRange   [ '0.0.1',
1738 silly addNameRange     '1.0.0',
1738 silly addNameRange     '1.0.1',
1738 silly addNameRange     '1.1.0',
1738 silly addNameRange     '1.1.1',
1738 silly addNameRange     '1.2.0',
1738 silly addNameRange     '2.0.0',
1738 silly addNameRange     '2.0.1' ] ]
1739 verbose addNamed jsonfile@2.0.1
1740 silly addNamed semver.valid 2.0.1
1741 silly addNamed semver.validRange 2.0.1
1742 silly mapToRegistry name jsonfile
1743 silly mapToRegistry using default registry
1744 silly mapToRegistry registry https://registry.npmjs.org/
1745 silly mapToRegistry uri https://registry.npmjs.org/jsonfile
1746 verbose addRemoteTarball https://registry.npmjs.org/jsonfile/-/jsonfile-2.0.1.tgz not in flight; adding
1747 verbose addRemoteTarball [ 'https://registry.npmjs.org/jsonfile/-/jsonfile-2.0.1.tgz',
1747 verbose addRemoteTarball   '4d78eb5d7986539e4c9fe52c0b55ffacacb85bd3' ]
1748 silly addNameRange number 2 { name: 'rimraf', range: '>=2.2.8 <3.0.0', hasData: true }
1749 silly addNameRange versions [ 'rimraf',
1749 silly addNameRange   [ '1.0.0',
1749 silly addNameRange     '1.0.1',
1749 silly addNameRange     '1.0.2',
1749 silly addNameRange     '1.0.4',
1749 silly addNameRange     '1.0.5',
1749 silly addNameRange     '1.0.6',
1749 silly addNameRange     '1.0.7',
1749 silly addNameRange     '1.0.8',
1749 silly addNameRange     '1.0.9',
1749 silly addNameRange     '2.0.0',
1749 silly addNameRange     '2.0.1',
1749 silly addNameRange     '2.0.2',
1749 silly addNameRange     '2.0.3',
1749 silly addNameRange     '2.1.0',
1749 silly addNameRange     '2.1.1',
1749 silly addNameRange     '2.1.2',
1749 silly addNameRange     '2.1.3',
1749 silly addNameRange     '2.1.4',
1749 silly addNameRange     '2.2.0',
1749 silly addNameRange     '2.2.1',
1749 silly addNameRange     '2.2.2',
1749 silly addNameRange     '2.2.3',
1749 silly addNameRange     '2.2.4',
1749 silly addNameRange     '2.2.5',
1749 silly addNameRange     '2.2.6',
1749 silly addNameRange     '2.2.8',
1749 silly addNameRange     '2.3.0',
1749 silly addNameRange     '2.3.1',
1749 silly addNameRange     '2.3.2',
1749 silly addNameRange     '2.3.3',
1749 silly addNameRange     '2.3.4' ] ]
1750 verbose addNamed rimraf@2.3.4
1751 silly addNamed semver.valid 2.3.4
1752 silly addNamed semver.validRange 2.3.4
1753 silly mapToRegistry name rimraf
1754 silly mapToRegistry using default registry
1755 silly mapToRegistry registry https://registry.npmjs.org/
1756 silly mapToRegistry uri https://registry.npmjs.org/rimraf
1757 verbose addRemoteTarball https://registry.npmjs.org/rimraf/-/rimraf-2.3.4.tgz not in flight; adding
1758 verbose addRemoteTarball [ 'https://registry.npmjs.org/rimraf/-/rimraf-2.3.4.tgz',
1758 verbose addRemoteTarball   '82d9bc1b2fcf31e205ac7b28138a025d08e9159a' ]
1759 info retry fetch attempt 1 at 21:51:39
1760 info attempt registry request try #1 at 21:51:39
1761 http fetch GET https://registry.npmjs.org/graceful-fs/-/graceful-fs-3.0.8.tgz
1762 info retry fetch attempt 1 at 21:51:39
1763 info attempt registry request try #1 at 21:51:39
1764 http fetch GET https://registry.npmjs.org/jsonfile/-/jsonfile-2.0.1.tgz
1765 info retry fetch attempt 1 at 21:51:39
1766 info attempt registry request try #1 at 21:51:39
1767 http fetch GET https://registry.npmjs.org/rimraf/-/rimraf-2.3.4.tgz
1768 http 304 https://registry.npmjs.org/forever-agent
1769 silly get cb [ 304,
1769 silly get   { date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1769 silly get     via: '1.1 varnish',
1769 silly get     'cache-control': 'max-age=60',
1769 silly get     etag: '"CWCRJ4EQTE7B8DNSNMGZFPBBZ"',
1769 silly get     age: '54',
1769 silly get     connection: 'keep-alive',
1769 silly get     'x-served-by': 'cache-lax1420-LAX',
1769 silly get     'x-cache': 'HIT',
1769 silly get     'x-cache-hits': '2',
1769 silly get     'x-timer': 'S1433339577.521769,VS0,VE0',
1769 silly get     vary: 'Accept' } ]
1770 verbose etag https://registry.npmjs.org/forever-agent from cache
1771 verbose get saving forever-agent to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\forever-agent\.cache.json
1772 http 200 https://registry.npmjs.org/json-stringify-safe
1773 silly get cb [ 200,
1773 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
1773 silly get     etag: '"BLWBSVOVL8T0DWRQLCTL0S30E"',
1773 silly get     'content-type': 'application/json',
1773 silly get     'cache-control': 'max-age=60',
1773 silly get     'content-length': '6884',
1773 silly get     'accept-ranges': 'bytes',
1773 silly get     date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1773 silly get     via: '1.1 varnish',
1773 silly get     age: '30',
1773 silly get     connection: 'keep-alive',
1773 silly get     'x-served-by': 'cache-lax1433-LAX',
1773 silly get     'x-cache': 'HIT',
1773 silly get     'x-cache-hits': '1',
1773 silly get     'x-timer': 'S1433339577.525980,VS0,VE0',
1773 silly get     vary: 'Accept' } ]
1774 verbose get saving json-stringify-safe to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\json-stringify-safe\.cache.json
1775 http 304 https://registry.npmjs.org/tunnel-agent
1776 silly get cb [ 304,
1776 silly get   { date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1776 silly get     via: '1.1 varnish',
1776 silly get     'cache-control': 'max-age=60',
1776 silly get     etag: '"7SIM5W8BAAIUSJ8JB9NACJEQ1"',
1776 silly get     age: '5',
1776 silly get     connection: 'keep-alive',
1776 silly get     'x-served-by': 'cache-lax1428-LAX',
1776 silly get     'x-cache': 'HIT',
1776 silly get     'x-cache-hits': '2',
1776 silly get     'x-timer': 'S1433339577.533373,VS0,VE0',
1776 silly get     vary: 'Accept' } ]
1777 verbose etag https://registry.npmjs.org/tunnel-agent from cache
1778 verbose get saving tunnel-agent to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\tunnel-agent\.cache.json
1779 http 304 https://registry.npmjs.org/form-data
1780 silly get cb [ 304,
1780 silly get   { date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1780 silly get     via: '1.1 varnish',
1780 silly get     'cache-control': 'max-age=60',
1780 silly get     etag: '"67GT2Y0C10Y4B0Z10S15YEGZB"',
1780 silly get     age: '30',
1780 silly get     connection: 'keep-alive',
1780 silly get     'x-served-by': 'cache-lax1422-LAX',
1780 silly get     'x-cache': 'HIT',
1780 silly get     'x-cache-hits': '2',
1780 silly get     'x-timer': 'S1433339577.537700,VS0,VE0',
1780 silly get     vary: 'Accept' } ]
1781 verbose etag https://registry.npmjs.org/form-data from cache
1782 verbose get saving form-data to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\form-data\.cache.json
1783 silly addNameRange number 2 { name: 'forever-agent', range: '>=0.5.0 <0.6.0', hasData: true }
1784 silly addNameRange versions [ 'forever-agent',
1784 silly addNameRange   [ '0.2.0', '0.3.0', '0.4.0', '0.5.0', '0.5.2', '0.6.0', '0.6.1' ] ]
1785 verbose addNamed forever-agent@0.5.2
1786 silly addNamed semver.valid 0.5.2
1787 silly addNamed semver.validRange 0.5.2
1788 http 304 https://registry.npmjs.org/stringstream
1789 silly get cb [ 304,
1789 silly get   { date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1789 silly get     via: '1.1 varnish',
1789 silly get     'cache-control': 'max-age=60',
1789 silly get     etag: '"94592EEG2SF9H78JE4ETM0S7W"',
1789 silly get     age: '29',
1789 silly get     connection: 'keep-alive',
1789 silly get     'x-served-by': 'cache-lax1427-LAX',
1789 silly get     'x-cache': 'HIT',
1789 silly get     'x-cache-hits': '3',
1789 silly get     'x-timer': 'S1433339577.545884,VS0,VE0',
1789 silly get     vary: 'Accept' } ]
1790 verbose etag https://registry.npmjs.org/stringstream from cache
1791 verbose get saving stringstream to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\stringstream\.cache.json
1792 http 304 https://registry.npmjs.org/http-signature
1793 silly get cb [ 304,
1793 silly get   { date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1793 silly get     via: '1.1 varnish',
1793 silly get     'cache-control': 'max-age=60',
1793 silly get     etag: '"6X2EFJAJVCHY73LZ2MHUQ1TCT"',
1793 silly get     age: '2',
1793 silly get     connection: 'keep-alive',
1793 silly get     'x-served-by': 'cache-lax1431-LAX',
1793 silly get     'x-cache': 'HIT',
1793 silly get     'x-cache-hits': '1',
1793 silly get     'x-timer': 'S1433339577.547893,VS0,VE0',
1793 silly get     vary: 'Accept' } ]
1794 verbose etag https://registry.npmjs.org/http-signature from cache
1795 verbose get saving http-signature to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\http-signature\.cache.json
1796 http 304 https://registry.npmjs.org/hawk
1797 silly get cb [ 304,
1797 silly get   { date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1797 silly get     via: '1.1 varnish',
1797 silly get     'cache-control': 'max-age=60',
1797 silly get     etag: '"1Y2WJ6SJ4IUSJL6WFP4AXZU5T"',
1797 silly get     age: '30',
1797 silly get     connection: 'keep-alive',
1797 silly get     'x-served-by': 'cache-lax1420-LAX',
1797 silly get     'x-cache': 'HIT',
1797 silly get     'x-cache-hits': '1',
1797 silly get     'x-timer': 'S1433339577.550580,VS0,VE0',
1797 silly get     vary: 'Accept' } ]
1798 verbose etag https://registry.npmjs.org/hawk from cache
1799 verbose get saving hawk to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\hawk\.cache.json
1800 silly addNameRange number 2 { name: 'json-stringify-safe',
1800 silly addNameRange   range: '>=5.0.0 <5.1.0',
1800 silly addNameRange   hasData: true }
1801 silly addNameRange versions [ 'json-stringify-safe',
1801 silly addNameRange   [ '2.0.0', '3.0.0', '4.0.0', '5.0.0', '5.0.1' ] ]
1802 verbose addNamed json-stringify-safe@5.0.1
1803 silly addNamed semver.valid 5.0.1
1804 silly addNamed semver.validRange 5.0.1
1805 http 304 https://registry.npmjs.org/aws-sign2
1806 silly get cb [ 304,
1806 silly get   { date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1806 silly get     via: '1.1 varnish',
1806 silly get     'cache-control': 'max-age=60',
1806 silly get     etag: '"77UTUEWZP9JOTXY7N5GC34AZF"',
1806 silly get     age: '1',
1806 silly get     connection: 'keep-alive',
1806 silly get     'x-served-by': 'cache-lax1427-LAX',
1806 silly get     'x-cache': 'HIT',
1806 silly get     'x-cache-hits': '1',
1806 silly get     'x-timer': 'S1433339577.554787,VS0,VE0',
1806 silly get     vary: 'Accept' } ]
1807 verbose etag https://registry.npmjs.org/aws-sign2 from cache
1808 verbose get saving aws-sign2 to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\aws-sign2\.cache.json
1809 silly mapToRegistry name json-stringify-safe
1810 silly mapToRegistry using default registry
1811 silly mapToRegistry registry https://registry.npmjs.org/
1812 silly mapToRegistry uri https://registry.npmjs.org/json-stringify-safe
1813 verbose addRemoteTarball https://registry.npmjs.org/json-stringify-safe/-/json-stringify-safe-5.0.1.tgz not in flight; adding
1814 verbose addRemoteTarball [ 'https://registry.npmjs.org/json-stringify-safe/-/json-stringify-safe-5.0.1.tgz',
1814 verbose addRemoteTarball   '1296a2d58fd45f19a0f6ce01d65701e2c735b6eb' ]
1815 http 200 https://registry.npmjs.org/uid-number
1816 silly get cb [ 200,
1816 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
1816 silly get     etag: '"CWFLK7S5CJT098IANBCL68CGK"',
1816 silly get     'content-type': 'application/json',
1816 silly get     'cache-control': 'max-age=60',
1816 silly get     'content-length': '6212',
1816 silly get     'accept-ranges': 'bytes',
1816 silly get     date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1816 silly get     via: '1.1 varnish',
1816 silly get     age: '2',
1816 silly get     connection: 'keep-alive',
1816 silly get     'x-served-by': 'cache-lax1426-LAX',
1816 silly get     'x-cache': 'HIT',
1816 silly get     'x-cache-hits': '1',
1816 silly get     'x-timer': 'S1433339577.559170,VS0,VE0',
1816 silly get     vary: 'Accept' } ]
1817 verbose get saving uid-number to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\uid-number\.cache.json
1818 silly addNameRange number 2 { name: 'tunnel-agent', range: '>=0.4.0 <0.5.0', hasData: true }
1819 silly addNameRange versions [ 'tunnel-agent', [ '0.2.0', '0.3.0', '0.4.0' ] ]
1820 verbose addNamed tunnel-agent@0.4.0
1821 silly addNamed semver.valid 0.4.0
1822 silly addNamed semver.validRange 0.4.0
1823 http 304 https://registry.npmjs.org/caseless
1824 silly get cb [ 304,
1824 silly get   { date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1824 silly get     via: '1.1 varnish',
1824 silly get     'cache-control': 'max-age=60',
1824 silly get     etag: '"BENJ3TBXFWPW6LYUZGHI9QOMY"',
1824 silly get     age: '29',
1824 silly get     connection: 'keep-alive',
1824 silly get     'x-served-by': 'cache-lax1428-LAX',
1824 silly get     'x-cache': 'HIT',
1824 silly get     'x-cache-hits': '1',
1824 silly get     'x-timer': 'S1433339577.566318,VS0,VE0',
1824 silly get     vary: 'Accept' } ]
1825 verbose etag https://registry.npmjs.org/caseless from cache
1826 verbose get saving caseless to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\caseless\.cache.json
1827 info retry fetch attempt 1 at 21:51:39
1828 info attempt registry request try #1 at 21:51:39
1829 http fetch GET https://registry.npmjs.org/json-stringify-safe/-/json-stringify-safe-5.0.1.tgz
1830 silly addNameRange number 2 { name: 'form-data', range: '>=0.1.0 <0.2.0', hasData: true }
1831 silly addNameRange versions [ 'form-data',
1831 silly addNameRange   [ '0.0.0',
1831 silly addNameRange     '0.0.2',
1831 silly addNameRange     '0.0.3',
1831 silly addNameRange     '0.0.4',
1831 silly addNameRange     '0.0.5',
1831 silly addNameRange     '0.0.6',
1831 silly addNameRange     '0.0.7',
1831 silly addNameRange     '0.0.8',
1831 silly addNameRange     '0.0.9',
1831 silly addNameRange     '0.0.10',
1831 silly addNameRange     '0.1.0',
1831 silly addNameRange     '0.1.1',
1831 silly addNameRange     '0.1.2',
1831 silly addNameRange     '0.1.3',
1831 silly addNameRange     '0.1.4',
1831 silly addNameRange     '0.2.0' ] ]
1832 verbose addNamed form-data@0.1.4
1833 silly addNamed semver.valid 0.1.4
1834 silly addNamed semver.validRange 0.1.4
1835 http 200 https://registry.npmjs.org/osenv
1836 silly get cb [ 200,
1836 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
1836 silly get     etag: '"8VJCXHKYJORAIQUIAP2E9KASS"',
1836 silly get     'content-type': 'application/json',
1836 silly get     'cache-control': 'max-age=60',
1836 silly get     'content-length': '6928',
1836 silly get     'accept-ranges': 'bytes',
1836 silly get     date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1836 silly get     via: '1.1 varnish',
1836 silly get     age: '32',
1836 silly get     connection: 'keep-alive',
1836 silly get     'x-served-by': 'cache-lax1433-LAX',
1836 silly get     'x-cache': 'HIT',
1836 silly get     'x-cache-hits': '43',
1836 silly get     'x-timer': 'S1433339577.569975,VS0,VE0',
1836 silly get     vary: 'Accept' } ]
1837 verbose get saving osenv to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\osenv\.cache.json
1838 silly cache afterAdd forever-agent@0.5.2
1839 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\forever-agent\0.5.2\package\package.json not in flight; writing
1840 http 304 https://registry.npmjs.org/nopt
1841 silly get cb [ 304,
1841 silly get   { date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1841 silly get     via: '1.1 varnish',
1841 silly get     'cache-control': 'max-age=60',
1841 silly get     etag: '"A8CBK40782AWTJ20USTOGAD1T"',
1841 silly get     age: '54',
1841 silly get     connection: 'keep-alive',
1841 silly get     'x-served-by': 'cache-lax1427-LAX',
1841 silly get     'x-cache': 'HIT',
1841 silly get     'x-cache-hits': '2',
1841 silly get     'x-timer': 'S1433339577.577892,VS0,VE0',
1841 silly get     vary: 'Accept' } ]
1842 verbose etag https://registry.npmjs.org/nopt from cache
1843 verbose get saving nopt to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\nopt\.cache.json
1844 http 304 https://registry.npmjs.org/inherits
1845 silly get cb [ 304,
1845 silly get   { date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1845 silly get     via: '1.1 varnish',
1845 silly get     'cache-control': 'max-age=60',
1845 silly get     etag: '"24DC2YNIGTAXPVOCGH3WF1GW6"',
1845 silly get     age: '49',
1845 silly get     connection: 'keep-alive',
1845 silly get     'x-served-by': 'cache-lax1432-LAX',
1845 silly get     'x-cache': 'HIT',
1845 silly get     'x-cache-hits': '4',
1845 silly get     'x-timer': 'S1433339577.580769,VS0,VE0',
1845 silly get     vary: 'Accept' } ]
1846 verbose etag https://registry.npmjs.org/inherits from cache
1847 verbose get saving inherits to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\inherits\.cache.json
1848 http 304 https://registry.npmjs.org/semver
1849 silly get cb [ 304,
1849 silly get   { date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1849 silly get     via: '1.1 varnish',
1849 silly get     'cache-control': 'max-age=60',
1849 silly get     etag: '"CX6SBIBAR8CNCC9FRV7RVDYPR"',
1849 silly get     age: '45',
1849 silly get     connection: 'keep-alive',
1849 silly get     'x-served-by': 'cache-lax1433-LAX',
1849 silly get     'x-cache': 'HIT',
1849 silly get     'x-cache-hits': '5',
1849 silly get     'x-timer': 'S1433339577.584741,VS0,VE0',
1849 silly get     vary: 'Accept' } ]
1850 verbose etag https://registry.npmjs.org/semver from cache
1851 verbose get saving semver to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\semver\.cache.json
1852 silly addNameRange number 2 { name: 'http-signature',
1852 silly addNameRange   range: '>=0.10.0 <0.11.0',
1852 silly addNameRange   hasData: true }
1853 silly addNameRange versions [ 'http-signature',
1853 silly addNameRange   [ '0.9.0',
1853 silly addNameRange     '0.9.2',
1853 silly addNameRange     '0.9.3',
1853 silly addNameRange     '0.9.4',
1853 silly addNameRange     '0.9.5',
1853 silly addNameRange     '0.9.6',
1853 silly addNameRange     '0.9.7',
1853 silly addNameRange     '0.9.8',
1853 silly addNameRange     '0.9.9',
1853 silly addNameRange     '0.9.10',
1853 silly addNameRange     '0.9.11',
1853 silly addNameRange     '0.10.0',
1853 silly addNameRange     '0.10.1',
1853 silly addNameRange     '0.11.0' ] ]
1854 verbose addNamed http-signature@0.10.1
1855 silly addNamed semver.valid 0.10.1
1856 silly addNamed semver.validRange 0.10.1
1857 silly addNameRange number 2 { name: 'stringstream', range: '>=0.0.4 <0.1.0', hasData: true }
1858 silly addNameRange versions [ 'stringstream',
1858 silly addNameRange   [ '0.0.0', '0.0.1', '0.0.2', '0.0.3', '0.0.4' ] ]
1859 verbose addNamed stringstream@0.0.4
1860 silly addNamed semver.valid 0.0.4
1861 silly addNamed semver.validRange 0.0.4
1862 http 304 https://registry.npmjs.org/ini
1863 silly get cb [ 304,
1863 silly get   { date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1863 silly get     via: '1.1 varnish',
1863 silly get     'cache-control': 'max-age=60',
1863 silly get     etag: '"C8SRA3I1RA969YHBD3W9WA881"',
1863 silly get     age: '20',
1863 silly get     connection: 'keep-alive',
1863 silly get     'x-served-by': 'cache-lax1435-LAX',
1863 silly get     'x-cache': 'HIT',
1863 silly get     'x-cache-hits': '1',
1863 silly get     'x-timer': 'S1433339577.594896,VS0,VE0',
1863 silly get     vary: 'Accept' } ]
1864 verbose etag https://registry.npmjs.org/ini from cache
1865 verbose get saving ini to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\ini\.cache.json
1866 http 200 https://registry.npmjs.org/once
1867 silly get cb [ 200,
1867 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
1867 silly get     etag: '"3YWV28M9KI0EKRW9JD4DYUV2K"',
1867 silly get     'content-type': 'application/json',
1867 silly get     'cache-control': 'max-age=60',
1867 silly get     'content-length': '6307',
1867 silly get     'accept-ranges': 'bytes',
1867 silly get     date: 'Wed, 03 Jun 2015 13:52:57 GMT',
1867 silly get     via: '1.1 varnish',
1867 silly get     age: '56',
1867 silly get     connection: 'keep-alive',
1867 silly get     'x-served-by': 'cache-lax1422-LAX',
1867 silly get     'x-cache': 'HIT',
1867 silly get     'x-cache-hits': '5',
1867 silly get     'x-timer': 'S1433339577.595407,VS0,VE0',
1867 silly get     vary: 'Accept' } ]
1868 verbose get saving once to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\once\.cache.json
1869 silly cache afterAdd tunnel-agent@0.4.0
1870 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\tunnel-agent\0.4.0\package\package.json not in flight; writing
1871 silly mapToRegistry name hawk
1872 silly mapToRegistry using default registry
1873 silly mapToRegistry registry https://registry.npmjs.org/
1874 silly mapToRegistry uri https://registry.npmjs.org/hawk
1875 verbose addRemoteTarball https://registry.npmjs.org/hawk/-/hawk-1.1.1.tgz not in flight; adding
1876 verbose addRemoteTarball [ 'https://registry.npmjs.org/hawk/-/hawk-1.1.1.tgz',
1876 verbose addRemoteTarball   '87cd491f9b46e4e2aeaca335416766885d2d1ed9' ]
1877 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\forever-agent\0.5.2\package\package.json written
1878 silly addNameRange number 2 { name: 'aws-sign2', range: '>=0.5.0 <0.6.0', hasData: true }
1879 silly addNameRange versions [ 'aws-sign2', [ '0.4.0', '0.5.0' ] ]
1880 verbose addNamed aws-sign2@0.5.0
1881 silly addNamed semver.valid 0.5.0
1882 silly addNamed semver.validRange 0.5.0
1883 silly cache afterAdd form-data@0.1.4
1884 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\form-data\0.1.4\package\package.json not in flight; writing
1885 silly mapToRegistry name uid-number
1886 silly mapToRegistry using default registry
1887 silly mapToRegistry registry https://registry.npmjs.org/
1888 silly mapToRegistry uri https://registry.npmjs.org/uid-number
1889 verbose addRemoteTarball https://registry.npmjs.org/uid-number/-/uid-number-0.0.5.tgz not in flight; adding
1890 verbose addRemoteTarball [ 'https://registry.npmjs.org/uid-number/-/uid-number-0.0.5.tgz',
1890 verbose addRemoteTarball   '5a3db23ef5dbd55b81fce0ec9a2ac6fccdebb81e' ]
1891 silly cache afterAdd http-signature@0.10.1
1892 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\http-signature\0.10.1\package\package.json not in flight; writing
1893 silly cache afterAdd stringstream@0.0.4
1894 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\stringstream\0.0.4\package\package.json not in flight; writing
1895 silly addNameRange number 2 { name: 'nopt', range: '>=3.0.1 <3.1.0', hasData: true }
1896 silly addNameRange versions [ 'nopt',
1896 silly addNameRange   [ '1.0.0',
1896 silly addNameRange     '1.0.1',
1896 silly addNameRange     '1.0.2',
1896 silly addNameRange     '1.0.3',
1896 silly addNameRange     '1.0.4',
1896 silly addNameRange     '1.0.5',
1896 silly addNameRange     '1.0.6',
1896 silly addNameRange     '1.0.7',
1896 silly addNameRange     '1.0.8',
1896 silly addNameRange     '1.0.9',
1896 silly addNameRange     '1.0.10',
1896 silly addNameRange     '2.0.0',
1896 silly addNameRange     '2.1.0',
1896 silly addNameRange     '2.1.1',
1896 silly addNameRange     '2.1.2',
1896 silly addNameRange     '2.2.0',
1896 silly addNameRange     '2.2.1',
1896 silly addNameRange     '3.0.0',
1896 silly addNameRange     '3.0.1',
1896 silly addNameRange     '3.0.2' ] ]
1897 verbose addNamed nopt@3.0.2
1898 silly addNamed semver.valid 3.0.2
1899 silly addNamed semver.validRange 3.0.2
1900 info retry fetch attempt 1 at 21:51:39
1901 info attempt registry request try #1 at 21:51:39
1902 http fetch GET https://registry.npmjs.org/hawk/-/hawk-1.1.1.tgz
1903 silly addNameRange number 2 { name: 'osenv', range: '>=0.1.0 <0.2.0', hasData: true }
1904 silly addNameRange versions [ 'osenv', [ '0.0.1', '0.0.2', '0.0.3', '0.1.0', '0.1.1' ] ]
1905 verbose addNamed osenv@0.1.1
1906 silly addNamed semver.valid 0.1.1
1907 silly addNamed semver.validRange 0.1.1
1908 silly addNameRange number 2 { name: 'caseless', range: '>=0.6.0 <0.7.0', hasData: true }
1909 silly addNameRange versions [ 'caseless',
1909 silly addNameRange   [ '0.1.0',
1909 silly addNameRange     '0.2.0',
1909 silly addNameRange     '0.3.0',
1909 silly addNameRange     '0.4.0',
1909 silly addNameRange     '0.5.0',
1909 silly addNameRange     '0.6.0',
1909 silly addNameRange     '0.7.0',
1909 silly addNameRange     '0.8.0',
1909 silly addNameRange     '0.9.0',
1909 silly addNameRange     '0.10.0' ] ]
1910 verbose addNamed caseless@0.6.0
1911 silly addNamed semver.valid 0.6.0
1912 silly addNamed semver.validRange 0.6.0
1913 silly mapToRegistry name nopt
1914 silly mapToRegistry using default registry
1915 silly mapToRegistry registry https://registry.npmjs.org/
1916 silly mapToRegistry uri https://registry.npmjs.org/nopt
1917 verbose addRemoteTarball https://registry.npmjs.org/nopt/-/nopt-3.0.2.tgz not in flight; adding
1918 verbose addRemoteTarball [ 'https://registry.npmjs.org/nopt/-/nopt-3.0.2.tgz',
1918 verbose addRemoteTarball   'a82a87f9d8c3df140fe78fb29657a7a774403b5e' ]
1919 silly addNameRange number 2 { name: 'semver',
1919 silly addNameRange   range: '>=2.0.0 <3.0.0||>=3.0.0 <4.0.0||>=4.0.0 <5.0.0',
1919 silly addNameRange   hasData: true }
1920 silly addNameRange versions [ 'semver',
1920 silly addNameRange   [ '1.0.0',
1920 silly addNameRange     '1.0.1',
1920 silly addNameRange     '1.0.2',
1920 silly addNameRange     '1.0.3',
1920 silly addNameRange     '1.0.4',
1920 silly addNameRange     '1.0.5',
1920 silly addNameRange     '1.0.6',
1920 silly addNameRange     '1.0.7',
1920 silly addNameRange     '1.0.8',
1920 silly addNameRange     '1.0.9',
1920 silly addNameRange     '1.0.10',
1920 silly addNameRange     '1.0.11',
1920 silly addNameRange     '1.0.12',
1920 silly addNameRange     '1.0.13',
1920 silly addNameRange     '1.0.14',
1920 silly addNameRange     '1.1.0',
1920 silly addNameRange     '1.1.1',
1920 silly addNameRange     '1.1.2',
1920 silly addNameRange     '1.1.3',
1920 silly addNameRange     '1.1.4',
1920 silly addNameRange     '2.0.0-alpha',
1920 silly addNameRange     '2.0.0-beta',
1920 silly addNameRange     '2.0.1',
1920 silly addNameRange     '2.0.2',
1920 silly addNameRange     '2.0.3',
1920 silly addNameRange     '2.0.4',
1920 silly addNameRange     '2.0.5',
1920 silly addNameRange     '2.0.6',
1920 silly addNameRange     '2.0.7',
1920 silly addNameRange     '2.0.8',
1920 silly addNameRange     '2.0.9',
1920 silly addNameRange     '2.0.10',
1920 silly addNameRange     '2.0.11',
1920 silly addNameRange     '2.1.0',
1920 silly addNameRange     '2.2.0',
1920 silly addNameRange     '2.2.1',
1920 silly addNameRange     '2.3.0',
1920 silly addNameRange     '2.3.1',
1920 silly addNameRange     '2.3.2',
1920 silly addNameRange     '3.0.0',
1920 silly addNameRange     '3.0.1',
1920 silly addNameRange     '4.0.0',
1920 silly addNameRange     '4.0.2',
1920 silly addNameRange     '4.0.3',
1920 silly addNameRange     '4.1.0',
1920 silly addNameRange     '4.1.1',
1920 silly addNameRange     '4.2.0',
1920 silly addNameRange     '4.2.1',
1920 silly addNameRange     '4.2.2',
1920 silly addNameRange     '4.3.0',
1920 silly addNameRange     '4.3.1',
1920 silly addNameRange     '4.3.2',
1920 silly addNameRange     '4.3.3',
1920 silly addNameRange     '4.3.4',
1920 silly addNameRange     '4.3.5',
1920 silly addNameRange     '4.3.6' ] ]
1921 verbose addNamed semver@4.3.6
1922 silly addNamed semver.valid 4.3.6
1923 silly addNamed semver.validRange 4.3.6
1924 silly mapToRegistry name osenv
1925 silly mapToRegistry using default registry
1926 silly mapToRegistry registry https://registry.npmjs.org/
1927 silly mapToRegistry uri https://registry.npmjs.org/osenv
1928 verbose addRemoteTarball https://registry.npmjs.org/osenv/-/osenv-0.1.1.tgz not in flight; adding
1929 verbose addRemoteTarball [ 'https://registry.npmjs.org/osenv/-/osenv-0.1.1.tgz',
1929 verbose addRemoteTarball   'ddc7c4bb86c64a3022e95f030ee028e9a5996c07' ]
1930 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\tunnel-agent\0.4.0\package\package.json written
1931 silly mapToRegistry name caseless
1932 silly mapToRegistry using default registry
1933 silly mapToRegistry registry https://registry.npmjs.org/
1934 silly mapToRegistry uri https://registry.npmjs.org/caseless
1935 verbose addRemoteTarball https://registry.npmjs.org/caseless/-/caseless-0.6.0.tgz not in flight; adding
1936 verbose addRemoteTarball [ 'https://registry.npmjs.org/caseless/-/caseless-0.6.0.tgz',
1936 verbose addRemoteTarball   '8167c1ab8397fb5bb95f96d28e5a81c50f247ac4' ]
1937 silly mapToRegistry name semver
1938 silly mapToRegistry using default registry
1939 silly mapToRegistry registry https://registry.npmjs.org/
1940 silly mapToRegistry uri https://registry.npmjs.org/semver
1941 verbose addRemoteTarball https://registry.npmjs.org/semver/-/semver-4.3.6.tgz not in flight; adding
1942 verbose addRemoteTarball [ 'https://registry.npmjs.org/semver/-/semver-4.3.6.tgz',
1942 verbose addRemoteTarball   '300bc6e0e86374f7ba61068b5b1ecd57fc6532da' ]
1943 silly addNameRange number 2 { name: 'inherits', range: '>=2.0.0 <2.1.0', hasData: true }
1944 silly addNameRange versions [ 'inherits', [ '1.0.0', '2.0.0', '2.0.1' ] ]
1945 verbose addNamed inherits@2.0.1
1946 silly addNamed semver.valid 2.0.1
1947 silly addNamed semver.validRange 2.0.1
1948 silly addNameRange number 2 { name: 'ini', range: '>=1.2.0 <2.0.0', hasData: true }
1949 silly addNameRange versions [ 'ini',
1949 silly addNameRange   [ '1.0.0',
1949 silly addNameRange     '1.0.1',
1949 silly addNameRange     '1.0.2',
1949 silly addNameRange     '1.0.3',
1949 silly addNameRange     '1.0.4',
1949 silly addNameRange     '1.0.5',
1949 silly addNameRange     '1.1.0',
1949 silly addNameRange     '1.2.0',
1949 silly addNameRange     '1.2.1',
1949 silly addNameRange     '1.3.0',
1949 silly addNameRange     '1.3.1',
1949 silly addNameRange     '1.3.2',
1949 silly addNameRange     '1.3.3' ] ]
1950 verbose addNamed ini@1.3.3
1951 silly addNamed semver.valid 1.3.3
1952 silly addNamed semver.validRange 1.3.3
1953 info retry fetch attempt 1 at 21:51:39
1954 info attempt registry request try #1 at 21:51:39
1955 http fetch GET https://registry.npmjs.org/uid-number/-/uid-number-0.0.5.tgz
1956 silly cache afterAdd aws-sign2@0.5.0
1957 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\aws-sign2\0.5.0\package\package.json not in flight; writing
1958 silly addNameRange number 2 { name: 'once', range: '>=1.3.0 <1.4.0', hasData: true }
1959 silly addNameRange versions [ 'once', [ '1.1.1', '1.2.0', '1.3.0', '1.3.1', '1.3.2' ] ]
1960 verbose addNamed once@1.3.2
1961 silly addNamed semver.valid 1.3.2
1962 silly addNamed semver.validRange 1.3.2
1963 silly mapToRegistry name ini
1964 silly mapToRegistry using default registry
1965 silly mapToRegistry registry https://registry.npmjs.org/
1966 silly mapToRegistry uri https://registry.npmjs.org/ini
1967 verbose addRemoteTarball https://registry.npmjs.org/ini/-/ini-1.3.3.tgz not in flight; adding
1968 verbose addRemoteTarball [ 'https://registry.npmjs.org/ini/-/ini-1.3.3.tgz',
1968 verbose addRemoteTarball   'c07e34aef1de06aff21d413b458e52b21533a11e' ]
1969 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\form-data\0.1.4\package\package.json written
1970 silly mapToRegistry name once
1971 silly mapToRegistry using default registry
1972 silly mapToRegistry registry https://registry.npmjs.org/
1973 silly mapToRegistry uri https://registry.npmjs.org/once
1974 verbose addRemoteTarball https://registry.npmjs.org/once/-/once-1.3.2.tgz not in flight; adding
1975 verbose addRemoteTarball [ 'https://registry.npmjs.org/once/-/once-1.3.2.tgz',
1975 verbose addRemoteTarball   'd8feeca93b039ec1dcdee7741c92bdac5e28081b' ]
1976 info retry fetch attempt 1 at 21:51:39
1977 info attempt registry request try #1 at 21:51:39
1978 http fetch GET https://registry.npmjs.org/semver/-/semver-4.3.6.tgz
1979 info retry fetch attempt 1 at 21:51:39
1980 info attempt registry request try #1 at 21:51:39
1981 http fetch GET https://registry.npmjs.org/nopt/-/nopt-3.0.2.tgz
1982 info retry fetch attempt 1 at 21:51:39
1983 info attempt registry request try #1 at 21:51:39
1984 http fetch GET https://registry.npmjs.org/caseless/-/caseless-0.6.0.tgz
1985 info retry fetch attempt 1 at 21:51:39
1986 info attempt registry request try #1 at 21:51:39
1987 http fetch GET https://registry.npmjs.org/osenv/-/osenv-0.1.1.tgz
1988 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\http-signature\0.10.1\package\package.json written
1989 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\stringstream\0.0.4\package\package.json written
1990 info retry fetch attempt 1 at 21:51:39
1991 info attempt registry request try #1 at 21:51:39
1992 http fetch GET https://registry.npmjs.org/ini/-/ini-1.3.3.tgz
1993 silly cache afterAdd inherits@2.0.1
1994 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\inherits\2.0.1\package\package.json not in flight; writing
1995 info retry fetch attempt 1 at 21:51:39
1996 info attempt registry request try #1 at 21:51:39
1997 http fetch GET https://registry.npmjs.org/once/-/once-1.3.2.tgz
1998 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\aws-sign2\0.5.0\package\package.json written
1999 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\inherits\2.0.1\package\package.json written
2000 http 200 https://registry.npmjs.org/mime-types
2001 silly get cb [ 200,
2001 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
2001 silly get     etag: '"3Z97H9A5O86YDOULWB91X1KGI"',
2001 silly get     'content-type': 'application/json',
2001 silly get     'cache-control': 'max-age=60',
2001 silly get     'content-length': '31287',
2001 silly get     'accept-ranges': 'bytes',
2001 silly get     date: 'Wed, 03 Jun 2015 13:52:57 GMT',
2001 silly get     via: '1.1 varnish',
2001 silly get     age: '37',
2001 silly get     connection: 'keep-alive',
2001 silly get     'x-served-by': 'cache-lax1425-LAX',
2001 silly get     'x-cache': 'HIT',
2001 silly get     'x-cache-hits': '1',
2001 silly get     'x-timer': 'S1433339577.515351,VS0,VE0',
2001 silly get     vary: 'Accept' } ]
2002 verbose get saving mime-types to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\mime-types\.cache.json
2003 silly addNameRange number 2 { name: 'mime-types', range: '>=1.0.1 <1.1.0', hasData: true }
2004 silly addNameRange versions [ 'mime-types',
2004 silly addNameRange   [ '0.1.0',
2004 silly addNameRange     '1.0.0',
2004 silly addNameRange     '1.0.1',
2004 silly addNameRange     '1.0.2',
2004 silly addNameRange     '2.0.0',
2004 silly addNameRange     '2.0.1',
2004 silly addNameRange     '2.0.2',
2004 silly addNameRange     '2.0.3',
2004 silly addNameRange     '2.0.4',
2004 silly addNameRange     '2.0.5',
2004 silly addNameRange     '2.0.6',
2004 silly addNameRange     '2.0.7',
2004 silly addNameRange     '2.0.8',
2004 silly addNameRange     '2.0.9',
2004 silly addNameRange     '2.0.10',
2004 silly addNameRange     '2.0.11',
2004 silly addNameRange     '2.0.12',
2004 silly addNameRange     '2.0.13' ] ]
2005 verbose addNamed mime-types@1.0.2
2006 silly addNamed semver.valid 1.0.2
2007 silly addNamed semver.validRange 1.0.2
2008 silly mapToRegistry name mime-types
2009 silly mapToRegistry using default registry
2010 silly mapToRegistry registry https://registry.npmjs.org/
2011 silly mapToRegistry uri https://registry.npmjs.org/mime-types
2012 verbose addRemoteTarball https://registry.npmjs.org/mime-types/-/mime-types-1.0.2.tgz not in flight; adding
2013 verbose addRemoteTarball [ 'https://registry.npmjs.org/mime-types/-/mime-types-1.0.2.tgz',
2013 verbose addRemoteTarball   '995ae1392ab8affcbfcb2641dd054e943c0d5dce' ]
2014 http 200 https://registry.npmjs.org/node-uuid
2015 silly get cb [ 200,
2015 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
2015 silly get     etag: '"AA1QI93B1LZ7XZN26K80OPIDL"',
2015 silly get     'content-type': 'application/json',
2015 silly get     'cache-control': 'max-age=60',
2015 silly get     'content-length': '19326',
2015 silly get     'accept-ranges': 'bytes',
2015 silly get     date: 'Wed, 03 Jun 2015 13:52:57 GMT',
2015 silly get     via: '1.1 varnish',
2015 silly get     age: '6',
2015 silly get     connection: 'keep-alive',
2015 silly get     'x-served-by': 'cache-lax1435-LAX',
2015 silly get     'x-cache': 'HIT',
2015 silly get     'x-cache-hits': '2',
2015 silly get     'x-timer': 'S1433339577.541841,VS0,VE0',
2015 silly get     vary: 'Accept' } ]
2016 verbose get saving node-uuid to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\node-uuid\.cache.json
2017 info retry fetch attempt 1 at 21:51:39
2018 info attempt registry request try #1 at 21:51:39
2019 http fetch GET https://registry.npmjs.org/mime-types/-/mime-types-1.0.2.tgz
2020 silly addNameRange number 2 { name: 'node-uuid', range: '>=1.4.0 <1.5.0', hasData: true }
2021 silly addNameRange versions [ 'node-uuid',
2021 silly addNameRange   [ '1.2.0',
2021 silly addNameRange     '1.3.0',
2021 silly addNameRange     '1.3.1',
2021 silly addNameRange     '1.3.2',
2021 silly addNameRange     '1.1.0',
2021 silly addNameRange     '1.0.0',
2021 silly addNameRange     '1.3.3',
2021 silly addNameRange     '1.4.0',
2021 silly addNameRange     '1.4.1',
2021 silly addNameRange     '1.4.2',
2021 silly addNameRange     '1.4.3' ] ]
2022 verbose addNamed node-uuid@1.4.3
2023 silly addNamed semver.valid 1.4.3
2024 silly addNamed semver.validRange 1.4.3
2025 http 200 https://registry.npmjs.org/bl
2026 silly get cb [ 200,
2026 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
2026 silly get     etag: '"6W5MC4PK09G4P91EKX09QELD1"',
2026 silly get     'content-type': 'application/json',
2026 silly get     'cache-control': 'max-age=60',
2026 silly get     'content-length': '31885',
2026 silly get     'accept-ranges': 'bytes',
2026 silly get     date: 'Wed, 03 Jun 2015 13:52:57 GMT',
2026 silly get     via: '1.1 varnish',
2026 silly get     age: '33',
2026 silly get     connection: 'keep-alive',
2026 silly get     'x-served-by': 'cache-lax1433-LAX',
2026 silly get     'x-cache': 'HIT',
2026 silly get     'x-cache-hits': '4',
2026 silly get     'x-timer': 'S1433339577.560665,VS0,VE0',
2026 silly get     vary: 'Accept' } ]
2027 verbose get saving bl to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\bl\.cache.json
2028 silly cache afterAdd node-uuid@1.4.3
2029 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\node-uuid\1.4.3\package\package.json not in flight; writing
2030 silly addNameRange number 2 { name: 'bl', range: '>=0.9.0 <0.10.0', hasData: true }
2031 silly addNameRange versions [ 'bl',
2031 silly addNameRange   [ '0.0.0',
2031 silly addNameRange     '0.1.0',
2031 silly addNameRange     '0.1.1',
2031 silly addNameRange     '0.2.0',
2031 silly addNameRange     '0.3.0',
2031 silly addNameRange     '0.4.0',
2031 silly addNameRange     '0.4.1',
2031 silly addNameRange     '0.4.2',
2031 silly addNameRange     '0.5.0',
2031 silly addNameRange     '0.6.0',
2031 silly addNameRange     '0.7.0',
2031 silly addNameRange     '0.8.0',
2031 silly addNameRange     '0.8.1',
2031 silly addNameRange     '0.8.2',
2031 silly addNameRange     '0.9.0',
2031 silly addNameRange     '0.9.1',
2031 silly addNameRange     '0.9.2',
2031 silly addNameRange     '0.9.3',
2031 silly addNameRange     '0.9.4' ] ]
2032 verbose addNamed bl@0.9.4
2033 silly addNamed semver.valid 0.9.4
2034 silly addNamed semver.validRange 0.9.4
2035 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\node-uuid\1.4.3\package\package.json written
2036 silly cache afterAdd bl@0.9.4
2037 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\bl\0.9.4\package\package.json not in flight; writing
2038 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\bl\0.9.4\package\package.json written
2039 http 200 https://registry.npmjs.org/mkdirp
2040 silly get cb [ 200,
2040 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
2040 silly get     etag: '"KK9LR8QPIP51Q21VSR8V3R12"',
2040 silly get     'content-type': 'application/json',
2040 silly get     'cache-control': 'max-age=60',
2040 silly get     'content-length': '22934',
2040 silly get     'accept-ranges': 'bytes',
2040 silly get     date: 'Wed, 03 Jun 2015 13:52:57 GMT',
2040 silly get     via: '1.1 varnish',
2040 silly get     age: '4',
2040 silly get     connection: 'keep-alive',
2040 silly get     'x-served-by': 'cache-lax1433-LAX',
2040 silly get     'x-cache': 'HIT',
2040 silly get     'x-cache-hits': '2',
2040 silly get     'x-timer': 'S1433339577.600771,VS0,VE0',
2040 silly get     vary: 'Accept' } ]
2041 verbose get saving mkdirp to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\mkdirp\.cache.json
2042 silly addNameRange number 2 { name: 'mkdirp', range: '>=0.5.0 <0.6.0', hasData: true }
2043 silly addNameRange versions [ 'mkdirp',
2043 silly addNameRange   [ '0.0.1',
2043 silly addNameRange     '0.0.2',
2043 silly addNameRange     '0.0.3',
2043 silly addNameRange     '0.0.4',
2043 silly addNameRange     '0.0.5',
2043 silly addNameRange     '0.0.6',
2043 silly addNameRange     '0.0.7',
2043 silly addNameRange     '0.1.0',
2043 silly addNameRange     '0.2.0',
2043 silly addNameRange     '0.2.1',
2043 silly addNameRange     '0.2.2',
2043 silly addNameRange     '0.3.0',
2043 silly addNameRange     '0.3.1',
2043 silly addNameRange     '0.3.2',
2043 silly addNameRange     '0.3.3',
2043 silly addNameRange     '0.3.4',
2043 silly addNameRange     '0.3.5',
2043 silly addNameRange     '0.4.0',
2043 silly addNameRange     '0.4.1',
2043 silly addNameRange     '0.4.2',
2043 silly addNameRange     '0.5.0',
2043 silly addNameRange     '0.5.1' ] ]
2044 verbose addNamed mkdirp@0.5.1
2045 silly addNamed semver.valid 0.5.1
2046 silly addNamed semver.validRange 0.5.1
2047 silly mapToRegistry name mkdirp
2048 silly mapToRegistry using default registry
2049 silly mapToRegistry registry https://registry.npmjs.org/
2050 silly mapToRegistry uri https://registry.npmjs.org/mkdirp
2051 verbose addRemoteTarball https://registry.npmjs.org/mkdirp/-/mkdirp-0.5.1.tgz not in flight; adding
2052 verbose addRemoteTarball [ 'https://registry.npmjs.org/mkdirp/-/mkdirp-0.5.1.tgz',
2052 verbose addRemoteTarball   '30057438eac6cf7f8c4767f38648d6697d75c903' ]
2053 info retry fetch attempt 1 at 21:51:39
2054 info attempt registry request try #1 at 21:51:39
2055 http fetch GET https://registry.npmjs.org/mkdirp/-/mkdirp-0.5.1.tgz
2056 http 200 https://registry.npmjs.org/config-chain
2057 silly get cb [ 200,
2057 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
2057 silly get     etag: '"C1BVJ0TJ7M0VQXZ23UR1O3CY2"',
2057 silly get     'content-type': 'application/json',
2057 silly get     'cache-control': 'max-age=60',
2057 silly get     'content-length': '23739',
2057 silly get     'accept-ranges': 'bytes',
2057 silly get     date: 'Wed, 03 Jun 2015 13:52:57 GMT',
2057 silly get     via: '1.1 varnish',
2057 silly get     age: '0',
2057 silly get     connection: 'keep-alive',
2057 silly get     'x-served-by': 'cache-lax1435-LAX',
2057 silly get     'x-cache': 'HIT',
2057 silly get     'x-cache-hits': '1',
2057 silly get     'x-timer': 'S1433339577.570800,VS0,VE329',
2057 silly get     vary: 'Accept' } ]
2058 verbose get saving config-chain to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\config-chain\.cache.json
2059 silly addNameRange number 2 { name: 'config-chain', range: '>=1.1.8 <1.2.0', hasData: true }
2060 silly addNameRange versions [ 'config-chain',
2060 silly addNameRange   [ '0.1.0',
2060 silly addNameRange     '0.1.1',
2060 silly addNameRange     '0.2.0',
2060 silly addNameRange     '0.3.0',
2060 silly addNameRange     '0.3.1',
2060 silly addNameRange     '0.3.2',
2060 silly addNameRange     '0.3.3',
2060 silly addNameRange     '1.0.0',
2060 silly addNameRange     '1.0.1',
2060 silly addNameRange     '1.1.0',
2060 silly addNameRange     '1.1.1',
2060 silly addNameRange     '1.1.2',
2060 silly addNameRange     '1.1.3',
2060 silly addNameRange     '1.1.4',
2060 silly addNameRange     '1.1.5',
2060 silly addNameRange     '1.1.6',
2060 silly addNameRange     '0.3.4',
2060 silly addNameRange     '1.1.7',
2060 silly addNameRange     '1.1.8',
2060 silly addNameRange     '1.1.9' ] ]
2061 verbose addNamed config-chain@1.1.9
2062 silly addNamed semver.valid 1.1.9
2063 silly addNamed semver.validRange 1.1.9
2064 silly mapToRegistry name config-chain
2065 silly mapToRegistry using default registry
2066 silly mapToRegistry registry https://registry.npmjs.org/
2067 silly mapToRegistry uri https://registry.npmjs.org/config-chain
2068 verbose addRemoteTarball https://registry.npmjs.org/config-chain/-/config-chain-1.1.9.tgz not in flight; adding
2069 verbose addRemoteTarball [ 'https://registry.npmjs.org/config-chain/-/config-chain-1.1.9.tgz',
2069 verbose addRemoteTarball   '39ac7d4dca84faad926124c54cff25a53aa8bf6e' ]
2070 info retry fetch attempt 1 at 21:51:39
2071 info attempt registry request try #1 at 21:51:39
2072 http fetch GET https://registry.npmjs.org/config-chain/-/config-chain-1.1.9.tgz
2073 http fetch 200 https://registry.npmjs.org/throttleit/-/throttleit-0.0.2.tgz
2074 silly fetchAndShaCheck shasum cfedf88e60c00dd9697b61fdd2a8343a9b680eaf
2075 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\throttleit\-\throttleit-0.0.2.tgz not in flight; adding
2076 verbose addTmpTarball already have metadata; skipping unpack for throttleit@0.0.2
2077 silly cache afterAdd throttleit@0.0.2
2078 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\throttleit\0.0.2\package\package.json not in flight; writing
2079 http 200 https://registry.npmjs.org/qs
2080 silly get cb [ 200,
2080 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
2080 silly get     etag: '"32DQMMPM7UN40DZIXD548OIVJ"',
2080 silly get     'content-type': 'application/json',
2080 silly get     'cache-control': 'max-age=60',
2080 silly get     'content-length': '55841',
2080 silly get     'accept-ranges': 'bytes',
2080 silly get     date: 'Wed, 03 Jun 2015 13:52:57 GMT',
2080 silly get     via: '1.1 varnish',
2080 silly get     age: '8',
2080 silly get     connection: 'keep-alive',
2080 silly get     'x-served-by': 'cache-lax1427-LAX',
2080 silly get     'x-cache': 'HIT',
2080 silly get     'x-cache-hits': '1',
2080 silly get     'x-timer': 'S1433339577.529646,VS0,VE0',
2080 silly get     vary: 'Accept' } ]
2081 verbose get saving qs to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\qs\.cache.json
2082 http 200 https://registry.npmjs.org/tough-cookie
2083 silly get cb [ 200,
2083 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
2083 silly get     etag: '"CDZT5F03EETXNHMB5GUIN3QXP"',
2083 silly get     'content-type': 'application/json',
2083 silly get     'cache-control': 'max-age=60',
2083 silly get     'content-length': '46313',
2083 silly get     'accept-ranges': 'bytes',
2083 silly get     date: 'Wed, 03 Jun 2015 13:52:57 GMT',
2083 silly get     via: '1.1 varnish',
2083 silly get     age: '32',
2083 silly get     connection: 'keep-alive',
2083 silly get     'x-served-by': 'cache-lax1427-LAX',
2083 silly get     'x-cache': 'HIT',
2083 silly get     'x-cache-hits': '4',
2083 silly get     'x-timer': 'S1433339577.535729,VS0,VE0',
2083 silly get     vary: 'Accept' } ]
2084 verbose get saving tough-cookie to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\tough-cookie\.cache.json
2085 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\throttleit\0.0.2\package\package.json written
2086 silly install resolved [ { name: 'throttleit',
2086 silly install resolved     description: 'Throttle a function',
2086 silly install resolved     version: '0.0.2',
2086 silly install resolved     keywords: [],
2086 silly install resolved     repository: { type: 'git', url: 'git://github.com/component/throttle.git' },
2086 silly install resolved     dependencies: {},
2086 silly install resolved     development: {},
2086 silly install resolved     license: 'MIT',
2086 silly install resolved     component: { scripts: [Object] },
2086 silly install resolved     _id: 'throttleit@0.0.2',
2086 silly install resolved     dist:
2086 silly install resolved      { shasum: 'cfedf88e60c00dd9697b61fdd2a8343a9b680eaf',
2086 silly install resolved        tarball: 'http://registry.npmjs.org/throttleit/-/throttleit-0.0.2.tgz' },
2086 silly install resolved     _from: 'throttleit@>=0.0.2 <0.1.0',
2086 silly install resolved     _npmVersion: '1.2.15',
2086 silly install resolved     _npmUser: { name: 'tootallnate', email: 'nathan@tootallnate.net' },
2086 silly install resolved     maintainers: [ [Object], [Object] ],
2086 silly install resolved     directories: {},
2086 silly install resolved     _shasum: 'cfedf88e60c00dd9697b61fdd2a8343a9b680eaf',
2086 silly install resolved     _resolved: 'https://registry.npmjs.org/throttleit/-/throttleit-0.0.2.tgz' } ]
2087 info install throttleit@0.0.2 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress
2088 info installOne throttleit@0.0.2
2089 verbose installOne of throttleit to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress not in flight; installing
2090 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\throttleit-7edaba7c86f5ca66.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress\node_modules\throttleit
2091 silly install write writing throttleit 0.0.2 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress\node_modules\throttleit
2092 silly cache addNamed cb throttleit@0.0.2
2093 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress\node_modules\throttleit
2094 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress\node_modules\throttleit
2095 silly addNameRange number 2 { name: 'qs', range: '>=1.2.0 <1.3.0', hasData: true }
2096 silly addNameRange versions [ 'qs',
2096 silly addNameRange   [ '0.0.1',
2096 silly addNameRange     '0.0.2',
2096 silly addNameRange     '0.0.3',
2096 silly addNameRange     '0.0.4',
2096 silly addNameRange     '0.0.5',
2096 silly addNameRange     '0.0.6',
2096 silly addNameRange     '0.0.7',
2096 silly addNameRange     '0.1.0',
2096 silly addNameRange     '0.2.0',
2096 silly addNameRange     '0.3.0',
2096 silly addNameRange     '0.3.1',
2096 silly addNameRange     '0.3.2',
2096 silly addNameRange     '0.4.0',
2096 silly addNameRange     '0.4.1',
2096 silly addNameRange     '0.4.2',
2096 silly addNameRange     '0.5.0',
2096 silly addNameRange     '0.5.1',
2096 silly addNameRange     '0.5.2',
2096 silly addNameRange     '0.5.3',
2096 silly addNameRange     '0.5.4',
2096 silly addNameRange     '0.5.5',
2096 silly addNameRange     '0.5.6',
2096 silly addNameRange     '0.6.0',
2096 silly addNameRange     '0.6.1',
2096 silly addNameRange     '0.6.2',
2096 silly addNameRange     '0.6.3',
2096 silly addNameRange     '0.6.4',
2096 silly addNameRange     '0.6.5',
2096 silly addNameRange     '0.6.6',
2096 silly addNameRange     '1.0.0',
2096 silly addNameRange     '1.0.1',
2096 silly addNameRange     '1.0.2',
2096 silly addNameRange     '1.1.0',
2096 silly addNameRange     '1.2.0',
2096 silly addNameRange     '1.2.1',
2096 silly addNameRange     '1.2.2',
2096 silly addNameRange     '2.0.0',
2096 silly addNameRange     '2.1.0',
2096 silly addNameRange     '2.2.0',
2096 silly addNameRange     '2.2.1',
2096 silly addNameRange     '2.2.2',
2096 silly addNameRange     '2.2.3',
2096 silly addNameRange     '2.2.4',
2096 silly addNameRange     '2.2.5',
2096 silly addNameRange     '2.3.0',
2096 silly addNameRange     '2.3.1',
2096 silly addNameRange     '2.3.2',
2096 silly addNameRange     '2.3.3',
2096 silly addNameRange     '2.4.0',
2096 silly addNameRange     '2.4.1',
2096 silly addNameRange     '2.4.2',
2096 silly addNameRange     '3.0.0',
2096 silly addNameRange     '3.1.0' ] ]
2097 verbose addNamed qs@1.2.2
2098 silly addNamed semver.valid 1.2.2
2099 silly addNamed semver.validRange 1.2.2
2100 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\throttleit\0.0.2\package.tgz
2101 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress\node_modules\throttleit
2102 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress\node_modules\throttleit
2103 silly mapToRegistry name qs
2104 silly mapToRegistry using default registry
2105 silly mapToRegistry registry https://registry.npmjs.org/
2106 silly mapToRegistry uri https://registry.npmjs.org/qs
2107 verbose addRemoteTarball https://registry.npmjs.org/qs/-/qs-1.2.2.tgz not in flight; adding
2108 verbose addRemoteTarball [ 'https://registry.npmjs.org/qs/-/qs-1.2.2.tgz',
2108 verbose addRemoteTarball   '19b57ff24dc2a99ce1f8bdf6afcda59f8ef61f88' ]
2109 silly addNameRange number 2 { name: 'tough-cookie', range: '>=0.12.0', hasData: true }
2110 silly addNameRange versions [ 'tough-cookie',
2110 silly addNameRange   [ '0.9.0',
2110 silly addNameRange     '0.9.1',
2110 silly addNameRange     '0.9.3',
2110 silly addNameRange     '0.9.4',
2110 silly addNameRange     '0.9.5',
2110 silly addNameRange     '0.9.6',
2110 silly addNameRange     '0.9.7',
2110 silly addNameRange     '0.9.8',
2110 silly addNameRange     '0.9.9',
2110 silly addNameRange     '0.9.11',
2110 silly addNameRange     '0.9.12',
2110 silly addNameRange     '0.9.13',
2110 silly addNameRange     '0.9.14',
2110 silly addNameRange     '0.9.15',
2110 silly addNameRange     '0.10.0',
2110 silly addNameRange     '0.11.0',
2110 silly addNameRange     '0.12.0',
2110 silly addNameRange     '0.12.1',
2110 silly addNameRange     '0.13.0',
2110 silly addNameRange     '1.0.0',
2110 silly addNameRange     '1.1.0',
2110 silly addNameRange     '1.2.0' ] ]
2111 verbose addNamed tough-cookie@1.2.0
2112 silly addNamed semver.valid 1.2.0
2113 silly addNamed semver.validRange 1.2.0
2114 silly gunzTarPerm modes [ '777', '666' ]
2115 silly mapToRegistry name tough-cookie
2116 silly mapToRegistry using default registry
2117 silly mapToRegistry registry https://registry.npmjs.org/
2118 silly mapToRegistry uri https://registry.npmjs.org/tough-cookie
2119 verbose addRemoteTarball https://registry.npmjs.org/tough-cookie/-/tough-cookie-1.2.0.tgz not in flight; adding
2120 verbose addRemoteTarball [ 'https://registry.npmjs.org/tough-cookie/-/tough-cookie-1.2.0.tgz',
2120 verbose addRemoteTarball   '9b7e9d98e769e80b5aa899d944fe44e02ebf82ad' ]
2121 info retry fetch attempt 1 at 21:51:40
2122 info attempt registry request try #1 at 21:51:40
2123 http fetch GET https://registry.npmjs.org/qs/-/qs-1.2.2.tgz
2124 info retry fetch attempt 1 at 21:51:40
2125 info attempt registry request try #1 at 21:51:40
2126 http fetch GET https://registry.npmjs.org/tough-cookie/-/tough-cookie-1.2.0.tgz
2127 silly gunzTarPerm extractEntry package.json
2128 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
2129 silly gunzTarPerm extractEntry .npmignore
2130 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
2131 silly gunzTarPerm extractEntry example.js
2132 silly gunzTarPerm modified mode [ 'example.js', 420, 438 ]
2133 silly gunzTarPerm extractEntry index.js
2134 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
2135 silly gunzTarPerm extractEntry History.md
2136 silly gunzTarPerm modified mode [ 'History.md', 420, 438 ]
2137 silly gunzTarPerm extractEntry Makefile
2138 silly gunzTarPerm modified mode [ 'Makefile', 420, 438 ]
2139 silly gunzTarPerm extractEntry Readme.md
2140 silly gunzTarPerm modified mode [ 'Readme.md', 420, 438 ]
2141 silly gunzTarPerm extractEntry component.json
2142 silly gunzTarPerm modified mode [ 'component.json', 420, 438 ]
2143 http fetch 200 https://registry.npmjs.org/graceful-fs/-/graceful-fs-3.0.8.tgz
2144 http fetch 200 https://registry.npmjs.org/jsonfile/-/jsonfile-2.0.1.tgz
2145 silly fetchAndShaCheck shasum ce813e725fa82f7e6147d51c9a5ca68270551c22
2146 http fetch 200 https://registry.npmjs.org/rimraf/-/rimraf-2.3.4.tgz
2147 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\graceful-fs\-\graceful-fs-3.0.8.tgz not in flight; adding
2148 verbose addTmpTarball already have metadata; skipping unpack for graceful-fs@3.0.8
2149 silly fetchAndShaCheck shasum 4d78eb5d7986539e4c9fe52c0b55ffacacb85bd3
2150 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\jsonfile\-\jsonfile-2.0.1.tgz not in flight; adding
2151 verbose addTmpTarball already have metadata; skipping unpack for jsonfile@2.0.1
2152 silly fetchAndShaCheck shasum 82d9bc1b2fcf31e205ac7b28138a025d08e9159a
2153 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\rimraf\-\rimraf-2.3.4.tgz not in flight; adding
2154 verbose addTmpTarball already have metadata; skipping unpack for rimraf@2.3.4
2155 silly cache afterAdd graceful-fs@3.0.8
2156 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\graceful-fs\3.0.8\package\package.json not in flight; writing
2157 info preinstall throttleit@0.0.2
2158 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\graceful-fs\3.0.8\package\package.json written
2159 silly install resolved []
2160 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress\node_modules\throttleit
2161 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress\node_modules\throttleit
2162 verbose linkStuff [ false,
2162 verbose linkStuff   false,
2162 verbose linkStuff   false,
2162 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request-progress\\node_modules' ]
2163 info linkStuff throttleit@0.0.2
2164 silly cache afterAdd jsonfile@2.0.1
2165 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\jsonfile\2.0.1\package\package.json not in flight; writing
2166 verbose linkBins throttleit@0.0.2
2167 verbose linkMans throttleit@0.0.2
2168 verbose rebuildBundles throttleit@0.0.2
2169 silly cache afterAdd rimraf@2.3.4
2170 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\rimraf\2.3.4\package\package.json not in flight; writing
2171 info install throttleit@0.0.2
2172 info postinstall throttleit@0.0.2
2173 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\throttleit-7edaba7c86f5ca66.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress\node_modules\throttleit
2174 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress
2175 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress
2176 verbose linkStuff [ false,
2176 verbose linkStuff   false,
2176 verbose linkStuff   false,
2176 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules' ]
2177 info linkStuff request-progress@0.3.1
2178 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\rimraf\2.3.4\package\package.json written
2179 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\jsonfile\2.0.1\package\package.json written
2180 silly install resolved [ { author:
2180 silly install resolved      { name: 'Isaac Z. Schlueter',
2180 silly install resolved        email: 'i@izs.me',
2180 silly install resolved        url: 'http://blog.izs.me' },
2180 silly install resolved     name: 'graceful-fs',
2180 silly install resolved     description: 'A drop-in replacement for fs, making various improvements.',
2180 silly install resolved     version: '3.0.8',
2180 silly install resolved     repository:
2180 silly install resolved      { type: 'git',
2180 silly install resolved        url: 'git://github.com/isaacs/node-graceful-fs.git' },
2180 silly install resolved     main: 'graceful-fs.js',
2180 silly install resolved     engines: { node: '>=0.4.0' },
2180 silly install resolved     directories: { test: 'test' },
2180 silly install resolved     scripts: { test: 'tap test/*.js' },
2180 silly install resolved     keywords:
2180 silly install resolved      [ 'fs',
2180 silly install resolved        'module',
2180 silly install resolved        'reading',
2180 silly install resolved        'retry',
2180 silly install resolved        'retries',
2180 silly install resolved        'queue',
2180 silly install resolved        'error',
2180 silly install resolved        'errors',
2180 silly install resolved        'handling',
2180 silly install resolved        'EMFILE',
2180 silly install resolved        'EAGAIN',
2180 silly install resolved        'EINVAL',
2180 silly install resolved        'EPERM',
2180 silly install resolved        'EACCESS' ],
2180 silly install resolved     license: 'ISC',
2180 silly install resolved     devDependencies: { mkdirp: '^0.5.0', rimraf: '^2.2.8', tap: '^1.2.0' },
2180 silly install resolved     gitHead: '45c57aa5e323c35a985a525de6f0c9a6ef59e1f8',
2180 silly install resolved     bugs: { url: 'https://github.com/isaacs/node-graceful-fs/issues' },
2180 silly install resolved     homepage: 'https://github.com/isaacs/node-graceful-fs#readme',
2180 silly install resolved     _id: 'graceful-fs@3.0.8',
2180 silly install resolved     _shasum: 'ce813e725fa82f7e6147d51c9a5ca68270551c22',
2180 silly install resolved     _from: 'graceful-fs@>=3.0.5 <4.0.0',
2180 silly install resolved     _npmVersion: '2.10.1',
2180 silly install resolved     _nodeVersion: '2.0.1',
2180 silly install resolved     _npmUser: { name: 'isaacs', email: 'isaacs@npmjs.com' },
2180 silly install resolved     dist:
2180 silly install resolved      { shasum: 'ce813e725fa82f7e6147d51c9a5ca68270551c22',
2180 silly install resolved        tarball: 'http://registry.npmjs.org/graceful-fs/-/graceful-fs-3.0.8.tgz' },
2180 silly install resolved     maintainers: [ [Object] ],
2180 silly install resolved     _resolved: 'https://registry.npmjs.org/graceful-fs/-/graceful-fs-3.0.8.tgz' },
2180 silly install resolved   { name: 'rimraf',
2180 silly install resolved     version: '2.3.4',
2180 silly install resolved     main: 'rimraf.js',
2180 silly install resolved     description: 'A deep deletion module for node (like `rm -rf`)',
2180 silly install resolved     author:
2180 silly install resolved      { name: 'Isaac Z. Schlueter',
2180 silly install resolved        email: 'i@izs.me',
2180 silly install resolved        url: 'http://blog.izs.me/' },
2180 silly install resolved     license: 'ISC',
2180 silly install resolved     repository: { type: 'git', url: 'git://github.com/isaacs/rimraf.git' },
2180 silly install resolved     scripts: { test: 'cd test && bash run.sh' },
2180 silly install resolved     bin: { rimraf: './bin.js' },
2180 silly install resolved     dependencies: { glob: '^4.4.2' },
2180 silly install resolved     files: [ 'bin.js', 'rimraf.js', 'LICENSE', 'README.md' ],
2180 silly install resolved     gitHead: '2a6cc45bbbdd8da5fd703d8af62843565f7dea57',
2180 silly install resolved     bugs: { url: 'https://github.com/isaacs/rimraf/issues' },
2180 silly install resolved     homepage: 'https://github.com/isaacs/rimraf#readme',
2180 silly install resolved     _id: 'rimraf@2.3.4',
2180 silly install resolved     _shasum: '82d9bc1b2fcf31e205ac7b28138a025d08e9159a',
2180 silly install resolved     _from: 'rimraf@>=2.2.8 <3.0.0',
2180 silly install resolved     _npmVersion: '2.10.0',
2180 silly install resolved     _nodeVersion: '2.0.1',
2180 silly install resolved     _npmUser: { name: 'isaacs', email: 'isaacs@npmjs.com' },
2180 silly install resolved     dist:
2180 silly install resolved      { shasum: '82d9bc1b2fcf31e205ac7b28138a025d08e9159a',
2180 silly install resolved        tarball: 'http://registry.npmjs.org/rimraf/-/rimraf-2.3.4.tgz' },
2180 silly install resolved     maintainers: [ [Object] ],
2180 silly install resolved     directories: {},
2180 silly install resolved     _resolved: 'https://registry.npmjs.org/rimraf/-/rimraf-2.3.4.tgz' },
2180 silly install resolved   { name: 'jsonfile',
2180 silly install resolved     version: '2.0.1',
2180 silly install resolved     description: 'Easily read/write JSON files.',
2180 silly install resolved     repository:
2180 silly install resolved      { type: 'git',
2180 silly install resolved        url: 'git@github.com:jprichardson/node-jsonfile.git' },
2180 silly install resolved     keywords: [ 'read', 'write', 'file', 'json' ],
2180 silly install resolved     author: { name: 'JP Richardson', email: 'jprichardson@gmail.com' },
2180 silly install resolved     license: 'MIT',
2180 silly install resolved     dependencies: {},
2180 silly install resolved     devDependencies: { testutil: '^0.7.0', mocha: '*', terst: '^0.2.0' },
2180 silly install resolved     main: './lib/jsonfile.js',
2180 silly install resolved     scripts: { test: 'mocha test' },
2180 silly install resolved     gitHead: '101690b5086a69addc05a1ddafd91e907f07464e',
2180 silly install resolved     bugs: { url: 'https://github.com/jprichardson/node-jsonfile/issues' },
2180 silly install resolved     homepage: 'https://github.com/jprichardson/node-jsonfile',
2180 silly install resolved     _id: 'jsonfile@2.0.1',
2180 silly install resolved     _shasum: '4d78eb5d7986539e4c9fe52c0b55ffacacb85bd3',
2180 silly install resolved     _from: 'jsonfile@>=2.0.0 <3.0.0',
2180 silly install resolved     _npmVersion: '2.3.0',
2180 silly install resolved     _nodeVersion: '0.10.32',
2180 silly install resolved     _npmUser: { name: 'jprichardson', email: 'jprichardson@gmail.com' },
2180 silly install resolved     maintainers: [ [Object] ],
2180 silly install resolved     dist:
2180 silly install resolved      { shasum: '4d78eb5d7986539e4c9fe52c0b55ffacacb85bd3',
2180 silly install resolved        tarball: 'http://registry.npmjs.org/jsonfile/-/jsonfile-2.0.1.tgz' },
2180 silly install resolved     directories: {},
2180 silly install resolved     _resolved: 'https://registry.npmjs.org/jsonfile/-/jsonfile-2.0.1.tgz' } ]
2181 info install graceful-fs@3.0.8 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra
2182 info install rimraf@2.3.4 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra
2183 info install jsonfile@2.0.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra
2184 info installOne graceful-fs@3.0.8
2185 verbose installOne of graceful-fs to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra not in flight; installing
2186 info installOne rimraf@2.3.4
2187 verbose installOne of rimraf to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra not in flight; installing
2188 info installOne jsonfile@2.0.1
2189 verbose installOne of jsonfile to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra not in flight; installing
2190 verbose linkBins request-progress@0.3.1
2191 verbose linkMans request-progress@0.3.1
2192 verbose rebuildBundles request-progress@0.3.1
2193 verbose rebuildBundles [ 'throttleit' ]
2194 info install request-progress@0.3.1
2195 info postinstall request-progress@0.3.1
2196 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\graceful-fs-b24d67631bddc559.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\graceful-fs
2197 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\rimraf-3afd5350686c5f00.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf
2198 silly install write writing graceful-fs 3.0.8 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\graceful-fs
2199 silly install write writing rimraf 2.3.4 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf
2200 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\jsonfile-38bbf121df7e7eba.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\jsonfile
2201 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\request-progress-f87e25f82df9faa0.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request-progress
2202 silly install write writing jsonfile 2.0.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\jsonfile
2203 silly cache addNamed cb graceful-fs@3.0.8
2204 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\graceful-fs
2205 silly cache addNamed cb rimraf@2.3.4
2206 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf
2207 silly cache addNamed cb jsonfile@2.0.1
2208 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\jsonfile
2209 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\graceful-fs
2210 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf
2211 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\graceful-fs\3.0.8\package.tgz
2212 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\graceful-fs
2213 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\graceful-fs
2214 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\rimraf\2.3.4\package.tgz
2215 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf
2216 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf
2217 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\jsonfile
2218 silly gunzTarPerm modes [ '777', '666' ]
2219 silly gunzTarPerm modes [ '777', '666' ]
2220 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\jsonfile\2.0.1\package.tgz
2221 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\jsonfile
2222 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\jsonfile
2223 silly gunzTarPerm modes [ '777', '666' ]
2224 silly gunzTarPerm extractEntry package.json
2225 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
2226 silly gunzTarPerm extractEntry package.json
2227 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
2228 silly gunzTarPerm extractEntry package.json
2229 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
2230 silly gunzTarPerm extractEntry .npmignore
2231 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
2232 silly gunzTarPerm extractEntry README.md
2233 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
2234 silly gunzTarPerm extractEntry .npmignore
2235 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
2236 silly gunzTarPerm extractEntry README.md
2237 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
2238 silly gunzTarPerm extractEntry README.md
2239 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
2240 silly gunzTarPerm extractEntry LICENSE
2241 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
2242 silly gunzTarPerm extractEntry LICENSE
2243 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
2244 silly gunzTarPerm extractEntry fs.js
2245 silly gunzTarPerm modified mode [ 'fs.js', 420, 438 ]
2246 silly gunzTarPerm extractEntry LICENSE
2247 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
2248 silly gunzTarPerm extractEntry CHANGELOG.md
2249 silly gunzTarPerm modified mode [ 'CHANGELOG.md', 420, 438 ]
2250 silly gunzTarPerm extractEntry bin.js
2251 silly gunzTarPerm modified mode [ 'bin.js', 493, 511 ]
2252 silly gunzTarPerm extractEntry rimraf.js
2253 silly gunzTarPerm modified mode [ 'rimraf.js', 420, 438 ]
2254 silly gunzTarPerm extractEntry graceful-fs.js
2255 silly gunzTarPerm modified mode [ 'graceful-fs.js', 420, 438 ]
2256 silly gunzTarPerm extractEntry polyfills.js
2257 silly gunzTarPerm modified mode [ 'polyfills.js', 420, 438 ]
2258 silly gunzTarPerm extractEntry lib/jsonfile.js
2259 silly gunzTarPerm modified mode [ 'lib/jsonfile.js', 420, 438 ]
2260 silly gunzTarPerm extractEntry test/max-open.js
2261 silly gunzTarPerm modified mode [ 'test/max-open.js', 420, 438 ]
2262 silly gunzTarPerm extractEntry test/open.js
2263 silly gunzTarPerm modified mode [ 'test/open.js', 420, 438 ]
2264 silly gunzTarPerm extractEntry test/readdir-sort.js
2265 silly gunzTarPerm modified mode [ 'test/readdir-sort.js', 420, 438 ]
2266 silly gunzTarPerm extractEntry test/write-then-read.js
2267 silly gunzTarPerm modified mode [ 'test/write-then-read.js', 420, 438 ]
2268 info preinstall rimraf@2.3.4
2269 silly prepareForInstallMany adding glob@^4.4.2 from rimraf dependencies
2270 silly cache add args [ 'glob@^4.4.2', null ]
2271 verbose cache add spec glob@^4.4.2
2272 silly cache add parsed spec { raw: 'glob@^4.4.2',
2272 silly cache add   scope: null,
2272 silly cache add   name: 'glob',
2272 silly cache add   rawSpec: '^4.4.2',
2272 silly cache add   spec: '>=4.4.2 <5.0.0',
2272 silly cache add   type: 'range' }
2273 verbose addNamed glob@>=4.4.2 <5.0.0
2274 silly addNamed semver.valid null
2275 silly addNamed semver.validRange >=4.4.2 <5.0.0
2276 silly addNameRange { name: 'glob', range: '>=4.4.2 <5.0.0', hasData: false }
2277 silly mapToRegistry name glob
2278 silly mapToRegistry using default registry
2279 silly mapToRegistry registry https://registry.npmjs.org/
2280 silly mapToRegistry uri https://registry.npmjs.org/glob
2281 verbose addNameRange registry:https://registry.npmjs.org/glob not in flight; fetching
2282 info preinstall jsonfile@2.0.1
2283 verbose request uri https://registry.npmjs.org/glob
2284 verbose request no auth needed
2285 info attempt registry request try #1 at 21:51:40
2286 verbose etag "EU4LIZW480B1C8KHA0PUJYT3Z"
2287 http request GET https://registry.npmjs.org/glob
2288 silly install resolved []
2289 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\jsonfile
2290 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\jsonfile
2291 verbose linkStuff [ false,
2291 verbose linkStuff   false,
2291 verbose linkStuff   false,
2291 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\fs-extra\\node_modules' ]
2292 info linkStuff jsonfile@2.0.1
2293 verbose linkBins jsonfile@2.0.1
2294 verbose linkMans jsonfile@2.0.1
2295 verbose rebuildBundles jsonfile@2.0.1
2296 info install jsonfile@2.0.1
2297 info postinstall jsonfile@2.0.1
2298 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\jsonfile-38bbf121df7e7eba.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\jsonfile
2299 info preinstall graceful-fs@3.0.8
2300 silly install resolved []
2301 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\graceful-fs
2302 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\graceful-fs
2303 verbose linkStuff [ false,
2303 verbose linkStuff   false,
2303 verbose linkStuff   false,
2303 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\fs-extra\\node_modules' ]
2304 info linkStuff graceful-fs@3.0.8
2305 verbose linkBins graceful-fs@3.0.8
2306 verbose linkMans graceful-fs@3.0.8
2307 verbose rebuildBundles graceful-fs@3.0.8
2308 info install graceful-fs@3.0.8
2309 info postinstall graceful-fs@3.0.8
2310 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\graceful-fs-b24d67631bddc559.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\graceful-fs
2311 http fetch 200 https://registry.npmjs.org/json-stringify-safe/-/json-stringify-safe-5.0.1.tgz
2312 silly fetchAndShaCheck shasum 1296a2d58fd45f19a0f6ce01d65701e2c735b6eb
2313 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\json-stringify-safe\-\json-stringify-safe-5.0.1.tgz not in flight; adding
2314 verbose addTmpTarball already have metadata; skipping unpack for json-stringify-safe@5.0.1
2315 silly cache afterAdd json-stringify-safe@5.0.1
2316 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\json-stringify-safe\5.0.1\package\package.json not in flight; writing
2317 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\json-stringify-safe\5.0.1\package\package.json written
2318 http fetch 200 https://registry.npmjs.org/uid-number/-/uid-number-0.0.5.tgz
2319 silly fetchAndShaCheck shasum 5a3db23ef5dbd55b81fce0ec9a2ac6fccdebb81e
2320 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\uid-number\-\uid-number-0.0.5.tgz not in flight; adding
2321 verbose addTmpTarball already have metadata; skipping unpack for uid-number@0.0.5
2322 http fetch 200 https://registry.npmjs.org/nopt/-/nopt-3.0.2.tgz
2323 silly cache afterAdd uid-number@0.0.5
2324 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\uid-number\0.0.5\package\package.json not in flight; writing
2325 http fetch 200 https://registry.npmjs.org/caseless/-/caseless-0.6.0.tgz
2326 http fetch 200 https://registry.npmjs.org/osenv/-/osenv-0.1.1.tgz
2327 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\uid-number\0.0.5\package\package.json written
2328 silly fetchAndShaCheck shasum 8167c1ab8397fb5bb95f96d28e5a81c50f247ac4
2329 http fetch 200 https://registry.npmjs.org/once/-/once-1.3.2.tgz
2330 silly fetchAndShaCheck shasum a82a87f9d8c3df140fe78fb29657a7a774403b5e
2331 silly fetchAndShaCheck shasum ddc7c4bb86c64a3022e95f030ee028e9a5996c07
2332 http 200 https://registry.npmjs.org/oauth-sign
2333 silly get cb [ 200,
2333 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
2333 silly get     etag: '"EDJNZ0SD5DV6ZTLTXN76D4X7I"',
2333 silly get     'content-type': 'application/json',
2333 silly get     'cache-control': 'max-age=60',
2333 silly get     'content-length': '8012',
2333 silly get     'accept-ranges': 'bytes',
2333 silly get     date: 'Wed, 03 Jun 2015 13:52:58 GMT',
2333 silly get     via: '1.1 varnish',
2333 silly get     age: '31',
2333 silly get     connection: 'keep-alive',
2333 silly get     'x-served-by': 'cache-lax1421-LAX',
2333 silly get     'x-cache': 'HIT',
2333 silly get     'x-cache-hits': '2',
2333 silly get     'x-timer': 'S1433339578.538280,VS0,VE0',
2333 silly get     vary: 'Accept' } ]
2334 verbose get saving oauth-sign to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\oauth-sign\.cache.json
2335 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\caseless\-\caseless-0.6.0.tgz not in flight; adding
2336 verbose addTmpTarball already have metadata; skipping unpack for caseless@0.6.0
2337 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\nopt\-\nopt-3.0.2.tgz not in flight; adding
2338 verbose addTmpTarball already have metadata; skipping unpack for nopt@3.0.2
2339 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\osenv\-\osenv-0.1.1.tgz not in flight; adding
2340 verbose addTmpTarball already have metadata; skipping unpack for osenv@0.1.1
2341 silly fetchAndShaCheck shasum d8feeca93b039ec1dcdee7741c92bdac5e28081b
2342 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\once\-\once-1.3.2.tgz not in flight; adding
2343 verbose addTmpTarball already have metadata; skipping unpack for once@1.3.2
2344 silly cache afterAdd caseless@0.6.0
2345 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\caseless\0.6.0\package\package.json not in flight; writing
2346 silly cache afterAdd nopt@3.0.2
2347 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\nopt\3.0.2\package\package.json not in flight; writing
2348 silly addNameRange number 2 { name: 'oauth-sign', range: '>=0.4.0 <0.5.0', hasData: true }
2349 silly addNameRange versions [ 'oauth-sign',
2349 silly addNameRange   [ '0.2.0', '0.3.0', '0.4.0', '0.5.0', '0.6.0', '0.7.0', '0.8.0' ] ]
2350 verbose addNamed oauth-sign@0.4.0
2351 silly addNamed semver.valid 0.4.0
2352 silly addNamed semver.validRange 0.4.0
2353 silly cache afterAdd osenv@0.1.1
2354 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\osenv\0.1.1\package\package.json not in flight; writing
2355 silly cache afterAdd once@1.3.2
2356 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\once\1.3.2\package\package.json not in flight; writing
2357 silly mapToRegistry name oauth-sign
2358 silly mapToRegistry using default registry
2359 silly mapToRegistry registry https://registry.npmjs.org/
2360 silly mapToRegistry uri https://registry.npmjs.org/oauth-sign
2361 verbose addRemoteTarball https://registry.npmjs.org/oauth-sign/-/oauth-sign-0.4.0.tgz not in flight; adding
2362 verbose addRemoteTarball [ 'https://registry.npmjs.org/oauth-sign/-/oauth-sign-0.4.0.tgz',
2362 verbose addRemoteTarball   'f22956f31ea7151a821e5f2fb32c113cad8b9f69' ]
2363 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\caseless\0.6.0\package\package.json written
2364 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\nopt\3.0.2\package\package.json written
2365 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\osenv\0.1.1\package\package.json written
2366 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\once\1.3.2\package\package.json written
2367 info retry fetch attempt 1 at 21:51:40
2368 info attempt registry request try #1 at 21:51:40
2369 http fetch GET https://registry.npmjs.org/oauth-sign/-/oauth-sign-0.4.0.tgz
2370 http fetch 200 https://registry.npmjs.org/mkdirp/-/mkdirp-0.5.1.tgz
2371 silly fetchAndShaCheck shasum 30057438eac6cf7f8c4767f38648d6697d75c903
2372 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\mkdirp\-\mkdirp-0.5.1.tgz not in flight; adding
2373 verbose addTmpTarball already have metadata; skipping unpack for mkdirp@0.5.1
2374 silly cache afterAdd mkdirp@0.5.1
2375 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\mkdirp\0.5.1\package\package.json not in flight; writing
2376 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\mkdirp\0.5.1\package\package.json written
2377 http fetch 200 https://registry.npmjs.org/hawk/-/hawk-1.1.1.tgz
2378 http fetch 200 https://registry.npmjs.org/mime-types/-/mime-types-1.0.2.tgz
2379 silly fetchAndShaCheck shasum 995ae1392ab8affcbfcb2641dd054e943c0d5dce
2380 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\mime-types\-\mime-types-1.0.2.tgz not in flight; adding
2381 verbose addTmpTarball already have metadata; skipping unpack for mime-types@1.0.2
2382 silly cache afterAdd mime-types@1.0.2
2383 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\mime-types\1.0.2\package\package.json not in flight; writing
2384 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\mime-types\1.0.2\package\package.json written
2385 http fetch 200 https://registry.npmjs.org/config-chain/-/config-chain-1.1.9.tgz
2386 silly fetchAndShaCheck shasum 39ac7d4dca84faad926124c54cff25a53aa8bf6e
2387 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\config-chain\-\config-chain-1.1.9.tgz not in flight; adding
2388 verbose addTmpTarball already have metadata; skipping unpack for config-chain@1.1.9
2389 silly cache afterAdd config-chain@1.1.9
2390 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\config-chain\1.1.9\package\package.json not in flight; writing
2391 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\config-chain\1.1.9\package\package.json written
2392 http fetch 200 https://registry.npmjs.org/semver/-/semver-4.3.6.tgz
2393 http fetch 200 https://registry.npmjs.org/qs/-/qs-1.2.2.tgz
2394 silly fetchAndShaCheck shasum 19b57ff24dc2a99ce1f8bdf6afcda59f8ef61f88
2395 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\qs\-\qs-1.2.2.tgz not in flight; adding
2396 verbose addTmpTarball already have metadata; skipping unpack for qs@1.2.2
2397 silly cache afterAdd qs@1.2.2
2398 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\qs\1.2.2\package\package.json not in flight; writing
2399 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\qs\1.2.2\package\package.json written
2400 http 304 https://registry.npmjs.org/glob
2401 silly get cb [ 304,
2401 silly get   { date: 'Wed, 03 Jun 2015 13:52:59 GMT',
2401 silly get     via: '1.1 varnish',
2401 silly get     'cache-control': 'max-age=60',
2401 silly get     etag: '"EU4LIZW480B1C8KHA0PUJYT3Z"',
2401 silly get     age: '36',
2401 silly get     connection: 'keep-alive',
2401 silly get     'x-served-by': 'cache-lax1420-LAX',
2401 silly get     'x-cache': 'HIT',
2401 silly get     'x-cache-hits': '103',
2401 silly get     'x-timer': 'S1433339579.664828,VS0,VE0',
2401 silly get     vary: 'Accept' } ]
2402 verbose etag https://registry.npmjs.org/glob from cache
2403 verbose get saving glob to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\glob\.cache.json
2404 silly addNameRange number 2 { name: 'glob', range: '>=4.4.2 <5.0.0', hasData: true }
2405 silly addNameRange versions [ 'glob',
2405 silly addNameRange   [ '1.1.0',
2405 silly addNameRange     '2.0.9',
2405 silly addNameRange     '2.0.8',
2405 silly addNameRange     '2.0.7',
2405 silly addNameRange     '2.1.0',
2405 silly addNameRange     '3.0.0',
2405 silly addNameRange     '3.0.1',
2405 silly addNameRange     '3.1.0',
2405 silly addNameRange     '3.1.1',
2405 silly addNameRange     '3.1.2',
2405 silly addNameRange     '3.1.3',
2405 silly addNameRange     '3.1.4',
2405 silly addNameRange     '3.1.5',
2405 silly addNameRange     '3.1.6',
2405 silly addNameRange     '3.1.7',
2405 silly addNameRange     '3.1.9',
2405 silly addNameRange     '3.1.10',
2405 silly addNameRange     '3.1.11',
2405 silly addNameRange     '3.1.12',
2405 silly addNameRange     '3.1.13',
2405 silly addNameRange     '3.1.14',
2405 silly addNameRange     '3.1.15',
2405 silly addNameRange     '3.1.16',
2405 silly addNameRange     '3.1.17',
2405 silly addNameRange     '3.1.18',
2405 silly addNameRange     '3.1.19',
2405 silly addNameRange     '3.1.20',
2405 silly addNameRange     '3.1.21',
2405 silly addNameRange     '3.2.0',
2405 silly addNameRange     '3.2.1',
2405 silly addNameRange     '3.2.3',
2405 silly addNameRange     '3.2.4',
2405 silly addNameRange     '3.2.5',
2405 silly addNameRange     '3.2.6',
2405 silly addNameRange     '3.2.7',
2405 silly addNameRange     '3.2.8',
2405 silly addNameRange     '3.2.9',
2405 silly addNameRange     '3.2.10',
2405 silly addNameRange     '3.2.11',
2405 silly addNameRange     '4.0.0',
2405 silly addNameRange     '4.0.1',
2405 silly addNameRange     '4.0.2',
2405 silly addNameRange     '4.0.3',
2405 silly addNameRange     '4.0.4',
2405 silly addNameRange     '4.0.5',
2405 silly addNameRange     '4.0.6',
2405 silly addNameRange     '4.1.2-beta',
2405 silly addNameRange     '4.1.2',
2405 silly addNameRange     '4.1.3',
2405 silly addNameRange     '4.1.4',
2405 silly addNameRange     '4.1.5',
2405 silly addNameRange     '4.1.6',
2405 silly addNameRange     '4.2.0',
2405 silly addNameRange     '4.2.1',
2405 silly addNameRange     '4.2.2',
2405 silly addNameRange     '4.3.0',
2405 silly addNameRange     '4.3.1',
2405 silly addNameRange     '4.3.2',
2405 silly addNameRange     '4.3.3',
2405 silly addNameRange     '4.3.4',
2405 silly addNameRange     '4.3.5',
2405 silly addNameRange     '4.4.0',
2405 silly addNameRange     '4.4.2',
2405 silly addNameRange     '4.5.0',
2405 silly addNameRange     '5.0.0',
2405 silly addNameRange     '4.5.1',
2405 silly addNameRange     '5.0.1',
2405 silly addNameRange     '4.5.2',
2405 silly addNameRange     '5.0.2',
2405 silly addNameRange     '4.5.3',
2405 silly addNameRange     '5.0.3',
2405 silly addNameRange     '5.0.4',
2405 silly addNameRange     '5.0.5',
2405 silly addNameRange     '5.0.6',
2405 silly addNameRange     '5.0.7',
2405 silly addNameRange     '5.0.9',
2405 silly addNameRange     '5.0.10' ] ]
2406 verbose addNamed glob@4.5.3
2407 silly addNamed semver.valid 4.5.3
2408 silly addNamed semver.validRange 4.5.3
2409 silly cache afterAdd glob@4.5.3
2410 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\glob\4.5.3\package\package.json not in flight; writing
2411 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\glob\4.5.3\package\package.json written
2412 silly install resolved [ { author:
2412 silly install resolved      { name: 'Isaac Z. Schlueter',
2412 silly install resolved        email: 'i@izs.me',
2412 silly install resolved        url: 'http://blog.izs.me/' },
2412 silly install resolved     name: 'glob',
2412 silly install resolved     description: 'a little globber',
2412 silly install resolved     version: '4.5.3',
2412 silly install resolved     repository: { type: 'git', url: 'git://github.com/isaacs/node-glob.git' },
2412 silly install resolved     main: 'glob.js',
2412 silly install resolved     files: [ 'glob.js', 'sync.js', 'common.js' ],
2412 silly install resolved     engines: { node: '*' },
2412 silly install resolved     dependencies:
2412 silly install resolved      { inflight: '^1.0.4',
2412 silly install resolved        inherits: '2',
2412 silly install resolved        minimatch: '^2.0.1',
2412 silly install resolved        once: '^1.3.0' },
2412 silly install resolved     devDependencies: { mkdirp: '0', rimraf: '^2.2.8', tap: '^0.5.0', tick: '0.0.6' },
2412 silly install resolved     scripts:
2412 silly install resolved      { prepublish: 'npm run benchclean',
2412 silly install resolved        profclean: 'rm -f v8.log profile.txt',
2412 silly install resolved        test: 'npm run profclean && tap test/*.js',
2412 silly install resolved        'test-regen': 'npm run profclean && TEST_REGEN=1 node test/00-setup.js',
2412 silly install resolved        bench: 'bash benchmark.sh',
2412 silly install resolved        prof: 'bash prof.sh && cat profile.txt',
2412 silly install resolved        benchclean: 'bash benchclean.sh' },
2412 silly install resolved     license: 'ISC',
2412 silly install resolved     gitHead: 'a4e461ab59a837eee80a4d8dbdbf5ae1054a646f',
2412 silly install resolved     bugs: { url: 'https://github.com/isaacs/node-glob/issues' },
2412 silly install resolved     homepage: 'https://github.com/isaacs/node-glob',
2412 silly install resolved     _id: 'glob@4.5.3',
2412 silly install resolved     _shasum: 'c6cb73d3226c1efef04de3c56d012f03377ee15f',
2412 silly install resolved     _from: 'glob@>=4.4.2 <5.0.0',
2412 silly install resolved     _npmVersion: '2.7.1',
2412 silly install resolved     _nodeVersion: '1.4.2',
2412 silly install resolved     _npmUser: { name: 'isaacs', email: 'i@izs.me' },
2412 silly install resolved     maintainers: [ [Object] ],
2412 silly install resolved     dist:
2412 silly install resolved      { shasum: 'c6cb73d3226c1efef04de3c56d012f03377ee15f',
2412 silly install resolved        tarball: 'http://registry.npmjs.org/glob/-/glob-4.5.3.tgz' },
2412 silly install resolved     directories: {},
2412 silly install resolved     _resolved: 'https://registry.npmjs.org/glob/-/glob-4.5.3.tgz',
2412 silly install resolved     readme: 'ERROR: No README data found!' } ]
2413 info install glob@4.5.3 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf
2414 info installOne glob@4.5.3
2415 verbose installOne of glob to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf not in flight; installing
2416 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\glob-d4192cf968d7f08d.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob
2417 silly install write writing glob 4.5.3 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob
2418 silly cache addNamed cb glob@4.5.3
2419 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob
2420 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob
2421 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\glob\4.5.3\package.tgz
2422 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob
2423 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob
2424 silly gunzTarPerm modes [ '777', '666' ]
2425 silly gunzTarPerm extractEntry package.json
2426 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
2427 http fetch 200 https://registry.npmjs.org/tough-cookie/-/tough-cookie-1.2.0.tgz
2428 silly gunzTarPerm extractEntry README.md
2429 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
2430 silly gunzTarPerm extractEntry LICENSE
2431 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
2432 silly gunzTarPerm extractEntry common.js
2433 silly gunzTarPerm modified mode [ 'common.js', 420, 438 ]
2434 silly gunzTarPerm extractEntry glob.js
2435 silly gunzTarPerm modified mode [ 'glob.js', 420, 438 ]
2436 silly gunzTarPerm extractEntry sync.js
2437 silly gunzTarPerm modified mode [ 'sync.js', 420, 438 ]
2438 info preinstall glob@4.5.3
2439 silly prepareForInstallMany adding inflight@^1.0.4 from glob dependencies
2440 silly prepareForInstallMany adding inherits@2 from glob dependencies
2441 silly prepareForInstallMany adding minimatch@^2.0.1 from glob dependencies
2442 silly prepareForInstallMany adding once@^1.3.0 from glob dependencies
2443 silly cache add args [ 'inflight@^1.0.4', null ]
2444 verbose cache add spec inflight@^1.0.4
2445 silly cache add args [ 'inherits@2', null ]
2446 verbose cache add spec inherits@2
2447 silly cache add parsed spec { raw: 'inflight@^1.0.4',
2447 silly cache add   scope: null,
2447 silly cache add   name: 'inflight',
2447 silly cache add   rawSpec: '^1.0.4',
2447 silly cache add   spec: '>=1.0.4 <2.0.0',
2447 silly cache add   type: 'range' }
2448 verbose addNamed inflight@>=1.0.4 <2.0.0
2449 silly addNamed semver.valid null
2450 silly addNamed semver.validRange >=1.0.4 <2.0.0
2451 silly addNameRange { name: 'inflight', range: '>=1.0.4 <2.0.0', hasData: false }
2452 silly mapToRegistry name inflight
2453 silly mapToRegistry using default registry
2454 silly mapToRegistry registry https://registry.npmjs.org/
2455 silly mapToRegistry uri https://registry.npmjs.org/inflight
2456 verbose addNameRange registry:https://registry.npmjs.org/inflight not in flight; fetching
2457 silly cache add parsed spec { raw: 'inherits@2',
2457 silly cache add   scope: null,
2457 silly cache add   name: 'inherits',
2457 silly cache add   rawSpec: '2',
2457 silly cache add   spec: '>=2.0.0 <3.0.0',
2457 silly cache add   type: 'range' }
2458 verbose addNamed inherits@>=2.0.0 <3.0.0
2459 silly addNamed semver.valid null
2460 silly addNamed semver.validRange >=2.0.0 <3.0.0
2461 silly addNameRange { name: 'inherits', range: '>=2.0.0 <3.0.0', hasData: false }
2462 silly mapToRegistry name inherits
2463 silly mapToRegistry using default registry
2464 silly mapToRegistry registry https://registry.npmjs.org/
2465 silly mapToRegistry uri https://registry.npmjs.org/inherits
2466 verbose addNameRange registry:https://registry.npmjs.org/inherits not in flight; fetching
2467 silly cache add args [ 'minimatch@^2.0.1', null ]
2468 verbose cache add spec minimatch@^2.0.1
2469 silly cache add parsed spec { raw: 'minimatch@^2.0.1',
2469 silly cache add   scope: null,
2469 silly cache add   name: 'minimatch',
2469 silly cache add   rawSpec: '^2.0.1',
2469 silly cache add   spec: '>=2.0.1 <3.0.0',
2469 silly cache add   type: 'range' }
2470 verbose addNamed minimatch@>=2.0.1 <3.0.0
2471 silly addNamed semver.valid null
2472 silly addNamed semver.validRange >=2.0.1 <3.0.0
2473 silly addNameRange { name: 'minimatch', range: '>=2.0.1 <3.0.0', hasData: false }
2474 silly mapToRegistry name minimatch
2475 silly mapToRegistry using default registry
2476 silly mapToRegistry registry https://registry.npmjs.org/
2477 silly mapToRegistry uri https://registry.npmjs.org/minimatch
2478 verbose addNameRange registry:https://registry.npmjs.org/minimatch not in flight; fetching
2479 silly cache add args [ 'once@^1.3.0', null ]
2480 verbose cache add spec once@^1.3.0
2481 silly cache add parsed spec { raw: 'once@^1.3.0',
2481 silly cache add   scope: null,
2481 silly cache add   name: 'once',
2481 silly cache add   rawSpec: '^1.3.0',
2481 silly cache add   spec: '>=1.3.0 <2.0.0',
2481 silly cache add   type: 'range' }
2482 verbose addNamed once@>=1.3.0 <2.0.0
2483 silly addNamed semver.valid null
2484 silly addNamed semver.validRange >=1.3.0 <2.0.0
2485 silly addNameRange { name: 'once', range: '>=1.3.0 <2.0.0', hasData: false }
2486 silly mapToRegistry name once
2487 silly mapToRegistry using default registry
2488 silly mapToRegistry registry https://registry.npmjs.org/
2489 silly mapToRegistry uri https://registry.npmjs.org/once
2490 verbose addNameRange registry:https://registry.npmjs.org/once not in flight; fetching
2491 verbose get https://registry.npmjs.org/inherits not expired, no request
2492 silly addNameRange number 2 { name: 'inherits', range: '>=2.0.0 <3.0.0', hasData: true }
2493 silly addNameRange versions [ 'inherits', [ '1.0.0', '2.0.0', '2.0.1' ] ]
2494 verbose addNamed inherits@2.0.1
2495 silly addNamed semver.valid 2.0.1
2496 silly addNamed semver.validRange 2.0.1
2497 verbose request uri https://registry.npmjs.org/minimatch
2498 verbose request no auth needed
2499 info attempt registry request try #1 at 21:51:41
2500 verbose etag "AH31MK4JMKC8MKID8NDI058Y0"
2501 http request GET https://registry.npmjs.org/minimatch
2502 verbose get https://registry.npmjs.org/once not expired, no request
2503 silly addNameRange number 2 { name: 'once', range: '>=1.3.0 <2.0.0', hasData: true }
2504 silly addNameRange versions [ 'once', [ '1.1.1', '1.2.0', '1.3.0', '1.3.1', '1.3.2' ] ]
2505 verbose addNamed once@1.3.2
2506 silly addNamed semver.valid 1.3.2
2507 silly addNamed semver.validRange 1.3.2
2508 silly cache afterAdd inherits@2.0.1
2509 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\inherits\2.0.1\package\package.json not in flight; writing
2510 verbose request uri https://registry.npmjs.org/inflight
2511 verbose request no auth needed
2512 info attempt registry request try #1 at 21:51:41
2513 verbose etag "6TGO37U1FD85W17TCDUWY0F9L"
2514 http request GET https://registry.npmjs.org/inflight
2515 silly cache afterAdd once@1.3.2
2516 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\once\1.3.2\package\package.json not in flight; writing
2517 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\inherits\2.0.1\package\package.json written
2518 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\once\1.3.2\package\package.json written
2519 silly fetchAndShaCheck shasum 300bc6e0e86374f7ba61068b5b1ecd57fc6532da
2520 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\semver\-\semver-4.3.6.tgz not in flight; adding
2521 verbose addTmpTarball already have metadata; skipping unpack for semver@4.3.6
2522 silly cache afterAdd semver@4.3.6
2523 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\semver\4.3.6\package\package.json not in flight; writing
2524 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\semver\4.3.6\package\package.json written
2525 http fetch 200 https://registry.npmjs.org/oauth-sign/-/oauth-sign-0.4.0.tgz
2526 silly fetchAndShaCheck shasum f22956f31ea7151a821e5f2fb32c113cad8b9f69
2527 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\oauth-sign\-\oauth-sign-0.4.0.tgz not in flight; adding
2528 verbose addTmpTarball already have metadata; skipping unpack for oauth-sign@0.4.0
2529 silly cache afterAdd oauth-sign@0.4.0
2530 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\oauth-sign\0.4.0\package\package.json not in flight; writing
2531 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\oauth-sign\0.4.0\package\package.json written
2532 silly fetchAndShaCheck shasum 87cd491f9b46e4e2aeaca335416766885d2d1ed9
2533 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\hawk\-\hawk-1.1.1.tgz not in flight; adding
2534 verbose addTmpTarball already have metadata; skipping unpack for hawk@1.1.1
2535 silly cache afterAdd hawk@1.1.1
2536 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\hawk\1.1.1\package\package.json not in flight; writing
2537 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\hawk\1.1.1\package\package.json written
2538 http fetch 200 https://registry.npmjs.org/ini/-/ini-1.3.3.tgz
2539 silly fetchAndShaCheck shasum c07e34aef1de06aff21d413b458e52b21533a11e
2540 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\ini\-\ini-1.3.3.tgz not in flight; adding
2541 verbose addTmpTarball already have metadata; skipping unpack for ini@1.3.3
2542 silly cache afterAdd ini@1.3.3
2543 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\ini\1.3.3\package\package.json not in flight; writing
2544 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\ini\1.3.3\package\package.json written
2545 silly install resolved [ { name: 'inherits',
2545 silly install resolved     description: 'Browser-friendly inheritance fully compatible with standard node.js inherits()',
2545 silly install resolved     version: '2.0.1',
2545 silly install resolved     keywords:
2545 silly install resolved      [ 'inheritance',
2545 silly install resolved        'class',
2545 silly install resolved        'klass',
2545 silly install resolved        'oop',
2545 silly install resolved        'object-oriented',
2545 silly install resolved        'inherits',
2545 silly install resolved        'browser',
2545 silly install resolved        'browserify' ],
2545 silly install resolved     main: './inherits.js',
2545 silly install resolved     browser: './inherits_browser.js',
2545 silly install resolved     repository: { type: 'git', url: 'git://github.com/isaacs/inherits' },
2545 silly install resolved     license: 'ISC',
2545 silly install resolved     scripts: { test: 'node test' },
2545 silly install resolved     bugs: { url: 'https://github.com/isaacs/inherits/issues' },
2545 silly install resolved     _id: 'inherits@2.0.1',
2545 silly install resolved     dist:
2545 silly install resolved      { shasum: 'b17d08d326b4423e568eff719f91b0b1cbdf69f1',
2545 silly install resolved        tarball: 'http://registry.npmjs.org/inherits/-/inherits-2.0.1.tgz' },
2545 silly install resolved     _from: 'inherits@>=2.0.0 <3.0.0',
2545 silly install resolved     _npmVersion: '1.3.8',
2545 silly install resolved     _npmUser: { name: 'isaacs', email: 'i@izs.me' },
2545 silly install resolved     maintainers: [ [Object] ],
2545 silly install resolved     directories: {},
2545 silly install resolved     _shasum: 'b17d08d326b4423e568eff719f91b0b1cbdf69f1',
2545 silly install resolved     _resolved: 'https://registry.npmjs.org/inherits/-/inherits-2.0.1.tgz',
2545 silly install resolved     readme: 'ERROR: No README data found!',
2545 silly install resolved     homepage: 'https://github.com/isaacs/inherits' },
2545 silly install resolved   { author:
2545 silly install resolved      { name: 'Isaac Z. Schlueter',
2545 silly install resolved        email: 'i@izs.me',
2545 silly install resolved        url: 'http://blog.izs.me/' },
2545 silly install resolved     name: 'uid-number',
2545 silly install resolved     description: 'Convert a username/group name to a uid/gid number',
2545 silly install resolved     version: '0.0.5',
2545 silly install resolved     repository: { type: 'git', url: 'git://github.com/isaacs/uid-number.git' },
2545 silly install resolved     main: 'uid-number.js',
2545 silly install resolved     dependencies: {},
2545 silly install resolved     devDependencies: {},
2545 silly install resolved     optionalDependencies: {},
2545 silly install resolved     engines: { node: '*' },
2545 silly install resolved     license: 'ISC',
2545 silly install resolved     bugs: { url: 'https://github.com/isaacs/uid-number/issues' },
2545 silly install resolved     homepage: 'https://github.com/isaacs/uid-number',
2545 silly install resolved     _id: 'uid-number@0.0.5',
2545 silly install resolved     dist:
2545 silly install resolved      { shasum: '5a3db23ef5dbd55b81fce0ec9a2ac6fccdebb81e',
2545 silly install resolved        tarball: 'http://registry.npmjs.org/uid-number/-/uid-number-0.0.5.tgz' },
2545 silly install resolved     _from: 'uid-number@0.0.5',
2545 silly install resolved     _npmVersion: '1.4.3',
2545 silly install resolved     _npmUser: { name: 'isaacs', email: 'i@izs.me' },
2545 silly install resolved     maintainers: [ [Object] ],
2545 silly install resolved     directories: {},
2545 silly install resolved     _shasum: '5a3db23ef5dbd55b81fce0ec9a2ac6fccdebb81e',
2545 silly install resolved     _resolved: 'https://registry.npmjs.org/uid-number/-/uid-number-0.0.5.tgz' },
2545 silly install resolved   { name: 'nopt',
2545 silly install resolved     version: '3.0.2',
2545 silly install resolved     description: 'Option parsing for Node, supporting types, shorthands, etc. Used by npm.',
2545 silly install resolved     author:
2545 silly install resolved      { name: 'Isaac Z. Schlueter',
2545 silly install resolved        email: 'i@izs.me',
2545 silly install resolved        url: 'http://blog.izs.me/' },
2545 silly install resolved     main: 'lib/nopt.js',
2545 silly install resolved     scripts: { test: 'tap test/*.js' },
2545 silly install resolved     repository: { type: 'git', url: 'git+ssh://git@github.com/isaacs/nopt.git' },
2545 silly install resolved     bin: { nopt: './bin/nopt.js' },
2545 silly install resolved     license: 'ISC',
2545 silly install resolved     dependencies: { abbrev: '1' },
2545 silly install resolved     devDependencies: { tap: '~0.4.8' },
2545 silly install resolved     gitHead: 'a0ff8dcbb29ae9da68769c9f782bd4d70746b02d',
2545 silly install resolved     bugs: { url: 'https://github.com/isaacs/nopt/issues' },
2545 silly install resolved     homepage: 'https://github.com/isaacs/nopt#readme',
2545 silly install resolved     _id: 'nopt@3.0.2',
2545 silly install resolved     _shasum: 'a82a87f9d8c3df140fe78fb29657a7a774403b5e',
2545 silly install resolved     _from: 'nopt@>=3.0.1 <3.1.0',
2545 silly install resolved     _npmVersion: '2.10.0',
2545 silly install resolved     _nodeVersion: '2.0.1',
2545 silly install resolved     _npmUser: { name: 'isaacs', email: 'isaacs@npmjs.com' },
2545 silly install resolved     dist:
2545 silly install resolved      { shasum: 'a82a87f9d8c3df140fe78fb29657a7a774403b5e',
2545 silly install resolved        tarball: 'http://registry.npmjs.org/nopt/-/nopt-3.0.2.tgz' },
2545 silly install resolved     maintainers: [ [Object] ],
2545 silly install resolved     directories: {},
2545 silly install resolved     _resolved: 'https://registry.npmjs.org/nopt/-/nopt-3.0.2.tgz' },
2545 silly install resolved   { name: 'osenv',
2545 silly install resolved     version: '0.1.1',
2545 silly install resolved     main: 'osenv.js',
2545 silly install resolved     directories: { test: 'test' },
2545 silly install resolved     dependencies: {},
2545 silly install resolved     devDependencies: { tap: '~0.4.9' },
2545 silly install resolved     scripts: { test: 'tap test/*.js' },
2545 silly install resolved     repository: { type: 'git', url: 'git+https://github.com/npm/osenv.git' },
2545 silly install resolved     keywords:
2545 silly install resolved      [ 'environment',
2545 silly install resolved        'variable',
2545 silly install resolved        'home',
2545 silly install resolved        'tmpdir',
2545 silly install resolved        'path',
2545 silly install resolved        'prompt',
2545 silly install resolved        'ps1' ],
2545 silly install resolved     author:
2545 silly install resolved      { name: 'Isaac Z. Schlueter',
2545 silly install resolved        email: 'i@izs.me',
2545 silly install resolved        url: 'http://blog.izs.me/' },
2545 silly install resolved     license: 'ISC',
2545 silly install resolved     description: 'Look up environment settings specific to different operating systems',
2545 silly install resolved     gitHead: '769ada6737026254372e3013b702c450a9b781e9',
2545 silly install resolved     bugs: { url: 'https://github.com/npm/osenv/issues' },
2545 silly install resolved     homepage: 'https://github.com/npm/osenv#readme',
2545 silly install resolved     _id: 'osenv@0.1.1',
2545 silly install resolved     _shasum: 'ddc7c4bb86c64a3022e95f030ee028e9a5996c07',
2545 silly install resolved     _from: 'osenv@>=0.1.0 <0.2.0',
2545 silly install resolved     _npmVersion: '2.10.0',
2545 silly install resolved     _nodeVersion: '2.0.1',
2545 silly install resolved     _npmUser: { name: 'isaacs', email: 'isaacs@npmjs.com' },
2545 silly install resolved     dist:
2545 silly install resolved      { shasum: 'ddc7c4bb86c64a3022e95f030ee028e9a5996c07',
2545 silly install resolved        tarball: 'http://registry.npmjs.org/osenv/-/osenv-0.1.1.tgz' },
2545 silly install resolved     maintainers: [ [Object], [Object], [Object], [Object] ],
2545 silly install resolved     _resolved: 'https://registry.npmjs.org/osenv/-/osenv-0.1.1.tgz' },
2545 silly install resolved   { name: 'once',
2545 silly install resolved     version: '1.3.2',
2545 silly install resolved     description: 'Run a function exactly one time',
2545 silly install resolved     main: 'once.js',
2545 silly install resolved     directories: { test: 'test' },
2545 silly install resolved     dependencies: { wrappy: '1' },
2545 silly install resolved     devDependencies: { tap: '~0.3.0' },
2545 silly install resolved     scripts: { test: 'tap test/*.js' },
2545 silly install resolved     repository: { type: 'git', url: 'git://github.com/isaacs/once.git' },
2545 silly install resolved     keywords: [ 'once', 'function', 'one', 'single' ],
2545 silly install resolved     author:
2545 silly install resolved      { name: 'Isaac Z. Schlueter',
2545 silly install resolved        email: 'i@izs.me',
2545 silly install resolved        url: 'http://blog.izs.me/' },
2545 silly install resolved     license: 'ISC',
2545 silly install resolved     gitHead: 'e35eed5a7867574e2bf2260a1ba23970958b22f2',
2545 silly install resolved     bugs: { url: 'https://github.com/isaacs/once/issues' },
2545 silly install resolved     homepage: 'https://github.com/isaacs/once#readme',
2545 silly install resolved     _id: 'once@1.3.2',
2545 silly install resolved     _shasum: 'd8feeca93b039ec1dcdee7741c92bdac5e28081b',
2545 silly install resolved     _from: 'once@>=1.3.0 <1.4.0',
2545 silly install resolved     _npmVersion: '2.9.1',
2545 silly install resolved     _nodeVersion: '2.0.0',
2545 silly install resolved     _npmUser: { name: 'isaacs', email: 'isaacs@npmjs.com' },
2545 silly install resolved     dist:
2545 silly install resolved      { shasum: 'd8feeca93b039ec1dcdee7741c92bdac5e28081b',
2545 silly install resolved        tarball: 'http://registry.npmjs.org/once/-/once-1.3.2.tgz' },
2545 silly install resolved     maintainers: [ [Object] ],
2545 silly install resolved     _resolved: 'https://registry.npmjs.org/once/-/once-1.3.2.tgz' },
2545 silly install resolved   { name: 'mkdirp',
2545 silly install resolved     description: 'Recursively mkdir, like `mkdir -p`',
2545 silly install resolved     version: '0.5.1',
2545 silly install resolved     author:
2545 silly install resolved      { name: 'James Halliday',
2545 silly install resolved        email: 'mail@substack.net',
2545 silly install resolved        url: 'http://substack.net' },
2545 silly install resolved     main: 'index.js',
2545 silly install resolved     keywords: [ 'mkdir', 'directory' ],
2545 silly install resolved     repository:
2545 silly install resolved      { type: 'git',
2545 silly install resolved        url: 'git+https://github.com/substack/node-mkdirp.git' },
2545 silly install resolved     scripts: { test: 'tap test/*.js' },
2545 silly install resolved     dependencies: { minimist: '0.0.8' },
2545 silly install resolved     devDependencies: { tap: '1', 'mock-fs': '2 >=2.7.0' },
2545 silly install resolved     bin: { mkdirp: 'bin/cmd.js' },
2545 silly install resolved     license: 'MIT',
2545 silly install resolved     gitHead: 'd4eff0f06093aed4f387e88e9fc301cb76beedc7',
2545 silly install resolved     bugs: { url: 'https://github.com/substack/node-mkdirp/issues' },
2545 silly install resolved     homepage: 'https://github.com/substack/node-mkdirp#readme',
2545 silly install resolved     _id: 'mkdirp@0.5.1',
2545 silly install resolved     _shasum: '30057438eac6cf7f8c4767f38648d6697d75c903',
2545 silly install resolved     _from: 'mkdirp@>=0.5.0 <0.6.0',
2545 silly install resolved     _npmVersion: '2.9.0',
2545 silly install resolved     _nodeVersion: '2.0.0',
2545 silly install resolved     _npmUser: { name: 'substack', email: 'substack@gmail.com' },
2545 silly install resolved     dist:
2545 silly install resolved      { shasum: '30057438eac6cf7f8c4767f38648d6697d75c903',
2545 silly install resolved        tarball: 'http://registry.npmjs.org/mkdirp/-/mkdirp-0.5.1.tgz' },
2545 silly install resolved     maintainers: [ [Object] ],
2545 silly install resolved     directories: {},
2545 silly install resolved     _resolved: 'https://registry.npmjs.org/mkdirp/-/mkdirp-0.5.1.tgz' },
2545 silly install resolved   { name: 'config-chain',
2545 silly install resolved     version: '1.1.9',
2545 silly install resolved     licenses: [ [Object] ],
2545 silly install resolved     description: 'HANDLE CONFIGURATION ONCE AND FOR ALL',
2545 silly install resolved     homepage: 'http://github.com/dominictarr/config-chain',
2545 silly install resolved     repository:
2545 silly install resolved      { type: 'git',
2545 silly install resolved        url: 'https://github.com/dominictarr/config-chain.git' },
2545 silly install resolved     dependencies: { 'proto-list': '~1.2.1', ini: '1' },
2545 silly install resolved     devDependencies: { tap: '0.3.0' },
2545 silly install resolved     author:
2545 silly install resolved      { name: 'Dominic Tarr',
2545 silly install resolved        email: 'dominic.tarr@gmail.com',
2545 silly install resolved        url: 'http://dominictarr.com' },
2545 silly install resolved     scripts: { test: 'tap test/' },
2545 silly install resolved     gitHead: '832609897082a0a887c59dadb105f4db6de1ab4c',
2545 silly install resolved     bugs: { url: 'https://github.com/dominictarr/config-chain/issues' },
2545 silly install resolved     _id: 'config-chain@1.1.9',
2545 silly install resolved     _shasum: '39ac7d4dca84faad926124c54cff25a53aa8bf6e',
2545 silly install resolved     _from: 'config-chain@>=1.1.8 <1.2.0',
2545 silly install resolved     _npmVersion: '2.11.0',
2545 silly install resolved     _nodeVersion: '0.12.4',
2545 silly install resolved     _npmUser: { name: 'dominictarr', email: 'dominic.tarr@gmail.com' },
2545 silly install resolved     maintainers: [ [Object], [Object] ],
2545 silly install resolved     dist:
2545 silly install resolved      { shasum: '39ac7d4dca84faad926124c54cff25a53aa8bf6e',
2545 silly install resolved        tarball: 'http://registry.npmjs.org/config-chain/-/config-chain-1.1.9.tgz' },
2545 silly install resolved     directories: {},
2545 silly install resolved     _resolved: 'https://registry.npmjs.org/config-chain/-/config-chain-1.1.9.tgz' },
2545 silly install resolved   { name: 'semver',
2545 silly install resolved     version: '4.3.6',
2545 silly install resolved     description: 'The semantic version parser used by npm.',
2545 silly install resolved     main: 'semver.js',
2545 silly install resolved     browser: 'semver.browser.js',
2545 silly install resolved     min: 'semver.min.js',
2545 silly install resolved     scripts: { test: 'tap test/*.js', prepublish: 'make' },
2545 silly install resolved     devDependencies: { tap: '^1.2.0', 'uglify-js': '~2.3.6' },
2545 silly install resolved     license: 'ISC',
2545 silly install resolved     repository: { type: 'git', url: 'git://github.com/npm/node-semver.git' },
2545 silly install resolved     bin: { semver: './bin/semver' },
2545 silly install resolved     gitHead: '63c48296ca5da3ba6a88c743bb8c92effc789811',
2545 silly install resolved     bugs: { url: 'https://github.com/npm/node-semver/issues' },
2545 silly install resolved     homepage: 'https://github.com/npm/node-semver#readme',
2545 silly install resolved     _id: 'semver@4.3.6',
2545 silly install resolved     _shasum: '300bc6e0e86374f7ba61068b5b1ecd57fc6532da',
2545 silly install resolved     _from: 'semver@>=2.0.0 <3.0.0||>=3.0.0 <4.0.0||>=4.0.0 <5.0.0',
2545 silly install resolved     _npmVersion: '2.10.1',
2545 silly install resolved     _nodeVersion: '2.0.1',
2545 silly install resolved     _npmUser: { name: 'isaacs', email: 'isaacs@npmjs.com' },
2545 silly install resolved     dist:
2545 silly install resolved      { shasum: '300bc6e0e86374f7ba61068b5b1ecd57fc6532da',
2545 silly install resolved        tarball: 'http://registry.npmjs.org/semver/-/semver-4.3.6.tgz' },
2545 silly install resolved     maintainers: [ [Object], [Object] ],
2545 silly install resolved     directories: {},
2545 silly install resolved     _resolved: 'https://registry.npmjs.org/semver/-/semver-4.3.6.tgz' },
2545 silly install resolved   { author:
2545 silly install resolved      { name: 'Isaac Z. Schlueter',
2545 silly install resolved        email: 'i@izs.me',
2545 silly install resolved        url: 'http://blog.izs.me/' },
2545 silly install resolved     name: 'ini',
2545 silly install resolved     description: 'An ini encoder/decoder for node',
2545 silly install resolved     version: '1.3.3',
2545 silly install resolved     repository: { type: 'git', url: 'git://github.com/isaacs/ini.git' },
2545 silly install resolved     main: 'ini.js',
2545 silly install resolved     scripts: { test: 'tap test/*.js' },
2545 silly install resolved     engines: { node: '*' },
2545 silly install resolved     dependencies: {},
2545 silly install resolved     devDependencies: { tap: '~0.4.0' },
2545 silly install resolved     license: 'ISC',
2545 silly install resolved     gitHead: '566268f1fb8dd3c0f7d968091de7b7fb2b97b483',
2545 silly install resolved     bugs: { url: 'https://github.com/isaacs/ini/issues' },
2545 silly install resolved     homepage: 'https://github.com/isaacs/ini',
2545 silly install resolved     _id: 'ini@1.3.3',
2545 silly install resolved     _shasum: 'c07e34aef1de06aff21d413b458e52b21533a11e',
2545 silly install resolved     _from: 'ini@>=1.2.0 <2.0.0',
2545 silly install resolved     _npmVersion: '2.5.1',
2545 silly install resolved     _nodeVersion: '1.1.0',
2545 silly install resolved     _npmUser: { name: 'isaacs', email: 'i@izs.me' },
2545 silly install resolved     maintainers: [ [Object] ],
2545 silly install resolved     dist:
2545 silly install resolved      { shasum: 'c07e34aef1de06aff21d413b458e52b21533a11e',
2545 silly install resolved        tarball: 'http://registry.npmjs.org/ini/-/ini-1.3.3.tgz' },
2545 silly install resolved     directories: {},
2545 silly install resolved     _resolved: 'https://registry.npmjs.org/ini/-/ini-1.3.3.tgz' } ]
2546 info install inherits@2.0.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
2547 info install uid-number@0.0.5 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
2548 info install nopt@3.0.2 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
2549 info install osenv@0.1.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
2550 info install once@1.3.2 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
2551 info install mkdirp@0.5.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
2552 info install config-chain@1.1.9 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
2553 info install semver@4.3.6 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
2554 info install ini@1.3.3 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
2555 info installOne inherits@2.0.1
2556 verbose installOne of inherits to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf not in flight; installing
2557 info installOne uid-number@0.0.5
2558 verbose installOne of uid-number to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf not in flight; installing
2559 info installOne nopt@3.0.2
2560 verbose installOne of nopt to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf not in flight; installing
2561 info installOne osenv@0.1.1
2562 verbose installOne of osenv to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf not in flight; installing
2563 info installOne once@1.3.2
2564 verbose installOne of once to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf not in flight; installing
2565 info installOne mkdirp@0.5.1
2566 verbose installOne of mkdirp to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf not in flight; installing
2567 info installOne config-chain@1.1.9
2568 verbose installOne of config-chain to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf not in flight; installing
2569 info installOne semver@4.3.6
2570 verbose installOne of semver to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf not in flight; installing
2571 info installOne ini@1.3.3
2572 verbose installOne of ini to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf not in flight; installing
2573 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\inherits-95683f2a30610843.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\inherits
2574 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\nopt-c2f3d75544cae62c.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt
2575 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\config-chain-27a2952a9559227d.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain
2576 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\mkdirp-243bad984bbd35ff.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp
2577 silly install write writing inherits 2.0.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\inherits
2578 silly cache addNamed cb inherits@2.0.1
2579 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\inherits
2580 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\uid-number-a8e8ebe5dbe7a96e.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\uid-number
2581 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\once-4c26d9327045b155.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once
2582 silly install write writing nopt 3.0.2 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt
2583 silly install write writing config-chain 1.1.9 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain
2584 silly install write writing mkdirp 0.5.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp
2585 silly install write writing uid-number 0.0.5 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\uid-number
2586 silly install write writing once 1.3.2 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once
2587 silly cache addNamed cb once@1.3.2
2588 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once
2589 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\inherits
2590 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\semver-94851fa97affefb9.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\semver
2591 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\inherits\2.0.1\package.tgz
2592 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\inherits
2593 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\inherits
2594 silly install write writing semver 4.3.6 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\semver
2595 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\ini-f65249823cd7cdc7.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\ini
2596 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once
2597 silly gunzTarPerm modes [ '777', '666' ]
2598 silly install write writing ini 1.3.3 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\ini
2599 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\once\1.3.2\package.tgz
2600 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once
2601 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once
2602 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\osenv-6de4d9b53b56fc97.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\osenv
2603 silly gunzTarPerm modes [ '777', '666' ]
2604 silly cache addNamed cb config-chain@1.1.9
2605 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain
2606 silly cache addNamed cb mkdirp@0.5.1
2607 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp
2608 silly cache addNamed cb nopt@3.0.2
2609 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt
2610 silly install write writing osenv 0.1.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\osenv
2611 silly cache addNamed cb uid-number@0.0.5
2612 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\uid-number
2613 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain
2614 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp
2615 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt
2616 silly cache addNamed cb semver@4.3.6
2617 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\semver
2618 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\uid-number
2619 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\config-chain\1.1.9\package.tgz
2620 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain
2621 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain
2622 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\mkdirp\0.5.1\package.tgz
2623 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp
2624 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp
2625 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\nopt\3.0.2\package.tgz
2626 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt
2627 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt
2628 silly cache addNamed cb ini@1.3.3
2629 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\ini
2630 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\uid-number\0.0.5\package.tgz
2631 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\uid-number
2632 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\uid-number
2633 silly gunzTarPerm modes [ '777', '666' ]
2634 silly gunzTarPerm modes [ '777', '666' ]
2635 silly gunzTarPerm extractEntry package.json
2636 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
2637 silly gunzTarPerm modes [ '777', '666' ]
2638 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\semver
2639 silly gunzTarPerm modes [ '777', '666' ]
2640 silly cache addNamed cb osenv@0.1.1
2641 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\osenv
2642 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\semver\4.3.6\package.tgz
2643 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\semver
2644 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\semver
2645 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\ini
2646 silly gunzTarPerm extractEntry package.json
2647 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
2648 silly gunzTarPerm modes [ '777', '666' ]
2649 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\ini\1.3.3\package.tgz
2650 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\ini
2651 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\ini
2652 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\osenv
2653 silly gunzTarPerm modes [ '777', '666' ]
2654 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\osenv\0.1.1\package.tgz
2655 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\osenv
2656 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\osenv
2657 silly gunzTarPerm extractEntry README.md
2658 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
2659 silly gunzTarPerm extractEntry LICENSE
2660 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
2661 silly gunzTarPerm modes [ '777', '666' ]
2662 silly gunzTarPerm extractEntry package.json
2663 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
2664 silly gunzTarPerm extractEntry package.json
2665 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
2666 silly gunzTarPerm extractEntry README.md
2667 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
2668 silly gunzTarPerm extractEntry LICENSE
2669 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
2670 silly gunzTarPerm extractEntry package.json
2671 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
2672 silly gunzTarPerm extractEntry package.json
2673 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
2674 silly gunzTarPerm extractEntry package.json
2675 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
2676 silly gunzTarPerm extractEntry .npmignore
2677 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
2678 silly gunzTarPerm extractEntry LICENCE
2679 silly gunzTarPerm modified mode [ 'LICENCE', 420, 438 ]
2680 silly gunzTarPerm extractEntry package.json
2681 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
2682 silly gunzTarPerm extractEntry LICENSE
2683 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
2684 silly gunzTarPerm extractEntry index.js
2685 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
2686 silly gunzTarPerm extractEntry .npmignore
2687 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
2688 silly gunzTarPerm extractEntry README.md
2689 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
2690 silly gunzTarPerm extractEntry README.md
2691 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
2692 silly gunzTarPerm extractEntry LICENSE
2693 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
2694 silly gunzTarPerm extractEntry package.json
2695 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
2696 silly gunzTarPerm extractEntry inherits.js
2697 silly gunzTarPerm modified mode [ 'inherits.js', 420, 438 ]
2698 silly gunzTarPerm extractEntry inherits_browser.js
2699 silly gunzTarPerm modified mode [ 'inherits_browser.js', 420, 438 ]
2700 silly gunzTarPerm extractEntry .npmignore
2701 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
2702 silly gunzTarPerm extractEntry README.md
2703 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
2704 silly gunzTarPerm extractEntry once.js
2705 silly gunzTarPerm modified mode [ 'once.js', 420, 438 ]
2706 silly gunzTarPerm extractEntry test/once.js
2707 silly gunzTarPerm modified mode [ 'test/once.js', 420, 438 ]
2708 silly gunzTarPerm extractEntry .npmignore
2709 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
2710 silly gunzTarPerm extractEntry README.md
2711 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
2712 silly gunzTarPerm extractEntry .npmignore
2713 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
2714 silly gunzTarPerm extractEntry README.md
2715 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
2716 silly gunzTarPerm extractEntry LICENSE
2717 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
2718 silly gunzTarPerm extractEntry bin/nopt.js
2719 silly gunzTarPerm modified mode [ 'bin/nopt.js', 489, 511 ]
2720 silly gunzTarPerm extractEntry index.js
2721 silly gunzTarPerm modified mode [ 'index.js', 493, 511 ]
2722 silly gunzTarPerm extractEntry readme.markdown
2723 silly gunzTarPerm modified mode [ 'readme.markdown', 420, 438 ]
2724 silly gunzTarPerm extractEntry get-uid-gid.js
2725 silly gunzTarPerm modified mode [ 'get-uid-gid.js', 493, 511 ]
2726 silly gunzTarPerm extractEntry uid-number.js
2727 silly gunzTarPerm modified mode [ 'uid-number.js', 420, 438 ]
2728 silly gunzTarPerm extractEntry .travis.yml
2729 silly gunzTarPerm modified mode [ '.travis.yml', 420, 438 ]
2730 silly gunzTarPerm extractEntry bin/cmd.js
2731 silly gunzTarPerm modified mode [ 'bin/cmd.js', 493, 511 ]
2732 silly gunzTarPerm extractEntry test.js
2733 silly gunzTarPerm modified mode [ 'test.js', 420, 438 ]
2734 silly gunzTarPerm extractEntry LICENSE
2735 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
2736 silly gunzTarPerm extractEntry ini.js
2737 silly gunzTarPerm modified mode [ 'ini.js', 420, 438 ]
2738 silly gunzTarPerm extractEntry LICENSE
2739 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
2740 silly gunzTarPerm extractEntry semver.browser.js
2741 silly gunzTarPerm modified mode [ 'semver.browser.js', 420, 438 ]
2742 silly gunzTarPerm extractEntry semver.js
2743 silly gunzTarPerm modified mode [ 'semver.js', 420, 438 ]
2744 silly gunzTarPerm extractEntry semver.min.js
2745 silly gunzTarPerm modified mode [ 'semver.min.js', 420, 438 ]
2746 silly gunzTarPerm extractEntry foot.js.txt
2747 silly gunzTarPerm modified mode [ 'foot.js.txt', 420, 438 ]
2748 silly gunzTarPerm extractEntry semver.min.js.gz
2749 silly gunzTarPerm modified mode [ 'semver.min.js.gz', 420, 438 ]
2750 silly gunzTarPerm extractEntry test/amd.js
2751 silly gunzTarPerm modified mode [ 'test/amd.js', 420, 438 ]
2752 silly gunzTarPerm extractEntry test/big-numbers.js
2753 silly gunzTarPerm modified mode [ 'test/big-numbers.js', 420, 438 ]
2754 silly gunzTarPerm extractEntry test/clean.js
2755 silly gunzTarPerm modified mode [ 'test/clean.js', 420, 438 ]
2756 silly gunzTarPerm extractEntry test/gtr.js
2757 silly gunzTarPerm modified mode [ 'test/gtr.js', 420, 438 ]
2758 silly gunzTarPerm extractEntry test/index.js
2759 silly gunzTarPerm modified mode [ 'test/index.js', 420, 438 ]
2760 silly gunzTarPerm extractEntry test/ltr.js
2761 silly gunzTarPerm modified mode [ 'test/ltr.js', 420, 438 ]
2762 silly gunzTarPerm extractEntry test/major-minor-patch.js
2763 silly gunzTarPerm modified mode [ 'test/major-minor-patch.js', 420, 438 ]
2764 silly gunzTarPerm extractEntry test/no-module.js
2765 silly gunzTarPerm modified mode [ 'test/no-module.js', 420, 438 ]
2766 silly gunzTarPerm extractEntry Makefile
2767 silly gunzTarPerm modified mode [ 'Makefile', 420, 438 ]
2768 silly gunzTarPerm extractEntry semver.browser.js.gz
2769 silly gunzTarPerm modified mode [ 'semver.browser.js.gz', 420, 438 ]
2770 silly gunzTarPerm extractEntry .travis.yml
2771 silly gunzTarPerm modified mode [ '.travis.yml', 420, 438 ]
2772 silly gunzTarPerm extractEntry bin/semver
2773 silly gunzTarPerm modified mode [ 'bin/semver', 493, 511 ]
2774 silly gunzTarPerm extractEntry head.js.txt
2775 silly gunzTarPerm modified mode [ 'head.js.txt', 420, 438 ]
2776 silly gunzTarPerm extractEntry LICENSE
2777 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
2778 silly gunzTarPerm extractEntry osenv.js
2779 silly gunzTarPerm modified mode [ 'osenv.js', 420, 438 ]
2780 silly gunzTarPerm extractEntry examples/my-program.js
2781 silly gunzTarPerm modified mode [ 'examples/my-program.js', 493, 511 ]
2782 silly gunzTarPerm extractEntry lib/nopt.js
2783 silly gunzTarPerm modified mode [ 'lib/nopt.js', 420, 438 ]
2784 silly gunzTarPerm extractEntry test/basic.js
2785 silly gunzTarPerm modified mode [ 'test/basic.js', 420, 438 ]
2786 silly gunzTarPerm extractEntry test/broken.js
2787 silly gunzTarPerm modified mode [ 'test/broken.js', 420, 438 ]
2788 silly gunzTarPerm extractEntry bin/usage.txt
2789 silly gunzTarPerm modified mode [ 'bin/usage.txt', 420, 438 ]
2790 silly gunzTarPerm extractEntry examples/pow.js
2791 silly gunzTarPerm modified mode [ 'examples/pow.js', 420, 438 ]
2792 silly gunzTarPerm extractEntry test/bar.js
2793 silly gunzTarPerm modified mode [ 'test/bar.js', 420, 438 ]
2794 silly gunzTarPerm extractEntry test/foo.js
2795 silly gunzTarPerm modified mode [ 'test/foo.js', 420, 438 ]
2796 silly gunzTarPerm extractEntry test/unix.js
2797 silly gunzTarPerm modified mode [ 'test/unix.js', 420, 438 ]
2798 silly gunzTarPerm extractEntry test/windows.js
2799 silly gunzTarPerm modified mode [ 'test/windows.js', 420, 438 ]
2800 silly gunzTarPerm extractEntry test/chain-class.js
2801 silly gunzTarPerm modified mode [ 'test/chain-class.js', 420, 438 ]
2802 silly gunzTarPerm extractEntry test/env.js
2803 silly gunzTarPerm modified mode [ 'test/env.js', 420, 438 ]
2804 silly fetchAndShaCheck shasum 9b7e9d98e769e80b5aa899d944fe44e02ebf82ad
2805 silly gunzTarPerm extractEntry readme.markdown
2806 silly gunzTarPerm modified mode [ 'readme.markdown', 420, 438 ]
2807 silly gunzTarPerm extractEntry test/chmod.js
2808 silly gunzTarPerm modified mode [ 'test/chmod.js', 420, 438 ]
2809 silly gunzTarPerm extractEntry test/fixtures/foo.ini
2810 silly gunzTarPerm modified mode [ 'test/fixtures/foo.ini', 420, 438 ]
2811 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\tough-cookie\-\tough-cookie-1.2.0.tgz not in flight; adding
2812 verbose addTmpTarball already have metadata; skipping unpack for tough-cookie@1.2.0
2813 silly gunzTarPerm extractEntry test/opts_fs_sync.js
2814 silly gunzTarPerm modified mode [ 'test/opts_fs_sync.js', 420, 438 ]
2815 silly cache afterAdd tough-cookie@1.2.0
2816 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\tough-cookie\1.2.0\package\package.json not in flight; writing
2817 silly gunzTarPerm extractEntry test/find-file.js
2818 silly gunzTarPerm modified mode [ 'test/find-file.js', 420, 438 ]
2819 silly gunzTarPerm extractEntry test/get.js
2820 silly gunzTarPerm modified mode [ 'test/get.js', 420, 438 ]
2821 silly gunzTarPerm extractEntry test/perm.js
2822 silly gunzTarPerm modified mode [ 'test/perm.js', 420, 438 ]
2823 silly gunzTarPerm extractEntry test/perm_sync.js
2824 silly gunzTarPerm modified mode [ 'test/perm_sync.js', 420, 438 ]
2825 info preinstall once@1.3.2
2826 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\tough-cookie\1.2.0\package\package.json written
2827 silly install resolved [ { author:
2827 silly install resolved      { name: 'Mikeal Rogers',
2827 silly install resolved        email: 'mikeal.rogers@gmail.com',
2827 silly install resolved        url: 'http://www.futurealoof.com' },
2827 silly install resolved     name: 'forever-agent',
2827 silly install resolved     description: 'HTTP Agent that keeps socket connections alive between keep-alive requests. Formerly part of mikeal/request, now a standalone module.',
2827 silly install resolved     version: '0.5.2',
2827 silly install resolved     repository: { url: 'https://github.com/mikeal/forever-agent' },
2827 silly install resolved     main: 'index.js',
2827 silly install resolved     dependencies: {},
2827 silly install resolved     devDependencies: {},
2827 silly install resolved     optionalDependencies: {},
2827 silly install resolved     engines: { node: '*' },
2827 silly install resolved     bugs: { url: 'https://github.com/mikeal/forever-agent/issues' },
2827 silly install resolved     homepage: 'https://github.com/mikeal/forever-agent',
2827 silly install resolved     _id: 'forever-agent@0.5.2',
2827 silly install resolved     dist:
2827 silly install resolved      { shasum: '6d0e09c4921f94a27f63d3b49c5feff1ea4c5130',
2827 silly install resolved        tarball: 'http://registry.npmjs.org/forever-agent/-/forever-agent-0.5.2.tgz' },
2827 silly install resolved     _from: 'forever-agent@>=0.5.0 <0.6.0',
2827 silly install resolved     _npmVersion: '1.3.21',
2827 silly install resolved     _npmUser: { name: 'mikeal', email: 'mikeal.rogers@gmail.com' },
2827 silly install resolved     maintainers: [ [Object] ],
2827 silly install resolved     directories: {},
2827 silly install resolved     _shasum: '6d0e09c4921f94a27f63d3b49c5feff1ea4c5130',
2827 silly install resolved     _resolved: 'https://registry.npmjs.org/forever-agent/-/forever-agent-0.5.2.tgz',
2827 silly install resolved     readme: 'ERROR: No README data found!' },
2827 silly install resolved   { author:
2827 silly install resolved      { name: 'Mikeal Rogers',
2827 silly install resolved        email: 'mikeal.rogers@gmail.com',
2827 silly install resolved        url: 'http://www.futurealoof.com' },
2827 silly install resolved     name: 'tunnel-agent',
2827 silly install resolved     description: 'HTTP proxy tunneling agent. Formerly part of mikeal/request, now a standalone module.',
2827 silly install resolved     version: '0.4.0',
2827 silly install resolved     repository: { url: 'https://github.com/mikeal/tunnel-agent' },
2827 silly install resolved     main: 'index.js',
2827 silly install resolved     dependencies: {},
2827 silly install resolved     devDependencies: {},
2827 silly install resolved     optionalDependencies: {},
2827 silly install resolved     engines: { node: '*' },
2827 silly install resolved     bugs: { url: 'https://github.com/mikeal/tunnel-agent/issues' },
2827 silly install resolved     homepage: 'https://github.com/mikeal/tunnel-agent',
2827 silly install resolved     _id: 'tunnel-agent@0.4.0',
2827 silly install resolved     dist:
2827 silly install resolved      { shasum: 'b1184e312ffbcf70b3b4c78e8c219de7ebb1c550',
2827 silly install resolved        tarball: 'http://registry.npmjs.org/tunnel-agent/-/tunnel-agent-0.4.0.tgz' },
2827 silly install resolved     _from: 'tunnel-agent@>=0.4.0 <0.5.0',
2827 silly install resolved     _npmVersion: '1.3.21',
2827 silly install resolved     _npmUser: { name: 'mikeal', email: 'mikeal.rogers@gmail.com' },
2827 silly install resolved     maintainers: [ [Object] ],
2827 silly install resolved     directories: {},
2827 silly install resolved     _shasum: 'b1184e312ffbcf70b3b4c78e8c219de7ebb1c550',
2827 silly install resolved     _resolved: 'https://registry.npmjs.org/tunnel-agent/-/tunnel-agent-0.4.0.tgz',
2827 silly install resolved     readme: 'ERROR: No README data found!' },
2827 silly install resolved   { author:
2827 silly install resolved      { name: 'Felix Geisendörfer',
2827 silly install resolved        email: 'felix@debuggable.com',
2827 silly install resolved        url: 'http://debuggable.com/' },
2827 silly install resolved     name: 'form-data',
2827 silly install resolved     description: 'A module to create readable "multipart/form-data" streams.  Can be used to submit forms and file uploads to other web applications.',
2827 silly install resolved     version: '0.1.4',
2827 silly install resolved     repository:
2827 silly install resolved      { type: 'git',
2827 silly install resolved        url: 'git://github.com/felixge/node-form-data.git' },
2827 silly install resolved     main: './lib/form_data',
2827 silly install resolved     scripts: { test: 'node test/run.js' },
2827 silly install resolved     engines: { node: '>= 0.8' },
2827 silly install resolved     dependencies: { 'combined-stream': '~0.0.4', mime: '~1.2.11', async: '~0.9.0' },
2827 silly install resolved     licenses: [ [Object] ],
2827 silly install resolved     devDependencies:
2827 silly install resolved      { fake: '~0.2.2',
2827 silly install resolved        far: '~0.0.7',
2827 silly install resolved        formidable: '~1.0.14',
2827 silly install resolved        request: '~2.36.0' },
2827 silly install resolved     gitHead: '5f5f4809ea685f32658809fa0f13d7eface0e45a',
2827 silly install resolved     bugs: { url: 'https://github.com/felixge/node-form-data/issues' },
2827 silly install resolved     homepage: 'https://github.com/felixge/node-form-data',
2827 silly install resolved     _id: 'form-data@0.1.4',
2827 silly install resolved     _shasum: '91abd788aba9702b1aabfa8bc01031a2ac9e3b12',
2827 silly install resolved     _from: 'form-data@>=0.1.0 <0.2.0',
2827 silly install resolved     _npmVersion: '1.4.14',
2827 silly install resolved     _npmUser: { name: 'alexindigo', email: 'iam@alexindigo.com' },
2827 silly install resolved     maintainers: [ [Object], [Object], [Object], [Object], [Object] ],
2827 silly install resolved     dist:
2827 silly install resolved      { shasum: '91abd788aba9702b1aabfa8bc01031a2ac9e3b12',
2827 silly install resolved        tarball: 'http://registry.npmjs.org/form-data/-/form-data-0.1.4.tgz' },
2827 silly install resolved     directories: {},
2827 silly install resolved     _resolved: 'https://registry.npmjs.org/form-data/-/form-data-0.1.4.tgz',
2827 silly install resolved     readme: 'ERROR: No README data found!' },
2827 silly install resolved   { name: 'http-signature',
2827 silly install resolved     description: 'Reference implementation of Joyent\'s HTTP Signature scheme.',
2827 silly install resolved     version: '0.10.1',
2827 silly install resolved     license: 'MIT',
2827 silly install resolved     author: { name: 'Joyent, Inc' },
2827 silly install resolved     contributors: [ [Object], [Object] ],
2827 silly install resolved     repository:
2827 silly install resolved      { type: 'git',
2827 silly install resolved        url: 'git://github.com/joyent/node-http-signature.git' },
2827 silly install resolved     homepage: 'https://github.com/joyent/node-http-signature/',
2827 silly install resolved     bugs: { url: 'https://github.com/joyent/node-http-signature/issues' },
2827 silly install resolved     keywords: [ 'https', 'request' ],
2827 silly install resolved     engines: { node: '>=0.8' },
2827 silly install resolved     main: 'lib/index.js',
2827 silly install resolved     scripts: { test: 'tap test/*.js' },
2827 silly install resolved     dependencies: { 'assert-plus': '^0.1.5', asn1: '0.1.11', ctype: '0.5.3' },
2827 silly install resolved     devDependencies: { 'node-uuid': '^1.4.1', tap: '0.4.2' },
2827 silly install resolved     _id: 'http-signature@0.10.1',
2827 silly install resolved     _shasum: '4fbdac132559aa8323121e540779c0a012b27e66',
2827 silly install resolved     _resolved: 'https://registry.npmjs.org/http-signature/-/http-signature-0.10.1.tgz',
2827 silly install resolved     _from: 'http-signature@>=0.10.0 <0.11.0',
2827 silly install resolved     _npmVersion: '1.4.28',
2827 silly install resolved     _npmUser: { name: 'pfmooney', email: 'patrick.f.mooney@gmail.com' },
2827 silly install resolved     maintainers: [ [Object], [Object] ],
2827 silly install resolved     dist:
2827 silly install resolved      { shasum: '4fbdac132559aa8323121e540779c0a012b27e66',
2827 silly install resolved        tarball: 'http://registry.npmjs.org/http-signature/-/http-signature-0.10.1.tgz' },
2827 silly install resolved     directories: {},
2827 silly install resolved     readme: 'ERROR: No README data found!' },
2827 silly install resolved   { name: 'stringstream',
2827 silly install resolved     version: '0.0.4',
2827 silly install resolved     description: 'Encode and decode streams into string streams',
2827 silly install resolved     author:
2827 silly install resolved      { name: 'Michael Hart',
2827 silly install resolved        email: 'michael.hart.au@gmail.com',
2827 silly install resolved        url: 'http://github.com/mhart' },
2827 silly install resolved     main: 'stringstream.js',
2827 silly install resolved     keywords: [ 'string', 'stream', 'base64', 'gzip' ],
2827 silly install resolved     repository:
2827 silly install resolved      { type: 'git',
2827 silly install resolved        url: 'https://github.com/mhart/StringStream.git' },
2827 silly install resolved     license: 'MIT',
2827 silly install resolved     readme: '# Decode streams into strings The Right Way(tm)\n\n```javascript\nvar fs   = require(\'fs\')\nvar zlib = require(\'zlib\')\nvar strs = require(\'stringstream\')\n\nvar utf8Stream = fs.createReadStream(\'massiveLogFile.gz\')\n  .pipe(zlib.createGunzip())\n  .pipe(strs(\'utf8\'))\n```\n\nNo need to deal with `setEncoding()` weirdness, just compose streams\nlike they were supposed to be!\n\nHandles input and output encoding:\n\n```javascript\n// Stream from utf8 to hex to base64... Why not, ay.\nvar hex64Stream = fs.createReadStream(\'myFile\')\n  .pipe(strs(\'utf8\', \'hex\'))\n  .pipe(strs(\'hex\', \'base64\'))\n```\n\nAlso deals with `base64` output correctly by aligning each emitted data\nchunk so that there are no dangling `=` characters:\n\n```javascript\nvar stream = fs.createReadStream(\'myFile\').pipe(strs(\'base64\'))\n\nvar base64Str = \'\'\n\nstream.on(\'data\', function(data) { base64Str += data })\nstream.on(\'end\', function() {\n  console.log(\'My base64 encoded file is: \' + base64Str) // Wouldn\'t work with setEncoding()\n  console.log(\'Original file is: \' + new Buffer(base64Str, \'base64\'))\n})\n```\n',
2827 silly install resolved     readmeFilename: 'README.md',
2827 silly install resolved     _id: 'stringstream@0.0.4',
2827 silly install resolved     dist:
2827 silly install resolved      { shasum: '0f0e3423f942960b5692ac324a57dd093bc41a92',
2827 silly install resolved        tarball: 'http://registry.npmjs.org/stringstream/-/stringstream-0.0.4.tgz' },
2827 silly install resolved     _npmVersion: '1.2.0',
2827 silly install resolved     _npmUser: { name: 'hichaelmart', email: 'michael.hart.au@gmail.com' },
2827 silly install resolved     maintainers: [ [Object] ],
2827 silly install resolved     directories: {},
2827 silly install resolved     _shasum: '0f0e3423f942960b5692ac324a57dd093bc41a92',
2827 silly install resolved     _resolved: 'https://registry.npmjs.org/stringstream/-/stringstream-0.0.4.tgz',
2827 silly install resolved     _from: 'stringstream@>=0.0.4 <0.1.0',
2827 silly install resolved     bugs: { url: 'https://github.com/mhart/StringStream/issues' },
2827 silly install resolved     homepage: 'https://github.com/mhart/StringStream' },
2827 silly install resolved   { author:
2827 silly install resolved      { name: 'Mikeal Rogers',
2827 silly install resolved        email: 'mikeal.rogers@gmail.com',
2827 silly install resolved        url: 'http://www.futurealoof.com' },
2827 silly install resolved     name: 'aws-sign2',
2827 silly install resolved     description: 'AWS signing. Originally pulled from LearnBoost/knox, maintained as vendor in request, now a standalone module.',
2827 silly install resolved     version: '0.5.0',
2827 silly install resolved     repository: { url: 'https://github.com/mikeal/aws-sign' },
2827 silly install resolved     main: 'index.js',
2827 silly install resolved     dependencies: {},
2827 silly install resolved     devDependencies: {},
2827 silly install resolved     optionalDependencies: {},
2827 silly install resolved     engines: { node: '*' },
2827 silly install resolved     readme: 'aws-sign\n========\n\nAWS signing. Originally pulled from LearnBoost/knox, maintained as vendor in request, now a standalone module.\n',
2827 silly install resolved     readmeFilename: 'README.md',
2827 silly install resolved     bugs: { url: 'https://github.com/mikeal/aws-sign/issues' },
2827 silly install resolved     _id: 'aws-sign2@0.5.0',
2827 silly install resolved     dist:
2827 silly install resolved      { shasum: 'c57103f7a17fc037f02d7c2e64b602ea223f7d63',
2827 silly install resolved        tarball: 'http://registry.npmjs.org/aws-sign2/-/aws-sign2-0.5.0.tgz' },
2827 silly install resolved     _from: 'aws-sign2@>=0.5.0 <0.6.0',
2827 silly install resolved     _npmVersion: '1.3.2',
2827 silly install resolved     _npmUser: { name: 'mikeal', email: 'mikeal.rogers@gmail.com' },
2827 silly install resolved     maintainers: [ [Object] ],
2827 silly install resolved     directories: {},
2827 silly install resolved     _shasum: 'c57103f7a17fc037f02d7c2e64b602ea223f7d63',
2827 silly install resolved     _resolved: 'https://registry.npmjs.org/aws-sign2/-/aws-sign2-0.5.0.tgz',
2827 silly install resolved     homepage: 'https://github.com/mikeal/aws-sign' },
2827 silly install resolved   { name: 'node-uuid',
2827 silly install resolved     description: 'Rigorous implementation of RFC4122 (v1 and v4) UUIDs.',
2827 silly install resolved     url: 'http://github.com/broofa/node-uuid',
2827 silly install resolved     keywords: [ 'uuid', 'guid', 'rfc4122' ],
2827 silly install resolved     author: { name: 'Robert Kieffer', email: 'robert@broofa.com' },
2827 silly install resolved     contributors: [ [Object] ],
2827 silly install resolved     bin: { uuid: './bin/uuid' },
2827 silly install resolved     scripts: { test: 'node test/test.js' },
2827 silly install resolved     lib: '.',
2827 silly install resolved     main: './uuid.js',
2827 silly install resolved     repository: { type: 'git', url: 'https://github.com/broofa/node-uuid.git' },
2827 silly install resolved     version: '1.4.3',
2827 silly install resolved     licenses: [ [Object] ],
2827 silly install resolved     gitHead: '886463c660a095dfebfa69603921a8d156fdb12c',
2827 silly install resolved     bugs: { url: 'https://github.com/broofa/node-uuid/issues' },
2827 silly install resolved     homepage: 'https://github.com/broofa/node-uuid',
2827 silly install resolved     _id: 'node-uuid@1.4.3',
2827 silly install resolved     _shasum: '319bb7a56e7cb63f00b5c0cd7851cd4b4ddf1df9',
2827 silly install resolved     _from: 'node-uuid@>=1.4.0 <1.5.0',
2827 silly install resolved     _npmVersion: '1.4.28',
2827 silly install resolved     _npmUser: { name: 'broofa', email: 'robert@broofa.com' },
2827 silly install resolved     maintainers: [ [Object] ],
2827 silly install resolved     dist:
2827 silly install resolved      { shasum: '319bb7a56e7cb63f00b5c0cd7851cd4b4ddf1df9',
2827 silly install resolved        tarball: 'http://registry.npmjs.org/node-uuid/-/node-uuid-1.4.3.tgz' },
2827 silly install resolved     directories: {},
2827 silly install resolved     _resolved: 'https://registry.npmjs.org/node-uuid/-/node-uuid-1.4.3.tgz',
2827 silly install resolved     readme: 'ERROR: No README data found!' },
2827 silly install resolved   { name: 'bl',
2827 silly install resolved     version: '0.9.4',
2827 silly install resolved     description: 'Buffer List: collect buffers and access with a standard readable Buffer interface, streamable too!',
2827 silly install resolved     main: 'bl.js',
2827 silly install resolved     scripts:
2827 silly install resolved      { test: 'node test/test.js | faucet',
2827 silly install resolved        'test-local': 'brtapsauce-local test/basic-test.js' },
2827 silly install resolved     repository: { type: 'git', url: 'https://github.com/rvagg/bl.git' },
2827 silly install resolved     homepage: 'https://github.com/rvagg/bl',
2827 silly install resolved     authors:
2827 silly install resolved      [ 'Rod Vagg <rod@vagg.org> (https://github.com/rvagg)',
2827 silly install resolved        'Matteo Collina <matteo.collina@gmail.com> (https://github.com/mcollina)',
2827 silly install resolved        'Jarett Cruger <jcrugzz@gmail.com> (https://github.com/jcrugzz)' ],
2827 silly install resolved     keywords: [ 'buffer', 'buffers', 'stream', 'awesomesauce' ],
2827 silly install resolved     license: 'MIT',
2827 silly install resolved     dependencies: { 'readable-stream': '~1.0.26' },
2827 silly install resolved     devDependencies:
2827 silly install resolved      { tape: '~2.12.3',
2827 silly install resolved        hash_file: '~0.1.1',
2827 silly install resolved        faucet: '~0.0.1',
2827 silly install resolved        brtapsauce: '~0.3.0' },
2827 silly install resolved     gitHead: 'e7f90703c5f90ca26f60455ea6ad0b6be4a9feee',
2827 silly install resolved     bugs: { url: 'https://github.com/rvagg/bl/issues' },
2827 silly install resolved     _id: 'bl@0.9.4',
2827 silly install resolved     _shasum: '4702ddf72fbe0ecd82787c00c113aea1935ad0e7',
2827 silly install resolved     _from: 'bl@>=0.9.0 <0.10.0',
2827 silly install resolved     _npmVersion: '2.1.18',
2827 silly install resolved     _nodeVersion: '1.0.3',
2827 silly install resolved     _npmUser: { name: 'rvagg', email: 'rod@vagg.org' },
2827 silly install resolved     maintainers: [ [Object] ],
2827 silly install resolved     dist:
2827 silly install resolved      { shasum: '4702ddf72fbe0ecd82787c00c113aea1935ad0e7',
2827 silly install resolved        tarball: 'http://registry.npmjs.org/bl/-/bl-0.9.4.tgz' },
2827 silly install resolved     directories: {},
2827 silly install resolved     _resolved: 'https://registry.npmjs.org/bl/-/bl-0.9.4.tgz',
2827 silly install resolved     readme: 'ERROR: No README data found!' },
2827 silly install resolved   { name: 'json-stringify-safe',
2827 silly install resolved     version: '5.0.1',
2827 silly install resolved     description: 'Like JSON.stringify, but doesn\'t blow up on circular refs.',
2827 silly install resolved     keywords: [ 'json', 'stringify', 'circular', 'safe' ],
2827 silly install resolved     homepage: 'https://github.com/isaacs/json-stringify-safe',
2827 silly install resolved     bugs: { url: 'https://github.com/isaacs/json-stringify-safe/issues' },
2827 silly install resolved     author:
2827 silly install resolved      { name: 'Isaac Z. Schlueter',
2827 silly install resolved        email: 'i@izs.me',
2827 silly install resolved        url: 'http://blog.izs.me' },
2827 silly install resolved     contributors: [ [Object] ],
2827 silly install resolved     license: 'ISC',
2827 silly install resolved     repository:
2827 silly install resolved      { type: 'git',
2827 silly install resolved        url: 'git://github.com/isaacs/json-stringify-safe.git' },
2827 silly install resolved     main: 'stringify.js',
2827 silly install resolved     scripts: { test: 'node test.js' },
2827 silly install resolved     devDependencies:
2827 silly install resolved      { mocha: '>= 2.1.0 < 3',
2827 silly install resolved        must: '>= 0.12 < 0.13',
2827 silly install resolved        sinon: '>= 1.12.2 < 2' },
2827 silly install resolved     gitHead: '3890dceab3ad14f8701e38ca74f38276abc76de5',
2827 silly install resolved     _id: 'json-stringify-safe@5.0.1',
2827 silly install resolved     _shasum: '1296a2d58fd45f19a0f6ce01d65701e2c735b6eb',
2827 silly install resolved     _from: 'json-stringify-safe@>=5.0.0 <5.1.0',
2827 silly install resolved     _npmVersion: '2.10.0',
2827 silly install resolved     _nodeVersion: '2.0.1',
2827 silly install resolved     _npmUser: { name: 'isaacs', email: 'isaacs@npmjs.com' },
2827 silly install resolved     dist:
2827 silly install resolved      { shasum: '1296a2d58fd45f19a0f6ce01d65701e2c735b6eb',
2827 silly install resolved        tarball: 'http://registry.npmjs.org/json-stringify-safe/-/json-stringify-safe-5.0.1.tgz' },
2827 silly install resolved     maintainers: [ [Object], [Object] ],
2827 silly install resolved     directories: {},
2827 silly install resolved     _resolved: 'https://registry.npmjs.org/json-stringify-safe/-/json-stringify-safe-5.0.1.tgz' },
2827 silly install resolved   { name: 'caseless',
2827 silly install resolved     version: '0.6.0',
2827 silly install resolved     description: 'Caseless object set/get/has, very useful when working with HTTP headers.',
2827 silly install resolved     main: 'index.js',
2827 silly install resolved     scripts: { test: 'node test.js' },
2827 silly install resolved     repository: { type: 'git', url: 'https://github.com/mikeal/caseless' },
2827 silly install resolved     keywords: [ 'headers', 'http', 'caseless' ],
2827 silly install resolved     test: 'node test.js',
2827 silly install resolved     author: { name: 'Mikeal Rogers', email: 'mikeal.rogers@gmail.com' },
2827 silly install resolved     license: 'BSD',
2827 silly install resolved     bugs: { url: 'https://github.com/mikeal/caseless/issues' },
2827 silly install resolved     devDependencies: { tape: '^2.10.2' },
2827 silly install resolved     homepage: 'https://github.com/mikeal/caseless',
2827 silly install resolved     _id: 'caseless@0.6.0',
2827 silly install resolved     _shasum: '8167c1ab8397fb5bb95f96d28e5a81c50f247ac4',
2827 silly install resolved     _from: 'caseless@>=0.6.0 <0.7.0',
2827 silly install resolved     _npmVersion: '1.4.9',
2827 silly install resolved     _npmUser: { name: 'mikeal', email: 'mikeal.rogers@gmail.com' },
2827 silly install resolved     maintainers: [ [Object] ],
2827 silly install resolved     dist:
2827 silly install resolved      { shasum: '8167c1ab8397fb5bb95f96d28e5a81c50f247ac4',
2827 silly install resolved        tarball: 'http://registry.npmjs.org/caseless/-/caseless-0.6.0.tgz' },
2827 silly install resolved     directories: {},
2827 silly install resolved     _resolved: 'https://registry.npmjs.org/caseless/-/caseless-0.6.0.tgz' },
2827 silly install resolved   { name: 'mime-types',
2827 silly install resolved     description: 'The ultimate javascript content-type utility.',
2827 silly install resolved     version: '1.0.2',
2827 silly install resolved     author:
2827 silly install resolved      { name: 'Jonathan Ong',
2827 silly install resolved        email: 'me@jongleberry.com',
2827 silly install resolved        url: 'http://jongleberry.com' },
2827 silly install resolved     contributors: [ [Object] ],
2827 silly install resolved     repository: { type: 'git', url: 'https://github.com/expressjs/mime-types' },
2827 silly install resolved     license: 'MIT',
2827 silly install resolved     main: 'lib',
2827 silly install resolved     devDependencies: { co: '3', cogent: '0', mocha: '1', should: '3' },
2827 silly install resolved     engines: { node: '>= 0.8.0' },
2827 silly install resolved     scripts: { test: 'make test' },
2827 silly install resolved     gitHead: 'e82b23836eb42003b8346fb31769da2fb7eb54e8',
2827 silly install resolved     bugs: { url: 'https://github.com/expressjs/mime-types/issues' },
2827 silly install resolved     homepage: 'https://github.com/expressjs/mime-types',
2827 silly install resolved     _id: 'mime-types@1.0.2',
2827 silly install resolved     _shasum: '995ae1392ab8affcbfcb2641dd054e943c0d5dce',
2827 silly install resolved     _from: 'mime-types@>=1.0.1 <1.1.0',
2827 silly install resolved     _npmVersion: '1.4.21',
2827 silly install resolved     _npmUser: { name: 'dougwilson', email: 'doug@somethingdoug.com' },
2827 silly install resolved     maintainers: [ [Object], [Object], [Object] ],
2827 silly install resolved     dist:
2827 silly install resolved      { shasum: '995ae1392ab8affcbfcb2641dd054e943c0d5dce',
2827 silly install resolved        tarball: 'http://registry.npmjs.org/mime-types/-/mime-types-1.0.2.tgz' },
2827 silly install resolved     directories: {},
2827 silly install resolved     _resolved: 'https://registry.npmjs.org/mime-types/-/mime-types-1.0.2.tgz' },
2827 silly install resolved   { name: 'qs',
2827 silly install resolved     version: '1.2.2',
2827 silly install resolved     description: 'A querystring parser that supports nesting and arrays, with a depth limit',
2827 silly install resolved     homepage: 'https://github.com/hapijs/qs',
2827 silly install resolved     main: 'index.js',
2827 silly install resolved     dependencies: {},
2827 silly install resolved     devDependencies: { lab: '3.x.x' },
2827 silly install resolved     scripts: { test: 'make test-cov' },
2827 silly install resolved     repository: { type: 'git', url: 'https://github.com/hapijs/qs.git' },
2827 silly install resolved     keywords: [ 'querystring', 'qs' ],
2827 silly install resolved     author: { name: 'Nathan LaFreniere', email: 'quitlahok@gmail.com' },
2827 silly install resolved     licenses: [ [Object] ],
2827 silly install resolved     gitHead: 'bd9455fea88d1c51a80dbf57ef0f99b4e553177d',
2827 silly install resolved     bugs: { url: 'https://github.com/hapijs/qs/issues' },
2827 silly install resolved     _id: 'qs@1.2.2',
2827 silly install resolved     _shasum: '19b57ff24dc2a99ce1f8bdf6afcda59f8ef61f88',
2827 silly install resolved     _from: 'qs@>=1.2.0 <1.3.0',
2827 silly install resolved     _npmVersion: '1.4.21',
2827 silly install resolved     _npmUser: { name: 'hueniverse', email: 'eran@hueniverse.com' },
2827 silly install resolved     maintainers: [ [Object], [Object] ],
2827 silly install resolved     dist:
2827 silly install resolved      { shasum: '19b57ff24dc2a99ce1f8bdf6afcda59f8ef61f88',
2827 silly install resolved        tarball: 'http://registry.npmjs.org/qs/-/qs-1.2.2.tgz' },
2827 silly install resolved     directories: {},
2827 silly install resolved     _resolved: 'https://registry.npmjs.org/qs/-/qs-1.2.2.tgz' },
2827 silly install resolved   { author:
2827 silly install resolved      { name: 'Mikeal Rogers',
2827 silly install resolved        email: 'mikeal.rogers@gmail.com',
2827 silly install resolved        url: 'http://www.futurealoof.com' },
2827 silly install resolved     name: 'oauth-sign',
2827 silly install resolved     description: 'OAuth 1 signing. Formerly a vendor lib in mikeal/request, now a standalone module.',
2827 silly install resolved     version: '0.4.0',
2827 silly install resolved     repository: { url: 'https://github.com/mikeal/oauth-sign' },
2827 silly install resolved     main: 'index.js',
2827 silly install resolved     dependencies: {},
2827 silly install resolved     devDependencies: {},
2827 silly install resolved     optionalDependencies: {},
2827 silly install resolved     engines: { node: '*' },
2827 silly install resolved     scripts: { test: 'node test.js' },
2827 silly install resolved     bugs: { url: 'https://github.com/mikeal/oauth-sign/issues' },
2827 silly install resolved     _id: 'oauth-sign@0.4.0',
2827 silly install resolved     dist:
2827 silly install resolved      { shasum: 'f22956f31ea7151a821e5f2fb32c113cad8b9f69',
2827 silly install resolved        tarball: 'http://registry.npmjs.org/oauth-sign/-/oauth-sign-0.4.0.tgz' },
2827 silly install resolved     _from: 'oauth-sign@>=0.4.0 <0.5.0',
2827 silly install resolved     _npmVersion: '1.3.2',
2827 silly install resolved     _npmUser: { name: 'mikeal', email: 'mikeal.rogers@gmail.com' },
2827 silly install resolved     maintainers: [ [Object] ],
2827 silly install resolved     directories: {},
2827 silly install resolved     _shasum: 'f22956f31ea7151a821e5f2fb32c113cad8b9f69',
2827 silly install resolved     _resolved: 'https://registry.npmjs.org/oauth-sign/-/oauth-sign-0.4.0.tgz' },
2827 silly install resolved   { name: 'hawk',
2827 silly install resolved     description: 'HTTP Hawk Authentication Scheme',
2827 silly install resolved     version: '1.1.1',
2827 silly install resolved     author:
2827 silly install resolved      { name: 'Eran Hammer',
2827 silly install resolved        email: 'eran@hueniverse.com',
2827 silly install resolved        url: 'http://hueniverse.com' },
2827 silly install resolved     contributors: [],
2827 silly install resolved     repository: { type: 'git', url: 'git://github.com/hueniverse/hawk' },
2827 silly install resolved     main: 'index',
2827 silly install resolved     keywords: [ 'http', 'authentication', 'scheme', 'hawk' ],
2827 silly install resolved     engines: { node: '>=0.8.0' },
2827 silly install resolved     dependencies:
2827 silly install resolved      { hoek: '0.9.x',
2827 silly install resolved        boom: '0.4.x',
2827 silly install resolved        cryptiles: '0.2.x',
2827 silly install resolved        sntp: '0.2.x' },
2827 silly install resolved     devDependencies:
2827 silly install resolved      { lab: '0.1.x',
2827 silly install resolved        'complexity-report': '0.x.x',
2827 silly install resolved        localStorage: '1.0.x' },
2827 silly install resolved     scripts: { test: 'make test-cov' },
2827 silly install resolved     licenses: [ [Object] ],
2827 silly install resolved     bugs: { url: 'https://github.com/hueniverse/hawk/issues' },
2827 silly install resolved     _id: 'hawk@1.1.1',
2827 silly install resolved     dist:
2827 silly install resolved      { shasum: '87cd491f9b46e4e2aeaca335416766885d2d1ed9',
2827 silly install resolved        tarball: 'http://registry.npmjs.org/hawk/-/hawk-1.1.1.tgz' },
2827 silly install resolved     _from: 'hawk@1.1.1',
2827 silly install resolved     _npmVersion: '1.3.8',
2827 silly install resolved     _npmUser: { name: 'hueniverse', email: 'eran@hueniverse.com' },
2827 silly install resolved     maintainers: [ [Object] ],
2827 silly install resolved     directories: {},
2827 silly install resolved     _shasum: '87cd491f9b46e4e2aeaca335416766885d2d1ed9',
2827 silly install resolved     _resolved: 'https://registry.npmjs.org/hawk/-/hawk-1.1.1.tgz' },
2827 silly install resolved   { author:
2827 silly install resolved      { name: 'Jeremy Stashewsky',
2827 silly install resolved        email: 'jstashewsky@salesforce.com' },
2827 silly install resolved     license: 'BSD-3-Clause',
2827 silly install resolved     name: 'tough-cookie',
2827 silly install resolved     description: 'RFC6265 Cookies and Cookie Jar for node.js',
2827 silly install resolved     keywords:
2827 silly install resolved      [ 'HTTP',
2827 silly install resolved        'cookie',
2827 silly install resolved        'cookies',
2827 silly install resolved        'set-cookie',
2827 silly install resolved        'cookiejar',
2827 silly install resolved        'jar',
2827 silly install resolved        'RFC6265',
2827 silly install resolved        'RFC2965' ],
2827 silly install resolved     version: '1.2.0',
2827 silly install resolved     homepage: 'https://github.com/SalesforceEng/tough-cookie',
2827 silly install resolved     repository:
2827 silly install resolved      { type: 'git',
2827 silly install resolved        url: 'git://github.com/SalesforceEng/tough-cookie.git' },
2827 silly install resolved     bugs: { url: 'https://github.com/SalesforceEng/tough-cookie/issues' },
2827 silly install resolved     main: './lib/cookie',
2827 silly install resolved     scripts: { test: 'vows test/*_test.js' },
2827 silly install resolved     engines: { node: '>=0.10.0' },
2827 silly install resolved     devDependencies: { vows: '0.7.0', async: '>=0.1.12' },
2827 silly install resolved     gitHead: '74e59de50b719bb9a1b01c8c9db57fa31401ed1a',
2827 silly install resolved     _id: 'tough-cookie@1.2.0',
2827 silly install resolved     _shasum: '9b7e9d98e769e80b5aa899d944fe44e02ebf82ad',
2827 silly install resolved     _from: 'tough-cookie@>=0.12.0',
2827 silly install resolved     _npmVersion: '2.7.4',
2827 silly install resolved     _nodeVersion: '0.12.2',
2827 silly install resolved     _npmUser: { name: 'jstash', email: 'jstash@gmail.com' },
2827 silly install resolved     dist:
2827 silly install resolved      { shasum: '9b7e9d98e769e80b5aa899d944fe44e02ebf82ad',
2827 silly install resolved        tarball: 'http://registry.npmjs.org/tough-cookie/-/tough-cookie-1.2.0.tgz' },
2827 silly install resolved     maintainers: [ [Object], [Object] ],
2827 silly install resolved     directories: {},
2827 silly install resolved     _resolved: 'https://registry.npmjs.org/tough-cookie/-/tough-cookie-1.2.0.tgz' } ]
2828 info install forever-agent@0.5.2 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
2829 info install tunnel-agent@0.4.0 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
2830 info install form-data@0.1.4 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
2831 info install http-signature@0.10.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
2832 info install stringstream@0.0.4 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
2833 info install aws-sign2@0.5.0 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
2834 info install node-uuid@1.4.3 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
2835 info install bl@0.9.4 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
2836 info install json-stringify-safe@5.0.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
2837 info install caseless@0.6.0 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
2838 info install mime-types@1.0.2 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
2839 info install qs@1.2.2 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
2840 info install oauth-sign@0.4.0 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
2841 info install hawk@1.1.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
2842 info install tough-cookie@1.2.0 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
2843 info installOne forever-agent@0.5.2
2844 verbose installOne of forever-agent to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request not in flight; installing
2845 info installOne tunnel-agent@0.4.0
2846 verbose installOne of tunnel-agent to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request not in flight; installing
2847 info installOne form-data@0.1.4
2848 verbose installOne of form-data to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request not in flight; installing
2849 info installOne http-signature@0.10.1
2850 verbose installOne of http-signature to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request not in flight; installing
2851 info installOne stringstream@0.0.4
2852 verbose installOne of stringstream to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request not in flight; installing
2853 info installOne aws-sign2@0.5.0
2854 verbose installOne of aws-sign2 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request not in flight; installing
2855 info installOne node-uuid@1.4.3
2856 verbose installOne of node-uuid to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request not in flight; installing
2857 info installOne bl@0.9.4
2858 verbose installOne of bl to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request not in flight; installing
2859 info installOne json-stringify-safe@5.0.1
2860 verbose installOne of json-stringify-safe to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request not in flight; installing
2861 info installOne caseless@0.6.0
2862 verbose installOne of caseless to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request not in flight; installing
2863 info installOne mime-types@1.0.2
2864 verbose installOne of mime-types to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request not in flight; installing
2865 info installOne qs@1.2.2
2866 verbose installOne of qs to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request not in flight; installing
2867 info installOne oauth-sign@0.4.0
2868 verbose installOne of oauth-sign to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request not in flight; installing
2869 info installOne hawk@1.1.1
2870 verbose installOne of hawk to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request not in flight; installing
2871 info installOne tough-cookie@1.2.0
2872 verbose installOne of tough-cookie to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request not in flight; installing
2873 silly prepareForInstallMany adding wrappy@1 from once dependencies
2874 info preinstall inherits@2.0.1
2875 info preinstall uid-number@0.0.5
2876 silly cache add args [ 'wrappy@1', null ]
2877 verbose cache add spec wrappy@1
2878 silly cache add parsed spec { raw: 'wrappy@1',
2878 silly cache add   scope: null,
2878 silly cache add   name: 'wrappy',
2878 silly cache add   rawSpec: '1',
2878 silly cache add   spec: '>=1.0.0 <2.0.0',
2878 silly cache add   type: 'range' }
2879 verbose addNamed wrappy@>=1.0.0 <2.0.0
2880 silly addNamed semver.valid null
2881 silly addNamed semver.validRange >=1.0.0 <2.0.0
2882 silly addNameRange { name: 'wrappy', range: '>=1.0.0 <2.0.0', hasData: false }
2883 silly mapToRegistry name wrappy
2884 silly mapToRegistry using default registry
2885 silly mapToRegistry registry https://registry.npmjs.org/
2886 silly mapToRegistry uri https://registry.npmjs.org/wrappy
2887 verbose addNameRange registry:https://registry.npmjs.org/wrappy not in flight; fetching
2888 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\tunnel-agent-4708cfd32726e219.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tunnel-agent
2889 silly gunzTarPerm extractEntry test/opts_fs.js
2890 silly gunzTarPerm modified mode [ 'test/opts_fs.js', 420, 438 ]
2891 silly gunzTarPerm extractEntry test/rel.js
2892 silly gunzTarPerm modified mode [ 'test/rel.js', 420, 438 ]
2893 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\forever-agent-328a458d8451caa5.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\forever-agent
2894 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\http-signature-21739983ac0f1695.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature
2895 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\stringstream-1d1caebe45f0f11f.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\stringstream
2896 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\node-uuid-f3e533edb0aa96ac.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\node-uuid
2897 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\form-data-0e0682c7b9267ab0.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data
2898 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\bl-5eca2022035ba59b.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl
2899 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\aws-sign2-e69eee5dc7b4984b.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\aws-sign2
2900 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\caseless-29f8bb6bb10f2855.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\caseless
2901 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\json-stringify-safe-119739939a232fe5.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\json-stringify-safe
2902 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\qs-f353e8be2195f271.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\qs
2903 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\hawk-c0f0512c60efa5b8.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk
2904 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\oauth-sign-403d3a2d291281aa.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\oauth-sign
2905 silly install write writing tunnel-agent 0.4.0 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tunnel-agent
2906 silly cache addNamed cb tunnel-agent@0.4.0
2907 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tunnel-agent
2908 silly install write writing forever-agent 0.5.2 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\forever-agent
2909 silly cache addNamed cb forever-agent@0.5.2
2910 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\forever-agent
2911 silly install write writing http-signature 0.10.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature
2912 silly cache addNamed cb http-signature@0.10.1
2913 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature
2914 silly install write writing stringstream 0.0.4 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\stringstream
2915 silly cache addNamed cb stringstream@0.0.4
2916 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\stringstream
2917 silly install write writing node-uuid 1.4.3 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\node-uuid
2918 silly cache addNamed cb node-uuid@1.4.3
2919 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\node-uuid
2920 silly install write writing bl 0.9.4 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl
2921 silly cache addNamed cb bl@0.9.4
2922 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl
2923 silly install write writing form-data 0.1.4 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data
2924 silly cache addNamed cb form-data@0.1.4
2925 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data
2926 silly install write writing aws-sign2 0.5.0 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\aws-sign2
2927 silly cache addNamed cb aws-sign2@0.5.0
2928 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\aws-sign2
2929 silly install write writing caseless 0.6.0 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\caseless
2930 silly install write writing json-stringify-safe 5.0.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\json-stringify-safe
2931 silly install write writing qs 1.2.2 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\qs
2932 silly install write writing hawk 1.1.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk
2933 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\tough-cookie-420ad5de89a820a9.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tough-cookie
2934 silly install write writing oauth-sign 0.4.0 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\oauth-sign
2935 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\mime-types-806b756966159eb8.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\mime-types
2936 silly install resolved []
2937 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\inherits
2938 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\inherits
2939 verbose linkStuff [ false,
2939 verbose linkStuff   false,
2939 verbose linkStuff   false,
2939 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules' ]
2940 info linkStuff inherits@2.0.1
2941 silly install write writing tough-cookie 1.2.0 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tough-cookie
2942 silly install resolved []
2943 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\uid-number
2944 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\uid-number
2945 verbose linkStuff [ false,
2945 verbose linkStuff   false,
2945 verbose linkStuff   false,
2945 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules' ]
2946 info linkStuff uid-number@0.0.5
2947 silly install write writing mime-types 1.0.2 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\mime-types
2948 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tunnel-agent
2949 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\forever-agent
2950 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature
2951 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\stringstream
2952 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\node-uuid
2953 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl
2954 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data
2955 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\aws-sign2
2956 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\tunnel-agent\0.4.0\package.tgz
2957 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tunnel-agent
2958 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tunnel-agent
2959 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\forever-agent\0.5.2\package.tgz
2960 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\forever-agent
2961 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\forever-agent
2962 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\http-signature\0.10.1\package.tgz
2963 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature
2964 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature
2965 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\stringstream\0.0.4\package.tgz
2966 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\stringstream
2967 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\stringstream
2968 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\node-uuid\1.4.3\package.tgz
2969 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\node-uuid
2970 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\node-uuid
2971 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\bl\0.9.4\package.tgz
2972 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl
2973 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl
2974 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\form-data\0.1.4\package.tgz
2975 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data
2976 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data
2977 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\aws-sign2\0.5.0\package.tgz
2978 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\aws-sign2
2979 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\aws-sign2
2980 verbose linkBins inherits@2.0.1
2981 verbose linkMans inherits@2.0.1
2982 verbose rebuildBundles inherits@2.0.1
2983 verbose linkBins uid-number@0.0.5
2984 verbose linkMans uid-number@0.0.5
2985 verbose rebuildBundles uid-number@0.0.5
2986 silly gunzTarPerm modes [ '777', '666' ]
2987 verbose request uri https://registry.npmjs.org/wrappy
2988 verbose request no auth needed
2989 info attempt registry request try #1 at 21:51:42
2990 verbose etag "BOZ8BM06UJZ9H42VL048PBQMV"
2991 http request GET https://registry.npmjs.org/wrappy
2992 silly gunzTarPerm modes [ '777', '666' ]
2993 silly gunzTarPerm modes [ '777', '666' ]
2994 silly gunzTarPerm modes [ '777', '666' ]
2995 silly gunzTarPerm modes [ '777', '666' ]
2996 silly gunzTarPerm modes [ '777', '666' ]
2997 silly gunzTarPerm modes [ '777', '666' ]
2998 silly gunzTarPerm modes [ '777', '666' ]
2999 info install inherits@2.0.1
3000 info install uid-number@0.0.5
3001 silly cache addNamed cb caseless@0.6.0
3002 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\caseless
3003 silly cache addNamed cb json-stringify-safe@5.0.1
3004 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\json-stringify-safe
3005 silly cache addNamed cb qs@1.2.2
3006 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\qs
3007 silly cache addNamed cb hawk@1.1.1
3008 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk
3009 silly cache addNamed cb oauth-sign@0.4.0
3010 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\oauth-sign
3011 info postinstall inherits@2.0.1
3012 silly cache addNamed cb tough-cookie@1.2.0
3013 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tough-cookie
3014 info postinstall uid-number@0.0.5
3015 silly cache addNamed cb mime-types@1.0.2
3016 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\mime-types
3017 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\caseless
3018 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\json-stringify-safe
3019 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\qs
3020 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk
3021 silly gunzTarPerm extractEntry test/ignore-unfound-file.js
3022 silly gunzTarPerm modified mode [ 'test/ignore-unfound-file.js', 420, 438 ]
3023 silly gunzTarPerm extractEntry test/ini.js
3024 silly gunzTarPerm modified mode [ 'test/ini.js', 420, 438 ]
3025 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\oauth-sign
3026 silly gunzTarPerm extractEntry test/return.js
3027 silly gunzTarPerm modified mode [ 'test/return.js', 420, 438 ]
3028 silly gunzTarPerm extractEntry test/return_sync.js
3029 silly gunzTarPerm modified mode [ 'test/return_sync.js', 420, 438 ]
3030 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\caseless\0.6.0\package.tgz
3031 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\caseless
3032 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\caseless
3033 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\json-stringify-safe\5.0.1\package.tgz
3034 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\json-stringify-safe
3035 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\json-stringify-safe
3036 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\qs\1.2.2\package.tgz
3037 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\qs
3038 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\qs
3039 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\hawk\1.1.1\package.tgz
3040 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk
3041 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk
3042 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tough-cookie
3043 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\oauth-sign\0.4.0\package.tgz
3044 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\oauth-sign
3045 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\oauth-sign
3046 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\mime-types
3047 silly gunzTarPerm extractEntry package.json
3048 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3049 silly gunzTarPerm modes [ '777', '666' ]
3050 silly gunzTarPerm modes [ '777', '666' ]
3051 silly gunzTarPerm modes [ '777', '666' ]
3052 silly gunzTarPerm modes [ '777', '666' ]
3053 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\tough-cookie\1.2.0\package.tgz
3054 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tough-cookie
3055 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tough-cookie
3056 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\inherits-95683f2a30610843.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\inherits
3057 silly gunzTarPerm modes [ '777', '666' ]
3058 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\mime-types\1.0.2\package.tgz
3059 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\mime-types
3060 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\mime-types
3061 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\uid-number-a8e8ebe5dbe7a96e.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\uid-number
3062 silly gunzTarPerm extractEntry package.json
3063 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3064 silly gunzTarPerm extractEntry package.json
3065 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3066 silly gunzTarPerm extractEntry package.json
3067 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3068 silly gunzTarPerm extractEntry package.json
3069 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3070 silly gunzTarPerm extractEntry package.json
3071 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3072 silly gunzTarPerm modes [ '777', '666' ]
3073 silly gunzTarPerm modes [ '777', '666' ]
3074 silly gunzTarPerm extractEntry package.json
3075 silly gunzTarPerm modified mode [ 'package.json', 436, 438 ]
3076 silly gunzTarPerm extractEntry package.json
3077 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3078 silly gunzTarPerm extractEntry README.md
3079 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3080 silly gunzTarPerm extractEntry LICENSE
3081 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
3082 silly gunzTarPerm extractEntry README.md
3083 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3084 silly gunzTarPerm extractEntry LICENSE
3085 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
3086 silly gunzTarPerm extractEntry .npmignore
3087 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
3088 silly gunzTarPerm extractEntry README.md
3089 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3090 silly gunzTarPerm extractEntry .npmignore
3091 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
3092 silly gunzTarPerm extractEntry README.md
3093 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3094 silly gunzTarPerm extractEntry .npmignore
3095 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
3096 silly gunzTarPerm extractEntry README.md
3097 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3098 silly gunzTarPerm extractEntry License
3099 silly gunzTarPerm extractEntry Readme.md
3100 silly gunzTarPerm modified mode [ 'Readme.md', 420, 438 ]
3101 silly gunzTarPerm extractEntry package.json
3102 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3103 silly gunzTarPerm extractEntry .npmignore
3104 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
3105 silly gunzTarPerm extractEntry README.md
3106 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3107 silly gunzTarPerm extractEntry README.md
3108 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3109 silly gunzTarPerm extractEntry LICENSE
3110 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
3111 silly gunzTarPerm extractEntry package.json
3112 silly gunzTarPerm modified mode [ 'package.json', 509, 511 ]
3113 silly gunzTarPerm extractEntry package.json
3114 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3115 silly gunzTarPerm extractEntry package.json
3116 silly gunzTarPerm modified mode [ 'package.json', 493, 511 ]
3117 silly gunzTarPerm extractEntry package.json
3118 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3119 silly gunzTarPerm extractEntry test/save.js
3120 silly gunzTarPerm modified mode [ 'test/save.js', 420, 438 ]
3121 silly gunzTarPerm extractEntry test/broken.json
3122 silly gunzTarPerm modified mode [ 'test/broken.json', 420, 438 ]
3123 silly gunzTarPerm extractEntry package.json
3124 silly gunzTarPerm extractEntry package.json
3125 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3126 http 304 https://registry.npmjs.org/minimatch
3127 silly get cb [ 304,
3127 silly get   { date: 'Wed, 03 Jun 2015 13:53:00 GMT',
3127 silly get     via: '1.1 varnish',
3127 silly get     'cache-control': 'max-age=60',
3127 silly get     etag: '"AH31MK4JMKC8MKID8NDI058Y0"',
3127 silly get     age: '3',
3127 silly get     connection: 'keep-alive',
3127 silly get     'x-served-by': 'cache-lax1433-LAX',
3127 silly get     'x-cache': 'HIT',
3127 silly get     'x-cache-hits': '1',
3127 silly get     'x-timer': 'S1433339580.840567,VS0,VE0',
3127 silly get     vary: 'Accept' } ]
3128 verbose etag https://registry.npmjs.org/minimatch from cache
3129 verbose get saving minimatch to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\minimatch\.cache.json
3130 http 304 https://registry.npmjs.org/inflight
3131 silly get cb [ 304,
3131 silly get   { date: 'Wed, 03 Jun 2015 13:53:00 GMT',
3131 silly get     via: '1.1 varnish',
3131 silly get     'cache-control': 'max-age=60',
3131 silly get     etag: '"6TGO37U1FD85W17TCDUWY0F9L"',
3131 silly get     age: '7',
3131 silly get     connection: 'keep-alive',
3131 silly get     'x-served-by': 'cache-lax1426-LAX',
3131 silly get     'x-cache': 'HIT',
3131 silly get     'x-cache-hits': '2',
3131 silly get     'x-timer': 'S1433339580.842006,VS0,VE0',
3131 silly get     vary: 'Accept' } ]
3132 verbose etag https://registry.npmjs.org/inflight from cache
3133 verbose get saving inflight to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\inflight\.cache.json
3134 silly gunzTarPerm extractEntry test/root.js
3135 silly gunzTarPerm modified mode [ 'test/root.js', 420, 438 ]
3136 silly gunzTarPerm extractEntry test/sync.js
3137 silly gunzTarPerm modified mode [ 'test/sync.js', 420, 438 ]
3138 silly gunzTarPerm extractEntry README.md
3139 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3140 silly gunzTarPerm extractEntry index.js
3141 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
3142 silly gunzTarPerm extractEntry .npmignore
3143 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
3144 silly gunzTarPerm extractEntry README.md
3145 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3146 silly gunzTarPerm extractEntry .npmignore
3147 silly gunzTarPerm modified mode [ '.npmignore', 436, 438 ]
3148 silly gunzTarPerm extractEntry README.md
3149 silly gunzTarPerm modified mode [ 'README.md', 509, 511 ]
3150 silly gunzTarPerm extractEntry index.js
3151 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
3152 silly gunzTarPerm extractEntry .jshintrc
3153 silly gunzTarPerm modified mode [ '.jshintrc', 420, 438 ]
3154 silly gunzTarPerm extractEntry .npmignore
3155 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
3156 silly gunzTarPerm extractEntry README.md
3157 silly gunzTarPerm modified mode [ 'README.md', 493, 511 ]
3158 silly gunzTarPerm extractEntry README.md
3159 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3160 silly gunzTarPerm extractEntry LICENSE
3161 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
3162 silly gunzTarPerm extractEntry index.js
3163 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
3164 silly gunzTarPerm extractEntry .npmignore
3165 silly gunzTarPerm extractEntry README.md
3166 silly gunzTarPerm extractEntry .npmignore
3167 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
3168 silly gunzTarPerm extractEntry README.md
3169 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3170 silly gunzTarPerm extractEntry example.js
3171 silly gunzTarPerm modified mode [ 'example.js', 420, 438 ]
3172 silly gunzTarPerm extractEntry stringstream.js
3173 silly gunzTarPerm modified mode [ 'stringstream.js', 420, 438 ]
3174 silly gunzTarPerm extractEntry LICENSE
3175 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
3176 silly gunzTarPerm extractEntry .dir-locals.el
3177 silly gunzTarPerm modified mode [ '.dir-locals.el', 420, 438 ]
3178 silly gunzTarPerm extractEntry uuid.js
3179 silly gunzTarPerm modified mode [ 'uuid.js', 420, 438 ]
3180 silly gunzTarPerm extractEntry benchmark/README.md
3181 silly gunzTarPerm modified mode [ 'benchmark/README.md', 420, 438 ]
3182 silly gunzTarPerm extractEntry benchmark/benchmark.js
3183 silly gunzTarPerm modified mode [ 'benchmark/benchmark.js', 420, 438 ]
3184 silly gunzTarPerm extractEntry benchmark/bench.gnu
3185 silly gunzTarPerm modified mode [ 'benchmark/bench.gnu', 420, 438 ]
3186 silly gunzTarPerm extractEntry benchmark/bench.sh
3187 silly gunzTarPerm modified mode [ 'benchmark/bench.sh', 493, 511 ]
3188 silly gunzTarPerm extractEntry benchmark/benchmark-native.c
3189 silly gunzTarPerm modified mode [ 'benchmark/benchmark-native.c', 420, 438 ]
3190 silly gunzTarPerm extractEntry bin/uuid
3191 silly gunzTarPerm modified mode [ 'bin/uuid', 493, 511 ]
3192 silly gunzTarPerm extractEntry LICENSE.md
3193 silly gunzTarPerm modified mode [ 'LICENSE.md', 420, 438 ]
3194 silly gunzTarPerm extractEntry component.json
3195 silly gunzTarPerm modified mode [ 'component.json', 420, 438 ]
3196 silly gunzTarPerm extractEntry test/compare_v1.js
3197 silly gunzTarPerm modified mode [ 'test/compare_v1.js', 420, 438 ]
3198 silly gunzTarPerm extractEntry test/test.js
3199 silly gunzTarPerm modified mode [ 'test/test.js', 420, 438 ]
3200 silly gunzTarPerm extractEntry test/test.html
3201 silly gunzTarPerm modified mode [ 'test/test.html', 420, 438 ]
3202 silly gunzTarPerm extractEntry bower.json
3203 silly gunzTarPerm modified mode [ 'bower.json', 420, 438 ]
3204 silly gunzTarPerm extractEntry index.js
3205 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
3206 silly gunzTarPerm extractEntry lib/form_data.js
3207 silly gunzTarPerm modified mode [ 'lib/form_data.js', 420, 438 ]
3208 silly gunzTarPerm extractEntry bl.js
3209 silly gunzTarPerm modified mode [ 'bl.js', 436, 438 ]
3210 silly gunzTarPerm extractEntry .jshintrc
3211 silly gunzTarPerm modified mode [ '.jshintrc', 420, 438 ]
3212 silly gunzTarPerm extractEntry .travis.yml
3213 silly gunzTarPerm modified mode [ '.travis.yml', 420, 438 ]
3214 silly gunzTarPerm extractEntry LICENSE.md
3215 silly gunzTarPerm modified mode [ 'LICENSE.md', 420, 438 ]
3216 silly gunzTarPerm extractEntry test/basic-test.js
3217 silly gunzTarPerm modified mode [ 'test/basic-test.js', 420, 438 ]
3218 silly gunzTarPerm extractEntry test/sauce.js
3219 silly gunzTarPerm modified mode [ 'test/sauce.js', 420, 438 ]
3220 silly gunzTarPerm extractEntry test/test.js
3221 silly gunzTarPerm modified mode [ 'test/test.js', 420, 438 ]
3222 silly addNameRange number 2 { name: 'minimatch', range: '>=2.0.1 <3.0.0', hasData: true }
3223 silly addNameRange versions [ 'minimatch',
3223 silly addNameRange   [ '0.0.1',
3223 silly addNameRange     '0.0.2',
3223 silly addNameRange     '0.0.4',
3223 silly addNameRange     '0.0.5',
3223 silly addNameRange     '0.1.1',
3223 silly addNameRange     '0.1.2',
3223 silly addNameRange     '0.1.3',
3223 silly addNameRange     '0.1.4',
3223 silly addNameRange     '0.1.5',
3223 silly addNameRange     '0.2.0',
3223 silly addNameRange     '0.2.2',
3223 silly addNameRange     '0.2.3',
3223 silly addNameRange     '0.2.4',
3223 silly addNameRange     '0.2.5',
3223 silly addNameRange     '0.2.6',
3223 silly addNameRange     '0.2.7',
3223 silly addNameRange     '0.2.8',
3223 silly addNameRange     '0.2.9',
3223 silly addNameRange     '0.2.10',
3223 silly addNameRange     '0.2.11',
3223 silly addNameRange     '0.2.12',
3223 silly addNameRange     '0.2.13',
3223 silly addNameRange     '0.2.14',
3223 silly addNameRange     '0.3.0',
3223 silly addNameRange     '0.4.0',
3223 silly addNameRange     '1.0.0',
3223 silly addNameRange     '2.0.0',
3223 silly addNameRange     '2.0.1',
3223 silly addNameRange     '2.0.2',
3223 silly addNameRange     '2.0.3',
3223 silly addNameRange     '2.0.4',
3223 silly addNameRange     '2.0.5',
3223 silly addNameRange     '2.0.6',
3223 silly addNameRange     '2.0.7',
3223 silly addNameRange     '2.0.8' ] ]
3224 verbose addNamed minimatch@2.0.8
3225 silly addNamed semver.valid 2.0.8
3226 silly addNamed semver.validRange 2.0.8
3227 silly addNameRange number 2 { name: 'inflight', range: '>=1.0.4 <2.0.0', hasData: true }
3228 silly addNameRange versions [ 'inflight', [ '1.0.0', '1.0.1', '1.0.2', '1.0.3', '1.0.4' ] ]
3229 verbose addNamed inflight@1.0.4
3230 silly addNamed semver.valid 1.0.4
3231 silly addNamed semver.validRange 1.0.4
3232 info preinstall osenv@0.1.1
3233 silly mapToRegistry name minimatch
3234 silly mapToRegistry using default registry
3235 silly mapToRegistry registry https://registry.npmjs.org/
3236 silly mapToRegistry uri https://registry.npmjs.org/minimatch
3237 verbose addRemoteTarball https://registry.npmjs.org/minimatch/-/minimatch-2.0.8.tgz not in flight; adding
3238 verbose addRemoteTarball [ 'https://registry.npmjs.org/minimatch/-/minimatch-2.0.8.tgz',
3238 verbose addRemoteTarball   '0bc20f6bf3570a698ef0ddff902063c6cabda6bf' ]
3239 silly gunzTarPerm extractEntry test.js
3240 silly gunzTarPerm modified mode [ 'test.js', 420, 438 ]
3241 silly gunzTarPerm extractEntry LICENSE
3242 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
3243 silly gunzTarPerm extractEntry stringify.js
3244 silly gunzTarPerm modified mode [ 'stringify.js', 420, 438 ]
3245 silly gunzTarPerm extractEntry index.js
3246 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
3247 silly gunzTarPerm extractEntry test.js
3248 silly gunzTarPerm modified mode [ 'test.js', 420, 438 ]
3249 silly gunzTarPerm extractEntry .travis.yml
3250 silly gunzTarPerm modified mode [ '.travis.yml', 420, 438 ]
3251 silly gunzTarPerm extractEntry LICENSE.txt
3252 silly gunzTarPerm modified mode [ 'LICENSE.txt', 420, 438 ]
3253 silly gunzTarPerm extractEntry test/mkdirp.js
3254 silly gunzTarPerm modified mode [ 'test/mkdirp.js', 420, 438 ]
3255 silly gunzTarPerm extractEntry test/umask.js
3256 silly gunzTarPerm modified mode [ 'test/umask.js', 420, 438 ]
3257 silly gunzTarPerm extractEntry http_signing.md
3258 silly gunzTarPerm modified mode [ 'http_signing.md', 420, 438 ]
3259 silly gunzTarPerm extractEntry lib/index.js
3260 silly gunzTarPerm modified mode [ 'lib/index.js', 420, 438 ]
3261 silly gunzTarPerm extractEntry lib/parser.js
3262 silly gunzTarPerm modified mode [ 'lib/parser.js', 420, 438 ]
3263 silly gunzTarPerm extractEntry lib/signer.js
3264 silly gunzTarPerm modified mode [ 'lib/signer.js', 420, 438 ]
3265 silly gunzTarPerm extractEntry lib/util.js
3266 silly gunzTarPerm modified mode [ 'lib/util.js', 420, 438 ]
3267 silly gunzTarPerm extractEntry lib/verify.js
3268 silly gunzTarPerm modified mode [ 'lib/verify.js', 420, 438 ]
3269 silly gunzTarPerm extractEntry LICENSE
3270 silly gunzTarPerm modified mode [ 'LICENSE', 508, 510 ]
3271 silly gunzTarPerm extractEntry index.js
3272 silly gunzTarPerm modified mode [ 'index.js', 436, 438 ]
3273 silly gunzTarPerm extractEntry LICENSE
3274 silly gunzTarPerm extractEntry .travis.yml
3275 silly gunzTarPerm extractEntry LICENSE
3276 silly gunzTarPerm modified mode [ 'LICENSE', 493, 511 ]
3277 silly gunzTarPerm extractEntry LICENSE
3278 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
3279 silly install resolved []
3280 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\osenv
3281 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\osenv
3282 verbose linkStuff [ false,
3282 verbose linkStuff   false,
3282 verbose linkStuff   false,
3282 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules' ]
3283 info linkStuff osenv@0.1.1
3284 info retry fetch attempt 1 at 21:51:42
3285 info attempt registry request try #1 at 21:51:42
3286 http fetch GET https://registry.npmjs.org/minimatch/-/minimatch-2.0.8.tgz
3287 silly cache afterAdd inflight@1.0.4
3288 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\inflight\1.0.4\package\package.json not in flight; writing
3289 verbose linkBins osenv@0.1.1
3290 verbose linkMans osenv@0.1.1
3291 verbose rebuildBundles osenv@0.1.1
3292 info install osenv@0.1.1
3293 info postinstall osenv@0.1.1
3294 silly gunzTarPerm extractEntry CHANGELOG.md
3295 silly gunzTarPerm modified mode [ 'CHANGELOG.md', 420, 438 ]
3296 silly gunzTarPerm extractEntry Makefile
3297 silly gunzTarPerm modified mode [ 'Makefile', 420, 438 ]
3298 silly gunzTarPerm extractEntry test/parse.js
3299 silly gunzTarPerm modified mode [ 'test/parse.js', 509, 511 ]
3300 silly gunzTarPerm extractEntry test/stringify.js
3301 silly gunzTarPerm modified mode [ 'test/stringify.js', 509, 511 ]
3302 silly gunzTarPerm extractEntry .jshintignore
3303 silly gunzTarPerm modified mode [ '.jshintignore', 436, 438 ]
3304 silly gunzTarPerm extractEntry .jshintrc
3305 silly gunzTarPerm modified mode [ '.jshintrc', 436, 438 ]
3306 silly gunzTarPerm extractEntry .travis.yml
3307 silly gunzTarPerm modified mode [ '.travis.yml', 436, 438 ]
3308 silly gunzTarPerm extractEntry lib/index.js
3309 silly gunzTarPerm modified mode [ 'lib/index.js', 508, 510 ]
3310 silly gunzTarPerm extractEntry lib/parse.js
3311 silly gunzTarPerm modified mode [ 'lib/parse.js', 509, 511 ]
3312 silly gunzTarPerm extractEntry lib/stringify.js
3313 silly gunzTarPerm modified mode [ 'lib/stringify.js', 509, 511 ]
3314 silly gunzTarPerm extractEntry lib/utils.js
3315 silly gunzTarPerm modified mode [ 'lib/utils.js', 509, 511 ]
3316 silly gunzTarPerm extractEntry CONTRIBUTING.md
3317 silly gunzTarPerm modified mode [ 'CONTRIBUTING.md', 436, 438 ]
3318 silly gunzTarPerm extractEntry Makefile
3319 silly gunzTarPerm modified mode [ 'Makefile', 436, 438 ]
3320 silly gunzTarPerm extractEntry Makefile
3321 silly gunzTarPerm extractEntry SOURCES.md
3322 silly gunzTarPerm extractEntry test/clobber.js
3323 silly gunzTarPerm modified mode [ 'test/clobber.js', 420, 438 ]
3324 silly gunzTarPerm extractEntry test/umask_sync.js
3325 silly gunzTarPerm modified mode [ 'test/umask_sync.js', 420, 438 ]
3326 silly gunzTarPerm extractEntry generate-pubsuffix.js
3327 silly gunzTarPerm modified mode [ 'generate-pubsuffix.js', 420, 438 ]
3328 silly gunzTarPerm extractEntry .travis.yml
3329 silly gunzTarPerm modified mode [ '.travis.yml', 420, 438 ]
3330 silly gunzTarPerm extractEntry .editorconfig
3331 silly gunzTarPerm modified mode [ '.editorconfig', 420, 438 ]
3332 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\inflight\1.0.4\package\package.json written
3333 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\osenv-6de4d9b53b56fc97.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\osenv
3334 silly gunzTarPerm extractEntry index.js
3335 silly gunzTarPerm modified mode [ 'index.js', 493, 511 ]
3336 silly gunzTarPerm extractEntry .travis.yml
3337 silly gunzTarPerm modified mode [ '.travis.yml', 493, 511 ]
3338 silly gunzTarPerm extractEntry images/hawk.png
3339 silly gunzTarPerm modified mode [ 'images/hawk.png', 493, 511 ]
3340 info preinstall ini@1.3.3
3341 silly install resolved []
3342 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\ini
3343 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\ini
3344 verbose linkStuff [ false,
3344 verbose linkStuff   false,
3344 verbose linkStuff   false,
3344 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules' ]
3345 info linkStuff ini@1.3.3
3346 silly gunzTarPerm extractEntry test/race.js
3347 silly gunzTarPerm modified mode [ 'test/race.js', 420, 438 ]
3348 silly gunzTarPerm extractEntry test/stringify_test.js
3349 silly gunzTarPerm modified mode [ 'test/stringify_test.js', 420, 438 ]
3350 silly gunzTarPerm extractEntry test/mocha.opts
3351 silly gunzTarPerm modified mode [ 'test/mocha.opts', 420, 438 ]
3352 verbose linkBins ini@1.3.3
3353 verbose linkMans ini@1.3.3
3354 verbose rebuildBundles ini@1.3.3
3355 info install ini@1.3.3
3356 silly gunzTarPerm extractEntry component.json
3357 silly gunzTarPerm extractEntry lib/index.js
3358 info postinstall ini@1.3.3
3359 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\ini-f65249823cd7cdc7.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\ini
3360 silly gunzTarPerm extractEntry lib/custom.json
3361 silly gunzTarPerm extractEntry lib/mime.json
3362 silly gunzTarPerm extractEntry lib/node.json
3363 info preinstall caseless@0.6.0
3364 silly install resolved []
3365 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\caseless
3366 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\caseless
3367 verbose linkStuff [ false,
3367 verbose linkStuff   false,
3367 verbose linkStuff   false,
3367 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules' ]
3368 info linkStuff caseless@0.6.0
3369 silly gunzTarPerm extractEntry lib/cookie.js
3370 silly gunzTarPerm modified mode [ 'lib/cookie.js', 420, 438 ]
3371 verbose linkBins caseless@0.6.0
3372 verbose linkMans caseless@0.6.0
3373 verbose rebuildBundles caseless@0.6.0
3374 info install caseless@0.6.0
3375 silly gunzTarPerm extractEntry images/logo.png
3376 silly gunzTarPerm modified mode [ 'images/logo.png', 493, 511 ]
3377 info preinstall nopt@3.0.2
3378 info postinstall caseless@0.6.0
3379 info preinstall forever-agent@0.5.2
3380 silly prepareForInstallMany adding abbrev@1 from nopt dependencies
3381 info preinstall aws-sign2@0.5.0
3382 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\caseless-29f8bb6bb10f2855.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\caseless
3383 silly install resolved []
3384 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\forever-agent
3385 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\forever-agent
3386 verbose linkStuff [ false,
3386 verbose linkStuff   false,
3386 verbose linkStuff   false,
3386 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules' ]
3387 info linkStuff forever-agent@0.5.2
3388 silly cache add args [ 'abbrev@1', null ]
3389 verbose cache add spec abbrev@1
3390 silly cache add parsed spec { raw: 'abbrev@1',
3390 silly cache add   scope: null,
3390 silly cache add   name: 'abbrev',
3390 silly cache add   rawSpec: '1',
3390 silly cache add   spec: '>=1.0.0 <2.0.0',
3390 silly cache add   type: 'range' }
3391 verbose addNamed abbrev@>=1.0.0 <2.0.0
3392 silly addNamed semver.valid null
3393 silly addNamed semver.validRange >=1.0.0 <2.0.0
3394 silly addNameRange { name: 'abbrev', range: '>=1.0.0 <2.0.0', hasData: false }
3395 silly mapToRegistry name abbrev
3396 silly mapToRegistry using default registry
3397 silly mapToRegistry registry https://registry.npmjs.org/
3398 silly mapToRegistry uri https://registry.npmjs.org/abbrev
3399 verbose addNameRange registry:https://registry.npmjs.org/abbrev not in flight; fetching
3400 verbose linkBins forever-agent@0.5.2
3401 verbose linkMans forever-agent@0.5.2
3402 verbose rebuildBundles forever-agent@0.5.2
3403 silly install resolved []
3404 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\aws-sign2
3405 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\aws-sign2
3406 verbose linkStuff [ false,
3406 verbose linkStuff   false,
3406 verbose linkStuff   false,
3406 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules' ]
3407 info linkStuff aws-sign2@0.5.0
3408 silly gunzTarPerm extractEntry lib/memstore.js
3409 silly gunzTarPerm modified mode [ 'lib/memstore.js', 420, 438 ]
3410 silly gunzTarPerm extractEntry lib/pathMatch.js
3411 silly gunzTarPerm modified mode [ 'lib/pathMatch.js', 420, 438 ]
3412 info install forever-agent@0.5.2
3413 verbose linkBins aws-sign2@0.5.0
3414 verbose linkMans aws-sign2@0.5.0
3415 verbose rebuildBundles aws-sign2@0.5.0
3416 info preinstall form-data@0.1.4
3417 info postinstall forever-agent@0.5.2
3418 info install aws-sign2@0.5.0
3419 verbose request uri https://registry.npmjs.org/abbrev
3420 verbose request no auth needed
3421 info attempt registry request try #1 at 21:51:43
3422 verbose etag "9LIZWD2QXRPQNVEKVLML5E2JN"
3423 http request GET https://registry.npmjs.org/abbrev
3424 info preinstall stringstream@0.0.4
3425 info postinstall aws-sign2@0.5.0
3426 silly prepareForInstallMany adding combined-stream@~0.0.4 from form-data dependencies
3427 silly prepareForInstallMany adding mime@~1.2.11 from form-data dependencies
3428 silly prepareForInstallMany adding async@~0.9.0 from form-data dependencies
3429 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\forever-agent-328a458d8451caa5.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\forever-agent
3430 info preinstall tunnel-agent@0.4.0
3431 silly cache add args [ 'mime@~1.2.11', null ]
3432 verbose cache add spec mime@~1.2.11
3433 silly cache add parsed spec { raw: 'mime@~1.2.11',
3433 silly cache add   scope: null,
3433 silly cache add   name: 'mime',
3433 silly cache add   rawSpec: '~1.2.11',
3433 silly cache add   spec: '>=1.2.11 <1.3.0',
3433 silly cache add   type: 'range' }
3434 verbose addNamed mime@>=1.2.11 <1.3.0
3435 silly addNamed semver.valid null
3436 silly addNamed semver.validRange >=1.2.11 <1.3.0
3437 silly addNameRange { name: 'mime', range: '>=1.2.11 <1.3.0', hasData: false }
3438 silly mapToRegistry name mime
3439 silly mapToRegistry using default registry
3440 silly mapToRegistry registry https://registry.npmjs.org/
3441 silly mapToRegistry uri https://registry.npmjs.org/mime
3442 verbose addNameRange registry:https://registry.npmjs.org/mime not in flight; fetching
3443 silly cache add args [ 'async@~0.9.0', null ]
3444 verbose cache add spec async@~0.9.0
3445 silly cache add parsed spec { raw: 'async@~0.9.0',
3445 silly cache add   scope: null,
3445 silly cache add   name: 'async',
3445 silly cache add   rawSpec: '~0.9.0',
3445 silly cache add   spec: '>=0.9.0 <0.10.0',
3445 silly cache add   type: 'range' }
3446 verbose addNamed async@>=0.9.0 <0.10.0
3447 silly addNamed semver.valid null
3448 silly addNamed semver.validRange >=0.9.0 <0.10.0
3449 silly addNameRange { name: 'async', range: '>=0.9.0 <0.10.0', hasData: false }
3450 silly mapToRegistry name async
3451 silly mapToRegistry using default registry
3452 silly mapToRegistry registry https://registry.npmjs.org/
3453 silly mapToRegistry uri https://registry.npmjs.org/async
3454 verbose addNameRange registry:https://registry.npmjs.org/async not in flight; fetching
3455 silly cache add args [ 'combined-stream@~0.0.4', null ]
3456 verbose cache add spec combined-stream@~0.0.4
3457 silly cache add parsed spec { raw: 'combined-stream@~0.0.4',
3457 silly cache add   scope: null,
3457 silly cache add   name: 'combined-stream',
3457 silly cache add   rawSpec: '~0.0.4',
3457 silly cache add   spec: '>=0.0.4 <0.1.0',
3457 silly cache add   type: 'range' }
3458 verbose addNamed combined-stream@>=0.0.4 <0.1.0
3459 silly addNamed semver.valid null
3460 silly addNamed semver.validRange >=0.0.4 <0.1.0
3461 silly addNameRange { name: 'combined-stream',
3461 silly addNameRange   range: '>=0.0.4 <0.1.0',
3461 silly addNameRange   hasData: false }
3462 silly mapToRegistry name combined-stream
3463 silly mapToRegistry using default registry
3464 silly mapToRegistry registry https://registry.npmjs.org/
3465 silly mapToRegistry uri https://registry.npmjs.org/combined-stream
3466 verbose addNameRange registry:https://registry.npmjs.org/combined-stream not in flight; fetching
3467 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\aws-sign2-e69eee5dc7b4984b.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\aws-sign2
3468 silly install resolved []
3469 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\stringstream
3470 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\stringstream
3471 verbose linkStuff [ false,
3471 verbose linkStuff   false,
3471 verbose linkStuff   false,
3471 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules' ]
3472 info linkStuff stringstream@0.0.4
3473 info preinstall oauth-sign@0.4.0
3474 verbose linkBins stringstream@0.0.4
3475 verbose linkMans stringstream@0.0.4
3476 verbose rebuildBundles stringstream@0.0.4
3477 silly install resolved []
3478 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tunnel-agent
3479 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tunnel-agent
3480 verbose linkStuff [ false,
3480 verbose linkStuff   false,
3480 verbose linkStuff   false,
3480 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules' ]
3481 info linkStuff tunnel-agent@0.4.0
3482 info install stringstream@0.0.4
3483 verbose request uri https://registry.npmjs.org/mime
3484 verbose request no auth needed
3485 info attempt registry request try #1 at 21:51:43
3486 verbose etag "3ZRQIU5H2D52GRYT3000WPDFS"
3487 http request GET https://registry.npmjs.org/mime
3488 verbose request uri https://registry.npmjs.org/async
3489 verbose request no auth needed
3490 info attempt registry request try #1 at 21:51:43
3491 verbose etag "76AGQ5DBQN6QJB0A50CLCMHMU"
3492 http request GET https://registry.npmjs.org/async
3493 verbose request uri https://registry.npmjs.org/combined-stream
3494 verbose request no auth needed
3495 info attempt registry request try #1 at 21:51:43
3496 verbose etag "9ETIJ705YCV72KYYQQZ5I2N6B"
3497 http request GET https://registry.npmjs.org/combined-stream
3498 verbose linkBins tunnel-agent@0.4.0
3499 verbose linkMans tunnel-agent@0.4.0
3500 verbose rebuildBundles tunnel-agent@0.4.0
3501 info postinstall stringstream@0.0.4
3502 info preinstall config-chain@1.1.9
3503 silly install resolved []
3504 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\oauth-sign
3505 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\oauth-sign
3506 verbose linkStuff [ false,
3506 verbose linkStuff   false,
3506 verbose linkStuff   false,
3506 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules' ]
3507 info linkStuff oauth-sign@0.4.0
3508 info install tunnel-agent@0.4.0
3509 silly gunzTarPerm extractEntry lib/permuteDomain.js
3510 silly gunzTarPerm modified mode [ 'lib/permuteDomain.js', 420, 438 ]
3511 silly gunzTarPerm extractEntry lib/pubsuffix.js
3512 silly gunzTarPerm modified mode [ 'lib/pubsuffix.js', 420, 438 ]
3513 verbose linkBins oauth-sign@0.4.0
3514 verbose linkMans oauth-sign@0.4.0
3515 verbose rebuildBundles oauth-sign@0.4.0
3516 info postinstall tunnel-agent@0.4.0
3517 silly prepareForInstallMany adding proto-list@~1.2.1 from config-chain dependencies
3518 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\stringstream-1d1caebe45f0f11f.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\stringstream
3519 info install oauth-sign@0.4.0
3520 silly cache add args [ 'proto-list@~1.2.1', null ]
3521 verbose cache add spec proto-list@~1.2.1
3522 silly cache add parsed spec { raw: 'proto-list@~1.2.1',
3522 silly cache add   scope: null,
3522 silly cache add   name: 'proto-list',
3522 silly cache add   rawSpec: '~1.2.1',
3522 silly cache add   spec: '>=1.2.1 <1.3.0',
3522 silly cache add   type: 'range' }
3523 verbose addNamed proto-list@>=1.2.1 <1.3.0
3524 silly addNamed semver.valid null
3525 silly addNamed semver.validRange >=1.2.1 <1.3.0
3526 silly addNameRange { name: 'proto-list', range: '>=1.2.1 <1.3.0', hasData: false }
3527 silly mapToRegistry name proto-list
3528 silly mapToRegistry using default registry
3529 silly mapToRegistry registry https://registry.npmjs.org/
3530 silly mapToRegistry uri https://registry.npmjs.org/proto-list
3531 verbose addNameRange registry:https://registry.npmjs.org/proto-list not in flight; fetching
3532 info postinstall oauth-sign@0.4.0
3533 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\tunnel-agent-4708cfd32726e219.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tunnel-agent
3534 verbose request uri https://registry.npmjs.org/proto-list
3535 verbose request no auth needed
3536 info attempt registry request try #1 at 21:51:43
3537 http request GET https://registry.npmjs.org/proto-list
3538 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\oauth-sign-403d3a2d291281aa.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\oauth-sign
3539 silly gunzTarPerm extractEntry Makefile
3540 silly gunzTarPerm modified mode [ 'Makefile', 493, 511 ]
3541 silly gunzTarPerm extractEntry lib/browser.js
3542 silly gunzTarPerm modified mode [ 'lib/browser.js', 493, 511 ]
3543 silly gunzTarPerm extractEntry lib/client.js
3544 silly gunzTarPerm modified mode [ 'lib/client.js', 493, 511 ]
3545 info preinstall json-stringify-safe@5.0.1
3546 silly gunzTarPerm extractEntry lib/store.js
3547 silly gunzTarPerm modified mode [ 'lib/store.js', 420, 438 ]
3548 silly gunzTarPerm extractEntry public-suffix.txt
3549 silly gunzTarPerm modified mode [ 'public-suffix.txt', 420, 438 ]
3550 silly install resolved []
3551 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\json-stringify-safe
3552 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\json-stringify-safe
3553 verbose linkStuff [ false,
3553 verbose linkStuff   false,
3553 verbose linkStuff   false,
3553 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules' ]
3554 info linkStuff json-stringify-safe@5.0.1
3555 verbose linkBins json-stringify-safe@5.0.1
3556 verbose linkMans json-stringify-safe@5.0.1
3557 verbose rebuildBundles json-stringify-safe@5.0.1
3558 info install json-stringify-safe@5.0.1
3559 silly gunzTarPerm extractEntry lib/crypto.js
3560 silly gunzTarPerm modified mode [ 'lib/crypto.js', 493, 511 ]
3561 silly gunzTarPerm extractEntry lib/index.js
3562 silly gunzTarPerm modified mode [ 'lib/index.js', 493, 511 ]
3563 info postinstall json-stringify-safe@5.0.1
3564 silly gunzTarPerm extractEntry .jshintrc
3565 silly gunzTarPerm modified mode [ '.jshintrc', 420, 438 ]
3566 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\json-stringify-safe-119739939a232fe5.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\json-stringify-safe
3567 silly gunzTarPerm extractEntry test/api_test.js
3568 silly gunzTarPerm modified mode [ 'test/api_test.js', 420, 438 ]
3569 silly gunzTarPerm extractEntry test/cookie_sorting_test.js
3570 silly gunzTarPerm modified mode [ 'test/cookie_sorting_test.js', 420, 438 ]
3571 silly gunzTarPerm extractEntry test/cookie_to_json_test.js
3572 silly gunzTarPerm modified mode [ 'test/cookie_to_json_test.js', 420, 438 ]
3573 silly gunzTarPerm extractEntry lib/server.js
3574 silly gunzTarPerm modified mode [ 'lib/server.js', 493, 511 ]
3575 silly gunzTarPerm extractEntry lib/utils.js
3576 silly gunzTarPerm modified mode [ 'lib/utils.js', 493, 511 ]
3577 info preinstall bl@0.9.4
3578 silly prepareForInstallMany adding readable-stream@~1.0.26 from bl dependencies
3579 info preinstall mkdirp@0.5.1
3580 silly gunzTarPerm extractEntry test/browser.js
3581 silly gunzTarPerm modified mode [ 'test/browser.js', 493, 511 ]
3582 silly gunzTarPerm extractEntry test/client.js
3583 silly gunzTarPerm modified mode [ 'test/client.js', 493, 511 ]
3584 silly gunzTarPerm extractEntry test/crypto.js
3585 silly gunzTarPerm modified mode [ 'test/crypto.js', 493, 511 ]
3586 silly cache add args [ 'readable-stream@~1.0.26', null ]
3587 verbose cache add spec readable-stream@~1.0.26
3588 silly cache add parsed spec { raw: 'readable-stream@~1.0.26',
3588 silly cache add   scope: null,
3588 silly cache add   name: 'readable-stream',
3588 silly cache add   rawSpec: '~1.0.26',
3588 silly cache add   spec: '>=1.0.26 <1.1.0',
3588 silly cache add   type: 'range' }
3589 verbose addNamed readable-stream@>=1.0.26 <1.1.0
3590 silly addNamed semver.valid null
3591 silly addNamed semver.validRange >=1.0.26 <1.1.0
3592 silly addNameRange { name: 'readable-stream',
3592 silly addNameRange   range: '>=1.0.26 <1.1.0',
3592 silly addNameRange   hasData: false }
3593 silly mapToRegistry name readable-stream
3594 silly mapToRegistry using default registry
3595 silly mapToRegistry registry https://registry.npmjs.org/
3596 silly mapToRegistry uri https://registry.npmjs.org/readable-stream
3597 verbose addNameRange registry:https://registry.npmjs.org/readable-stream not in flight; fetching
3598 silly prepareForInstallMany adding minimist@0.0.8 from mkdirp dependencies
3599 silly cache add args [ 'minimist@0.0.8', null ]
3600 verbose cache add spec minimist@0.0.8
3601 silly cache add parsed spec { raw: 'minimist@0.0.8',
3601 silly cache add   scope: null,
3601 silly cache add   name: 'minimist',
3601 silly cache add   rawSpec: '0.0.8',
3601 silly cache add   spec: '0.0.8',
3601 silly cache add   type: 'version' }
3602 verbose addNamed minimist@0.0.8
3603 silly addNamed semver.valid 0.0.8
3604 silly addNamed semver.validRange 0.0.8
3605 silly mapToRegistry name minimist
3606 silly mapToRegistry using default registry
3607 silly mapToRegistry registry https://registry.npmjs.org/
3608 silly mapToRegistry uri https://registry.npmjs.org/minimist
3609 verbose addNameVersion registry:https://registry.npmjs.org/minimist not in flight; fetching
3610 silly gunzTarPerm extractEntry test/cookie_to_string_test.js
3611 silly gunzTarPerm modified mode [ 'test/cookie_to_string_test.js', 420, 438 ]
3612 verbose request uri https://registry.npmjs.org/readable-stream
3613 verbose request no auth needed
3614 info attempt registry request try #1 at 21:51:43
3615 verbose etag "6O1H7OGAPQTOP5BUMS29K973M"
3616 http request GET https://registry.npmjs.org/readable-stream
3617 verbose request uri https://registry.npmjs.org/minimist
3618 verbose request no auth needed
3619 info attempt registry request try #1 at 21:51:43
3620 verbose etag "3HSKZR20G9QNJTG99KBHO72DL"
3621 http request GET https://registry.npmjs.org/minimist
3622 info preinstall http-signature@0.10.1
3623 silly prepareForInstallMany adding assert-plus@^0.1.5 from http-signature dependencies
3624 silly prepareForInstallMany adding asn1@0.1.11 from http-signature dependencies
3625 silly prepareForInstallMany adding ctype@0.5.3 from http-signature dependencies
3626 silly cache add args [ 'ctype@0.5.3', null ]
3627 verbose cache add spec ctype@0.5.3
3628 silly cache add parsed spec { raw: 'ctype@0.5.3',
3628 silly cache add   scope: null,
3628 silly cache add   name: 'ctype',
3628 silly cache add   rawSpec: '0.5.3',
3628 silly cache add   spec: '0.5.3',
3628 silly cache add   type: 'version' }
3629 verbose addNamed ctype@0.5.3
3630 silly addNamed semver.valid 0.5.3
3631 silly addNamed semver.validRange 0.5.3
3632 silly mapToRegistry name ctype
3633 silly mapToRegistry using default registry
3634 silly mapToRegistry registry https://registry.npmjs.org/
3635 silly mapToRegistry uri https://registry.npmjs.org/ctype
3636 verbose addNameVersion registry:https://registry.npmjs.org/ctype not in flight; fetching
3637 silly cache add args [ 'assert-plus@^0.1.5', null ]
3638 verbose cache add spec assert-plus@^0.1.5
3639 silly cache add parsed spec { raw: 'assert-plus@^0.1.5',
3639 silly cache add   scope: null,
3639 silly cache add   name: 'assert-plus',
3639 silly cache add   rawSpec: '^0.1.5',
3639 silly cache add   spec: '>=0.1.5 <0.2.0',
3639 silly cache add   type: 'range' }
3640 verbose addNamed assert-plus@>=0.1.5 <0.2.0
3641 silly addNamed semver.valid null
3642 silly addNamed semver.validRange >=0.1.5 <0.2.0
3643 silly addNameRange { name: 'assert-plus', range: '>=0.1.5 <0.2.0', hasData: false }
3644 silly mapToRegistry name assert-plus
3645 silly mapToRegistry using default registry
3646 silly mapToRegistry registry https://registry.npmjs.org/
3647 silly mapToRegistry uri https://registry.npmjs.org/assert-plus
3648 verbose addNameRange registry:https://registry.npmjs.org/assert-plus not in flight; fetching
3649 silly cache add args [ 'asn1@0.1.11', null ]
3650 verbose cache add spec asn1@0.1.11
3651 silly cache add parsed spec { raw: 'asn1@0.1.11',
3651 silly cache add   scope: null,
3651 silly cache add   name: 'asn1',
3651 silly cache add   rawSpec: '0.1.11',
3651 silly cache add   spec: '0.1.11',
3651 silly cache add   type: 'version' }
3652 verbose addNamed asn1@0.1.11
3653 silly addNamed semver.valid 0.1.11
3654 silly addNamed semver.validRange 0.1.11
3655 silly mapToRegistry name asn1
3656 silly mapToRegistry using default registry
3657 silly mapToRegistry registry https://registry.npmjs.org/
3658 silly mapToRegistry uri https://registry.npmjs.org/asn1
3659 verbose addNameVersion registry:https://registry.npmjs.org/asn1 not in flight; fetching
3660 verbose request uri https://registry.npmjs.org/assert-plus
3661 verbose request no auth needed
3662 info attempt registry request try #1 at 21:51:43
3663 verbose etag "BJ6UE1EGKYKF2OZ2UJOCA8YAB"
3664 http request GET https://registry.npmjs.org/assert-plus
3665 verbose request uri https://registry.npmjs.org/ctype
3666 verbose request no auth needed
3667 info attempt registry request try #1 at 21:51:43
3668 verbose etag "9HXDEJQPPE1F7UJCISKGFRWPT"
3669 http request GET https://registry.npmjs.org/ctype
3670 verbose request uri https://registry.npmjs.org/asn1
3671 verbose request no auth needed
3672 info attempt registry request try #1 at 21:51:43
3673 verbose etag "68E36A3KXYBYELOVRJJMLAXLK"
3674 http request GET https://registry.npmjs.org/asn1
3675 silly gunzTarPerm extractEntry test/index.js
3676 silly gunzTarPerm modified mode [ 'test/index.js', 493, 511 ]
3677 silly gunzTarPerm extractEntry test/date_test.js
3678 silly gunzTarPerm modified mode [ 'test/date_test.js', 420, 438 ]
3679 silly gunzTarPerm extractEntry test/cookie_jar_test.js
3680 silly gunzTarPerm modified mode [ 'test/cookie_jar_test.js', 420, 438 ]
3681 info preinstall qs@1.2.2
3682 info preinstall node-uuid@1.4.3
3683 silly install resolved []
3684 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\qs
3685 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\qs
3686 verbose linkStuff [ false,
3686 verbose linkStuff   false,
3686 verbose linkStuff   false,
3686 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules' ]
3687 info linkStuff qs@1.2.2
3688 silly gunzTarPerm extractEntry test/message.js
3689 silly gunzTarPerm modified mode [ 'test/message.js', 484, 502 ]
3690 verbose linkBins qs@1.2.2
3691 verbose linkMans qs@1.2.2
3692 verbose rebuildBundles qs@1.2.2
3693 info install qs@1.2.2
3694 silly gunzTarPerm extractEntry test/parsing_test.js
3695 silly gunzTarPerm modified mode [ 'test/parsing_test.js', 420, 438 ]
3696 silly gunzTarPerm extractEntry test/ietf_test.js
3697 silly gunzTarPerm modified mode [ 'test/ietf_test.js', 420, 438 ]
3698 silly install resolved []
3699 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\node-uuid
3700 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\node-uuid
3701 verbose linkStuff [ false,
3701 verbose linkStuff   false,
3701 verbose linkStuff   false,
3701 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules' ]
3702 info linkStuff node-uuid@1.4.3
3703 info postinstall qs@1.2.2
3704 verbose linkBins node-uuid@1.4.3
3705 verbose link bins [ { uuid: './bin/uuid' },
3705 verbose link bins   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\.bin',
3705 verbose link bins   false ]
3706 verbose linkMans node-uuid@1.4.3
3707 verbose rebuildBundles node-uuid@1.4.3
3708 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\qs-f353e8be2195f271.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\qs
3709 silly gunzTarPerm extractEntry test/lifetime_test.js
3710 silly gunzTarPerm modified mode [ 'test/lifetime_test.js', 420, 438 ]
3711 silly gunzTarPerm extractEntry test/regression_test.js
3712 silly gunzTarPerm modified mode [ 'test/regression_test.js', 420, 438 ]
3713 silly gunzTarPerm extractEntry test/readme.js
3714 silly gunzTarPerm modified mode [ 'test/readme.js', 493, 511 ]
3715 info install node-uuid@1.4.3
3716 info postinstall node-uuid@1.4.3
3717 silly gunzTarPerm extractEntry test/domain_and_path_test.js
3718 silly gunzTarPerm modified mode [ 'test/domain_and_path_test.js', 420, 438 ]
3719 silly gunzTarPerm extractEntry test/ietf_data/dates/bsd-examples.json
3720 silly gunzTarPerm modified mode [ 'test/ietf_data/dates/bsd-examples.json', 420, 438 ]
3721 silly gunzTarPerm extractEntry test/ietf_data/dates/examples.json
3722 silly gunzTarPerm modified mode [ 'test/ietf_data/dates/examples.json', 420, 438 ]
3723 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\node-uuid-f3e533edb0aa96ac.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\node-uuid
3724 silly gunzTarPerm extractEntry test/server.js
3725 silly gunzTarPerm modified mode [ 'test/server.js', 493, 511 ]
3726 info preinstall mime-types@1.0.2
3727 silly install resolved []
3728 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\mime-types
3729 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\mime-types
3730 verbose linkStuff [ false,
3730 verbose linkStuff   false,
3730 verbose linkStuff   false,
3730 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules' ]
3731 info linkStuff mime-types@1.0.2
3732 verbose linkBins mime-types@1.0.2
3733 verbose linkMans mime-types@1.0.2
3734 verbose rebuildBundles mime-types@1.0.2
3735 silly gunzTarPerm extractEntry test/ietf_data/parser.json
3736 silly gunzTarPerm modified mode [ 'test/ietf_data/parser.json', 420, 438 ]
3737 info install mime-types@1.0.2
3738 info postinstall mime-types@1.0.2
3739 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\mime-types-806b756966159eb8.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\mime-types
3740 silly gunzTarPerm extractEntry test/uri.js
3741 silly gunzTarPerm modified mode [ 'test/uri.js', 493, 511 ]
3742 silly gunzTarPerm extractEntry test/utils.js
3743 silly gunzTarPerm modified mode [ 'test/utils.js', 493, 511 ]
3744 silly gunzTarPerm extractEntry example/usage.js
3745 silly gunzTarPerm modified mode [ 'example/usage.js', 493, 511 ]
3746 info preinstall semver@4.3.6
3747 silly install resolved []
3748 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\semver
3749 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\semver
3750 verbose linkStuff [ false,
3750 verbose linkStuff   false,
3750 verbose linkStuff   false,
3750 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules' ]
3751 info linkStuff semver@4.3.6
3752 verbose linkBins semver@4.3.6
3753 verbose link bins [ { semver: './bin/semver' },
3753 verbose link bins   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules\\.bin',
3753 verbose link bins   false ]
3754 verbose linkMans semver@4.3.6
3755 verbose rebuildBundles semver@4.3.6
3756 info install semver@4.3.6
3757 info postinstall semver@4.3.6
3758 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\semver-94851fa97affefb9.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\semver
3759 http 304 https://registry.npmjs.org/wrappy
3760 silly get cb [ 304,
3760 silly get   { date: 'Wed, 03 Jun 2015 13:53:01 GMT',
3760 silly get     via: '1.1 varnish',
3760 silly get     'cache-control': 'max-age=60',
3760 silly get     etag: '"BOZ8BM06UJZ9H42VL048PBQMV"',
3760 silly get     age: '20',
3760 silly get     connection: 'keep-alive',
3760 silly get     'x-served-by': 'cache-lax1427-LAX',
3760 silly get     'x-cache': 'HIT',
3760 silly get     'x-cache-hits': '2',
3760 silly get     'x-timer': 'S1433339581.773613,VS0,VE0',
3760 silly get     vary: 'Accept' } ]
3761 verbose etag https://registry.npmjs.org/wrappy from cache
3762 verbose get saving wrappy to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\wrappy\.cache.json
3763 silly addNameRange number 2 { name: 'wrappy', range: '>=1.0.0 <2.0.0', hasData: true }
3764 silly addNameRange versions [ 'wrappy', [ '1.0.0', '1.0.1' ] ]
3765 verbose addNamed wrappy@1.0.1
3766 silly addNamed semver.valid 1.0.1
3767 silly addNamed semver.validRange 1.0.1
3768 silly cache afterAdd wrappy@1.0.1
3769 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\wrappy\1.0.1\package\package.json not in flight; writing
3770 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\wrappy\1.0.1\package\package.json written
3771 silly install resolved [ { name: 'wrappy',
3771 silly install resolved     version: '1.0.1',
3771 silly install resolved     description: 'Callback wrapping utility',
3771 silly install resolved     main: 'wrappy.js',
3771 silly install resolved     directories: { test: 'test' },
3771 silly install resolved     dependencies: {},
3771 silly install resolved     devDependencies: { tap: '^0.4.12' },
3771 silly install resolved     scripts: { test: 'tap test/*.js' },
3771 silly install resolved     repository: { type: 'git', url: 'https://github.com/npm/wrappy' },
3771 silly install resolved     author:
3771 silly install resolved      { name: 'Isaac Z. Schlueter',
3771 silly install resolved        email: 'i@izs.me',
3771 silly install resolved        url: 'http://blog.izs.me/' },
3771 silly install resolved     license: 'ISC',
3771 silly install resolved     bugs: { url: 'https://github.com/npm/wrappy/issues' },
3771 silly install resolved     homepage: 'https://github.com/npm/wrappy',
3771 silly install resolved     gitHead: '006a8cbac6b99988315834c207896eed71fd069a',
3771 silly install resolved     _id: 'wrappy@1.0.1',
3771 silly install resolved     _shasum: '1e65969965ccbc2db4548c6b84a6f2c5aedd4739',
3771 silly install resolved     _from: 'wrappy@>=1.0.0 <2.0.0',
3771 silly install resolved     _npmVersion: '2.0.0',
3771 silly install resolved     _nodeVersion: '0.10.31',
3771 silly install resolved     _npmUser: { name: 'isaacs', email: 'i@izs.me' },
3771 silly install resolved     maintainers: [ [Object] ],
3771 silly install resolved     dist:
3771 silly install resolved      { shasum: '1e65969965ccbc2db4548c6b84a6f2c5aedd4739',
3771 silly install resolved        tarball: 'http://registry.npmjs.org/wrappy/-/wrappy-1.0.1.tgz' },
3771 silly install resolved     _resolved: 'https://registry.npmjs.org/wrappy/-/wrappy-1.0.1.tgz',
3771 silly install resolved     readme: 'ERROR: No README data found!' } ]
3772 info install wrappy@1.0.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once
3773 info installOne wrappy@1.0.1
3774 verbose installOne of wrappy to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once not in flight; installing
3775 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\wrappy-669b3b2e8066cf20.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once\node_modules\wrappy
3776 silly install write writing wrappy 1.0.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once\node_modules\wrappy
3777 silly cache addNamed cb wrappy@1.0.1
3778 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once\node_modules\wrappy
3779 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once\node_modules\wrappy
3780 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\wrappy\1.0.1\package.tgz
3781 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once\node_modules\wrappy
3782 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once\node_modules\wrappy
3783 silly gunzTarPerm modes [ '777', '666' ]
3784 silly gunzTarPerm extractEntry package.json
3785 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3786 silly gunzTarPerm extractEntry README.md
3787 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3788 silly gunzTarPerm extractEntry LICENSE
3789 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
3790 silly gunzTarPerm extractEntry wrappy.js
3791 silly gunzTarPerm modified mode [ 'wrappy.js', 420, 438 ]
3792 silly gunzTarPerm extractEntry test/basic.js
3793 silly gunzTarPerm modified mode [ 'test/basic.js', 420, 438 ]
3794 info preinstall wrappy@1.0.1
3795 silly install resolved []
3796 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once\node_modules\wrappy
3797 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once\node_modules\wrappy
3798 verbose linkStuff [ false,
3798 verbose linkStuff   false,
3798 verbose linkStuff   false,
3798 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules\\once\\node_modules' ]
3799 info linkStuff wrappy@1.0.1
3800 verbose linkBins wrappy@1.0.1
3801 verbose linkMans wrappy@1.0.1
3802 verbose rebuildBundles wrappy@1.0.1
3803 info install wrappy@1.0.1
3804 info postinstall wrappy@1.0.1
3805 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\wrappy-669b3b2e8066cf20.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once\node_modules\wrappy
3806 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once
3807 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once
3808 verbose linkStuff [ false,
3808 verbose linkStuff   false,
3808 verbose linkStuff   false,
3808 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules' ]
3809 info linkStuff once@1.3.2
3810 verbose linkBins once@1.3.2
3811 verbose linkMans once@1.3.2
3812 verbose rebuildBundles once@1.3.2
3813 verbose rebuildBundles [ 'wrappy' ]
3814 info install once@1.3.2
3815 info preinstall hawk@1.1.1
3816 info postinstall once@1.3.2
3817 silly prepareForInstallMany adding hoek@0.9.x from hawk dependencies
3818 silly prepareForInstallMany adding boom@0.4.x from hawk dependencies
3819 silly prepareForInstallMany adding cryptiles@0.2.x from hawk dependencies
3820 silly prepareForInstallMany adding sntp@0.2.x from hawk dependencies
3821 silly cache add args [ 'hoek@0.9.x', null ]
3822 verbose cache add spec hoek@0.9.x
3823 silly cache add args [ 'boom@0.4.x', null ]
3824 verbose cache add spec boom@0.4.x
3825 silly cache add parsed spec { raw: 'hoek@0.9.x',
3825 silly cache add   scope: null,
3825 silly cache add   name: 'hoek',
3825 silly cache add   rawSpec: '0.9.x',
3825 silly cache add   spec: '>=0.9.0 <0.10.0',
3825 silly cache add   type: 'range' }
3826 verbose addNamed hoek@>=0.9.0 <0.10.0
3827 silly addNamed semver.valid null
3828 silly addNamed semver.validRange >=0.9.0 <0.10.0
3829 silly addNameRange { name: 'hoek', range: '>=0.9.0 <0.10.0', hasData: false }
3830 silly mapToRegistry name hoek
3831 silly mapToRegistry using default registry
3832 silly mapToRegistry registry https://registry.npmjs.org/
3833 silly mapToRegistry uri https://registry.npmjs.org/hoek
3834 verbose addNameRange registry:https://registry.npmjs.org/hoek not in flight; fetching
3835 silly cache add parsed spec { raw: 'boom@0.4.x',
3835 silly cache add   scope: null,
3835 silly cache add   name: 'boom',
3835 silly cache add   rawSpec: '0.4.x',
3835 silly cache add   spec: '>=0.4.0 <0.5.0',
3835 silly cache add   type: 'range' }
3836 verbose addNamed boom@>=0.4.0 <0.5.0
3837 silly addNamed semver.valid null
3838 silly addNamed semver.validRange >=0.4.0 <0.5.0
3839 silly addNameRange { name: 'boom', range: '>=0.4.0 <0.5.0', hasData: false }
3840 silly mapToRegistry name boom
3841 silly mapToRegistry using default registry
3842 silly mapToRegistry registry https://registry.npmjs.org/
3843 silly mapToRegistry uri https://registry.npmjs.org/boom
3844 verbose addNameRange registry:https://registry.npmjs.org/boom not in flight; fetching
3845 silly cache add args [ 'cryptiles@0.2.x', null ]
3846 verbose cache add spec cryptiles@0.2.x
3847 silly cache add parsed spec { raw: 'cryptiles@0.2.x',
3847 silly cache add   scope: null,
3847 silly cache add   name: 'cryptiles',
3847 silly cache add   rawSpec: '0.2.x',
3847 silly cache add   spec: '>=0.2.0 <0.3.0',
3847 silly cache add   type: 'range' }
3848 verbose addNamed cryptiles@>=0.2.0 <0.3.0
3849 silly addNamed semver.valid null
3850 silly addNamed semver.validRange >=0.2.0 <0.3.0
3851 silly addNameRange { name: 'cryptiles', range: '>=0.2.0 <0.3.0', hasData: false }
3852 silly mapToRegistry name cryptiles
3853 silly mapToRegistry using default registry
3854 silly mapToRegistry registry https://registry.npmjs.org/
3855 silly mapToRegistry uri https://registry.npmjs.org/cryptiles
3856 verbose addNameRange registry:https://registry.npmjs.org/cryptiles not in flight; fetching
3857 silly cache add args [ 'sntp@0.2.x', null ]
3858 verbose cache add spec sntp@0.2.x
3859 silly cache add parsed spec { raw: 'sntp@0.2.x',
3859 silly cache add   scope: null,
3859 silly cache add   name: 'sntp',
3859 silly cache add   rawSpec: '0.2.x',
3859 silly cache add   spec: '>=0.2.0 <0.3.0',
3859 silly cache add   type: 'range' }
3860 verbose addNamed sntp@>=0.2.0 <0.3.0
3861 silly addNamed semver.valid null
3862 silly addNamed semver.validRange >=0.2.0 <0.3.0
3863 silly addNameRange { name: 'sntp', range: '>=0.2.0 <0.3.0', hasData: false }
3864 silly mapToRegistry name sntp
3865 silly mapToRegistry using default registry
3866 silly mapToRegistry registry https://registry.npmjs.org/
3867 silly mapToRegistry uri https://registry.npmjs.org/sntp
3868 verbose addNameRange registry:https://registry.npmjs.org/sntp not in flight; fetching
3869 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\once-4c26d9327045b155.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\once
3870 verbose request uri https://registry.npmjs.org/cryptiles
3871 verbose request no auth needed
3872 info attempt registry request try #1 at 21:51:43
3873 verbose etag "EK7D98U2X9GXU4ZYIGHGJ3DK8"
3874 http request GET https://registry.npmjs.org/cryptiles
3875 verbose request uri https://registry.npmjs.org/boom
3876 verbose request no auth needed
3877 info attempt registry request try #1 at 21:51:43
3878 verbose etag "2XQV4C6CZJ81VF0L8OO0FTP6T"
3879 http request GET https://registry.npmjs.org/boom
3880 verbose request uri https://registry.npmjs.org/hoek
3881 verbose request no auth needed
3882 info attempt registry request try #1 at 21:51:43
3883 verbose etag "CJ28ZHMRQPIZXXH70P8M3KEHL"
3884 http request GET https://registry.npmjs.org/hoek
3885 verbose request uri https://registry.npmjs.org/sntp
3886 verbose request no auth needed
3887 info attempt registry request try #1 at 21:51:43
3888 verbose etag "5YREQ0A5C8VFHIONY56XKL4T3"
3889 http request GET https://registry.npmjs.org/sntp
3890 info preinstall tough-cookie@1.2.0
3891 silly install resolved []
3892 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tough-cookie
3893 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tough-cookie
3894 verbose linkStuff [ false,
3894 verbose linkStuff   false,
3894 verbose linkStuff   false,
3894 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules' ]
3895 info linkStuff tough-cookie@1.2.0
3896 verbose linkBins tough-cookie@1.2.0
3897 verbose linkMans tough-cookie@1.2.0
3898 verbose rebuildBundles tough-cookie@1.2.0
3899 info install tough-cookie@1.2.0
3900 info postinstall tough-cookie@1.2.0
3901 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\tough-cookie-420ad5de89a820a9.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\tough-cookie
3902 http fetch 200 https://registry.npmjs.org/minimatch/-/minimatch-2.0.8.tgz
3903 silly fetchAndShaCheck shasum 0bc20f6bf3570a698ef0ddff902063c6cabda6bf
3904 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\minimatch\-\minimatch-2.0.8.tgz not in flight; adding
3905 verbose addTmpTarball already have metadata; skipping unpack for minimatch@2.0.8
3906 silly cache afterAdd minimatch@2.0.8
3907 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\minimatch\2.0.8\package\package.json not in flight; writing
3908 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\minimatch\2.0.8\package\package.json written
3909 silly install resolved [ { name: 'inherits',
3909 silly install resolved     description: 'Browser-friendly inheritance fully compatible with standard node.js inherits()',
3909 silly install resolved     version: '2.0.1',
3909 silly install resolved     keywords:
3909 silly install resolved      [ 'inheritance',
3909 silly install resolved        'class',
3909 silly install resolved        'klass',
3909 silly install resolved        'oop',
3909 silly install resolved        'object-oriented',
3909 silly install resolved        'inherits',
3909 silly install resolved        'browser',
3909 silly install resolved        'browserify' ],
3909 silly install resolved     main: './inherits.js',
3909 silly install resolved     browser: './inherits_browser.js',
3909 silly install resolved     repository: { type: 'git', url: 'git://github.com/isaacs/inherits' },
3909 silly install resolved     license: 'ISC',
3909 silly install resolved     scripts: { test: 'node test' },
3909 silly install resolved     bugs: { url: 'https://github.com/isaacs/inherits/issues' },
3909 silly install resolved     _id: 'inherits@2.0.1',
3909 silly install resolved     dist:
3909 silly install resolved      { shasum: 'b17d08d326b4423e568eff719f91b0b1cbdf69f1',
3909 silly install resolved        tarball: 'http://registry.npmjs.org/inherits/-/inherits-2.0.1.tgz' },
3909 silly install resolved     _from: 'inherits@>=2.0.0 <3.0.0',
3909 silly install resolved     _npmVersion: '1.3.8',
3909 silly install resolved     _npmUser: { name: 'isaacs', email: 'i@izs.me' },
3909 silly install resolved     maintainers: [ [Object] ],
3909 silly install resolved     directories: {},
3909 silly install resolved     _shasum: 'b17d08d326b4423e568eff719f91b0b1cbdf69f1',
3909 silly install resolved     _resolved: 'https://registry.npmjs.org/inherits/-/inherits-2.0.1.tgz',
3909 silly install resolved     readme: 'ERROR: No README data found!',
3909 silly install resolved     homepage: 'https://github.com/isaacs/inherits' },
3909 silly install resolved   { name: 'once',
3909 silly install resolved     version: '1.3.2',
3909 silly install resolved     description: 'Run a function exactly one time',
3909 silly install resolved     main: 'once.js',
3909 silly install resolved     directories: { test: 'test' },
3909 silly install resolved     dependencies: { wrappy: '1' },
3909 silly install resolved     devDependencies: { tap: '~0.3.0' },
3909 silly install resolved     scripts: { test: 'tap test/*.js' },
3909 silly install resolved     repository: { type: 'git', url: 'git://github.com/isaacs/once.git' },
3909 silly install resolved     keywords: [ 'once', 'function', 'one', 'single' ],
3909 silly install resolved     author:
3909 silly install resolved      { name: 'Isaac Z. Schlueter',
3909 silly install resolved        email: 'i@izs.me',
3909 silly install resolved        url: 'http://blog.izs.me/' },
3909 silly install resolved     license: 'ISC',
3909 silly install resolved     gitHead: 'e35eed5a7867574e2bf2260a1ba23970958b22f2',
3909 silly install resolved     bugs: { url: 'https://github.com/isaacs/once/issues' },
3909 silly install resolved     homepage: 'https://github.com/isaacs/once#readme',
3909 silly install resolved     _id: 'once@1.3.2',
3909 silly install resolved     _shasum: 'd8feeca93b039ec1dcdee7741c92bdac5e28081b',
3909 silly install resolved     _from: 'once@>=1.3.0 <2.0.0',
3909 silly install resolved     _npmVersion: '2.9.1',
3909 silly install resolved     _nodeVersion: '2.0.0',
3909 silly install resolved     _npmUser: { name: 'isaacs', email: 'isaacs@npmjs.com' },
3909 silly install resolved     dist:
3909 silly install resolved      { shasum: 'd8feeca93b039ec1dcdee7741c92bdac5e28081b',
3909 silly install resolved        tarball: 'http://registry.npmjs.org/once/-/once-1.3.2.tgz' },
3909 silly install resolved     maintainers: [ [Object] ],
3909 silly install resolved     _resolved: 'https://registry.npmjs.org/once/-/once-1.3.2.tgz',
3909 silly install resolved     readme: 'ERROR: No README data found!' },
3909 silly install resolved   { name: 'inflight',
3909 silly install resolved     version: '1.0.4',
3909 silly install resolved     description: 'Add callbacks to requests in flight to avoid async duplication',
3909 silly install resolved     main: 'inflight.js',
3909 silly install resolved     dependencies: { once: '^1.3.0', wrappy: '1' },
3909 silly install resolved     devDependencies: { tap: '^0.4.10' },
3909 silly install resolved     scripts: { test: 'tap test.js' },
3909 silly install resolved     repository: { type: 'git', url: 'git://github.com/isaacs/inflight' },
3909 silly install resolved     author:
3909 silly install resolved      { name: 'Isaac Z. Schlueter',
3909 silly install resolved        email: 'i@izs.me',
3909 silly install resolved        url: 'http://blog.izs.me/' },
3909 silly install resolved     bugs: { url: 'https://github.com/isaacs/inflight/issues' },
3909 silly install resolved     homepage: 'https://github.com/isaacs/inflight',
3909 silly install resolved     license: 'ISC',
3909 silly install resolved     gitHead: 'c7b5531d572a867064d4a1da9e013e8910b7d1ba',
3909 silly install resolved     _id: 'inflight@1.0.4',
3909 silly install resolved     _shasum: '6cbb4521ebd51ce0ec0a936bfd7657ef7e9b172a',
3909 silly install resolved     _from: 'inflight@>=1.0.4 <2.0.0',
3909 silly install resolved     _npmVersion: '2.1.3',
3909 silly install resolved     _nodeVersion: '0.10.32',
3909 silly install resolved     _npmUser: { name: 'othiym23', email: 'ogd@aoaioxxysz.net' },
3909 silly install resolved     maintainers: [ [Object], [Object], [Object] ],
3909 silly install resolved     dist:
3909 silly install resolved      { shasum: '6cbb4521ebd51ce0ec0a936bfd7657ef7e9b172a',
3909 silly install resolved        tarball: 'http://registry.npmjs.org/inflight/-/inflight-1.0.4.tgz' },
3909 silly install resolved     directories: {},
3909 silly install resolved     _resolved: 'https://registry.npmjs.org/inflight/-/inflight-1.0.4.tgz',
3909 silly install resolved     readme: 'ERROR: No README data found!' },
3909 silly install resolved   { author:
3909 silly install resolved      { name: 'Isaac Z. Schlueter',
3909 silly install resolved        email: 'i@izs.me',
3909 silly install resolved        url: 'http://blog.izs.me' },
3909 silly install resolved     name: 'minimatch',
3909 silly install resolved     description: 'a glob matcher in javascript',
3909 silly install resolved     version: '2.0.8',
3909 silly install resolved     repository: { type: 'git', url: 'git://github.com/isaacs/minimatch.git' },
3909 silly install resolved     main: 'minimatch.js',
3909 silly install resolved     scripts:
3909 silly install resolved      { pretest: 'standard minimatch.js test/*.js',
3909 silly install resolved        test: 'tap test/*.js',
3909 silly install resolved        prepublish: 'browserify -o browser.js -e minimatch.js --bare' },
3909 silly install resolved     engines: { node: '*' },
3909 silly install resolved     dependencies: { 'brace-expansion': '^1.0.0' },
3909 silly install resolved     devDependencies: { browserify: '^9.0.3', standard: '^3.7.2', tap: '' },
3909 silly install resolved     license: 'ISC',
3909 silly install resolved     files: [ 'minimatch.js', 'browser.js' ],
3909 silly install resolved     gitHead: '0bc7d9c4b2bc816502184862b45bd090de3406a3',
3909 silly install resolved     bugs: { url: 'https://github.com/isaacs/minimatch/issues' },
3909 silly install resolved     homepage: 'https://github.com/isaacs/minimatch#readme',
3909 silly install resolved     _id: 'minimatch@2.0.8',
3909 silly install resolved     _shasum: '0bc20f6bf3570a698ef0ddff902063c6cabda6bf',
3909 silly install resolved     _from: 'minimatch@>=2.0.1 <3.0.0',
3909 silly install resolved     _npmVersion: '2.10.0',
3909 silly install resolved     _nodeVersion: '2.0.1',
3909 silly install resolved     _npmUser: { name: 'isaacs', email: 'isaacs@npmjs.com' },
3909 silly install resolved     dist:
3909 silly install resolved      { shasum: '0bc20f6bf3570a698ef0ddff902063c6cabda6bf',
3909 silly install resolved        tarball: 'http://registry.npmjs.org/minimatch/-/minimatch-2.0.8.tgz' },
3909 silly install resolved     maintainers: [ [Object] ],
3909 silly install resolved     directories: {},
3909 silly install resolved     _resolved: 'https://registry.npmjs.org/minimatch/-/minimatch-2.0.8.tgz' } ]
3910 info install inherits@2.0.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob
3911 info install once@1.3.2 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob
3912 info install inflight@1.0.4 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob
3913 info install minimatch@2.0.8 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob
3914 info installOne inherits@2.0.1
3915 verbose installOne of inherits to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob not in flight; installing
3916 info installOne once@1.3.2
3917 verbose installOne of once to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob not in flight; installing
3918 info installOne inflight@1.0.4
3919 verbose installOne of inflight to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob not in flight; installing
3920 info installOne minimatch@2.0.8
3921 verbose installOne of minimatch to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob not in flight; installing
3922 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\inherits-772dd3eb946f9c06.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inherits
3923 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\minimatch-17575b4bffe14c5b.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch
3924 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\inflight-7cd6ff3a11484e13.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight
3925 silly install write writing inherits 2.0.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inherits
3926 silly cache addNamed cb inherits@2.0.1
3927 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inherits
3928 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\once-c0aa146635797a69.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once
3929 silly install write writing minimatch 2.0.8 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch
3930 silly install write writing inflight 1.0.4 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight
3931 silly cache addNamed cb inflight@1.0.4
3932 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight
3933 silly install write writing once 1.3.2 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once
3934 silly cache addNamed cb once@1.3.2
3935 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once
3936 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inherits
3937 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight
3938 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\inherits\2.0.1\package.tgz
3939 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inherits
3940 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inherits
3941 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once
3942 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\inflight\1.0.4\package.tgz
3943 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight
3944 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight
3945 silly gunzTarPerm modes [ '777', '666' ]
3946 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\once\1.3.2\package.tgz
3947 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once
3948 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once
3949 silly gunzTarPerm modes [ '777', '666' ]
3950 silly cache addNamed cb minimatch@2.0.8
3951 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch
3952 silly gunzTarPerm modes [ '777', '666' ]
3953 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch
3954 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\minimatch\2.0.8\package.tgz
3955 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch
3956 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch
3957 silly gunzTarPerm modes [ '777', '666' ]
3958 silly gunzTarPerm extractEntry package.json
3959 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3960 silly gunzTarPerm extractEntry package.json
3961 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3962 silly gunzTarPerm extractEntry package.json
3963 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3964 silly gunzTarPerm extractEntry package.json
3965 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
3966 silly gunzTarPerm extractEntry README.md
3967 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3968 silly gunzTarPerm extractEntry LICENSE
3969 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
3970 silly gunzTarPerm extractEntry README.md
3971 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3972 silly gunzTarPerm extractEntry LICENSE
3973 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
3974 silly gunzTarPerm extractEntry README.md
3975 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3976 silly gunzTarPerm extractEntry LICENSE
3977 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
3978 silly gunzTarPerm extractEntry README.md
3979 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
3980 silly gunzTarPerm extractEntry LICENSE
3981 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
3982 silly gunzTarPerm extractEntry inherits.js
3983 silly gunzTarPerm modified mode [ 'inherits.js', 420, 438 ]
3984 silly gunzTarPerm extractEntry inherits_browser.js
3985 silly gunzTarPerm modified mode [ 'inherits_browser.js', 420, 438 ]
3986 silly gunzTarPerm extractEntry inflight.js
3987 silly gunzTarPerm modified mode [ 'inflight.js', 420, 438 ]
3988 silly gunzTarPerm extractEntry test.js
3989 silly gunzTarPerm modified mode [ 'test.js', 420, 438 ]
3990 silly gunzTarPerm extractEntry once.js
3991 silly gunzTarPerm modified mode [ 'once.js', 420, 438 ]
3992 silly gunzTarPerm extractEntry test/once.js
3993 silly gunzTarPerm modified mode [ 'test/once.js', 420, 438 ]
3994 silly gunzTarPerm extractEntry browser.js
3995 silly gunzTarPerm modified mode [ 'browser.js', 420, 438 ]
3996 silly gunzTarPerm extractEntry minimatch.js
3997 silly gunzTarPerm modified mode [ 'minimatch.js', 420, 438 ]
3998 silly gunzTarPerm extractEntry test.js
3999 silly gunzTarPerm modified mode [ 'test.js', 420, 438 ]
4000 silly gunzTarPerm extractEntry .eslintrc
4001 silly gunzTarPerm modified mode [ '.eslintrc', 420, 438 ]
4002 info preinstall once@1.3.2
4003 silly prepareForInstallMany adding wrappy@1 from once dependencies
4004 silly cache add args [ 'wrappy@1', null ]
4005 verbose cache add spec wrappy@1
4006 silly cache add parsed spec { raw: 'wrappy@1',
4006 silly cache add   scope: null,
4006 silly cache add   name: 'wrappy',
4006 silly cache add   rawSpec: '1',
4006 silly cache add   spec: '>=1.0.0 <2.0.0',
4006 silly cache add   type: 'range' }
4007 verbose addNamed wrappy@>=1.0.0 <2.0.0
4008 silly addNamed semver.valid null
4009 silly addNamed semver.validRange >=1.0.0 <2.0.0
4010 silly addNameRange { name: 'wrappy', range: '>=1.0.0 <2.0.0', hasData: false }
4011 silly mapToRegistry name wrappy
4012 silly mapToRegistry using default registry
4013 silly mapToRegistry registry https://registry.npmjs.org/
4014 silly mapToRegistry uri https://registry.npmjs.org/wrappy
4015 verbose addNameRange registry:https://registry.npmjs.org/wrappy not in flight; fetching
4016 verbose get https://registry.npmjs.org/wrappy not expired, no request
4017 silly addNameRange number 2 { name: 'wrappy', range: '>=1.0.0 <2.0.0', hasData: true }
4018 silly addNameRange versions [ 'wrappy', [ '1.0.0', '1.0.1' ] ]
4019 verbose addNamed wrappy@1.0.1
4020 silly addNamed semver.valid 1.0.1
4021 silly addNamed semver.validRange 1.0.1
4022 silly cache afterAdd wrappy@1.0.1
4023 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\wrappy\1.0.1\package\package.json not in flight; writing
4024 info preinstall inflight@1.0.4
4025 silly prepareForInstallMany adding wrappy@1 from inflight dependencies
4026 silly cache add args [ 'wrappy@1', null ]
4027 verbose cache add spec wrappy@1
4028 silly cache add parsed spec { raw: 'wrappy@1',
4028 silly cache add   scope: null,
4028 silly cache add   name: 'wrappy',
4028 silly cache add   rawSpec: '1',
4028 silly cache add   spec: '>=1.0.0 <2.0.0',
4028 silly cache add   type: 'range' }
4029 verbose addNamed wrappy@>=1.0.0 <2.0.0
4030 silly addNamed semver.valid null
4031 silly addNamed semver.validRange >=1.0.0 <2.0.0
4032 silly addNameRange { name: 'wrappy', range: '>=1.0.0 <2.0.0', hasData: false }
4033 silly mapToRegistry name wrappy
4034 silly mapToRegistry using default registry
4035 silly mapToRegistry registry https://registry.npmjs.org/
4036 silly mapToRegistry uri https://registry.npmjs.org/wrappy
4037 verbose addNameRange registry:https://registry.npmjs.org/wrappy not in flight; fetching
4038 info preinstall inherits@2.0.1
4039 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\wrappy\1.0.1\package\package.json written
4040 silly install resolved [ { name: 'wrappy',
4040 silly install resolved     version: '1.0.1',
4040 silly install resolved     description: 'Callback wrapping utility',
4040 silly install resolved     main: 'wrappy.js',
4040 silly install resolved     directories: { test: 'test' },
4040 silly install resolved     dependencies: {},
4040 silly install resolved     devDependencies: { tap: '^0.4.12' },
4040 silly install resolved     scripts: { test: 'tap test/*.js' },
4040 silly install resolved     repository: { type: 'git', url: 'https://github.com/npm/wrappy' },
4040 silly install resolved     author:
4040 silly install resolved      { name: 'Isaac Z. Schlueter',
4040 silly install resolved        email: 'i@izs.me',
4040 silly install resolved        url: 'http://blog.izs.me/' },
4040 silly install resolved     license: 'ISC',
4040 silly install resolved     bugs: { url: 'https://github.com/npm/wrappy/issues' },
4040 silly install resolved     homepage: 'https://github.com/npm/wrappy',
4040 silly install resolved     gitHead: '006a8cbac6b99988315834c207896eed71fd069a',
4040 silly install resolved     _id: 'wrappy@1.0.1',
4040 silly install resolved     _shasum: '1e65969965ccbc2db4548c6b84a6f2c5aedd4739',
4040 silly install resolved     _from: 'wrappy@>=1.0.0 <2.0.0',
4040 silly install resolved     _npmVersion: '2.0.0',
4040 silly install resolved     _nodeVersion: '0.10.31',
4040 silly install resolved     _npmUser: { name: 'isaacs', email: 'i@izs.me' },
4040 silly install resolved     maintainers: [ [Object] ],
4040 silly install resolved     dist:
4040 silly install resolved      { shasum: '1e65969965ccbc2db4548c6b84a6f2c5aedd4739',
4040 silly install resolved        tarball: 'http://registry.npmjs.org/wrappy/-/wrappy-1.0.1.tgz' },
4040 silly install resolved     _resolved: 'https://registry.npmjs.org/wrappy/-/wrappy-1.0.1.tgz',
4040 silly install resolved     readme: 'ERROR: No README data found!' } ]
4041 info install wrappy@1.0.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once
4042 info installOne wrappy@1.0.1
4043 verbose installOne of wrappy to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once not in flight; installing
4044 silly install resolved []
4045 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inherits
4046 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inherits
4047 verbose linkStuff [ false,
4047 verbose linkStuff   false,
4047 verbose linkStuff   false,
4047 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\fs-extra\\node_modules\\rimraf\\node_modules\\glob\\node_modules' ]
4048 info linkStuff inherits@2.0.1
4049 verbose get https://registry.npmjs.org/wrappy not expired, no request
4050 silly addNameRange number 2 { name: 'wrappy', range: '>=1.0.0 <2.0.0', hasData: true }
4051 silly addNameRange versions [ 'wrappy', [ '1.0.0', '1.0.1' ] ]
4052 verbose addNamed wrappy@1.0.1
4053 silly addNamed semver.valid 1.0.1
4054 silly addNamed semver.validRange 1.0.1
4055 silly cache afterAdd wrappy@1.0.1
4056 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\wrappy\1.0.1\package\package.json not in flight; writing
4057 verbose linkBins inherits@2.0.1
4058 verbose linkMans inherits@2.0.1
4059 verbose rebuildBundles inherits@2.0.1
4060 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\wrappy-854569a930f20553.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once\node_modules\wrappy
4061 info install inherits@2.0.1
4062 silly install write writing wrappy 1.0.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once\node_modules\wrappy
4063 silly cache addNamed cb wrappy@1.0.1
4064 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once\node_modules\wrappy
4065 info postinstall inherits@2.0.1
4066 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once\node_modules\wrappy
4067 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\wrappy\1.0.1\package.tgz
4068 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once\node_modules\wrappy
4069 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once\node_modules\wrappy
4070 silly gunzTarPerm modes [ '777', '666' ]
4071 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\wrappy\1.0.1\package\package.json written
4072 silly install resolved [ { name: 'wrappy',
4072 silly install resolved     version: '1.0.1',
4072 silly install resolved     description: 'Callback wrapping utility',
4072 silly install resolved     main: 'wrappy.js',
4072 silly install resolved     directories: { test: 'test' },
4072 silly install resolved     dependencies: {},
4072 silly install resolved     devDependencies: { tap: '^0.4.12' },
4072 silly install resolved     scripts: { test: 'tap test/*.js' },
4072 silly install resolved     repository: { type: 'git', url: 'https://github.com/npm/wrappy' },
4072 silly install resolved     author:
4072 silly install resolved      { name: 'Isaac Z. Schlueter',
4072 silly install resolved        email: 'i@izs.me',
4072 silly install resolved        url: 'http://blog.izs.me/' },
4072 silly install resolved     license: 'ISC',
4072 silly install resolved     bugs: { url: 'https://github.com/npm/wrappy/issues' },
4072 silly install resolved     homepage: 'https://github.com/npm/wrappy',
4072 silly install resolved     gitHead: '006a8cbac6b99988315834c207896eed71fd069a',
4072 silly install resolved     _id: 'wrappy@1.0.1',
4072 silly install resolved     _shasum: '1e65969965ccbc2db4548c6b84a6f2c5aedd4739',
4072 silly install resolved     _from: 'wrappy@>=1.0.0 <2.0.0',
4072 silly install resolved     _npmVersion: '2.0.0',
4072 silly install resolved     _nodeVersion: '0.10.31',
4072 silly install resolved     _npmUser: { name: 'isaacs', email: 'i@izs.me' },
4072 silly install resolved     maintainers: [ [Object] ],
4072 silly install resolved     dist:
4072 silly install resolved      { shasum: '1e65969965ccbc2db4548c6b84a6f2c5aedd4739',
4072 silly install resolved        tarball: 'http://registry.npmjs.org/wrappy/-/wrappy-1.0.1.tgz' },
4072 silly install resolved     _resolved: 'https://registry.npmjs.org/wrappy/-/wrappy-1.0.1.tgz',
4072 silly install resolved     readme: 'ERROR: No README data found!' } ]
4073 info install wrappy@1.0.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight
4074 info installOne wrappy@1.0.1
4075 verbose installOne of wrappy to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight not in flight; installing
4076 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\inherits-772dd3eb946f9c06.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inherits
4077 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\wrappy-50bdb85d78f47b57.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight\node_modules\wrappy
4078 silly gunzTarPerm extractEntry package.json
4079 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
4080 silly install write writing wrappy 1.0.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight\node_modules\wrappy
4081 silly cache addNamed cb wrappy@1.0.1
4082 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight\node_modules\wrappy
4083 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight\node_modules\wrappy
4084 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\wrappy\1.0.1\package.tgz
4085 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight\node_modules\wrappy
4086 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight\node_modules\wrappy
4087 silly gunzTarPerm modes [ '777', '666' ]
4088 silly gunzTarPerm extractEntry README.md
4089 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
4090 silly gunzTarPerm extractEntry LICENSE
4091 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
4092 silly gunzTarPerm extractEntry package.json
4093 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
4094 silly gunzTarPerm extractEntry wrappy.js
4095 silly gunzTarPerm modified mode [ 'wrappy.js', 420, 438 ]
4096 silly gunzTarPerm extractEntry test/basic.js
4097 silly gunzTarPerm modified mode [ 'test/basic.js', 420, 438 ]
4098 silly gunzTarPerm extractEntry README.md
4099 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
4100 silly gunzTarPerm extractEntry LICENSE
4101 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
4102 info preinstall minimatch@2.0.8
4103 silly prepareForInstallMany adding brace-expansion@^1.0.0 from minimatch dependencies
4104 silly cache add args [ 'brace-expansion@^1.0.0', null ]
4105 verbose cache add spec brace-expansion@^1.0.0
4106 silly cache add parsed spec { raw: 'brace-expansion@^1.0.0',
4106 silly cache add   scope: null,
4106 silly cache add   name: 'brace-expansion',
4106 silly cache add   rawSpec: '^1.0.0',
4106 silly cache add   spec: '>=1.0.0 <2.0.0',
4106 silly cache add   type: 'range' }
4107 verbose addNamed brace-expansion@>=1.0.0 <2.0.0
4108 silly addNamed semver.valid null
4109 silly addNamed semver.validRange >=1.0.0 <2.0.0
4110 silly addNameRange { name: 'brace-expansion',
4110 silly addNameRange   range: '>=1.0.0 <2.0.0',
4110 silly addNameRange   hasData: false }
4111 silly mapToRegistry name brace-expansion
4112 silly mapToRegistry using default registry
4113 silly mapToRegistry registry https://registry.npmjs.org/
4114 silly mapToRegistry uri https://registry.npmjs.org/brace-expansion
4115 verbose addNameRange registry:https://registry.npmjs.org/brace-expansion not in flight; fetching
4116 silly gunzTarPerm extractEntry wrappy.js
4117 silly gunzTarPerm modified mode [ 'wrappy.js', 420, 438 ]
4118 silly gunzTarPerm extractEntry test/basic.js
4119 silly gunzTarPerm modified mode [ 'test/basic.js', 420, 438 ]
4120 verbose request uri https://registry.npmjs.org/brace-expansion
4121 verbose request no auth needed
4122 info attempt registry request try #1 at 21:51:44
4123 verbose etag "18Z2VDE6EPY9JHP7D0I3PN5DH"
4124 http request GET https://registry.npmjs.org/brace-expansion
4125 http 304 https://registry.npmjs.org/abbrev
4126 silly get cb [ 304,
4126 silly get   { date: 'Wed, 03 Jun 2015 13:53:02 GMT',
4126 silly get     via: '1.1 varnish',
4126 silly get     'cache-control': 'max-age=60',
4126 silly get     etag: '"9LIZWD2QXRPQNVEKVLML5E2JN"',
4126 silly get     age: '28',
4126 silly get     connection: 'keep-alive',
4126 silly get     'x-served-by': 'cache-lax1432-LAX',
4126 silly get     'x-cache': 'HIT',
4126 silly get     'x-cache-hits': '7',
4126 silly get     'x-timer': 'S1433339582.292220,VS0,VE0',
4126 silly get     vary: 'Accept' } ]
4127 verbose etag https://registry.npmjs.org/abbrev from cache
4128 verbose get saving abbrev to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\abbrev\.cache.json
4129 info preinstall wrappy@1.0.1
4130 silly install resolved []
4131 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once\node_modules\wrappy
4132 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once\node_modules\wrappy
4133 verbose linkStuff [ false,
4133 verbose linkStuff   false,
4133 verbose linkStuff   false,
4133 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\fs-extra\\node_modules\\rimraf\\node_modules\\glob\\node_modules\\once\\node_modules' ]
4134 info linkStuff wrappy@1.0.1
4135 verbose linkBins wrappy@1.0.1
4136 verbose linkMans wrappy@1.0.1
4137 verbose rebuildBundles wrappy@1.0.1
4138 info install wrappy@1.0.1
4139 info postinstall wrappy@1.0.1
4140 silly addNameRange number 2 { name: 'abbrev', range: '>=1.0.0 <2.0.0', hasData: true }
4141 silly addNameRange versions [ 'abbrev', [ '1.0.3', '1.0.4', '1.0.5', '1.0.6', '1.0.7' ] ]
4142 verbose addNamed abbrev@1.0.7
4143 silly addNamed semver.valid 1.0.7
4144 silly addNamed semver.validRange 1.0.7
4145 info preinstall wrappy@1.0.1
4146 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\wrappy-854569a930f20553.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once\node_modules\wrappy
4147 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once
4148 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once
4149 verbose linkStuff [ false,
4149 verbose linkStuff   false,
4149 verbose linkStuff   false,
4149 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\fs-extra\\node_modules\\rimraf\\node_modules\\glob\\node_modules' ]
4150 info linkStuff once@1.3.2
4151 verbose linkBins once@1.3.2
4152 verbose linkMans once@1.3.2
4153 verbose rebuildBundles once@1.3.2
4154 silly install resolved []
4155 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight\node_modules\wrappy
4156 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight\node_modules\wrappy
4157 verbose linkStuff [ false,
4157 verbose linkStuff   false,
4157 verbose linkStuff   false,
4157 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\fs-extra\\node_modules\\rimraf\\node_modules\\glob\\node_modules\\inflight\\node_modules' ]
4158 info linkStuff wrappy@1.0.1
4159 verbose rebuildBundles [ 'wrappy' ]
4160 info install once@1.3.2
4161 silly cache afterAdd abbrev@1.0.7
4162 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\abbrev\1.0.7\package\package.json not in flight; writing
4163 verbose linkBins wrappy@1.0.1
4164 verbose linkMans wrappy@1.0.1
4165 verbose rebuildBundles wrappy@1.0.1
4166 info postinstall once@1.3.2
4167 info install wrappy@1.0.1
4168 info postinstall wrappy@1.0.1
4169 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\once-c0aa146635797a69.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\once
4170 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\abbrev\1.0.7\package\package.json written
4171 silly install resolved [ { name: 'abbrev',
4171 silly install resolved     version: '1.0.7',
4171 silly install resolved     description: 'Like ruby\'s abbrev module, but in js',
4171 silly install resolved     author: { name: 'Isaac Z. Schlueter', email: 'i@izs.me' },
4171 silly install resolved     main: 'abbrev.js',
4171 silly install resolved     scripts: { test: 'tap test.js --cov' },
4171 silly install resolved     repository:
4171 silly install resolved      { type: 'git',
4171 silly install resolved        url: 'git+ssh://git@github.com/isaacs/abbrev-js.git' },
4171 silly install resolved     license: 'ISC',
4171 silly install resolved     devDependencies: { tap: '^1.2.0' },
4171 silly install resolved     gitHead: '821d09ce7da33627f91bbd8ed631497ed6f760c2',
4171 silly install resolved     bugs: { url: 'https://github.com/isaacs/abbrev-js/issues' },
4171 silly install resolved     homepage: 'https://github.com/isaacs/abbrev-js#readme',
4171 silly install resolved     _id: 'abbrev@1.0.7',
4171 silly install resolved     _shasum: '5b6035b2ee9d4fb5cf859f08a9be81b208491843',
4171 silly install resolved     _from: 'abbrev@>=1.0.0 <2.0.0',
4171 silly install resolved     _npmVersion: '2.10.1',
4171 silly install resolved     _nodeVersion: '2.0.1',
4171 silly install resolved     _npmUser: { name: 'isaacs', email: 'isaacs@npmjs.com' },
4171 silly install resolved     dist:
4171 silly install resolved      { shasum: '5b6035b2ee9d4fb5cf859f08a9be81b208491843',
4171 silly install resolved        tarball: 'http://registry.npmjs.org/abbrev/-/abbrev-1.0.7.tgz' },
4171 silly install resolved     maintainers: [ [Object] ],
4171 silly install resolved     directories: {},
4171 silly install resolved     _resolved: 'https://registry.npmjs.org/abbrev/-/abbrev-1.0.7.tgz',
4171 silly install resolved     readme: 'ERROR: No README data found!' } ]
4172 info install abbrev@1.0.7 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt
4173 info installOne abbrev@1.0.7
4174 verbose installOne of abbrev to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt not in flight; installing
4175 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\wrappy-50bdb85d78f47b57.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight\node_modules\wrappy
4176 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight
4177 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight
4178 verbose linkStuff [ false,
4178 verbose linkStuff   false,
4178 verbose linkStuff   false,
4178 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\fs-extra\\node_modules\\rimraf\\node_modules\\glob\\node_modules' ]
4179 info linkStuff inflight@1.0.4
4180 verbose linkBins inflight@1.0.4
4181 verbose linkMans inflight@1.0.4
4182 verbose rebuildBundles inflight@1.0.4
4183 verbose rebuildBundles [ 'wrappy' ]
4184 info install inflight@1.0.4
4185 info postinstall inflight@1.0.4
4186 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\abbrev-d84b839a2e13f086.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt\node_modules\abbrev
4187 silly install write writing abbrev 1.0.7 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt\node_modules\abbrev
4188 silly cache addNamed cb abbrev@1.0.7
4189 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt\node_modules\abbrev
4190 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\inflight-7cd6ff3a11484e13.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\inflight
4191 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt\node_modules\abbrev
4192 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\abbrev\1.0.7\package.tgz
4193 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt\node_modules\abbrev
4194 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt\node_modules\abbrev
4195 silly gunzTarPerm modes [ '777', '666' ]
4196 silly gunzTarPerm extractEntry package.json
4197 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
4198 silly gunzTarPerm extractEntry .npmignore
4199 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
4200 silly gunzTarPerm extractEntry README.md
4201 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
4202 silly gunzTarPerm extractEntry LICENSE
4203 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
4204 silly gunzTarPerm extractEntry abbrev.js
4205 silly gunzTarPerm modified mode [ 'abbrev.js', 420, 438 ]
4206 silly gunzTarPerm extractEntry test.js
4207 silly gunzTarPerm modified mode [ 'test.js', 420, 438 ]
4208 silly gunzTarPerm extractEntry CONTRIBUTING.md
4209 silly gunzTarPerm modified mode [ 'CONTRIBUTING.md', 420, 438 ]
4210 silly gunzTarPerm extractEntry .travis.yml
4211 silly gunzTarPerm modified mode [ '.travis.yml', 420, 438 ]
4212 http 304 https://registry.npmjs.org/mime
4213 silly get cb [ 304,
4213 silly get   { date: 'Wed, 03 Jun 2015 13:53:02 GMT',
4213 silly get     via: '1.1 varnish',
4213 silly get     'cache-control': 'max-age=60',
4213 silly get     etag: '"3ZRQIU5H2D52GRYT3000WPDFS"',
4213 silly get     age: '35',
4213 silly get     connection: 'keep-alive',
4213 silly get     'x-served-by': 'cache-lax1420-LAX',
4213 silly get     'x-cache': 'HIT',
4213 silly get     'x-cache-hits': '1',
4213 silly get     'x-timer': 'S1433339582.377758,VS0,VE0',
4213 silly get     vary: 'Accept' } ]
4214 verbose etag https://registry.npmjs.org/mime from cache
4215 verbose get saving mime to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\mime\.cache.json
4216 http 304 https://registry.npmjs.org/async
4217 silly get cb [ 304,
4217 silly get   { date: 'Wed, 03 Jun 2015 13:53:02 GMT',
4217 silly get     via: '1.1 varnish',
4217 silly get     'cache-control': 'max-age=60',
4217 silly get     etag: '"76AGQ5DBQN6QJB0A50CLCMHMU"',
4217 silly get     age: '48',
4217 silly get     connection: 'keep-alive',
4217 silly get     'x-served-by': 'cache-lax1431-LAX',
4217 silly get     'x-cache': 'HIT',
4217 silly get     'x-cache-hits': '3',
4217 silly get     'x-timer': 'S1433339582.378754,VS0,VE0',
4217 silly get     vary: 'Accept' } ]
4218 verbose etag https://registry.npmjs.org/async from cache
4219 verbose get saving async to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\async\.cache.json
4220 silly addNameRange number 2 { name: 'mime', range: '>=1.2.11 <1.3.0', hasData: true }
4221 silly addNameRange versions [ 'mime',
4221 silly addNameRange   [ '1.0.0',
4221 silly addNameRange     '1.1.0',
4221 silly addNameRange     '1.2.1',
4221 silly addNameRange     '1.2.2',
4221 silly addNameRange     '1.2.3',
4221 silly addNameRange     '1.2.4',
4221 silly addNameRange     '1.2.5',
4221 silly addNameRange     '1.2.6',
4221 silly addNameRange     '1.2.7',
4221 silly addNameRange     '1.2.8',
4221 silly addNameRange     '1.2.9',
4221 silly addNameRange     '1.2.10',
4221 silly addNameRange     '1.2.11',
4221 silly addNameRange     '1.3.0',
4221 silly addNameRange     '1.3.2',
4221 silly addNameRange     '1.3.3',
4221 silly addNameRange     '1.3.4' ] ]
4222 verbose addNamed mime@1.2.11
4223 silly addNamed semver.valid 1.2.11
4224 silly addNamed semver.validRange 1.2.11
4225 silly addNameRange number 2 { name: 'async', range: '>=0.9.0 <0.10.0', hasData: true }
4226 silly addNameRange versions [ 'async',
4226 silly addNameRange   [ '0.1.0',
4226 silly addNameRange     '0.1.1',
4226 silly addNameRange     '0.1.2',
4226 silly addNameRange     '0.1.3',
4226 silly addNameRange     '0.1.4',
4226 silly addNameRange     '0.1.5',
4226 silly addNameRange     '0.1.6',
4226 silly addNameRange     '0.1.7',
4226 silly addNameRange     '0.1.8',
4226 silly addNameRange     '0.1.9',
4226 silly addNameRange     '0.1.10',
4226 silly addNameRange     '0.1.11',
4226 silly addNameRange     '0.1.12',
4226 silly addNameRange     '0.1.13',
4226 silly addNameRange     '0.1.14',
4226 silly addNameRange     '0.1.15',
4226 silly addNameRange     '0.1.16',
4226 silly addNameRange     '0.1.17',
4226 silly addNameRange     '0.1.18',
4226 silly addNameRange     '0.1.19',
4226 silly addNameRange     '0.1.20',
4226 silly addNameRange     '0.1.21',
4226 silly addNameRange     '0.1.22',
4226 silly addNameRange     '0.2.0',
4226 silly addNameRange     '0.2.1',
4226 silly addNameRange     '0.2.2',
4226 silly addNameRange     '0.2.3',
4226 silly addNameRange     '0.2.4',
4226 silly addNameRange     '0.2.5',
4226 silly addNameRange     '0.2.6',
4226 silly addNameRange     '0.2.7',
4226 silly addNameRange     '0.2.8',
4226 silly addNameRange     '0.2.9',
4226 silly addNameRange     '0.2.10',
4226 silly addNameRange     '0.3.0',
4226 silly addNameRange     '0.4.0',
4226 silly addNameRange     '0.4.1',
4226 silly addNameRange     '0.5.0',
4226 silly addNameRange     '0.6.0',
4226 silly addNameRange     '0.6.1',
4226 silly addNameRange     '0.6.2',
4226 silly addNameRange     '0.7.0',
4226 silly addNameRange     '0.8.0',
4226 silly addNameRange     '0.9.0',
4226 silly addNameRange     '0.9.2',
4226 silly addNameRange     '1.0.0',
4226 silly addNameRange     '1.1.0',
4226 silly addNameRange     '1.2.0' ] ]
4227 verbose addNamed async@0.9.2
4228 silly addNamed semver.valid 0.9.2
4229 silly addNamed semver.validRange 0.9.2
4230 silly mapToRegistry name async
4231 silly mapToRegistry using default registry
4232 silly mapToRegistry registry https://registry.npmjs.org/
4233 silly mapToRegistry uri https://registry.npmjs.org/async
4234 verbose addRemoteTarball https://registry.npmjs.org/async/-/async-0.9.2.tgz not in flight; adding
4235 verbose addRemoteTarball [ 'https://registry.npmjs.org/async/-/async-0.9.2.tgz',
4235 verbose addRemoteTarball   'aea74d5e61c1f899613bf64bda66d4c78f2fd17d' ]
4236 silly cache afterAdd mime@1.2.11
4237 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\mime\1.2.11\package\package.json not in flight; writing
4238 info retry fetch attempt 1 at 21:51:44
4239 info attempt registry request try #1 at 21:51:44
4240 http fetch GET https://registry.npmjs.org/async/-/async-0.9.2.tgz
4241 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\mime\1.2.11\package\package.json written
4242 info preinstall abbrev@1.0.7
4243 silly install resolved []
4244 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt\node_modules\abbrev
4245 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt\node_modules\abbrev
4246 verbose linkStuff [ false,
4246 verbose linkStuff   false,
4246 verbose linkStuff   false,
4246 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules\\nopt\\node_modules' ]
4247 info linkStuff abbrev@1.0.7
4248 verbose linkBins abbrev@1.0.7
4249 verbose linkMans abbrev@1.0.7
4250 verbose rebuildBundles abbrev@1.0.7
4251 info install abbrev@1.0.7
4252 info postinstall abbrev@1.0.7
4253 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\abbrev-d84b839a2e13f086.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt\node_modules\abbrev
4254 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt
4255 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt
4256 verbose linkStuff [ false,
4256 verbose linkStuff   false,
4256 verbose linkStuff   false,
4256 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules' ]
4257 info linkStuff nopt@3.0.2
4258 verbose linkBins nopt@3.0.2
4259 verbose link bins [ { nopt: './bin/nopt.js' },
4259 verbose link bins   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules\\.bin',
4259 verbose link bins   false ]
4260 verbose linkMans nopt@3.0.2
4261 verbose rebuildBundles nopt@3.0.2
4262 verbose rebuildBundles [ 'abbrev' ]
4263 info install nopt@3.0.2
4264 info postinstall nopt@3.0.2
4265 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\nopt-c2f3d75544cae62c.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\nopt
4266 http 304 https://registry.npmjs.org/readable-stream
4267 silly get cb [ 304,
4267 silly get   { date: 'Wed, 03 Jun 2015 13:53:02 GMT',
4267 silly get     via: '1.1 varnish',
4267 silly get     'cache-control': 'max-age=60',
4267 silly get     etag: '"6O1H7OGAPQTOP5BUMS29K973M"',
4267 silly get     age: '59',
4267 silly get     connection: 'keep-alive',
4267 silly get     'x-served-by': 'cache-lax1420-LAX',
4267 silly get     'x-cache': 'HIT',
4267 silly get     'x-cache-hits': '5',
4267 silly get     'x-timer': 'S1433339582.550688,VS0,VE0',
4267 silly get     vary: 'Accept' } ]
4268 verbose etag https://registry.npmjs.org/readable-stream from cache
4269 verbose get saving readable-stream to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\readable-stream\.cache.json
4270 silly addNameRange number 2 { name: 'readable-stream',
4270 silly addNameRange   range: '>=1.0.26 <1.1.0',
4270 silly addNameRange   hasData: true }
4271 silly addNameRange versions [ 'readable-stream',
4271 silly addNameRange   [ '0.0.1',
4271 silly addNameRange     '0.0.2',
4271 silly addNameRange     '0.0.3',
4271 silly addNameRange     '0.0.4',
4271 silly addNameRange     '0.1.0',
4271 silly addNameRange     '0.2.0',
4271 silly addNameRange     '0.3.0',
4271 silly addNameRange     '0.3.1',
4271 silly addNameRange     '1.0.0',
4271 silly addNameRange     '1.0.1',
4271 silly addNameRange     '1.0.2',
4271 silly addNameRange     '1.0.15',
4271 silly addNameRange     '1.0.17',
4271 silly addNameRange     '1.1.7',
4271 silly addNameRange     '1.1.8',
4271 silly addNameRange     '1.1.9',
4271 silly addNameRange     '1.0.24',
4271 silly addNameRange     '1.0.25',
4271 silly addNameRange     '1.1.10',
4271 silly addNameRange     '1.0.25-1',
4271 silly addNameRange     '1.1.11',
4271 silly addNameRange     '1.0.26',
4271 silly addNameRange     '1.0.26-1',
4271 silly addNameRange     '1.1.11-1',
4271 silly addNameRange     '1.0.26-2',
4271 silly addNameRange     '1.1.12',
4271 silly addNameRange     '1.0.26-3',
4271 silly addNameRange     '1.0.26-4',
4271 silly addNameRange     '1.1.12-1',
4271 silly addNameRange     '1.0.27-1',
4271 silly addNameRange     '1.1.13-1',
4271 silly addNameRange     '1.0.31',
4271 silly addNameRange     '1.1.13',
4271 silly addNameRange     '1.0.32',
4271 silly addNameRange     '1.0.32-1',
4271 silly addNameRange     '1.0.33-1',
4271 silly addNameRange     '1.0.33-2',
4271 silly addNameRange     '1.0.33' ] ]
4272 verbose addNamed readable-stream@1.0.33
4273 silly addNamed semver.valid 1.0.33
4274 silly addNamed semver.validRange 1.0.33
4275 silly cache afterAdd readable-stream@1.0.33
4276 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\readable-stream\1.0.33\package\package.json not in flight; writing
4277 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\readable-stream\1.0.33\package\package.json written
4278 silly install resolved [ { name: 'readable-stream',
4278 silly install resolved     version: '1.0.33',
4278 silly install resolved     description: 'Streams2, a user-land copy of the stream library from Node.js v0.10.x',
4278 silly install resolved     main: 'readable.js',
4278 silly install resolved     dependencies:
4278 silly install resolved      { 'core-util-is': '~1.0.0',
4278 silly install resolved        isarray: '0.0.1',
4278 silly install resolved        string_decoder: '~0.10.x',
4278 silly install resolved        inherits: '~2.0.1' },
4278 silly install resolved     devDependencies: { tap: '~0.2.6' },
4278 silly install resolved     scripts: { test: 'tap test/simple/*.js' },
4278 silly install resolved     repository: { type: 'git', url: 'git://github.com/isaacs/readable-stream' },
4278 silly install resolved     keywords: [ 'readable', 'stream', 'pipe' ],
4278 silly install resolved     browser: { util: false },
4278 silly install resolved     author:
4278 silly install resolved      { name: 'Isaac Z. Schlueter',
4278 silly install resolved        email: 'i@izs.me',
4278 silly install resolved        url: 'http://blog.izs.me/' },
4278 silly install resolved     license: 'MIT',
4278 silly install resolved     gitHead: '0bf97a117c5646556548966409ebc57a6dda2638',
4278 silly install resolved     bugs: { url: 'https://github.com/isaacs/readable-stream/issues' },
4278 silly install resolved     homepage: 'https://github.com/isaacs/readable-stream',
4278 silly install resolved     _id: 'readable-stream@1.0.33',
4278 silly install resolved     _shasum: '3a360dd66c1b1d7fd4705389860eda1d0f61126c',
4278 silly install resolved     _from: 'readable-stream@>=1.0.26 <1.1.0',
4278 silly install resolved     _npmVersion: '1.4.28',
4278 silly install resolved     _npmUser: { name: 'rvagg', email: 'rod@vagg.org' },
4278 silly install resolved     maintainers: [ [Object], [Object], [Object] ],
4278 silly install resolved     dist:
4278 silly install resolved      { shasum: '3a360dd66c1b1d7fd4705389860eda1d0f61126c',
4278 silly install resolved        tarball: 'http://registry.npmjs.org/readable-stream/-/readable-stream-1.0.33.tgz' },
4278 silly install resolved     directories: {},
4278 silly install resolved     _resolved: 'https://registry.npmjs.org/readable-stream/-/readable-stream-1.0.33.tgz',
4278 silly install resolved     readme: 'ERROR: No README data found!' } ]
4279 info install readable-stream@1.0.33 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl
4280 info installOne readable-stream@1.0.33
4281 verbose installOne of readable-stream to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl not in flight; installing
4282 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\readable-stream-52c1bf278af04ae6.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream
4283 silly install write writing readable-stream 1.0.33 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream
4284 silly cache addNamed cb readable-stream@1.0.33
4285 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream
4286 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream
4287 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\readable-stream\1.0.33\package.tgz
4288 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream
4289 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream
4290 silly gunzTarPerm modes [ '777', '666' ]
4291 silly gunzTarPerm extractEntry package.json
4292 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
4293 silly gunzTarPerm extractEntry .npmignore
4294 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
4295 silly gunzTarPerm extractEntry README.md
4296 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
4297 silly gunzTarPerm extractEntry LICENSE
4298 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
4299 silly gunzTarPerm extractEntry duplex.js
4300 silly gunzTarPerm modified mode [ 'duplex.js', 420, 438 ]
4301 http 304 https://registry.npmjs.org/asn1
4302 silly get cb [ 304,
4302 silly get   { date: 'Wed, 03 Jun 2015 13:53:02 GMT',
4302 silly get     via: '1.1 varnish',
4302 silly get     'cache-control': 'max-age=60',
4302 silly get     etag: '"68E36A3KXYBYELOVRJJMLAXLK"',
4302 silly get     age: '29',
4302 silly get     connection: 'keep-alive',
4302 silly get     'x-served-by': 'cache-lax1422-LAX',
4302 silly get     'x-cache': 'HIT',
4302 silly get     'x-cache-hits': '1',
4302 silly get     'x-timer': 'S1433339582.616746,VS0,VE0',
4302 silly get     vary: 'Accept' } ]
4303 verbose etag https://registry.npmjs.org/asn1 from cache
4304 verbose get saving asn1 to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\asn1\.cache.json
4305 silly gunzTarPerm extractEntry writable.js
4306 silly gunzTarPerm modified mode [ 'writable.js', 420, 438 ]
4307 silly gunzTarPerm extractEntry passthrough.js
4308 silly gunzTarPerm modified mode [ 'passthrough.js', 420, 438 ]
4309 silly gunzTarPerm extractEntry readable.js
4310 silly gunzTarPerm modified mode [ 'readable.js', 420, 438 ]
4311 silly gunzTarPerm extractEntry transform.js
4312 silly gunzTarPerm modified mode [ 'transform.js', 420, 438 ]
4313 silly cache afterAdd asn1@0.1.11
4314 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\asn1\0.1.11\package\package.json not in flight; writing
4315 silly gunzTarPerm extractEntry lib/_stream_duplex.js
4316 silly gunzTarPerm modified mode [ 'lib/_stream_duplex.js', 420, 438 ]
4317 silly gunzTarPerm extractEntry lib/_stream_passthrough.js
4318 silly gunzTarPerm modified mode [ 'lib/_stream_passthrough.js', 420, 438 ]
4319 silly gunzTarPerm extractEntry lib/_stream_readable.js
4320 silly gunzTarPerm modified mode [ 'lib/_stream_readable.js', 420, 438 ]
4321 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\asn1\0.1.11\package\package.json written
4322 silly gunzTarPerm extractEntry lib/_stream_transform.js
4323 silly gunzTarPerm modified mode [ 'lib/_stream_transform.js', 420, 438 ]
4324 silly gunzTarPerm extractEntry lib/_stream_writable.js
4325 silly gunzTarPerm modified mode [ 'lib/_stream_writable.js', 420, 438 ]
4326 http 304 https://registry.npmjs.org/assert-plus
4327 silly get cb [ 304,
4327 silly get   { date: 'Wed, 03 Jun 2015 13:53:02 GMT',
4327 silly get     via: '1.1 varnish',
4327 silly get     'cache-control': 'max-age=60',
4327 silly get     etag: '"BJ6UE1EGKYKF2OZ2UJOCA8YAB"',
4327 silly get     age: '0',
4327 silly get     connection: 'keep-alive',
4327 silly get     'x-served-by': 'cache-lax1422-LAX',
4327 silly get     'x-cache': 'HIT',
4327 silly get     'x-cache-hits': '1',
4327 silly get     'x-timer': 'S1433339582.603739,VS0,VE80',
4327 silly get     vary: 'Accept' } ]
4328 verbose etag https://registry.npmjs.org/assert-plus from cache
4329 verbose get saving assert-plus to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\assert-plus\.cache.json
4330 silly addNameRange number 2 { name: 'assert-plus', range: '>=0.1.5 <0.2.0', hasData: true }
4331 silly addNameRange versions [ 'assert-plus',
4331 silly addNameRange   [ '0.1.0', '0.1.1', '0.1.2', '0.1.3', '0.1.4', '0.1.5' ] ]
4332 verbose addNamed assert-plus@0.1.5
4333 silly addNamed semver.valid 0.1.5
4334 silly addNamed semver.validRange 0.1.5
4335 silly cache afterAdd assert-plus@0.1.5
4336 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\assert-plus\0.1.5\package\package.json not in flight; writing
4337 info preinstall readable-stream@1.0.33
4338 silly prepareForInstallMany adding core-util-is@~1.0.0 from readable-stream dependencies
4339 silly prepareForInstallMany adding isarray@0.0.1 from readable-stream dependencies
4340 silly prepareForInstallMany adding string_decoder@~0.10.x from readable-stream dependencies
4341 silly prepareForInstallMany adding inherits@~2.0.1 from readable-stream dependencies
4342 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\assert-plus\0.1.5\package\package.json written
4343 silly cache add args [ 'core-util-is@~1.0.0', null ]
4344 verbose cache add spec core-util-is@~1.0.0
4345 silly cache add args [ 'isarray@0.0.1', null ]
4346 verbose cache add spec isarray@0.0.1
4347 silly cache add parsed spec { raw: 'core-util-is@~1.0.0',
4347 silly cache add   scope: null,
4347 silly cache add   name: 'core-util-is',
4347 silly cache add   rawSpec: '~1.0.0',
4347 silly cache add   spec: '>=1.0.0 <1.1.0',
4347 silly cache add   type: 'range' }
4348 verbose addNamed core-util-is@>=1.0.0 <1.1.0
4349 silly addNamed semver.valid null
4350 silly addNamed semver.validRange >=1.0.0 <1.1.0
4351 silly addNameRange { name: 'core-util-is', range: '>=1.0.0 <1.1.0', hasData: false }
4352 silly mapToRegistry name core-util-is
4353 silly mapToRegistry using default registry
4354 silly mapToRegistry registry https://registry.npmjs.org/
4355 silly mapToRegistry uri https://registry.npmjs.org/core-util-is
4356 verbose addNameRange registry:https://registry.npmjs.org/core-util-is not in flight; fetching
4357 silly cache add parsed spec { raw: 'isarray@0.0.1',
4357 silly cache add   scope: null,
4357 silly cache add   name: 'isarray',
4357 silly cache add   rawSpec: '0.0.1',
4357 silly cache add   spec: '0.0.1',
4357 silly cache add   type: 'version' }
4358 verbose addNamed isarray@0.0.1
4359 silly addNamed semver.valid 0.0.1
4360 silly addNamed semver.validRange 0.0.1
4361 silly mapToRegistry name isarray
4362 silly mapToRegistry using default registry
4363 silly mapToRegistry registry https://registry.npmjs.org/
4364 silly mapToRegistry uri https://registry.npmjs.org/isarray
4365 verbose addNameVersion registry:https://registry.npmjs.org/isarray not in flight; fetching
4366 silly cache add args [ 'string_decoder@~0.10.x', null ]
4367 verbose cache add spec string_decoder@~0.10.x
4368 silly cache add parsed spec { raw: 'string_decoder@~0.10.x',
4368 silly cache add   scope: null,
4368 silly cache add   name: 'string_decoder',
4368 silly cache add   rawSpec: '~0.10.x',
4368 silly cache add   spec: '>=0.10.0 <0.11.0',
4368 silly cache add   type: 'range' }
4369 verbose addNamed string_decoder@>=0.10.0 <0.11.0
4370 silly addNamed semver.valid null
4371 silly addNamed semver.validRange >=0.10.0 <0.11.0
4372 silly addNameRange { name: 'string_decoder',
4372 silly addNameRange   range: '>=0.10.0 <0.11.0',
4372 silly addNameRange   hasData: false }
4373 silly mapToRegistry name string_decoder
4374 silly mapToRegistry using default registry
4375 silly mapToRegistry registry https://registry.npmjs.org/
4376 silly mapToRegistry uri https://registry.npmjs.org/string_decoder
4377 verbose addNameRange registry:https://registry.npmjs.org/string_decoder not in flight; fetching
4378 silly cache add args [ 'inherits@~2.0.1', null ]
4379 verbose cache add spec inherits@~2.0.1
4380 silly cache add parsed spec { raw: 'inherits@~2.0.1',
4380 silly cache add   scope: null,
4380 silly cache add   name: 'inherits',
4380 silly cache add   rawSpec: '~2.0.1',
4380 silly cache add   spec: '>=2.0.1 <2.1.0',
4380 silly cache add   type: 'range' }
4381 verbose addNamed inherits@>=2.0.1 <2.1.0
4382 silly addNamed semver.valid null
4383 silly addNamed semver.validRange >=2.0.1 <2.1.0
4384 silly addNameRange { name: 'inherits', range: '>=2.0.1 <2.1.0', hasData: false }
4385 silly mapToRegistry name inherits
4386 silly mapToRegistry using default registry
4387 silly mapToRegistry registry https://registry.npmjs.org/
4388 silly mapToRegistry uri https://registry.npmjs.org/inherits
4389 verbose addNameRange registry:https://registry.npmjs.org/inherits not in flight; fetching
4390 verbose request uri https://registry.npmjs.org/core-util-is
4391 verbose request no auth needed
4392 info attempt registry request try #1 at 21:51:44
4393 verbose etag "8N932ER6J79FE9PNV7H41QYLJ"
4394 http request GET https://registry.npmjs.org/core-util-is
4395 verbose request uri https://registry.npmjs.org/isarray
4396 verbose request no auth needed
4397 info attempt registry request try #1 at 21:51:44
4398 verbose etag "79XQA3ZXVF5QN0X2VYCD81HMN"
4399 http request GET https://registry.npmjs.org/isarray
4400 verbose request uri https://registry.npmjs.org/string_decoder
4401 verbose request no auth needed
4402 info attempt registry request try #1 at 21:51:44
4403 verbose etag "89NG6AVWTXZBFGLGXXUONULF1"
4404 http request GET https://registry.npmjs.org/string_decoder
4405 verbose get https://registry.npmjs.org/inherits not expired, no request
4406 silly addNameRange number 2 { name: 'inherits', range: '>=2.0.1 <2.1.0', hasData: true }
4407 silly addNameRange versions [ 'inherits', [ '1.0.0', '2.0.0', '2.0.1' ] ]
4408 verbose addNamed inherits@2.0.1
4409 silly addNamed semver.valid 2.0.1
4410 silly addNamed semver.validRange 2.0.1
4411 silly cache afterAdd inherits@2.0.1
4412 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\inherits\2.0.1\package\package.json not in flight; writing
4413 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\inherits\2.0.1\package\package.json written
4414 http 304 https://registry.npmjs.org/brace-expansion
4415 silly get cb [ 304,
4415 silly get   { date: 'Wed, 03 Jun 2015 13:53:03 GMT',
4415 silly get     via: '1.1 varnish',
4415 silly get     'cache-control': 'max-age=60',
4415 silly get     etag: '"18Z2VDE6EPY9JHP7D0I3PN5DH"',
4415 silly get     age: '51',
4415 silly get     connection: 'keep-alive',
4415 silly get     'x-served-by': 'cache-lax1432-LAX',
4415 silly get     'x-cache': 'HIT',
4415 silly get     'x-cache-hits': '2',
4415 silly get     'x-timer': 'S1433339583.350185,VS0,VE0',
4415 silly get     vary: 'Accept' } ]
4416 verbose etag https://registry.npmjs.org/brace-expansion from cache
4417 verbose get saving brace-expansion to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\brace-expansion\.cache.json
4418 http 304 https://registry.npmjs.org/ctype
4419 silly get cb [ 304,
4419 silly get   { date: 'Wed, 03 Jun 2015 13:53:02 GMT',
4419 silly get     via: '1.1 varnish',
4419 silly get     'cache-control': 'max-age=60',
4419 silly get     etag: '"9HXDEJQPPE1F7UJCISKGFRWPT"',
4419 silly get     age: '55',
4419 silly get     connection: 'keep-alive',
4419 silly get     'x-served-by': 'cache-lax1434-LAX',
4419 silly get     'x-cache': 'HIT',
4419 silly get     'x-cache-hits': '2',
4419 silly get     'x-timer': 'S1433339582.610555,VS0,VE0',
4419 silly get     vary: 'Accept' } ]
4420 verbose etag https://registry.npmjs.org/ctype from cache
4421 verbose get saving ctype to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\ctype\.cache.json
4422 silly addNameRange number 2 { name: 'brace-expansion',
4422 silly addNameRange   range: '>=1.0.0 <2.0.0',
4422 silly addNameRange   hasData: true }
4423 silly addNameRange versions [ 'brace-expansion', [ '0.0.0', '1.0.0', '1.0.1', '1.1.0' ] ]
4424 verbose addNamed brace-expansion@1.1.0
4425 silly addNamed semver.valid 1.1.0
4426 silly addNamed semver.validRange 1.1.0
4427 silly cache afterAdd brace-expansion@1.1.0
4428 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\brace-expansion\1.1.0\package\package.json not in flight; writing
4429 silly cache afterAdd ctype@0.5.3
4430 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\ctype\0.5.3\package\package.json not in flight; writing
4431 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\brace-expansion\1.1.0\package\package.json written
4432 silly install resolved [ { name: 'brace-expansion',
4432 silly install resolved     description: 'Brace expansion as known from sh/bash',
4432 silly install resolved     version: '1.1.0',
4432 silly install resolved     repository:
4432 silly install resolved      { type: 'git',
4432 silly install resolved        url: 'git://github.com/juliangruber/brace-expansion.git' },
4432 silly install resolved     homepage: 'https://github.com/juliangruber/brace-expansion',
4432 silly install resolved     main: 'index.js',
4432 silly install resolved     scripts: { test: 'tape test/*.js', gentest: 'bash test/generate.sh' },
4432 silly install resolved     dependencies: { 'balanced-match': '^0.2.0', 'concat-map': '0.0.1' },
4432 silly install resolved     devDependencies: { tape: '^3.0.3' },
4432 silly install resolved     keywords: [],
4432 silly install resolved     author:
4432 silly install resolved      { name: 'Julian Gruber',
4432 silly install resolved        email: 'mail@juliangruber.com',
4432 silly install resolved        url: 'http://juliangruber.com' },
4432 silly install resolved     license: 'MIT',
4432 silly install resolved     testling: { files: 'test/*.js', browsers: [Object] },
4432 silly install resolved     gitHead: 'b5fa3b1c74e5e2dba2d0efa19b28335641bc1164',
4432 silly install resolved     bugs: { url: 'https://github.com/juliangruber/brace-expansion/issues' },
4432 silly install resolved     _id: 'brace-expansion@1.1.0',
4432 silly install resolved     _shasum: 'c9b7d03c03f37bc704be100e522b40db8f6cfcd9',
4432 silly install resolved     _from: 'brace-expansion@>=1.0.0 <2.0.0',
4432 silly install resolved     _npmVersion: '2.1.10',
4432 silly install resolved     _nodeVersion: '0.10.32',
4432 silly install resolved     _npmUser: { name: 'juliangruber', email: 'julian@juliangruber.com' },
4432 silly install resolved     maintainers: [ [Object], [Object] ],
4432 silly install resolved     dist:
4432 silly install resolved      { shasum: 'c9b7d03c03f37bc704be100e522b40db8f6cfcd9',
4432 silly install resolved        tarball: 'http://registry.npmjs.org/brace-expansion/-/brace-expansion-1.1.0.tgz' },
4432 silly install resolved     directories: {},
4432 silly install resolved     _resolved: 'https://registry.npmjs.org/brace-expansion/-/brace-expansion-1.1.0.tgz',
4432 silly install resolved     readme: 'ERROR: No README data found!' } ]
4433 info install brace-expansion@1.1.0 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch
4434 info installOne brace-expansion@1.1.0
4435 verbose installOne of brace-expansion to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch not in flight; installing
4436 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\brace-expansion-5ee6b48d266e16a2.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion
4437 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\ctype\0.5.3\package\package.json written
4438 silly install resolved [ { author: { name: 'Mark Cavage', email: 'mcavage@gmail.com' },
4438 silly install resolved     contributors: [ [Object], [Object] ],
4438 silly install resolved     name: 'asn1',
4438 silly install resolved     description: 'Contains parsers and serializers for ASN.1 (currently BER only)',
4438 silly install resolved     version: '0.1.11',
4438 silly install resolved     repository: { type: 'git', url: 'git://github.com/mcavage/node-asn1.git' },
4438 silly install resolved     main: 'lib/index.js',
4438 silly install resolved     engines: { node: '>=0.4.9' },
4438 silly install resolved     dependencies: {},
4438 silly install resolved     devDependencies: { tap: '0.1.4' },
4438 silly install resolved     scripts:
4438 silly install resolved      { pretest: 'which gjslint; if [[ "$?" = 0 ]] ; then  gjslint --nojsdoc -r lib -r tst; else echo "Missing gjslint. Skipping lint"; fi',
4438 silly install resolved        test: 'tap ./tst' },
4438 silly install resolved     _npmUser: { name: 'mcavage', email: 'mcavage@gmail.com' },
4438 silly install resolved     _id: 'asn1@0.1.11',
4438 silly install resolved     _engineSupported: true,
4438 silly install resolved     _npmVersion: '1.1.0-beta-4',
4438 silly install resolved     _nodeVersion: 'v0.6.6',
4438 silly install resolved     _defaultsLoaded: true,
4438 silly install resolved     dist:
4438 silly install resolved      { shasum: '559be18376d08a4ec4dbe80877d27818639b2df7',
4438 silly install resolved        tarball: 'http://registry.npmjs.org/asn1/-/asn1-0.1.11.tgz' },
4438 silly install resolved     maintainers: [ [Object] ],
4438 silly install resolved     directories: {},
4438 silly install resolved     _shasum: '559be18376d08a4ec4dbe80877d27818639b2df7',
4438 silly install resolved     _resolved: 'https://registry.npmjs.org/asn1/-/asn1-0.1.11.tgz',
4438 silly install resolved     _from: 'asn1@0.1.11',
4438 silly install resolved     bugs: { url: 'https://github.com/mcavage/node-asn1/issues' },
4438 silly install resolved     readme: 'ERROR: No README data found!',
4438 silly install resolved     homepage: 'https://github.com/mcavage/node-asn1' },
4438 silly install resolved   { author: { name: 'Mark Cavage', email: 'mcavage@gmail.com' },
4438 silly install resolved     name: 'assert-plus',
4438 silly install resolved     description: 'Extra assertions on top of node\'s assert module',
4438 silly install resolved     version: '0.1.5',
4438 silly install resolved     main: './assert.js',
4438 silly install resolved     devDependencies: {},
4438 silly install resolved     optionalDependencies: {},
4438 silly install resolved     repository:
4438 silly install resolved      { type: 'git',
4438 silly install resolved        url: 'https://github.com/mcavage/node-assert-plus.git' },
4438 silly install resolved     engines: { node: '>=0.8' },
4438 silly install resolved     bugs: { url: 'https://github.com/mcavage/node-assert-plus/issues' },
4438 silly install resolved     dependencies: {},
4438 silly install resolved     _id: 'assert-plus@0.1.5',
4438 silly install resolved     dist:
4438 silly install resolved      { shasum: 'ee74009413002d84cec7219c6ac811812e723160',
4438 silly install resolved        tarball: 'http://registry.npmjs.org/assert-plus/-/assert-plus-0.1.5.tgz' },
4438 silly install resolved     _from: 'assert-plus@>=0.1.5 <0.2.0',
4438 silly install resolved     _npmVersion: '1.3.11',
4438 silly install resolved     _npmUser: { name: 'mcavage', email: 'mcavage@gmail.com' },
4438 silly install resolved     maintainers: [ [Object] ],
4438 silly install resolved     directories: {},
4438 silly install resolved     _shasum: 'ee74009413002d84cec7219c6ac811812e723160',
4438 silly install resolved     _resolved: 'https://registry.npmjs.org/assert-plus/-/assert-plus-0.1.5.tgz',
4438 silly install resolved     readme: 'ERROR: No README data found!',
4438 silly install resolved     homepage: 'https://github.com/mcavage/node-assert-plus',
4438 silly install resolved     scripts: {} },
4438 silly install resolved   { name: 'ctype',
4438 silly install resolved     version: '0.5.3',
4438 silly install resolved     description: 'read and write binary structures and data types',
4438 silly install resolved     homepage: 'https://github.com/rmustacc/node-ctype',
4438 silly install resolved     author: { name: 'Robert Mustacchi', email: 'rm@fingolfin.org' },
4438 silly install resolved     engines: { node: '>= 0.4' },
4438 silly install resolved     main: 'ctype.js',
4438 silly install resolved     repository:
4438 silly install resolved      { type: 'git',
4438 silly install resolved        url: 'https://github.com/rmustacc/node-ctype.git' },
4438 silly install resolved     _id: 'ctype@0.5.3',
4438 silly install resolved     dist:
4438 silly install resolved      { shasum: '82c18c2461f74114ef16c135224ad0b9144ca12f',
4438 silly install resolved        tarball: 'http://registry.npmjs.org/ctype/-/ctype-0.5.3.tgz' },
4438 silly install resolved     _npmVersion: '1.1.59',
4438 silly install resolved     _npmUser: { name: 'rm', email: 'rm@fingolfin.org' },
4438 silly install resolved     maintainers: [ [Object] ],
4438 silly install resolved     directories: {},
4438 silly install resolved     _shasum: '82c18c2461f74114ef16c135224ad0b9144ca12f',
4438 silly install resolved     _resolved: 'https://registry.npmjs.org/ctype/-/ctype-0.5.3.tgz',
4438 silly install resolved     _from: 'ctype@0.5.3',
4438 silly install resolved     bugs: { url: 'https://github.com/rmustacc/node-ctype/issues' },
4438 silly install resolved     readme: 'ERROR: No README data found!',
4438 silly install resolved     scripts: {} } ]
4439 info install asn1@0.1.11 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature
4440 info install assert-plus@0.1.5 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature
4441 info install ctype@0.5.3 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature
4442 info installOne asn1@0.1.11
4443 verbose installOne of asn1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature not in flight; installing
4444 info installOne assert-plus@0.1.5
4445 verbose installOne of assert-plus to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature not in flight; installing
4446 info installOne ctype@0.5.3
4447 verbose installOne of ctype to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature not in flight; installing
4448 silly install write writing brace-expansion 1.1.0 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion
4449 silly cache addNamed cb brace-expansion@1.1.0
4450 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion
4451 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion
4452 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\brace-expansion\1.1.0\package.tgz
4453 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion
4454 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion
4455 silly gunzTarPerm modes [ '777', '666' ]
4456 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\asn1-8fceb3d1e476aa4f.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\asn1
4457 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\assert-plus-7162f04ed79c9012.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\assert-plus
4458 silly install write writing asn1 0.1.11 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\asn1
4459 silly cache addNamed cb asn1@0.1.11
4460 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\asn1
4461 silly install write writing assert-plus 0.1.5 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\assert-plus
4462 silly cache addNamed cb assert-plus@0.1.5
4463 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\assert-plus
4464 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\ctype-cd88b1c070f7468c.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\ctype
4465 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\asn1
4466 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\assert-plus
4467 silly install write writing ctype 0.5.3 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\ctype
4468 silly cache addNamed cb ctype@0.5.3
4469 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\ctype
4470 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\asn1\0.1.11\package.tgz
4471 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\asn1
4472 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\asn1
4473 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\assert-plus\0.1.5\package.tgz
4474 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\assert-plus
4475 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\assert-plus
4476 silly gunzTarPerm extractEntry package.json
4477 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
4478 silly gunzTarPerm modes [ '777', '666' ]
4479 silly gunzTarPerm modes [ '777', '666' ]
4480 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\ctype
4481 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\ctype\0.5.3\package.tgz
4482 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\ctype
4483 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\ctype
4484 silly gunzTarPerm modes [ '777', '666' ]
4485 silly gunzTarPerm extractEntry .npmignore
4486 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
4487 silly gunzTarPerm extractEntry README.md
4488 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
4489 silly gunzTarPerm extractEntry package.json
4490 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
4491 silly gunzTarPerm extractEntry .npmignore
4492 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
4493 silly gunzTarPerm extractEntry package.json
4494 silly gunzTarPerm extractEntry README.md
4495 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
4496 silly gunzTarPerm extractEntry assert.js
4497 silly gunzTarPerm modified mode [ 'assert.js', 420, 438 ]
4498 silly gunzTarPerm extractEntry lib/
4499 silly gunzTarPerm modified mode [ 'lib/', 493, 511 ]
4500 silly gunzTarPerm extractEntry lib/ber/
4501 silly gunzTarPerm modified mode [ 'lib/ber/', 493, 511 ]
4502 silly gunzTarPerm extractEntry example.js
4503 silly gunzTarPerm modified mode [ 'example.js', 420, 438 ]
4504 silly gunzTarPerm extractEntry index.js
4505 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
4506 silly gunzTarPerm extractEntry .npmignore
4507 silly gunzTarPerm extractEntry README
4508 silly gunzTarPerm extractEntry LICENSE
4509 silly gunzTarPerm extractEntry ctio.js
4510 silly gunzTarPerm extractEntry lib/ber/errors.js
4511 silly gunzTarPerm modified mode [ 'lib/ber/errors.js', 420, 438 ]
4512 silly gunzTarPerm extractEntry lib/ber/index.js
4513 silly gunzTarPerm modified mode [ 'lib/ber/index.js', 420, 438 ]
4514 silly gunzTarPerm extractEntry lib/ber/reader.js
4515 silly gunzTarPerm modified mode [ 'lib/ber/reader.js', 420, 438 ]
4516 silly gunzTarPerm extractEntry .travis.yml
4517 silly gunzTarPerm modified mode [ '.travis.yml', 420, 438 ]
4518 silly gunzTarPerm extractEntry test/bash-comparison.js
4519 silly gunzTarPerm modified mode [ 'test/bash-comparison.js', 420, 438 ]
4520 silly gunzTarPerm extractEntry lib/ber/types.js
4521 silly gunzTarPerm modified mode [ 'lib/ber/types.js', 420, 438 ]
4522 silly gunzTarPerm extractEntry lib/ber/writer.js
4523 silly gunzTarPerm modified mode [ 'lib/ber/writer.js', 420, 438 ]
4524 silly gunzTarPerm extractEntry lib/index.js
4525 silly gunzTarPerm modified mode [ 'lib/index.js', 420, 438 ]
4526 silly gunzTarPerm extractEntry LICENSE
4527 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
4528 silly gunzTarPerm extractEntry package.json
4529 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
4530 silly gunzTarPerm extractEntry README.md
4531 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
4532 silly gunzTarPerm extractEntry tst/
4533 silly gunzTarPerm modified mode [ 'tst/', 493, 511 ]
4534 silly gunzTarPerm extractEntry tst/ber/
4535 silly gunzTarPerm modified mode [ 'tst/ber/', 493, 511 ]
4536 silly gunzTarPerm extractEntry tst/ber/reader.test.js
4537 silly gunzTarPerm modified mode [ 'tst/ber/reader.test.js', 420, 438 ]
4538 silly gunzTarPerm extractEntry tst/ber/writer.test.js
4539 silly gunzTarPerm modified mode [ 'tst/ber/writer.test.js', 420, 438 ]
4540 silly gunzTarPerm extractEntry ctf.js
4541 silly gunzTarPerm extractEntry test/same-type.js
4542 silly gunzTarPerm modified mode [ 'test/same-type.js', 420, 438 ]
4543 silly gunzTarPerm extractEntry test/dollar.js
4544 silly gunzTarPerm modified mode [ 'test/dollar.js', 420, 438 ]
4545 silly gunzTarPerm extractEntry test/empty-option.js
4546 silly gunzTarPerm modified mode [ 'test/empty-option.js', 420, 438 ]
4547 silly gunzTarPerm extractEntry test/pad.js
4548 silly gunzTarPerm modified mode [ 'test/pad.js', 420, 438 ]
4549 silly gunzTarPerm extractEntry test/order.js
4550 silly gunzTarPerm modified mode [ 'test/order.js', 420, 438 ]
4551 silly gunzTarPerm extractEntry test/nested.js
4552 silly gunzTarPerm modified mode [ 'test/nested.js', 420, 438 ]
4553 silly gunzTarPerm extractEntry test/sequence.js
4554 silly gunzTarPerm modified mode [ 'test/sequence.js', 420, 438 ]
4555 silly gunzTarPerm extractEntry test/negative-increment.js
4556 silly gunzTarPerm modified mode [ 'test/negative-increment.js', 420, 438 ]
4557 silly gunzTarPerm extractEntry test/bash-results.txt
4558 silly gunzTarPerm modified mode [ 'test/bash-results.txt', 420, 438 ]
4559 silly gunzTarPerm extractEntry test/generate.sh
4560 silly gunzTarPerm modified mode [ 'test/generate.sh', 420, 438 ]
4561 silly gunzTarPerm extractEntry test/cases.txt
4562 silly gunzTarPerm modified mode [ 'test/cases.txt', 420, 438 ]
4563 silly gunzTarPerm extractEntry ctype.js
4564 silly gunzTarPerm extractEntry man/man3ctype/ctio.3ctype
4565 info preinstall assert-plus@0.1.5
4566 silly gunzTarPerm extractEntry CHANGELOG
4567 silly gunzTarPerm extractEntry tools/jsstyle
4568 silly gunzTarPerm extractEntry tools/jsl.conf
4569 silly install resolved []
4570 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\assert-plus
4571 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\assert-plus
4572 verbose linkStuff [ false,
4572 verbose linkStuff   false,
4572 verbose linkStuff   false,
4572 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\http-signature\\node_modules' ]
4573 info linkStuff assert-plus@0.1.5
4574 verbose linkBins assert-plus@0.1.5
4575 verbose linkMans assert-plus@0.1.5
4576 verbose rebuildBundles assert-plus@0.1.5
4577 info install assert-plus@0.1.5
4578 info postinstall assert-plus@0.1.5
4579 silly gunzTarPerm extractEntry README.old
4580 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\assert-plus-7162f04ed79c9012.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\assert-plus
4581 http 200 https://registry.npmjs.org/proto-list
4582 silly get cb [ 200,
4582 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
4582 silly get     etag: '"1EC5XUKN8V3HQ1E5A7O7S3GM6"',
4582 silly get     'content-type': 'application/json',
4582 silly get     'cache-control': 'max-age=60',
4582 silly get     'content-length': '6843',
4582 silly get     'accept-ranges': 'bytes',
4582 silly get     date: 'Wed, 03 Jun 2015 13:53:02 GMT',
4582 silly get     via: '1.1 varnish',
4582 silly get     age: '0',
4582 silly get     connection: 'keep-alive',
4582 silly get     'x-served-by': 'cache-lax1433-LAX',
4582 silly get     'x-cache': 'HIT',
4582 silly get     'x-cache-hits': '1',
4582 silly get     'x-timer': 'S1433339582.416102,VS0,VE81',
4582 silly get     vary: 'Accept' } ]
4583 verbose get saving proto-list to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\proto-list\.cache.json
4584 info preinstall asn1@0.1.11
4585 silly install resolved []
4586 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\asn1
4587 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\asn1
4588 verbose linkStuff [ false,
4588 verbose linkStuff   false,
4588 verbose linkStuff   false,
4588 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\http-signature\\node_modules' ]
4589 info linkStuff asn1@0.1.11
4590 verbose linkBins asn1@0.1.11
4591 verbose linkMans asn1@0.1.11
4592 verbose rebuildBundles asn1@0.1.11
4593 info install asn1@0.1.11
4594 info postinstall asn1@0.1.11
4595 silly addNameRange number 2 { name: 'proto-list', range: '>=1.2.1 <1.3.0', hasData: true }
4596 silly addNameRange versions [ 'proto-list',
4596 silly addNameRange   [ '1.0.0', '1.1.0', '1.2.0', '1.2.1', '1.2.2', '1.2.3', '1.2.4' ] ]
4597 verbose addNamed proto-list@1.2.4
4598 silly addNamed semver.valid 1.2.4
4599 silly addNamed semver.validRange 1.2.4
4600 silly mapToRegistry name proto-list
4601 silly mapToRegistry using default registry
4602 silly mapToRegistry registry https://registry.npmjs.org/
4603 silly mapToRegistry uri https://registry.npmjs.org/proto-list
4604 verbose addRemoteTarball https://registry.npmjs.org/proto-list/-/proto-list-1.2.4.tgz not in flight; adding
4605 verbose addRemoteTarball [ 'https://registry.npmjs.org/proto-list/-/proto-list-1.2.4.tgz',
4605 verbose addRemoteTarball   '212d5bfe1318306a420f6402b8e26ff39647a849' ]
4606 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\asn1-8fceb3d1e476aa4f.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\asn1
4607 info preinstall brace-expansion@1.1.0
4608 info retry fetch attempt 1 at 21:51:45
4609 info attempt registry request try #1 at 21:51:45
4610 http fetch GET https://registry.npmjs.org/proto-list/-/proto-list-1.2.4.tgz
4611 silly prepareForInstallMany adding balanced-match@^0.2.0 from brace-expansion dependencies
4612 silly prepareForInstallMany adding concat-map@0.0.1 from brace-expansion dependencies
4613 info preinstall ctype@0.5.3
4614 silly cache add args [ 'balanced-match@^0.2.0', null ]
4615 verbose cache add spec balanced-match@^0.2.0
4616 silly cache add args [ 'concat-map@0.0.1', null ]
4617 verbose cache add spec concat-map@0.0.1
4618 silly cache add parsed spec { raw: 'balanced-match@^0.2.0',
4618 silly cache add   scope: null,
4618 silly cache add   name: 'balanced-match',
4618 silly cache add   rawSpec: '^0.2.0',
4618 silly cache add   spec: '>=0.2.0 <0.3.0',
4618 silly cache add   type: 'range' }
4619 verbose addNamed balanced-match@>=0.2.0 <0.3.0
4620 silly addNamed semver.valid null
4621 silly addNamed semver.validRange >=0.2.0 <0.3.0
4622 silly addNameRange { name: 'balanced-match',
4622 silly addNameRange   range: '>=0.2.0 <0.3.0',
4622 silly addNameRange   hasData: false }
4623 silly mapToRegistry name balanced-match
4624 silly mapToRegistry using default registry
4625 silly mapToRegistry registry https://registry.npmjs.org/
4626 silly mapToRegistry uri https://registry.npmjs.org/balanced-match
4627 verbose addNameRange registry:https://registry.npmjs.org/balanced-match not in flight; fetching
4628 silly cache add parsed spec { raw: 'concat-map@0.0.1',
4628 silly cache add   scope: null,
4628 silly cache add   name: 'concat-map',
4628 silly cache add   rawSpec: '0.0.1',
4628 silly cache add   spec: '0.0.1',
4628 silly cache add   type: 'version' }
4629 verbose addNamed concat-map@0.0.1
4630 silly addNamed semver.valid 0.0.1
4631 silly addNamed semver.validRange 0.0.1
4632 silly mapToRegistry name concat-map
4633 silly mapToRegistry using default registry
4634 silly mapToRegistry registry https://registry.npmjs.org/
4635 silly mapToRegistry uri https://registry.npmjs.org/concat-map
4636 verbose addNameVersion registry:https://registry.npmjs.org/concat-map not in flight; fetching
4637 silly install resolved []
4638 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\ctype
4639 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\ctype
4640 verbose linkStuff [ false,
4640 verbose linkStuff   false,
4640 verbose linkStuff   false,
4640 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\http-signature\\node_modules' ]
4641 info linkStuff ctype@0.5.3
4642 verbose linkBins ctype@0.5.3
4643 verbose linkMans ctype@0.5.3
4644 verbose rebuildBundles ctype@0.5.3
4645 verbose request uri https://registry.npmjs.org/concat-map
4646 verbose request no auth needed
4647 info attempt registry request try #1 at 21:51:45
4648 verbose etag "2U454Y0TO6HIGLHDYCQETYTN8"
4649 http request GET https://registry.npmjs.org/concat-map
4650 verbose request uri https://registry.npmjs.org/balanced-match
4651 verbose request no auth needed
4652 info attempt registry request try #1 at 21:51:45
4653 verbose etag "2H6AO94YXV8VUX762CZ8KGSIJ"
4654 http request GET https://registry.npmjs.org/balanced-match
4655 info install ctype@0.5.3
4656 info postinstall ctype@0.5.3
4657 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\ctype-cd88b1c070f7468c.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature\node_modules\ctype
4658 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature
4659 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature
4660 verbose linkStuff [ false,
4660 verbose linkStuff   false,
4660 verbose linkStuff   false,
4660 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules' ]
4661 info linkStuff http-signature@0.10.1
4662 http 304 https://registry.npmjs.org/cryptiles
4663 silly get cb [ 304,
4663 silly get   { date: 'Wed, 03 Jun 2015 13:53:03 GMT',
4663 silly get     via: '1.1 varnish',
4663 silly get     'cache-control': 'max-age=60',
4663 silly get     etag: '"EK7D98U2X9GXU4ZYIGHGJ3DK8"',
4663 silly get     age: '11',
4663 silly get     connection: 'keep-alive',
4663 silly get     'x-served-by': 'cache-lax1431-LAX',
4663 silly get     'x-cache': 'HIT',
4663 silly get     'x-cache-hits': '1',
4663 silly get     'x-timer': 'S1433339583.625954,VS0,VE0',
4663 silly get     vary: 'Accept' } ]
4664 verbose etag https://registry.npmjs.org/cryptiles from cache
4665 verbose get saving cryptiles to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\cryptiles\.cache.json
4666 verbose linkBins http-signature@0.10.1
4667 verbose linkMans http-signature@0.10.1
4668 verbose rebuildBundles http-signature@0.10.1
4669 verbose rebuildBundles [ 'asn1', 'assert-plus', 'ctype' ]
4670 info install http-signature@0.10.1
4671 info postinstall http-signature@0.10.1
4672 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\http-signature-21739983ac0f1695.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\http-signature
4673 silly addNameRange number 2 { name: 'cryptiles', range: '>=0.2.0 <0.3.0', hasData: true }
4674 silly addNameRange versions [ 'cryptiles',
4674 silly addNameRange   [ '0.0.1',
4674 silly addNameRange     '0.0.2',
4674 silly addNameRange     '0.1.0',
4674 silly addNameRange     '0.1.1',
4674 silly addNameRange     '0.1.2',
4674 silly addNameRange     '0.1.3',
4674 silly addNameRange     '0.2.0',
4674 silly addNameRange     '0.2.1',
4674 silly addNameRange     '0.2.2',
4674 silly addNameRange     '1.0.0',
4674 silly addNameRange     '1.0.1',
4674 silly addNameRange     '2.0.0',
4674 silly addNameRange     '2.0.1',
4674 silly addNameRange     '2.0.2',
4674 silly addNameRange     '2.0.3',
4674 silly addNameRange     '2.0.4' ] ]
4675 verbose addNamed cryptiles@0.2.2
4676 silly addNamed semver.valid 0.2.2
4677 silly addNamed semver.validRange 0.2.2
4678 silly cache afterAdd cryptiles@0.2.2
4679 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\cryptiles\0.2.2\package\package.json not in flight; writing
4680 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\cryptiles\0.2.2\package\package.json written
4681 http 304 https://registry.npmjs.org/string_decoder
4682 silly get cb [ 304,
4682 silly get   { date: 'Wed, 03 Jun 2015 13:53:03 GMT',
4682 silly get     via: '1.1 varnish',
4682 silly get     'cache-control': 'max-age=60',
4682 silly get     etag: '"89NG6AVWTXZBFGLGXXUONULF1"',
4682 silly get     age: '47',
4682 silly get     connection: 'keep-alive',
4682 silly get     'x-served-by': 'cache-lax1425-LAX',
4682 silly get     'x-cache': 'HIT',
4682 silly get     'x-cache-hits': '3',
4682 silly get     'x-timer': 'S1433339583.805076,VS0,VE0',
4682 silly get     vary: 'Accept' } ]
4683 verbose etag https://registry.npmjs.org/string_decoder from cache
4684 verbose get saving string_decoder to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\string_decoder\.cache.json
4685 http 304 https://registry.npmjs.org/isarray
4686 silly get cb [ 304,
4686 silly get   { date: 'Wed, 03 Jun 2015 13:53:03 GMT',
4686 silly get     via: '1.1 varnish',
4686 silly get     'cache-control': 'max-age=60',
4686 silly get     etag: '"79XQA3ZXVF5QN0X2VYCD81HMN"',
4686 silly get     age: '40',
4686 silly get     connection: 'keep-alive',
4686 silly get     'x-served-by': 'cache-lax1431-LAX',
4686 silly get     'x-cache': 'HIT',
4686 silly get     'x-cache-hits': '1',
4686 silly get     'x-timer': 'S1433339583.808752,VS0,VE0',
4686 silly get     vary: 'Accept' } ]
4687 verbose etag https://registry.npmjs.org/isarray from cache
4688 verbose get saving isarray to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\isarray\.cache.json
4689 http 200 https://registry.npmjs.org/boom
4690 silly get cb [ 200,
4690 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
4690 silly get     etag: '"61MB427PP8M3J40YW1V593172"',
4690 silly get     'content-type': 'application/json',
4690 silly get     'cache-control': 'max-age=60',
4690 silly get     'content-length': '58875',
4690 silly get     'accept-ranges': 'bytes',
4690 silly get     date: 'Wed, 03 Jun 2015 13:53:03 GMT',
4690 silly get     via: '1.1 varnish',
4690 silly get     age: '11',
4690 silly get     connection: 'keep-alive',
4690 silly get     'x-served-by': 'cache-lax1428-LAX',
4690 silly get     'x-cache': 'HIT',
4690 silly get     'x-cache-hits': '3',
4690 silly get     'x-timer': 'S1433339583.029789,VS0,VE0',
4690 silly get     vary: 'Accept' } ]
4691 verbose get saving boom to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\boom\.cache.json
4692 silly addNameRange number 2 { name: 'string_decoder',
4692 silly addNameRange   range: '>=0.10.0 <0.11.0',
4692 silly addNameRange   hasData: true }
4693 silly addNameRange versions [ 'string_decoder',
4693 silly addNameRange   [ '0.0.0',
4693 silly addNameRange     '0.0.1',
4693 silly addNameRange     '0.10.24',
4693 silly addNameRange     '0.11.10',
4693 silly addNameRange     '0.10.25',
4693 silly addNameRange     '0.11.10-1',
4693 silly addNameRange     '0.10.25-1',
4693 silly addNameRange     '0.10.31' ] ]
4694 verbose addNamed string_decoder@0.10.31
4695 silly addNamed semver.valid 0.10.31
4696 silly addNamed semver.validRange 0.10.31
4697 silly cache afterAdd isarray@0.0.1
4698 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\isarray\0.0.1\package\package.json not in flight; writing
4699 silly cache afterAdd string_decoder@0.10.31
4700 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\string_decoder\0.10.31\package\package.json not in flight; writing
4701 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\isarray\0.0.1\package\package.json written
4702 silly addNameRange number 2 { name: 'boom', range: '>=0.4.0 <0.5.0', hasData: true }
4703 silly addNameRange versions [ 'boom',
4703 silly addNameRange   [ '0.0.1',
4703 silly addNameRange     '0.0.2',
4703 silly addNameRange     '0.1.0',
4703 silly addNameRange     '0.2.0',
4703 silly addNameRange     '0.2.1',
4703 silly addNameRange     '0.3.0',
4703 silly addNameRange     '0.3.1',
4703 silly addNameRange     '0.3.2',
4703 silly addNameRange     '0.3.3',
4703 silly addNameRange     '0.3.4',
4703 silly addNameRange     '0.3.5',
4703 silly addNameRange     '0.3.6',
4703 silly addNameRange     '0.3.7',
4703 silly addNameRange     '0.3.8',
4703 silly addNameRange     '0.4.0',
4703 silly addNameRange     '0.4.1',
4703 silly addNameRange     '0.4.2',
4703 silly addNameRange     '1.0.0',
4703 silly addNameRange     '1.0.1',
4703 silly addNameRange     '1.0.2',
4703 silly addNameRange     '1.1.0',
4703 silly addNameRange     '1.1.1',
4703 silly addNameRange     '1.1.2',
4703 silly addNameRange     '1.2.0',
4703 silly addNameRange     '1.2.1',
4703 silly addNameRange     '2.0.0',
4703 silly addNameRange     '2.1.0',
4703 silly addNameRange     '2.2.0',
4703 silly addNameRange     '2.2.1',
4703 silly addNameRange     '2.2.2',
4703 silly addNameRange     '2.3.0',
4703 silly addNameRange     '2.4.0',
4703 silly addNameRange     '2.4.1',
4703 silly addNameRange     '2.4.2',
4703 silly addNameRange     '2.5.0',
4703 silly addNameRange     '2.5.1',
4703 silly addNameRange     '2.6.0',
4703 silly addNameRange     '2.6.1',
4703 silly addNameRange     '2.7.0',
4703 silly addNameRange     '2.7.1',
4703 silly addNameRange     '2.7.2' ] ]
4704 verbose addNamed boom@0.4.2
4705 silly addNamed semver.valid 0.4.2
4706 silly addNamed semver.validRange 0.4.2
4707 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\string_decoder\0.10.31\package\package.json written
4708 silly cache afterAdd boom@0.4.2
4709 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\boom\0.4.2\package\package.json not in flight; writing
4710 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\boom\0.4.2\package\package.json written
4711 http 200 https://registry.npmjs.org/combined-stream
4712 silly get cb [ 200,
4712 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
4712 silly get     etag: '"DK78JBVRHZ5QSU7AGQ1M874DL"',
4712 silly get     'content-type': 'application/json',
4712 silly get     'cache-control': 'max-age=60',
4712 silly get     'content-length': '17245',
4712 silly get     'accept-ranges': 'bytes',
4712 silly get     date: 'Wed, 03 Jun 2015 13:53:03 GMT',
4712 silly get     via: '1.1 varnish',
4712 silly get     age: '36',
4712 silly get     connection: 'keep-alive',
4712 silly get     'x-served-by': 'cache-lax1434-LAX',
4712 silly get     'x-cache': 'HIT',
4712 silly get     'x-cache-hits': '3',
4712 silly get     'x-timer': 'S1433339583.634885,VS0,VE0',
4712 silly get     vary: 'Accept' } ]
4713 verbose get saving combined-stream to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\combined-stream\.cache.json
4714 silly addNameRange number 2 { name: 'combined-stream',
4714 silly addNameRange   range: '>=0.0.4 <0.1.0',
4714 silly addNameRange   hasData: true }
4715 silly addNameRange versions [ 'combined-stream',
4715 silly addNameRange   [ '0.0.0',
4715 silly addNameRange     '0.0.1',
4715 silly addNameRange     '0.0.2',
4715 silly addNameRange     '0.0.3',
4715 silly addNameRange     '0.0.4',
4715 silly addNameRange     '0.0.5',
4715 silly addNameRange     '0.0.7',
4715 silly addNameRange     '1.0.0',
4715 silly addNameRange     '1.0.1',
4715 silly addNameRange     '1.0.2',
4715 silly addNameRange     '1.0.3' ] ]
4716 verbose addNamed combined-stream@0.0.7
4717 silly addNamed semver.valid 0.0.7
4718 silly addNamed semver.validRange 0.0.7
4719 silly cache afterAdd combined-stream@0.0.7
4720 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\combined-stream\0.0.7\package\package.json not in flight; writing
4721 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\combined-stream\0.0.7\package\package.json written
4722 http 304 https://registry.npmjs.org/minimist
4723 silly get cb [ 304,
4723 silly get   { date: 'Wed, 03 Jun 2015 13:53:04 GMT',
4723 silly get     via: '1.1 varnish',
4723 silly get     'cache-control': 'max-age=60',
4723 silly get     etag: '"3HSKZR20G9QNJTG99KBHO72DL"',
4723 silly get     age: '16',
4723 silly get     connection: 'keep-alive',
4723 silly get     'x-served-by': 'cache-lax1425-LAX',
4723 silly get     'x-cache': 'HIT',
4723 silly get     'x-cache-hits': '2',
4723 silly get     'x-timer': 'S1433339584.233235,VS0,VE0',
4723 silly get     vary: 'Accept' } ]
4724 verbose etag https://registry.npmjs.org/minimist from cache
4725 verbose get saving minimist to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\minimist\.cache.json
4726 silly cache afterAdd minimist@0.0.8
4727 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\minimist\0.0.8\package\package.json not in flight; writing
4728 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\minimist\0.0.8\package\package.json written
4729 silly install resolved [ { name: 'minimist',
4729 silly install resolved     version: '0.0.8',
4729 silly install resolved     description: 'parse argument options',
4729 silly install resolved     main: 'index.js',
4729 silly install resolved     devDependencies: { tape: '~1.0.4', tap: '~0.4.0' },
4729 silly install resolved     scripts: { test: 'tap test/*.js' },
4729 silly install resolved     testling: { files: 'test/*.js', browsers: [Object] },
4729 silly install resolved     repository: { type: 'git', url: 'git://github.com/substack/minimist.git' },
4729 silly install resolved     homepage: 'https://github.com/substack/minimist',
4729 silly install resolved     keywords: [ 'argv', 'getopt', 'parser', 'optimist' ],
4729 silly install resolved     author:
4729 silly install resolved      { name: 'James Halliday',
4729 silly install resolved        email: 'mail@substack.net',
4729 silly install resolved        url: 'http://substack.net' },
4729 silly install resolved     license: 'MIT',
4729 silly install resolved     bugs: { url: 'https://github.com/substack/minimist/issues' },
4729 silly install resolved     _id: 'minimist@0.0.8',
4729 silly install resolved     dist:
4729 silly install resolved      { shasum: '857fcabfc3397d2625b8228262e86aa7a011b05d',
4729 silly install resolved        tarball: 'http://registry.npmjs.org/minimist/-/minimist-0.0.8.tgz' },
4729 silly install resolved     _from: 'minimist@0.0.8',
4729 silly install resolved     _npmVersion: '1.4.3',
4729 silly install resolved     _npmUser: { name: 'substack', email: 'mail@substack.net' },
4729 silly install resolved     maintainers: [ [Object] ],
4729 silly install resolved     directories: {},
4729 silly install resolved     _shasum: '857fcabfc3397d2625b8228262e86aa7a011b05d',
4729 silly install resolved     _resolved: 'https://registry.npmjs.org/minimist/-/minimist-0.0.8.tgz',
4729 silly install resolved     readme: 'ERROR: No README data found!' } ]
4730 info install minimist@0.0.8 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp
4731 info installOne minimist@0.0.8
4732 verbose installOne of minimist to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp not in flight; installing
4733 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\minimist-df5bba2bc439c1d9.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp\node_modules\minimist
4734 silly install write writing minimist 0.0.8 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp\node_modules\minimist
4735 silly cache addNamed cb minimist@0.0.8
4736 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp\node_modules\minimist
4737 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp\node_modules\minimist
4738 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\minimist\0.0.8\package.tgz
4739 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp\node_modules\minimist
4740 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp\node_modules\minimist
4741 silly gunzTarPerm modes [ '777', '666' ]
4742 silly gunzTarPerm extractEntry package.json
4743 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
4744 silly gunzTarPerm extractEntry LICENSE
4745 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
4746 silly gunzTarPerm extractEntry index.js
4747 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
4748 silly gunzTarPerm extractEntry .travis.yml
4749 silly gunzTarPerm modified mode [ '.travis.yml', 420, 438 ]
4750 silly gunzTarPerm extractEntry example/parse.js
4751 silly gunzTarPerm modified mode [ 'example/parse.js', 420, 438 ]
4752 silly gunzTarPerm extractEntry readme.markdown
4753 silly gunzTarPerm modified mode [ 'readme.markdown', 420, 438 ]
4754 silly gunzTarPerm extractEntry test/dash.js
4755 silly gunzTarPerm modified mode [ 'test/dash.js', 420, 438 ]
4756 silly gunzTarPerm extractEntry test/default_bool.js
4757 silly gunzTarPerm modified mode [ 'test/default_bool.js', 420, 438 ]
4758 silly gunzTarPerm extractEntry test/dotted.js
4759 silly gunzTarPerm modified mode [ 'test/dotted.js', 420, 438 ]
4760 silly gunzTarPerm extractEntry test/long.js
4761 silly gunzTarPerm modified mode [ 'test/long.js', 420, 438 ]
4762 silly gunzTarPerm extractEntry test/parse.js
4763 silly gunzTarPerm modified mode [ 'test/parse.js', 420, 438 ]
4764 silly gunzTarPerm extractEntry test/parse_modified.js
4765 silly gunzTarPerm modified mode [ 'test/parse_modified.js', 420, 438 ]
4766 silly gunzTarPerm extractEntry test/short.js
4767 silly gunzTarPerm modified mode [ 'test/short.js', 420, 438 ]
4768 silly gunzTarPerm extractEntry test/whitespace.js
4769 silly gunzTarPerm modified mode [ 'test/whitespace.js', 420, 438 ]
4770 http 200 https://registry.npmjs.org/hoek
4771 silly get cb [ 200,
4771 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
4771 silly get     etag: '"8U5OMD0ORIAFCKIVSUUNMQ9L9"',
4771 silly get     'content-type': 'application/json',
4771 silly get     'cache-control': 'max-age=60',
4771 silly get     'content-length': '110007',
4771 silly get     'accept-ranges': 'bytes',
4771 silly get     date: 'Wed, 03 Jun 2015 13:53:03 GMT',
4771 silly get     via: '1.1 varnish',
4771 silly get     age: '11',
4771 silly get     connection: 'keep-alive',
4771 silly get     'x-served-by': 'cache-lax1428-LAX',
4771 silly get     'x-cache': 'HIT',
4771 silly get     'x-cache-hits': '1',
4771 silly get     'x-timer': 'S1433339583.026393,VS0,VE1',
4771 silly get     vary: 'Accept' } ]
4772 verbose get saving hoek to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\hoek\.cache.json
4773 silly addNameRange number 2 { name: 'hoek', range: '>=0.9.0 <0.10.0', hasData: true }
4774 silly addNameRange versions [ 'hoek',
4774 silly addNameRange   [ '0.0.1',
4774 silly addNameRange     '0.0.2',
4774 silly addNameRange     '0.0.3',
4774 silly addNameRange     '0.0.4',
4774 silly addNameRange     '0.0.5',
4774 silly addNameRange     '0.0.6',
4774 silly addNameRange     '0.0.7',
4774 silly addNameRange     '0.0.8',
4774 silly addNameRange     '0.0.9',
4774 silly addNameRange     '0.0.10',
4774 silly addNameRange     '0.0.11',
4774 silly addNameRange     '0.0.12',
4774 silly addNameRange     '0.0.13',
4774 silly addNameRange     '0.0.14',
4774 silly addNameRange     '0.0.15',
4774 silly addNameRange     '0.0.16',
4774 silly addNameRange     '0.0.17',
4774 silly addNameRange     '0.0.18',
4774 silly addNameRange     '0.0.19',
4774 silly addNameRange     '0.0.21',
4774 silly addNameRange     '0.1.0',
4774 silly addNameRange     '0.2.0',
4774 silly addNameRange     '0.3.0',
4774 silly addNameRange     '0.4.0',
4774 silly addNameRange     '0.4.1',
4774 silly addNameRange     '0.4.2',
4774 silly addNameRange     '0.4.3',
4774 silly addNameRange     '0.4.4',
4774 silly addNameRange     '0.4.5',
4774 silly addNameRange     '0.5.0',
4774 silly addNameRange     '0.6.0',
4774 silly addNameRange     '0.6.1',
4774 silly addNameRange     '0.6.2',
4774 silly addNameRange     '0.7.0',
4774 silly addNameRange     '0.7.1',
4774 silly addNameRange     '0.7.2',
4774 silly addNameRange     '0.7.3',
4774 silly addNameRange     '0.7.4',
4774 silly addNameRange     '0.7.5',
4774 silly addNameRange     '0.7.6',
4774 silly addNameRange     '0.8.0',
4774 silly addNameRange     '0.8.1',
4774 silly addNameRange     '0.8.2',
4774 silly addNameRange     '0.8.3',
4774 silly addNameRange     '0.8.4',
4774 silly addNameRange     '0.8.5',
4774 silly addNameRange     '0.9.0',
4774 silly addNameRange     '0.9.1',
4774 silly addNameRange     '0.10.0',
4774 silly addNameRange     '1.0.0',
4774 silly addNameRange     '1.0.1',
4774 silly addNameRange     '1.0.2',
4774 silly addNameRange     '1.0.3',
4774 silly addNameRange     '1.1.0',
4774 silly addNameRange     '1.1.1',
4774 silly addNameRange     '1.1.2',
4774 silly addNameRange     '1.2.0',
4774 silly addNameRange     '1.3.0',
4774 silly addNameRange     '1.4.0',
4774 silly addNameRange     '1.4.1',
4774 silly addNameRange     '1.5.0',
4774 silly addNameRange     '1.5.1',
4774 silly addNameRange     '1.5.2',
4774 silly addNameRange     '2.0.0',
4774 silly addNameRange     '2.1.0',
4774 silly addNameRange     '2.1.1',
4774 silly addNameRange     '2.2.0',
4774 silly addNameRange     '2.3.0',
4774 silly addNameRange     '2.4.0',
4774 silly addNameRange     '2.4.1',
4774 silly addNameRange     '2.5.0',
4774 silly addNameRange     '2.5.1',
4774 silly addNameRange     '2.6.0',
4774 silly addNameRange     '2.7.0',
4774 silly addNameRange     '2.8.0',
4774 silly addNameRange     '2.8.1',
4774 silly addNameRange     '2.9.0',
4774 silly addNameRange     '2.9.1',
4774 silly addNameRange     '2.10.0',
4774 silly addNameRange     '2.11.0',
4774 silly addNameRange     '2.11.1',
4774 silly addNameRange     '2.12.0',
4774 silly addNameRange     '2.13.0',
4774 silly addNameRange     '2.13.1',
4774 silly addNameRange     '2.14.0' ] ]
4775 verbose addNamed hoek@0.9.1
4776 silly addNamed semver.valid 0.9.1
4777 silly addNamed semver.validRange 0.9.1
4778 silly cache afterAdd hoek@0.9.1
4779 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\hoek\0.9.1\package\package.json not in flight; writing
4780 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\hoek\0.9.1\package\package.json written
4781 info preinstall minimist@0.0.8
4782 silly install resolved []
4783 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp\node_modules\minimist
4784 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp\node_modules\minimist
4785 verbose linkStuff [ false,
4785 verbose linkStuff   false,
4785 verbose linkStuff   false,
4785 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules\\mkdirp\\node_modules' ]
4786 info linkStuff minimist@0.0.8
4787 verbose linkBins minimist@0.0.8
4788 verbose linkMans minimist@0.0.8
4789 verbose rebuildBundles minimist@0.0.8
4790 info install minimist@0.0.8
4791 info postinstall minimist@0.0.8
4792 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\minimist-df5bba2bc439c1d9.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp\node_modules\minimist
4793 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp
4794 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp
4795 verbose linkStuff [ false,
4795 verbose linkStuff   false,
4795 verbose linkStuff   false,
4795 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules' ]
4796 info linkStuff mkdirp@0.5.1
4797 verbose linkBins mkdirp@0.5.1
4798 verbose link bins [ { mkdirp: 'bin/cmd.js' },
4798 verbose link bins   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules\\.bin',
4798 verbose link bins   false ]
4799 verbose linkMans mkdirp@0.5.1
4800 verbose rebuildBundles mkdirp@0.5.1
4801 verbose rebuildBundles [ 'minimist' ]
4802 info install mkdirp@0.5.1
4803 info postinstall mkdirp@0.5.1
4804 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\mkdirp-243bad984bbd35ff.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\mkdirp
4805 http 304 https://registry.npmjs.org/balanced-match
4806 silly get cb [ 304,
4806 silly get   { date: 'Wed, 03 Jun 2015 13:53:04 GMT',
4806 silly get     via: '1.1 varnish',
4806 silly get     'cache-control': 'max-age=60',
4806 silly get     etag: '"2H6AO94YXV8VUX762CZ8KGSIJ"',
4806 silly get     age: '57',
4806 silly get     connection: 'keep-alive',
4806 silly get     'x-served-by': 'cache-lax1433-LAX',
4806 silly get     'x-cache': 'HIT',
4806 silly get     'x-cache-hits': '4',
4806 silly get     'x-timer': 'S1433339584.681820,VS0,VE0',
4806 silly get     vary: 'Accept' } ]
4807 verbose etag https://registry.npmjs.org/balanced-match from cache
4808 verbose get saving balanced-match to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\balanced-match\.cache.json
4809 http 304 https://registry.npmjs.org/concat-map
4810 silly get cb [ 304,
4810 silly get   { date: 'Wed, 03 Jun 2015 13:53:04 GMT',
4810 silly get     via: '1.1 varnish',
4810 silly get     'cache-control': 'max-age=60',
4810 silly get     etag: '"2U454Y0TO6HIGLHDYCQETYTN8"',
4810 silly get     age: '9',
4810 silly get     connection: 'keep-alive',
4810 silly get     'x-served-by': 'cache-lax1427-LAX',
4810 silly get     'x-cache': 'HIT',
4810 silly get     'x-cache-hits': '2',
4810 silly get     'x-timer': 'S1433339584.683750,VS0,VE0',
4810 silly get     vary: 'Accept' } ]
4811 verbose etag https://registry.npmjs.org/concat-map from cache
4812 verbose get saving concat-map to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\concat-map\.cache.json
4813 silly addNameRange number 2 { name: 'balanced-match',
4813 silly addNameRange   range: '>=0.2.0 <0.3.0',
4813 silly addNameRange   hasData: true }
4814 silly addNameRange versions [ 'balanced-match', [ '0.0.0', '0.0.1', '0.1.0', '0.2.0' ] ]
4815 verbose addNamed balanced-match@0.2.0
4816 silly addNamed semver.valid 0.2.0
4817 silly addNamed semver.validRange 0.2.0
4818 silly cache afterAdd balanced-match@0.2.0
4819 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\balanced-match\0.2.0\package\package.json not in flight; writing
4820 silly cache afterAdd concat-map@0.0.1
4821 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\concat-map\0.0.1\package\package.json not in flight; writing
4822 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\balanced-match\0.2.0\package\package.json written
4823 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\concat-map\0.0.1\package\package.json written
4824 silly install resolved [ { name: 'balanced-match',
4824 silly install resolved     description: 'Match balanced character pairs, like "{" and "}"',
4824 silly install resolved     version: '0.2.0',
4824 silly install resolved     repository:
4824 silly install resolved      { type: 'git',
4824 silly install resolved        url: 'git://github.com/juliangruber/balanced-match.git' },
4824 silly install resolved     homepage: 'https://github.com/juliangruber/balanced-match',
4824 silly install resolved     main: 'index.js',
4824 silly install resolved     scripts: { test: 'make test' },
4824 silly install resolved     dependencies: {},
4824 silly install resolved     devDependencies: { tape: '~1.1.1' },
4824 silly install resolved     keywords: [ 'match', 'regexp', 'test', 'balanced', 'parse' ],
4824 silly install resolved     author:
4824 silly install resolved      { name: 'Julian Gruber',
4824 silly install resolved        email: 'mail@juliangruber.com',
4824 silly install resolved        url: 'http://juliangruber.com' },
4824 silly install resolved     license: 'MIT',
4824 silly install resolved     testling: { files: 'test/*.js', browsers: [Object] },
4824 silly install resolved     gitHead: 'ba40ed78e7114a4a67c51da768a100184dead39c',
4824 silly install resolved     bugs: { url: 'https://github.com/juliangruber/balanced-match/issues' },
4824 silly install resolved     _id: 'balanced-match@0.2.0',
4824 silly install resolved     _shasum: '38f6730c03aab6d5edbb52bd934885e756d71674',
4824 silly install resolved     _from: 'balanced-match@>=0.2.0 <0.3.0',
4824 silly install resolved     _npmVersion: '2.1.8',
4824 silly install resolved     _nodeVersion: '0.10.32',
4824 silly install resolved     _npmUser: { name: 'juliangruber', email: 'julian@juliangruber.com' },
4824 silly install resolved     maintainers: [ [Object] ],
4824 silly install resolved     dist:
4824 silly install resolved      { shasum: '38f6730c03aab6d5edbb52bd934885e756d71674',
4824 silly install resolved        tarball: 'http://registry.npmjs.org/balanced-match/-/balanced-match-0.2.0.tgz' },
4824 silly install resolved     directories: {},
4824 silly install resolved     _resolved: 'https://registry.npmjs.org/balanced-match/-/balanced-match-0.2.0.tgz',
4824 silly install resolved     readme: 'ERROR: No README data found!' },
4824 silly install resolved   { name: 'concat-map',
4824 silly install resolved     description: 'concatenative mapdashery',
4824 silly install resolved     version: '0.0.1',
4824 silly install resolved     repository:
4824 silly install resolved      { type: 'git',
4824 silly install resolved        url: 'git://github.com/substack/node-concat-map.git' },
4824 silly install resolved     main: 'index.js',
4824 silly install resolved     keywords: [ 'concat', 'concatMap', 'map', 'functional', 'higher-order' ],
4824 silly install resolved     directories: { example: 'example', test: 'test' },
4824 silly install resolved     scripts: { test: 'tape test/*.js' },
4824 silly install resolved     devDependencies: { tape: '~2.4.0' },
4824 silly install resolved     license: 'MIT',
4824 silly install resolved     author:
4824 silly install resolved      { name: 'James Halliday',
4824 silly install resolved        email: 'mail@substack.net',
4824 silly install resolved        url: 'http://substack.net' },
4824 silly install resolved     testling: { files: 'test/*.js', browsers: [Object] },
4824 silly install resolved     bugs: { url: 'https://github.com/substack/node-concat-map/issues' },
4824 silly install resolved     homepage: 'https://github.com/substack/node-concat-map',
4824 silly install resolved     _id: 'concat-map@0.0.1',
4824 silly install resolved     dist:
4824 silly install resolved      { shasum: 'd8a96bd77fd68df7793a73036a3ba0d5405d477b',
4824 silly install resolved        tarball: 'http://registry.npmjs.org/concat-map/-/concat-map-0.0.1.tgz' },
4824 silly install resolved     _from: 'concat-map@0.0.1',
4824 silly install resolved     _npmVersion: '1.3.21',
4824 silly install resolved     _npmUser: { name: 'substack', email: 'mail@substack.net' },
4824 silly install resolved     maintainers: [ [Object] ],
4824 silly install resolved     _shasum: 'd8a96bd77fd68df7793a73036a3ba0d5405d477b',
4824 silly install resolved     _resolved: 'https://registry.npmjs.org/concat-map/-/concat-map-0.0.1.tgz',
4824 silly install resolved     readme: 'ERROR: No README data found!' } ]
4825 info install balanced-match@0.2.0 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion
4826 info install concat-map@0.0.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion
4827 info installOne balanced-match@0.2.0
4828 verbose installOne of balanced-match to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion not in flight; installing
4829 info installOne concat-map@0.0.1
4830 verbose installOne of concat-map to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion not in flight; installing
4831 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\concat-map-52b09c3f41183030.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\concat-map
4832 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\balanced-match-e146c0c51be3df7a.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\balanced-match
4833 silly install write writing concat-map 0.0.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\concat-map
4834 silly cache addNamed cb concat-map@0.0.1
4835 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\concat-map
4836 silly install write writing balanced-match 0.2.0 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\balanced-match
4837 silly cache addNamed cb balanced-match@0.2.0
4838 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\balanced-match
4839 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\concat-map
4840 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\balanced-match
4841 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\concat-map\0.0.1\package.tgz
4842 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\concat-map
4843 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\concat-map
4844 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\balanced-match\0.2.0\package.tgz
4845 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\balanced-match
4846 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\balanced-match
4847 silly gunzTarPerm modes [ '777', '666' ]
4848 silly gunzTarPerm modes [ '777', '666' ]
4849 silly gunzTarPerm extractEntry package.json
4850 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
4851 silly gunzTarPerm extractEntry package.json
4852 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
4853 http 200 https://registry.npmjs.org/sntp
4854 silly get cb [ 200,
4854 silly get   { server: 'CouchDB/1.5.0 (Erlang OTP/R16B03)',
4854 silly get     etag: '"BIQL559CK9WWT2W3XDIZP620E"',
4854 silly get     'content-type': 'application/json',
4854 silly get     'cache-control': 'max-age=60',
4854 silly get     'content-length': '23641',
4854 silly get     'accept-ranges': 'bytes',
4854 silly get     date: 'Wed, 03 Jun 2015 13:53:03 GMT',
4854 silly get     via: '1.1 varnish',
4854 silly get     age: '46',
4854 silly get     connection: 'keep-alive',
4854 silly get     'x-served-by': 'cache-lax1421-LAX',
4854 silly get     'x-cache': 'HIT',
4854 silly get     'x-cache-hits': '30',
4854 silly get     'x-timer': 'S1433339583.360195,VS0,VE0',
4854 silly get     vary: 'Accept' } ]
4855 verbose get saving sntp to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\sntp\.cache.json
4856 silly gunzTarPerm extractEntry .npmignore
4857 silly gunzTarPerm modified mode [ '.npmignore', 436, 438 ]
4858 silly gunzTarPerm extractEntry README.md
4859 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
4860 silly gunzTarPerm extractEntry LICENSE
4861 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
4862 silly gunzTarPerm extractEntry index.js
4863 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
4864 silly addNameRange number 2 { name: 'sntp', range: '>=0.2.0 <0.3.0', hasData: true }
4865 silly addNameRange versions [ 'sntp',
4865 silly addNameRange   [ '0.0.0',
4865 silly addNameRange     '0.0.1',
4865 silly addNameRange     '0.1.0',
4865 silly addNameRange     '0.1.1',
4865 silly addNameRange     '0.1.2',
4865 silly addNameRange     '0.1.3',
4865 silly addNameRange     '0.1.4',
4865 silly addNameRange     '0.2.0',
4865 silly addNameRange     '0.2.1',
4865 silly addNameRange     '0.2.2',
4865 silly addNameRange     '0.2.3',
4865 silly addNameRange     '0.2.4',
4865 silly addNameRange     '1.0.0',
4865 silly addNameRange     '1.0.1',
4865 silly addNameRange     '1.0.2',
4865 silly addNameRange     '1.0.3',
4865 silly addNameRange     '1.0.4',
4865 silly addNameRange     '1.0.5',
4865 silly addNameRange     '1.0.6',
4865 silly addNameRange     '1.0.7',
4865 silly addNameRange     '1.0.8',
4865 silly addNameRange     '1.0.9' ] ]
4866 verbose addNamed sntp@0.2.4
4867 silly addNamed semver.valid 0.2.4
4868 silly addNamed semver.validRange 0.2.4
4869 silly gunzTarPerm extractEntry example.js
4870 silly gunzTarPerm modified mode [ 'example.js', 436, 438 ]
4871 silly gunzTarPerm extractEntry index.js
4872 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
4873 silly gunzTarPerm extractEntry .travis.yml
4874 silly gunzTarPerm modified mode [ '.travis.yml', 420, 438 ]
4875 silly gunzTarPerm extractEntry README.markdown
4876 silly gunzTarPerm modified mode [ 'README.markdown', 420, 438 ]
4877 silly cache afterAdd sntp@0.2.4
4878 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\sntp\0.2.4\package\package.json not in flight; writing
4879 silly gunzTarPerm extractEntry .travis.yml
4880 silly gunzTarPerm modified mode [ '.travis.yml', 436, 438 ]
4881 silly gunzTarPerm extractEntry Makefile
4882 silly gunzTarPerm modified mode [ 'Makefile', 436, 438 ]
4883 silly gunzTarPerm extractEntry example/map.js
4884 silly gunzTarPerm modified mode [ 'example/map.js', 420, 438 ]
4885 silly gunzTarPerm extractEntry test/map.js
4886 silly gunzTarPerm modified mode [ 'test/map.js', 420, 438 ]
4887 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\sntp\0.2.4\package\package.json written
4888 silly install resolved [ { name: 'cryptiles',
4888 silly install resolved     description: 'General purpose crypto utilities',
4888 silly install resolved     version: '0.2.2',
4888 silly install resolved     author:
4888 silly install resolved      { name: 'Eran Hammer',
4888 silly install resolved        email: 'eran@hueniverse.com',
4888 silly install resolved        url: 'http://hueniverse.com' },
4888 silly install resolved     contributors: [],
4888 silly install resolved     repository: { type: 'git', url: 'git://github.com/hueniverse/cryptiles' },
4888 silly install resolved     main: 'index',
4888 silly install resolved     keywords: [ 'cryptography', 'security', 'utilites' ],
4888 silly install resolved     engines: { node: '>=0.8.0' },
4888 silly install resolved     dependencies: { boom: '0.4.x' },
4888 silly install resolved     devDependencies: { lab: '0.1.x', 'complexity-report': '0.x.x' },
4888 silly install resolved     scripts: { test: 'make test-cov' },
4888 silly install resolved     licenses: [ [Object] ],
4888 silly install resolved     bugs: { url: 'https://github.com/hueniverse/cryptiles/issues' },
4888 silly install resolved     _id: 'cryptiles@0.2.2',
4888 silly install resolved     dist:
4888 silly install resolved      { shasum: 'ed91ff1f17ad13d3748288594f8a48a0d26f325c',
4888 silly install resolved        tarball: 'http://registry.npmjs.org/cryptiles/-/cryptiles-0.2.2.tgz' },
4888 silly install resolved     _from: 'cryptiles@>=0.2.0 <0.3.0',
4888 silly install resolved     _npmVersion: '1.2.24',
4888 silly install resolved     _npmUser: { name: 'hueniverse', email: 'eran@hueniverse.com' },
4888 silly install resolved     maintainers: [ [Object] ],
4888 silly install resolved     directories: {},
4888 silly install resolved     _shasum: 'ed91ff1f17ad13d3748288594f8a48a0d26f325c',
4888 silly install resolved     _resolved: 'https://registry.npmjs.org/cryptiles/-/cryptiles-0.2.2.tgz',
4888 silly install resolved     readme: 'ERROR: No README data found!',
4888 silly install resolved     homepage: 'https://github.com/hueniverse/cryptiles' },
4888 silly install resolved   { name: 'boom',
4888 silly install resolved     description: 'HTTP-friendly error objects',
4888 silly install resolved     version: '0.4.2',
4888 silly install resolved     author:
4888 silly install resolved      { name: 'Eran Hammer',
4888 silly install resolved        email: 'eran@hueniverse.com',
4888 silly install resolved        url: 'http://hueniverse.com' },
4888 silly install resolved     contributors: [],
4888 silly install resolved     repository: { type: 'git', url: 'git://github.com/spumko/boom' },
4888 silly install resolved     main: 'index',
4888 silly install resolved     keywords: [ 'error', 'http' ],
4888 silly install resolved     engines: { node: '>=0.8.0' },
4888 silly install resolved     dependencies: { hoek: '0.9.x' },
4888 silly install resolved     devDependencies: { lab: '0.1.x', 'complexity-report': '0.x.x' },
4888 silly install resolved     scripts: { test: 'make test-cov' },
4888 silly install resolved     licenses: [ [Object] ],
4888 silly install resolved     _id: 'boom@0.4.2',
4888 silly install resolved     dist:
4888 silly install resolved      { shasum: '7a636e9ded4efcefb19cef4947a3c67dfaee911b',
4888 silly install resolved        tarball: 'http://registry.npmjs.org/boom/-/boom-0.4.2.tgz' },
4888 silly install resolved     _from: 'boom@>=0.4.0 <0.5.0',
4888 silly install resolved     _npmVersion: '1.2.18',
4888 silly install resolved     _npmUser: { name: 'hueniverse', email: 'eran@hueniverse.com' },
4888 silly install resolved     maintainers: [ [Object] ],
4888 silly install resolved     directories: {},
4888 silly install resolved     _shasum: '7a636e9ded4efcefb19cef4947a3c67dfaee911b',
4888 silly install resolved     _resolved: 'https://registry.npmjs.org/boom/-/boom-0.4.2.tgz',
4888 silly install resolved     bugs: { url: 'https://github.com/spumko/boom/issues' },
4888 silly install resolved     readme: 'ERROR: No README data found!',
4888 silly install resolved     homepage: 'https://github.com/spumko/boom' },
4888 silly install resolved   { name: 'hoek',
4888 silly install resolved     description: 'General purpose node utilities',
4888 silly install resolved     version: '0.9.1',
4888 silly install resolved     author:
4888 silly install resolved      { name: 'Eran Hammer',
4888 silly install resolved        email: 'eran@hueniverse.com',
4888 silly install resolved        url: 'http://hueniverse.com' },
4888 silly install resolved     contributors: [ [Object] ],
4888 silly install resolved     repository: { type: 'git', url: 'git://github.com/spumko/hoek' },
4888 silly install resolved     main: 'index',
4888 silly install resolved     keywords: [ 'utilities' ],
4888 silly install resolved     engines: { node: '>=0.8.0' },
4888 silly install resolved     dependencies: {},
4888 silly install resolved     devDependencies: { lab: '0.1.x', 'complexity-report': '0.x.x' },
4888 silly install resolved     scripts: { test: 'make test-cov' },
4888 silly install resolved     licenses: [ [Object] ],
4888 silly install resolved     _id: 'hoek@0.9.1',
4888 silly install resolved     dist:
4888 silly install resolved      { shasum: '3d322462badf07716ea7eb85baf88079cddce505',
4888 silly install resolved        tarball: 'http://registry.npmjs.org/hoek/-/hoek-0.9.1.tgz' },
4888 silly install resolved     _from: 'hoek@>=0.9.0 <0.10.0',
4888 silly install resolved     _npmVersion: '1.2.18',
4888 silly install resolved     _npmUser: { name: 'hueniverse', email: 'eran@hueniverse.com' },
4888 silly install resolved     maintainers: [ [Object], [Object] ],
4888 silly install resolved     directories: {},
4888 silly install resolved     _shasum: '3d322462badf07716ea7eb85baf88079cddce505',
4888 silly install resolved     _resolved: 'https://registry.npmjs.org/hoek/-/hoek-0.9.1.tgz',
4888 silly install resolved     bugs: { url: 'https://github.com/spumko/hoek/issues' },
4888 silly install resolved     readme: 'ERROR: No README data found!',
4888 silly install resolved     homepage: 'https://github.com/spumko/hoek' },
4888 silly install resolved   { name: 'sntp',
4888 silly install resolved     description: 'SNTP Client',
4888 silly install resolved     version: '0.2.4',
4888 silly install resolved     author:
4888 silly install resolved      { name: 'Eran Hammer',
4888 silly install resolved        email: 'eran@hueniverse.com',
4888 silly install resolved        url: 'http://hueniverse.com' },
4888 silly install resolved     contributors: [],
4888 silly install resolved     repository: { type: 'git', url: 'git://github.com/hueniverse/sntp' },
4888 silly install resolved     main: 'index',
4888 silly install resolved     keywords: [ 'sntp', 'ntp', 'time' ],
4888 silly install resolved     engines: { node: '>=0.8.0' },
4888 silly install resolved     dependencies: { hoek: '0.9.x' },
4888 silly install resolved     devDependencies: { lab: '0.1.x', 'complexity-report': '0.x.x' },
4888 silly install resolved     scripts: { test: 'make test-cov' },
4888 silly install resolved     licenses: [ [Object] ],
4888 silly install resolved     _id: 'sntp@0.2.4',
4888 silly install resolved     dist:
4888 silly install resolved      { shasum: 'fb885f18b0f3aad189f824862536bceeec750900',
4888 silly install resolved        tarball: 'http://registry.npmjs.org/sntp/-/sntp-0.2.4.tgz' },
4888 silly install resolved     _from: 'sntp@>=0.2.0 <0.3.0',
4888 silly install resolved     _npmVersion: '1.2.18',
4888 silly install resolved     _npmUser: { name: 'hueniverse', email: 'eran@hueniverse.com' },
4888 silly install resolved     maintainers: [ [Object] ],
4888 silly install resolved     directories: {},
4888 silly install resolved     _shasum: 'fb885f18b0f3aad189f824862536bceeec750900',
4888 silly install resolved     _resolved: 'https://registry.npmjs.org/sntp/-/sntp-0.2.4.tgz',
4888 silly install resolved     bugs: { url: 'https://github.com/hueniverse/sntp/issues' },
4888 silly install resolved     readme: 'ERROR: No README data found!',
4888 silly install resolved     homepage: 'https://github.com/hueniverse/sntp' } ]
4889 info install cryptiles@0.2.2 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk
4890 info install boom@0.4.2 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk
4891 info install hoek@0.9.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk
4892 info install sntp@0.2.4 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk
4893 info installOne cryptiles@0.2.2
4894 verbose installOne of cryptiles to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk not in flight; installing
4895 info installOne boom@0.4.2
4896 verbose installOne of boom to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk not in flight; installing
4897 info installOne hoek@0.9.1
4898 verbose installOne of hoek to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk not in flight; installing
4899 info installOne sntp@0.2.4
4900 verbose installOne of sntp to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk not in flight; installing
4901 silly gunzTarPerm extractEntry test/balanced.js
4902 silly gunzTarPerm modified mode [ 'test/balanced.js', 420, 438 ]
4903 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\sntp-d5f336a8fb32b858.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\sntp
4904 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\boom-910a88bb2100627e.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\boom
4905 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\cryptiles-e7935cfd8ac7d683.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\cryptiles
4906 silly install write writing sntp 0.2.4 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\sntp
4907 silly cache addNamed cb sntp@0.2.4
4908 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\sntp
4909 silly install write writing boom 0.4.2 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\boom
4910 silly cache addNamed cb boom@0.4.2
4911 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\boom
4912 silly install write writing cryptiles 0.2.2 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\cryptiles
4913 silly cache addNamed cb cryptiles@0.2.2
4914 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\cryptiles
4915 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\hoek-422a64b7ff005972.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\hoek
4916 silly install write writing hoek 0.9.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\hoek
4917 silly cache addNamed cb hoek@0.9.1
4918 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\hoek
4919 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\sntp
4920 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\boom
4921 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\cryptiles
4922 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\sntp\0.2.4\package.tgz
4923 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\sntp
4924 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\sntp
4925 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\boom\0.4.2\package.tgz
4926 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\boom
4927 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\boom
4928 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\cryptiles\0.2.2\package.tgz
4929 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\cryptiles
4930 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\cryptiles
4931 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\hoek
4932 silly gunzTarPerm modes [ '777', '666' ]
4933 silly gunzTarPerm modes [ '777', '666' ]
4934 silly gunzTarPerm modes [ '777', '666' ]
4935 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\hoek\0.9.1\package.tgz
4936 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\hoek
4937 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\hoek
4938 silly gunzTarPerm modes [ '777', '666' ]
4939 silly gunzTarPerm extractEntry package.json
4940 silly gunzTarPerm modified mode [ 'package.json', 493, 511 ]
4941 silly gunzTarPerm extractEntry package.json
4942 silly gunzTarPerm modified mode [ 'package.json', 493, 511 ]
4943 silly gunzTarPerm extractEntry package.json
4944 silly gunzTarPerm modified mode [ 'package.json', 493, 511 ]
4945 silly gunzTarPerm extractEntry package.json
4946 silly gunzTarPerm modified mode [ 'package.json', 493, 511 ]
4947 silly gunzTarPerm extractEntry .npmignore
4948 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
4949 silly gunzTarPerm extractEntry README.md
4950 silly gunzTarPerm modified mode [ 'README.md', 493, 511 ]
4951 silly gunzTarPerm extractEntry .npmignore
4952 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
4953 silly gunzTarPerm extractEntry README.md
4954 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
4955 silly gunzTarPerm extractEntry .npmignore
4956 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
4957 silly gunzTarPerm extractEntry README.md
4958 silly gunzTarPerm modified mode [ 'README.md', 493, 511 ]
4959 silly gunzTarPerm extractEntry .npmignore
4960 silly gunzTarPerm modified mode [ '.npmignore', 420, 438 ]
4961 silly gunzTarPerm extractEntry README.md
4962 silly gunzTarPerm modified mode [ 'README.md', 493, 511 ]
4963 silly gunzTarPerm extractEntry LICENSE
4964 silly gunzTarPerm modified mode [ 'LICENSE', 493, 511 ]
4965 silly gunzTarPerm extractEntry index.js
4966 silly gunzTarPerm modified mode [ 'index.js', 493, 511 ]
4967 silly gunzTarPerm extractEntry LICENSE
4968 silly gunzTarPerm modified mode [ 'LICENSE', 493, 511 ]
4969 silly gunzTarPerm extractEntry index.js
4970 silly gunzTarPerm modified mode [ 'index.js', 493, 511 ]
4971 silly gunzTarPerm extractEntry LICENSE
4972 silly gunzTarPerm modified mode [ 'LICENSE', 493, 511 ]
4973 silly gunzTarPerm extractEntry index.js
4974 silly gunzTarPerm modified mode [ 'index.js', 493, 511 ]
4975 silly gunzTarPerm extractEntry .travis.yml
4976 silly gunzTarPerm modified mode [ '.travis.yml', 493, 511 ]
4977 silly gunzTarPerm extractEntry Makefile
4978 silly gunzTarPerm modified mode [ 'Makefile', 493, 511 ]
4979 silly gunzTarPerm extractEntry images/hoek.png
4980 silly gunzTarPerm modified mode [ 'images/hoek.png', 493, 511 ]
4981 silly gunzTarPerm extractEntry lib/escape.js
4982 silly gunzTarPerm modified mode [ 'lib/escape.js', 493, 511 ]
4983 silly gunzTarPerm extractEntry lib/index.js
4984 silly gunzTarPerm modified mode [ 'lib/index.js', 493, 511 ]
4985 silly gunzTarPerm extractEntry test/escaper.js
4986 silly gunzTarPerm modified mode [ 'test/escaper.js', 420, 438 ]
4987 silly gunzTarPerm extractEntry test/index.js
4988 silly gunzTarPerm modified mode [ 'test/index.js', 493, 511 ]
4989 silly gunzTarPerm extractEntry test/modules/test1.js
4990 silly gunzTarPerm modified mode [ 'test/modules/test1.js', 493, 511 ]
4991 silly gunzTarPerm extractEntry test/modules/test2.js
4992 silly gunzTarPerm modified mode [ 'test/modules/test2.js', 493, 511 ]
4993 silly gunzTarPerm extractEntry test/modules/test3.js
4994 silly gunzTarPerm modified mode [ 'test/modules/test3.js', 493, 511 ]
4995 silly gunzTarPerm extractEntry LICENSE
4996 silly gunzTarPerm modified mode [ 'LICENSE', 493, 511 ]
4997 silly gunzTarPerm extractEntry index.js
4998 silly gunzTarPerm modified mode [ 'index.js', 493, 511 ]
4999 silly gunzTarPerm extractEntry .travis.yml
5000 silly gunzTarPerm modified mode [ '.travis.yml', 493, 511 ]
5001 silly gunzTarPerm extractEntry Makefile
5002 silly gunzTarPerm modified mode [ 'Makefile', 493, 511 ]
5003 silly gunzTarPerm extractEntry .travis.yml
5004 silly gunzTarPerm modified mode [ '.travis.yml', 493, 511 ]
5005 silly gunzTarPerm extractEntry Makefile
5006 silly gunzTarPerm modified mode [ 'Makefile', 493, 511 ]
5007 silly gunzTarPerm extractEntry .travis.yml
5008 silly gunzTarPerm modified mode [ '.travis.yml', 493, 511 ]
5009 silly gunzTarPerm extractEntry Makefile
5010 silly gunzTarPerm modified mode [ 'Makefile', 493, 511 ]
5011 info preinstall concat-map@0.0.1
5012 silly gunzTarPerm extractEntry lib/index.js
5013 silly gunzTarPerm modified mode [ 'lib/index.js', 493, 511 ]
5014 silly gunzTarPerm extractEntry test/index.js
5015 silly gunzTarPerm modified mode [ 'test/index.js', 493, 511 ]
5016 info preinstall balanced-match@0.2.0
5017 silly install resolved []
5018 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\concat-map
5019 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\concat-map
5020 verbose linkStuff [ false,
5020 verbose linkStuff   false,
5020 verbose linkStuff   false,
5020 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\fs-extra\\node_modules\\rimraf\\node_modules\\glob\\node_modules\\minimatch\\node_modules\\brace-expansion\\node_modules' ]
5021 info linkStuff concat-map@0.0.1
5022 silly gunzTarPerm extractEntry images/boom.png
5023 silly gunzTarPerm modified mode [ 'images/boom.png', 493, 511 ]
5024 silly gunzTarPerm extractEntry lib/index.js
5025 silly gunzTarPerm modified mode [ 'lib/index.js', 493, 511 ]
5026 silly gunzTarPerm extractEntry test/index.js
5027 silly gunzTarPerm modified mode [ 'test/index.js', 493, 511 ]
5028 silly gunzTarPerm extractEntry examples/offset.js
5029 silly gunzTarPerm modified mode [ 'examples/offset.js', 493, 511 ]
5030 silly gunzTarPerm extractEntry examples/time.js
5031 silly gunzTarPerm modified mode [ 'examples/time.js', 493, 511 ]
5032 verbose linkBins concat-map@0.0.1
5033 verbose linkMans concat-map@0.0.1
5034 verbose rebuildBundles concat-map@0.0.1
5035 info install concat-map@0.0.1
5036 silly install resolved []
5037 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\balanced-match
5038 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\balanced-match
5039 verbose linkStuff [ false,
5039 verbose linkStuff   false,
5039 verbose linkStuff   false,
5039 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\fs-extra\\node_modules\\rimraf\\node_modules\\glob\\node_modules\\minimatch\\node_modules\\brace-expansion\\node_modules' ]
5040 info linkStuff balanced-match@0.2.0
5041 info postinstall concat-map@0.0.1
5042 verbose linkBins balanced-match@0.2.0
5043 verbose linkMans balanced-match@0.2.0
5044 verbose rebuildBundles balanced-match@0.2.0
5045 info install balanced-match@0.2.0
5046 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\concat-map-52b09c3f41183030.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\concat-map
5047 info postinstall balanced-match@0.2.0
5048 silly gunzTarPerm extractEntry lib/index.js
5049 silly gunzTarPerm modified mode [ 'lib/index.js', 493, 511 ]
5050 silly gunzTarPerm extractEntry test/index.js
5051 silly gunzTarPerm modified mode [ 'test/index.js', 493, 511 ]
5052 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\balanced-match-e146c0c51be3df7a.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion\node_modules\balanced-match
5053 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion
5054 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion
5055 verbose linkStuff [ false,
5055 verbose linkStuff   false,
5055 verbose linkStuff   false,
5055 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\fs-extra\\node_modules\\rimraf\\node_modules\\glob\\node_modules\\minimatch\\node_modules' ]
5056 info linkStuff brace-expansion@1.1.0
5057 verbose linkBins brace-expansion@1.1.0
5058 verbose linkMans brace-expansion@1.1.0
5059 verbose rebuildBundles brace-expansion@1.1.0
5060 verbose rebuildBundles [ 'balanced-match', 'concat-map' ]
5061 info install brace-expansion@1.1.0
5062 info postinstall brace-expansion@1.1.0
5063 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\brace-expansion-5ee6b48d266e16a2.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch\node_modules\brace-expansion
5064 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch
5065 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch
5066 verbose linkStuff [ false,
5066 verbose linkStuff   false,
5066 verbose linkStuff   false,
5066 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\fs-extra\\node_modules\\rimraf\\node_modules\\glob\\node_modules' ]
5067 info linkStuff minimatch@2.0.8
5068 verbose linkBins minimatch@2.0.8
5069 verbose linkMans minimatch@2.0.8
5070 verbose rebuildBundles minimatch@2.0.8
5071 verbose rebuildBundles [ 'brace-expansion' ]
5072 info install minimatch@2.0.8
5073 info postinstall minimatch@2.0.8
5074 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\minimatch-17575b4bffe14c5b.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob\node_modules\minimatch
5075 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob
5076 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob
5077 verbose linkStuff [ false,
5077 verbose linkStuff   false,
5077 verbose linkStuff   false,
5077 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\fs-extra\\node_modules\\rimraf\\node_modules' ]
5078 info linkStuff glob@4.5.3
5079 verbose linkBins glob@4.5.3
5080 verbose linkMans glob@4.5.3
5081 verbose rebuildBundles glob@4.5.3
5082 verbose rebuildBundles [ 'inflight', 'inherits', 'minimatch', 'once' ]
5083 info install glob@4.5.3
5084 info postinstall glob@4.5.3
5085 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\glob-d4192cf968d7f08d.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf\node_modules\glob
5086 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf
5087 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf
5088 verbose linkStuff [ false,
5088 verbose linkStuff   false,
5088 verbose linkStuff   false,
5088 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\fs-extra\\node_modules' ]
5089 info linkStuff rimraf@2.3.4
5090 verbose linkBins rimraf@2.3.4
5091 verbose link bins [ { rimraf: './bin.js' },
5091 verbose link bins   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\fs-extra\\node_modules\\.bin',
5091 verbose link bins   false ]
5092 verbose linkMans rimraf@2.3.4
5093 verbose rebuildBundles rimraf@2.3.4
5094 verbose rebuildBundles [ 'glob' ]
5095 info install rimraf@2.3.4
5096 info postinstall rimraf@2.3.4
5097 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\rimraf-3afd5350686c5f00.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra\node_modules\rimraf
5098 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra
5099 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra
5100 verbose linkStuff [ false,
5100 verbose linkStuff   false,
5100 verbose linkStuff   false,
5100 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules' ]
5101 info linkStuff fs-extra@0.18.4
5102 verbose linkBins fs-extra@0.18.4
5103 verbose linkMans fs-extra@0.18.4
5104 verbose rebuildBundles fs-extra@0.18.4
5105 verbose rebuildBundles [ '.bin', 'graceful-fs', 'jsonfile', 'rimraf' ]
5106 info install fs-extra@0.18.4
5107 info postinstall fs-extra@0.18.4
5108 info preinstall cryptiles@0.2.2
5109 silly install resolved []
5110 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\cryptiles
5111 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\cryptiles
5112 verbose linkStuff [ false,
5112 verbose linkStuff   false,
5112 verbose linkStuff   false,
5112 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\hawk\\node_modules' ]
5113 info linkStuff cryptiles@0.2.2
5114 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\fs-extra-7495bf3a3b58a141.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\fs-extra
5115 verbose linkBins cryptiles@0.2.2
5116 verbose linkMans cryptiles@0.2.2
5117 verbose rebuildBundles cryptiles@0.2.2
5118 info install cryptiles@0.2.2
5119 info postinstall cryptiles@0.2.2
5120 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\cryptiles-e7935cfd8ac7d683.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\cryptiles
5121 info preinstall sntp@0.2.4
5122 silly install resolved []
5123 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\sntp
5124 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\sntp
5125 verbose linkStuff [ false,
5125 verbose linkStuff   false,
5125 verbose linkStuff   false,
5125 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\hawk\\node_modules' ]
5126 info linkStuff sntp@0.2.4
5127 verbose linkBins sntp@0.2.4
5128 verbose linkMans sntp@0.2.4
5129 verbose rebuildBundles sntp@0.2.4
5130 info install sntp@0.2.4
5131 info postinstall sntp@0.2.4
5132 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\sntp-d5f336a8fb32b858.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\sntp
5133 info preinstall boom@0.4.2
5134 silly install resolved []
5135 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\boom
5136 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\boom
5137 verbose linkStuff [ false,
5137 verbose linkStuff   false,
5137 verbose linkStuff   false,
5137 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\hawk\\node_modules' ]
5138 info linkStuff boom@0.4.2
5139 verbose linkBins boom@0.4.2
5140 verbose linkMans boom@0.4.2
5141 verbose rebuildBundles boom@0.4.2
5142 info install boom@0.4.2
5143 info postinstall boom@0.4.2
5144 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\boom-910a88bb2100627e.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\boom
5145 info preinstall hoek@0.9.1
5146 silly install resolved []
5147 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\hoek
5148 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\hoek
5149 verbose linkStuff [ false,
5149 verbose linkStuff   false,
5149 verbose linkStuff   false,
5149 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\hawk\\node_modules' ]
5150 info linkStuff hoek@0.9.1
5151 verbose linkBins hoek@0.9.1
5152 verbose linkMans hoek@0.9.1
5153 verbose rebuildBundles hoek@0.9.1
5154 info install hoek@0.9.1
5155 info postinstall hoek@0.9.1
5156 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\hoek-422a64b7ff005972.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk\node_modules\hoek
5157 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk
5158 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk
5159 verbose linkStuff [ false,
5159 verbose linkStuff   false,
5159 verbose linkStuff   false,
5159 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules' ]
5160 info linkStuff hawk@1.1.1
5161 verbose linkBins hawk@1.1.1
5162 verbose linkMans hawk@1.1.1
5163 verbose rebuildBundles hawk@1.1.1
5164 verbose rebuildBundles [ 'boom', 'cryptiles', 'hoek', 'sntp' ]
5165 info install hawk@1.1.1
5166 info postinstall hawk@1.1.1
5167 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\hawk-c0f0512c60efa5b8.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\hawk
5168 http 304 https://registry.npmjs.org/core-util-is
5169 silly get cb [ 304,
5169 silly get   { date: 'Wed, 03 Jun 2015 13:53:05 GMT',
5169 silly get     via: '1.1 varnish',
5169 silly get     'cache-control': 'max-age=60',
5169 silly get     etag: '"8N932ER6J79FE9PNV7H41QYLJ"',
5169 silly get     age: '6',
5169 silly get     connection: 'keep-alive',
5169 silly get     'x-served-by': 'cache-lax1429-LAX',
5169 silly get     'x-cache': 'HIT',
5169 silly get     'x-cache-hits': '1',
5169 silly get     'x-timer': 'S1433339585.126812,VS0,VE0',
5169 silly get     vary: 'Accept' } ]
5170 verbose etag https://registry.npmjs.org/core-util-is from cache
5171 verbose get saving core-util-is to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\core-util-is\.cache.json
5172 silly addNameRange number 2 { name: 'core-util-is', range: '>=1.0.0 <1.1.0', hasData: true }
5173 silly addNameRange versions [ 'core-util-is', [ '1.0.0', '1.0.1' ] ]
5174 verbose addNamed core-util-is@1.0.1
5175 silly addNamed semver.valid 1.0.1
5176 silly addNamed semver.validRange 1.0.1
5177 silly cache afterAdd core-util-is@1.0.1
5178 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\core-util-is\1.0.1\package\package.json not in flight; writing
5179 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\core-util-is\1.0.1\package\package.json written
5180 silly install resolved [ { name: 'inherits',
5180 silly install resolved     description: 'Browser-friendly inheritance fully compatible with standard node.js inherits()',
5180 silly install resolved     version: '2.0.1',
5180 silly install resolved     keywords:
5180 silly install resolved      [ 'inheritance',
5180 silly install resolved        'class',
5180 silly install resolved        'klass',
5180 silly install resolved        'oop',
5180 silly install resolved        'object-oriented',
5180 silly install resolved        'inherits',
5180 silly install resolved        'browser',
5180 silly install resolved        'browserify' ],
5180 silly install resolved     main: './inherits.js',
5180 silly install resolved     browser: './inherits_browser.js',
5180 silly install resolved     repository: { type: 'git', url: 'git://github.com/isaacs/inherits' },
5180 silly install resolved     license: 'ISC',
5180 silly install resolved     scripts: { test: 'node test' },
5180 silly install resolved     bugs: { url: 'https://github.com/isaacs/inherits/issues' },
5180 silly install resolved     _id: 'inherits@2.0.1',
5180 silly install resolved     dist:
5180 silly install resolved      { shasum: 'b17d08d326b4423e568eff719f91b0b1cbdf69f1',
5180 silly install resolved        tarball: 'http://registry.npmjs.org/inherits/-/inherits-2.0.1.tgz' },
5180 silly install resolved     _from: 'inherits@>=2.0.1 <2.1.0',
5180 silly install resolved     _npmVersion: '1.3.8',
5180 silly install resolved     _npmUser: { name: 'isaacs', email: 'i@izs.me' },
5180 silly install resolved     maintainers: [ [Object] ],
5180 silly install resolved     directories: {},
5180 silly install resolved     _shasum: 'b17d08d326b4423e568eff719f91b0b1cbdf69f1',
5180 silly install resolved     _resolved: 'https://registry.npmjs.org/inherits/-/inherits-2.0.1.tgz',
5180 silly install resolved     readme: 'ERROR: No README data found!',
5180 silly install resolved     homepage: 'https://github.com/isaacs/inherits' },
5180 silly install resolved   { name: 'isarray',
5180 silly install resolved     description: 'Array#isArray for older browsers',
5180 silly install resolved     version: '0.0.1',
5180 silly install resolved     repository:
5180 silly install resolved      { type: 'git',
5180 silly install resolved        url: 'git://github.com/juliangruber/isarray.git' },
5180 silly install resolved     homepage: 'https://github.com/juliangruber/isarray',
5180 silly install resolved     main: 'index.js',
5180 silly install resolved     scripts: { test: 'tap test/*.js' },
5180 silly install resolved     dependencies: {},
5180 silly install resolved     devDependencies: { tap: '*' },
5180 silly install resolved     keywords: [ 'browser', 'isarray', 'array' ],
5180 silly install resolved     author:
5180 silly install resolved      { name: 'Julian Gruber',
5180 silly install resolved        email: 'mail@juliangruber.com',
5180 silly install resolved        url: 'http://juliangruber.com' },
5180 silly install resolved     license: 'MIT',
5180 silly install resolved     _id: 'isarray@0.0.1',
5180 silly install resolved     dist:
5180 silly install resolved      { shasum: '8a18acfca9a8f4177e09abfc6038939b05d1eedf',
5180 silly install resolved        tarball: 'http://registry.npmjs.org/isarray/-/isarray-0.0.1.tgz' },
5180 silly install resolved     _from: 'isarray@0.0.1',
5180 silly install resolved     _npmVersion: '1.2.18',
5180 silly install resolved     _npmUser: { name: 'juliangruber', email: 'julian@juliangruber.com' },
5180 silly install resolved     maintainers: [ [Object] ],
5180 silly install resolved     directories: {},
5180 silly install resolved     _shasum: '8a18acfca9a8f4177e09abfc6038939b05d1eedf',
5180 silly install resolved     _resolved: 'https://registry.npmjs.org/isarray/-/isarray-0.0.1.tgz',
5180 silly install resolved     bugs: { url: 'https://github.com/juliangruber/isarray/issues' },
5180 silly install resolved     readme: 'ERROR: No README data found!' },
5180 silly install resolved   { name: 'string_decoder',
5180 silly install resolved     version: '0.10.31',
5180 silly install resolved     description: 'The string_decoder module from Node core',
5180 silly install resolved     main: 'index.js',
5180 silly install resolved     dependencies: {},
5180 silly install resolved     devDependencies: { tap: '~0.4.8' },
5180 silly install resolved     scripts: { test: 'tap test/simple/*.js' },
5180 silly install resolved     repository:
5180 silly install resolved      { type: 'git',
5180 silly install resolved        url: 'git://github.com/rvagg/string_decoder.git' },
5180 silly install resolved     homepage: 'https://github.com/rvagg/string_decoder',
5180 silly install resolved     keywords: [ 'string', 'decoder', 'browser', 'browserify' ],
5180 silly install resolved     license: 'MIT',
5180 silly install resolved     gitHead: 'd46d4fd87cf1d06e031c23f1ba170ca7d4ade9a0',
5180 silly install resolved     bugs: { url: 'https://github.com/rvagg/string_decoder/issues' },
5180 silly install resolved     _id: 'string_decoder@0.10.31',
5180 silly install resolved     _shasum: '62e203bc41766c6c28c9fc84301dab1c5310fa94',
5180 silly install resolved     _from: 'string_decoder@>=0.10.0 <0.11.0',
5180 silly install resolved     _npmVersion: '1.4.23',
5180 silly install resolved     _npmUser: { name: 'rvagg', email: 'rod@vagg.org' },
5180 silly install resolved     maintainers: [ [Object], [Object] ],
5180 silly install resolved     dist:
5180 silly install resolved      { shasum: '62e203bc41766c6c28c9fc84301dab1c5310fa94',
5180 silly install resolved        tarball: 'http://registry.npmjs.org/string_decoder/-/string_decoder-0.10.31.tgz' },
5180 silly install resolved     directories: {},
5180 silly install resolved     _resolved: 'https://registry.npmjs.org/string_decoder/-/string_decoder-0.10.31.tgz',
5180 silly install resolved     readme: 'ERROR: No README data found!' },
5180 silly install resolved   { name: 'core-util-is',
5180 silly install resolved     version: '1.0.1',
5180 silly install resolved     description: 'The `util.is*` functions introduced in Node v0.12.',
5180 silly install resolved     main: 'lib/util.js',
5180 silly install resolved     repository: { type: 'git', url: 'git://github.com/isaacs/core-util-is' },
5180 silly install resolved     keywords:
5180 silly install resolved      [ 'util',
5180 silly install resolved        'isBuffer',
5180 silly install resolved        'isArray',
5180 silly install resolved        'isNumber',
5180 silly install resolved        'isString',
5180 silly install resolved        'isRegExp',
5180 silly install resolved        'isThis',
5180 silly install resolved        'isThat',
5180 silly install resolved        'polyfill' ],
5180 silly install resolved     author:
5180 silly install resolved      { name: 'Isaac Z. Schlueter',
5180 silly install resolved        email: 'i@izs.me',
5180 silly install resolved        url: 'http://blog.izs.me/' },
5180 silly install resolved     license: 'MIT',
5180 silly install resolved     bugs: { url: 'https://github.com/isaacs/core-util-is/issues' },
5180 silly install resolved     readme: '# core-util-is\n\nThe `util.is*` functions introduced in Node v0.12.\n',
5180 silly install resolved     readmeFilename: 'README.md',
5180 silly install resolved     homepage: 'https://github.com/isaacs/core-util-is',
5180 silly install resolved     _id: 'core-util-is@1.0.1',
5180 silly install resolved     dist:
5180 silly install resolved      { shasum: '6b07085aef9a3ccac6ee53bf9d3df0c1521a5538',
5180 silly install resolved        tarball: 'http://registry.npmjs.org/core-util-is/-/core-util-is-1.0.1.tgz' },
5180 silly install resolved     _from: 'core-util-is@>=1.0.0 <1.1.0',
5180 silly install resolved     _npmVersion: '1.3.23',
5180 silly install resolved     _npmUser: { name: 'isaacs', email: 'i@izs.me' },
5180 silly install resolved     maintainers: [ [Object] ],
5180 silly install resolved     directories: {},
5180 silly install resolved     _shasum: '6b07085aef9a3ccac6ee53bf9d3df0c1521a5538',
5180 silly install resolved     _resolved: 'https://registry.npmjs.org/core-util-is/-/core-util-is-1.0.1.tgz' } ]
5181 info install inherits@2.0.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream
5182 info install isarray@0.0.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream
5183 info install string_decoder@0.10.31 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream
5184 info install core-util-is@1.0.1 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream
5185 info installOne inherits@2.0.1
5186 verbose installOne of inherits to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream not in flight; installing
5187 info installOne isarray@0.0.1
5188 verbose installOne of isarray to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream not in flight; installing
5189 info installOne string_decoder@0.10.31
5190 verbose installOne of string_decoder to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream not in flight; installing
5191 info installOne core-util-is@1.0.1
5192 verbose installOne of core-util-is to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream not in flight; installing
5193 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\core-util-is-4bb3f18abdf4ca87.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\core-util-is
5194 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\inherits-c2b1352067026bcf.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\inherits
5195 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\string-decoder-6c9b7eb757e806fc.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\string_decoder
5196 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\isarray-3cbb5c86707afb2d.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\isarray
5197 silly install write writing core-util-is 1.0.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\core-util-is
5198 silly cache addNamed cb core-util-is@1.0.1
5199 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\core-util-is
5200 silly install write writing inherits 2.0.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\inherits
5201 silly cache addNamed cb inherits@2.0.1
5202 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\inherits
5203 silly install write writing string_decoder 0.10.31 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\string_decoder
5204 silly cache addNamed cb string_decoder@0.10.31
5205 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\string_decoder
5206 silly install write writing isarray 0.0.1 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\isarray
5207 silly cache addNamed cb isarray@0.0.1
5208 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\isarray
5209 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\core-util-is
5210 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\inherits
5211 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\string_decoder
5212 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\isarray
5213 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\core-util-is\1.0.1\package.tgz
5214 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\core-util-is
5215 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\core-util-is
5216 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\inherits\2.0.1\package.tgz
5217 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\inherits
5218 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\inherits
5219 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\string_decoder\0.10.31\package.tgz
5220 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\string_decoder
5221 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\string_decoder
5222 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\isarray\0.0.1\package.tgz
5223 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\isarray
5224 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\isarray
5225 silly gunzTarPerm modes [ '777', '666' ]
5226 silly gunzTarPerm modes [ '777', '666' ]
5227 silly gunzTarPerm modes [ '777', '666' ]
5228 silly gunzTarPerm modes [ '777', '666' ]
5229 silly gunzTarPerm extractEntry package.json
5230 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
5231 silly gunzTarPerm extractEntry package.json
5232 silly gunzTarPerm modified mode [ 'package.json', 436, 438 ]
5233 silly gunzTarPerm extractEntry package.json
5234 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
5235 silly gunzTarPerm extractEntry package.json
5236 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
5237 silly gunzTarPerm extractEntry .npmignore
5238 silly gunzTarPerm modified mode [ '.npmignore', 436, 438 ]
5239 silly gunzTarPerm extractEntry README.md
5240 silly gunzTarPerm modified mode [ 'README.md', 436, 438 ]
5241 silly gunzTarPerm extractEntry README.md
5242 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
5243 silly gunzTarPerm extractEntry util.js
5244 silly gunzTarPerm modified mode [ 'util.js', 420, 438 ]
5245 silly gunzTarPerm extractEntry README.md
5246 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
5247 silly gunzTarPerm extractEntry LICENSE
5248 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
5249 silly gunzTarPerm extractEntry README.md
5250 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
5251 silly gunzTarPerm extractEntry index.js
5252 silly gunzTarPerm modified mode [ 'index.js', 420, 438 ]
5253 silly gunzTarPerm extractEntry LICENSE
5254 silly gunzTarPerm modified mode [ 'LICENSE', 436, 438 ]
5255 silly gunzTarPerm extractEntry index.js
5256 silly gunzTarPerm modified mode [ 'index.js', 436, 438 ]
5257 silly gunzTarPerm extractEntry float.patch
5258 silly gunzTarPerm modified mode [ 'float.patch', 420, 438 ]
5259 silly gunzTarPerm extractEntry lib/util.js
5260 silly gunzTarPerm modified mode [ 'lib/util.js', 420, 438 ]
5261 silly gunzTarPerm extractEntry build/build.js
5262 silly gunzTarPerm modified mode [ 'build/build.js', 420, 438 ]
5263 silly gunzTarPerm extractEntry component.json
5264 silly gunzTarPerm modified mode [ 'component.json', 420, 438 ]
5265 silly gunzTarPerm extractEntry inherits.js
5266 silly gunzTarPerm modified mode [ 'inherits.js', 420, 438 ]
5267 silly gunzTarPerm extractEntry inherits_browser.js
5268 silly gunzTarPerm modified mode [ 'inherits_browser.js', 420, 438 ]
5269 silly gunzTarPerm extractEntry test.js
5270 silly gunzTarPerm modified mode [ 'test.js', 420, 438 ]
5271 http fetch 200 https://registry.npmjs.org/async/-/async-0.9.2.tgz
5272 http fetch 200 https://registry.npmjs.org/proto-list/-/proto-list-1.2.4.tgz
5273 info preinstall string_decoder@0.10.31
5274 silly install resolved []
5275 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\string_decoder
5276 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\string_decoder
5277 verbose linkStuff [ false,
5277 verbose linkStuff   false,
5277 verbose linkStuff   false,
5277 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\bl\\node_modules\\readable-stream\\node_modules' ]
5278 info linkStuff string_decoder@0.10.31
5279 silly fetchAndShaCheck shasum 212d5bfe1318306a420f6402b8e26ff39647a849
5280 verbose linkBins string_decoder@0.10.31
5281 verbose linkMans string_decoder@0.10.31
5282 verbose rebuildBundles string_decoder@0.10.31
5283 info preinstall isarray@0.0.1
5284 info install string_decoder@0.10.31
5285 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\proto-list\-\proto-list-1.2.4.tgz not in flight; adding
5286 verbose addTmpTarball already have metadata; skipping unpack for proto-list@1.2.4
5287 info preinstall inherits@2.0.1
5288 info postinstall string_decoder@0.10.31
5289 silly install resolved []
5290 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\isarray
5291 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\isarray
5292 verbose linkStuff [ false,
5292 verbose linkStuff   false,
5292 verbose linkStuff   false,
5292 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\bl\\node_modules\\readable-stream\\node_modules' ]
5293 info linkStuff isarray@0.0.1
5294 silly install resolved []
5295 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\inherits
5296 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\inherits
5297 verbose linkStuff [ false,
5297 verbose linkStuff   false,
5297 verbose linkStuff   false,
5297 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\bl\\node_modules\\readable-stream\\node_modules' ]
5298 info linkStuff inherits@2.0.1
5299 verbose linkBins isarray@0.0.1
5300 verbose linkMans isarray@0.0.1
5301 verbose rebuildBundles isarray@0.0.1
5302 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\string-decoder-6c9b7eb757e806fc.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\string_decoder
5303 info install isarray@0.0.1
5304 verbose linkBins inherits@2.0.1
5305 verbose linkMans inherits@2.0.1
5306 verbose rebuildBundles inherits@2.0.1
5307 info install inherits@2.0.1
5308 info postinstall isarray@0.0.1
5309 info postinstall inherits@2.0.1
5310 info preinstall core-util-is@1.0.1
5311 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\isarray-3cbb5c86707afb2d.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\isarray
5312 silly cache afterAdd proto-list@1.2.4
5313 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\proto-list\1.2.4\package\package.json not in flight; writing
5314 silly install resolved []
5315 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\core-util-is
5316 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\core-util-is
5317 verbose linkStuff [ false,
5317 verbose linkStuff   false,
5317 verbose linkStuff   false,
5317 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\bl\\node_modules\\readable-stream\\node_modules' ]
5318 info linkStuff core-util-is@1.0.1
5319 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\inherits-c2b1352067026bcf.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\inherits
5320 verbose linkBins core-util-is@1.0.1
5321 verbose linkMans core-util-is@1.0.1
5322 verbose rebuildBundles core-util-is@1.0.1
5323 info install core-util-is@1.0.1
5324 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\proto-list\1.2.4\package\package.json written
5325 silly install resolved [ { name: 'proto-list',
5325 silly install resolved     version: '1.2.4',
5325 silly install resolved     description: 'A utility for managing a prototype chain',
5325 silly install resolved     main: './proto-list.js',
5325 silly install resolved     author:
5325 silly install resolved      { name: 'Isaac Z. Schlueter',
5325 silly install resolved        email: 'i@izs.me',
5325 silly install resolved        url: 'http://blog.izs.me/' },
5325 silly install resolved     scripts: { test: 'tap test/*.js' },
5325 silly install resolved     repository:
5325 silly install resolved      { type: 'git',
5325 silly install resolved        url: 'git+https://github.com/isaacs/proto-list.git' },
5325 silly install resolved     license: 'ISC',
5325 silly install resolved     devDependencies: { tap: '0' },
5325 silly install resolved     gitHead: '9e4af12d4dddee2fd531f0fe0c21c9cfacb78ac0',
5325 silly install resolved     bugs: { url: 'https://github.com/isaacs/proto-list/issues' },
5325 silly install resolved     homepage: 'https://github.com/isaacs/proto-list#readme',
5325 silly install resolved     _id: 'proto-list@1.2.4',
5325 silly install resolved     _shasum: '212d5bfe1318306a420f6402b8e26ff39647a849',
5325 silly install resolved     _from: 'proto-list@>=1.2.1 <1.3.0',
5325 silly install resolved     _npmVersion: '2.10.0',
5325 silly install resolved     _nodeVersion: '2.0.1',
5325 silly install resolved     _npmUser: { name: 'isaacs', email: 'isaacs@npmjs.com' },
5325 silly install resolved     dist:
5325 silly install resolved      { shasum: '212d5bfe1318306a420f6402b8e26ff39647a849',
5325 silly install resolved        tarball: 'http://registry.npmjs.org/proto-list/-/proto-list-1.2.4.tgz' },
5325 silly install resolved     maintainers: [ [Object] ],
5325 silly install resolved     directories: {},
5325 silly install resolved     _resolved: 'https://registry.npmjs.org/proto-list/-/proto-list-1.2.4.tgz' } ]
5326 info install proto-list@1.2.4 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain
5327 info installOne proto-list@1.2.4
5328 verbose installOne of proto-list to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain not in flight; installing
5329 info postinstall core-util-is@1.0.1
5330 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\core-util-is-4bb3f18abdf4ca87.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream\node_modules\core-util-is
5331 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream
5332 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream
5333 verbose linkStuff [ false,
5333 verbose linkStuff   false,
5333 verbose linkStuff   false,
5333 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\bl\\node_modules' ]
5334 info linkStuff readable-stream@1.0.33
5335 verbose linkBins readable-stream@1.0.33
5336 verbose linkMans readable-stream@1.0.33
5337 verbose rebuildBundles readable-stream@1.0.33
5338 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\proto-list-85817cce7b6c241b.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain\node_modules\proto-list
5339 verbose rebuildBundles [ 'core-util-is', 'inherits', 'isarray', 'string_decoder' ]
5340 info install readable-stream@1.0.33
5341 silly install write writing proto-list 1.2.4 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain\node_modules\proto-list
5342 info postinstall readable-stream@1.0.33
5343 silly cache addNamed cb proto-list@1.2.4
5344 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain\node_modules\proto-list
5345 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\readable-stream-52c1bf278af04ae6.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl\node_modules\readable-stream
5346 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl
5347 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl
5348 verbose linkStuff [ false,
5348 verbose linkStuff   false,
5348 verbose linkStuff   false,
5348 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules' ]
5349 info linkStuff bl@0.9.4
5350 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain\node_modules\proto-list
5351 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\proto-list\1.2.4\package.tgz
5352 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain\node_modules\proto-list
5353 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain\node_modules\proto-list
5354 verbose linkBins bl@0.9.4
5355 verbose linkMans bl@0.9.4
5356 verbose rebuildBundles bl@0.9.4
5357 silly gunzTarPerm modes [ '777', '666' ]
5358 verbose rebuildBundles [ 'readable-stream' ]
5359 info install bl@0.9.4
5360 info postinstall bl@0.9.4
5361 silly gunzTarPerm extractEntry package.json
5362 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
5363 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\bl-5eca2022035ba59b.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\bl
5364 silly gunzTarPerm extractEntry README.md
5365 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
5366 silly gunzTarPerm extractEntry LICENSE
5367 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
5368 silly gunzTarPerm extractEntry proto-list.js
5369 silly gunzTarPerm modified mode [ 'proto-list.js', 420, 438 ]
5370 silly gunzTarPerm extractEntry test/basic.js
5371 silly gunzTarPerm modified mode [ 'test/basic.js', 420, 438 ]
5372 info preinstall proto-list@1.2.4
5373 silly install resolved []
5374 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain\node_modules\proto-list
5375 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain\node_modules\proto-list
5376 verbose linkStuff [ false,
5376 verbose linkStuff   false,
5376 verbose linkStuff   false,
5376 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules\\config-chain\\node_modules' ]
5377 info linkStuff proto-list@1.2.4
5378 verbose linkBins proto-list@1.2.4
5379 verbose linkMans proto-list@1.2.4
5380 verbose rebuildBundles proto-list@1.2.4
5381 info install proto-list@1.2.4
5382 info postinstall proto-list@1.2.4
5383 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\proto-list-85817cce7b6c241b.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain\node_modules\proto-list
5384 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain
5385 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain
5386 verbose linkStuff [ false,
5386 verbose linkStuff   false,
5386 verbose linkStuff   false,
5386 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\npmconf\\node_modules' ]
5387 info linkStuff config-chain@1.1.9
5388 verbose linkBins config-chain@1.1.9
5389 verbose linkMans config-chain@1.1.9
5390 verbose rebuildBundles config-chain@1.1.9
5391 verbose rebuildBundles [ 'proto-list' ]
5392 info install config-chain@1.1.9
5393 info postinstall config-chain@1.1.9
5394 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\config-chain-27a2952a9559227d.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf\node_modules\config-chain
5395 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
5396 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
5397 verbose linkStuff [ false,
5397 verbose linkStuff   false,
5397 verbose linkStuff   false,
5397 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules' ]
5398 info linkStuff npmconf@2.1.1
5399 verbose linkBins npmconf@2.1.1
5400 verbose linkMans npmconf@2.1.1
5401 verbose rebuildBundles npmconf@2.1.1
5402 verbose rebuildBundles [ '.bin',
5402 verbose rebuildBundles   'config-chain',
5402 verbose rebuildBundles   'inherits',
5402 verbose rebuildBundles   'ini',
5402 verbose rebuildBundles   'mkdirp',
5402 verbose rebuildBundles   'nopt',
5402 verbose rebuildBundles   'once',
5402 verbose rebuildBundles   'osenv',
5402 verbose rebuildBundles   'semver',
5402 verbose rebuildBundles   'uid-number' ]
5403 info install npmconf@2.1.1
5404 info postinstall npmconf@2.1.1
5405 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\npmconf-dcd6972620c215a2.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\npmconf
5406 silly fetchAndShaCheck shasum aea74d5e61c1f899613bf64bda66d4c78f2fd17d
5407 verbose addTmpTarball C:\Users\ADMINI~1\AppData\Local\Temp\npm-19904-b1b5c923\registry.npmjs.org\async\-\async-0.9.2.tgz not in flight; adding
5408 verbose addTmpTarball already have metadata; skipping unpack for async@0.9.2
5409 silly cache afterAdd async@0.9.2
5410 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\async\0.9.2\package\package.json not in flight; writing
5411 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\async\0.9.2\package\package.json written
5412 silly install resolved [ { author:
5412 silly install resolved      { name: 'Robert Kieffer',
5412 silly install resolved        email: 'robert@broofa.com',
5412 silly install resolved        url: 'http://github.com/broofa' },
5412 silly install resolved     contributors: [ [Object] ],
5412 silly install resolved     dependencies: {},
5412 silly install resolved     description: 'A comprehensive library for mime-type mapping',
5412 silly install resolved     devDependencies: {},
5412 silly install resolved     keywords: [ 'util', 'mime' ],
5412 silly install resolved     main: 'mime.js',
5412 silly install resolved     name: 'mime',
5412 silly install resolved     repository: { url: 'https://github.com/broofa/node-mime', type: 'git' },
5412 silly install resolved     version: '1.2.11',
5412 silly install resolved     bugs: { url: 'https://github.com/broofa/node-mime/issues' },
5412 silly install resolved     _id: 'mime@1.2.11',
5412 silly install resolved     dist:
5412 silly install resolved      { shasum: '58203eed86e3a5ef17aed2b7d9ebd47f0a60dd10',
5412 silly install resolved        tarball: 'http://registry.npmjs.org/mime/-/mime-1.2.11.tgz' },
5412 silly install resolved     _from: 'mime@>=1.2.11 <1.3.0',
5412 silly install resolved     _npmVersion: '1.3.6',
5412 silly install resolved     _npmUser: { name: 'broofa', email: 'robert@broofa.com' },
5412 silly install resolved     maintainers: [ [Object], [Object] ],
5412 silly install resolved     directories: {},
5412 silly install resolved     _shasum: '58203eed86e3a5ef17aed2b7d9ebd47f0a60dd10',
5412 silly install resolved     _resolved: 'https://registry.npmjs.org/mime/-/mime-1.2.11.tgz',
5412 silly install resolved     readme: 'ERROR: No README data found!',
5412 silly install resolved     homepage: 'https://github.com/broofa/node-mime' },
5412 silly install resolved   { author:
5412 silly install resolved      { name: 'Felix Geisendörfer',
5412 silly install resolved        email: 'felix@debuggable.com',
5412 silly install resolved        url: 'http://debuggable.com/' },
5412 silly install resolved     name: 'combined-stream',
5412 silly install resolved     description: 'A stream that emits multiple other streams one after another.',
5412 silly install resolved     version: '0.0.7',
5412 silly install resolved     homepage: 'https://github.com/felixge/node-combined-stream',
5412 silly install resolved     repository:
5412 silly install resolved      { type: 'git',
5412 silly install resolved        url: 'git://github.com/felixge/node-combined-stream.git' },
5412 silly install resolved     main: './lib/combined_stream',
5412 silly install resolved     scripts: { test: 'node test/run.js' },
5412 silly install resolved     engines: { node: '>= 0.8' },
5412 silly install resolved     dependencies: { 'delayed-stream': '0.0.5' },
5412 silly install resolved     devDependencies: { far: '~0.0.7' },
5412 silly install resolved     bugs: { url: 'https://github.com/felixge/node-combined-stream/issues' },
5412 silly install resolved     _id: 'combined-stream@0.0.7',
5412 silly install resolved     dist:
5412 silly install resolved      { shasum: '0137e657baa5a7541c57ac37ac5fc07d73b4dc1f',
5412 silly install resolved        tarball: 'http://registry.npmjs.org/combined-stream/-/combined-stream-0.0.7.tgz' },
5412 silly install resolved     _from: 'combined-stream@>=0.0.4 <0.1.0',
5412 silly install resolved     _npmVersion: '1.4.3',
5412 silly install resolved     _npmUser: { name: 'felixge', email: 'felix@debuggable.com' },
5412 silly install resolved     maintainers: [ [Object], [Object], [Object] ],
5412 silly install resolved     directories: {},
5412 silly install resolved     _shasum: '0137e657baa5a7541c57ac37ac5fc07d73b4dc1f',
5412 silly install resolved     _resolved: 'https://registry.npmjs.org/combined-stream/-/combined-stream-0.0.7.tgz',
5412 silly install resolved     readme: 'ERROR: No README data found!' },
5412 silly install resolved   { name: 'async',
5412 silly install resolved     description: 'Higher-order functions and common patterns for asynchronous code',
5412 silly install resolved     main: 'lib/async.js',
5412 silly install resolved     author: { name: 'Caolan McMahon' },
5412 silly install resolved     version: '0.9.2',
5412 silly install resolved     keywords: [ 'async', 'callback', 'utility', 'module' ],
5412 silly install resolved     repository: { type: 'git', url: 'git+https://github.com/caolan/async.git' },
5412 silly install resolved     bugs: { url: 'https://github.com/caolan/async/issues' },
5412 silly install resolved     license: 'MIT',
5412 silly install resolved     devDependencies:
5412 silly install resolved      { nodeunit: '>0.0.0',
5412 silly install resolved        'uglify-js': '1.2.x',
5412 silly install resolved        nodelint: '>0.0.0',
5412 silly install resolved        lodash: '>=2.4.1' },
5412 silly install resolved     jam: { main: 'lib/async.js', include: [Object], categories: [Object] },
5412 silly install resolved     scripts: { test: 'nodeunit test/test-async.js' },
5412 silly install resolved     spm: { main: 'lib/async.js' },
5412 silly install resolved     volo: { main: 'lib/async.js', ignore: [Object] },
5412 silly install resolved     gitHead: 'de3a16091d5125384eff4a54deb3998b13c3814c',
5412 silly install resolved     homepage: 'https://github.com/caolan/async#readme',
5412 silly install resolved     _id: 'async@0.9.2',
5412 silly install resolved     _shasum: 'aea74d5e61c1f899613bf64bda66d4c78f2fd17d',
5412 silly install resolved     _from: 'async@>=0.9.0 <0.10.0',
5412 silly install resolved     _npmVersion: '2.9.0',
5412 silly install resolved     _nodeVersion: '2.0.1',
5412 silly install resolved     _npmUser: { name: 'beaugunderson', email: 'beau@beaugunderson.com' },
5412 silly install resolved     maintainers: [ [Object], [Object] ],
5412 silly install resolved     dist:
5412 silly install resolved      { shasum: 'aea74d5e61c1f899613bf64bda66d4c78f2fd17d',
5412 silly install resolved        tarball: 'http://registry.npmjs.org/async/-/async-0.9.2.tgz' },
5412 silly install resolved     directories: {},
5412 silly install resolved     _resolved: 'https://registry.npmjs.org/async/-/async-0.9.2.tgz' } ]
5413 info install mime@1.2.11 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data
5414 info install combined-stream@0.0.7 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data
5415 info install async@0.9.2 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data
5416 info installOne mime@1.2.11
5417 verbose installOne of mime to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data not in flight; installing
5418 info installOne combined-stream@0.0.7
5419 verbose installOne of combined-stream to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data not in flight; installing
5420 info installOne async@0.9.2
5421 verbose installOne of async to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data not in flight; installing
5422 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\mime-4c34cd9784e6ed09.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\mime
5423 silly install write writing mime 1.2.11 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\mime
5424 silly cache addNamed cb mime@1.2.11
5425 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\mime
5426 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\combined-stream-2af54947419fbc7a.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream
5427 silly install write writing combined-stream 0.0.7 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream
5428 silly cache addNamed cb combined-stream@0.0.7
5429 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream
5430 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\async-5ecd74e1347aa257.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\async
5431 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\mime
5432 silly install write writing async 0.9.2 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\async
5433 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\mime\1.2.11\package.tgz
5434 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\mime
5435 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\mime
5436 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream
5437 silly gunzTarPerm modes [ '777', '666' ]
5438 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\combined-stream\0.0.7\package.tgz
5439 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream
5440 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream
5441 silly gunzTarPerm modes [ '777', '666' ]
5442 silly cache addNamed cb async@0.9.2
5443 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\async
5444 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\async
5445 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\async\0.9.2\package.tgz
5446 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\async
5447 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\async
5448 silly gunzTarPerm modes [ '777', '666' ]
5449 silly gunzTarPerm extractEntry package.json
5450 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
5451 silly gunzTarPerm extractEntry package.json
5452 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
5453 silly gunzTarPerm extractEntry package.json
5454 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
5455 silly gunzTarPerm extractEntry README.md
5456 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
5457 silly gunzTarPerm extractEntry LICENSE
5458 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
5459 silly gunzTarPerm extractEntry License
5460 silly gunzTarPerm modified mode [ 'License', 420, 438 ]
5461 silly gunzTarPerm extractEntry Readme.md
5462 silly gunzTarPerm modified mode [ 'Readme.md', 420, 438 ]
5463 silly gunzTarPerm extractEntry README.md
5464 silly gunzTarPerm modified mode [ 'README.md', 420, 438 ]
5465 silly gunzTarPerm extractEntry LICENSE
5466 silly gunzTarPerm modified mode [ 'LICENSE', 420, 438 ]
5467 silly gunzTarPerm extractEntry component.json
5468 silly gunzTarPerm modified mode [ 'component.json', 420, 438 ]
5469 silly gunzTarPerm extractEntry .travis.yml
5470 silly gunzTarPerm modified mode [ '.travis.yml', 420, 438 ]
5471 silly gunzTarPerm extractEntry bower.json
5472 silly gunzTarPerm modified mode [ 'bower.json', 420, 438 ]
5473 silly gunzTarPerm extractEntry lib/async.js
5474 silly gunzTarPerm modified mode [ 'lib/async.js', 420, 438 ]
5475 silly gunzTarPerm extractEntry support/sync-package-managers.js
5476 silly gunzTarPerm modified mode [ 'support/sync-package-managers.js', 493, 511 ]
5477 silly gunzTarPerm extractEntry mime.js
5478 silly gunzTarPerm modified mode [ 'mime.js', 420, 438 ]
5479 silly gunzTarPerm extractEntry test.js
5480 silly gunzTarPerm modified mode [ 'test.js', 420, 438 ]
5481 silly gunzTarPerm extractEntry types/mime.types
5482 silly gunzTarPerm modified mode [ 'types/mime.types', 420, 438 ]
5483 silly gunzTarPerm extractEntry types/node.types
5484 silly gunzTarPerm modified mode [ 'types/node.types', 420, 438 ]
5485 silly gunzTarPerm extractEntry lib/combined_stream.js
5486 silly gunzTarPerm modified mode [ 'lib/combined_stream.js', 420, 438 ]
5487 info preinstall combined-stream@0.0.7
5488 silly prepareForInstallMany adding delayed-stream@0.0.5 from combined-stream dependencies
5489 silly cache add args [ 'delayed-stream@0.0.5', null ]
5490 verbose cache add spec delayed-stream@0.0.5
5491 silly cache add parsed spec { raw: 'delayed-stream@0.0.5',
5491 silly cache add   scope: null,
5491 silly cache add   name: 'delayed-stream',
5491 silly cache add   rawSpec: '0.0.5',
5491 silly cache add   spec: '0.0.5',
5491 silly cache add   type: 'version' }
5492 verbose addNamed delayed-stream@0.0.5
5493 silly addNamed semver.valid 0.0.5
5494 silly addNamed semver.validRange 0.0.5
5495 silly mapToRegistry name delayed-stream
5496 silly mapToRegistry using default registry
5497 silly mapToRegistry registry https://registry.npmjs.org/
5498 silly mapToRegistry uri https://registry.npmjs.org/delayed-stream
5499 verbose addNameVersion registry:https://registry.npmjs.org/delayed-stream not in flight; fetching
5500 verbose request uri https://registry.npmjs.org/delayed-stream
5501 verbose request no auth needed
5502 info attempt registry request try #1 at 21:51:47
5503 verbose etag "3R3PDLMYOHW7LS95R001QU3HH"
5504 http request GET https://registry.npmjs.org/delayed-stream
5505 info preinstall mime@1.2.11
5506 silly install resolved []
5507 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\mime
5508 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\mime
5509 verbose linkStuff [ false,
5509 verbose linkStuff   false,
5509 verbose linkStuff   false,
5509 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\form-data\\node_modules' ]
5510 info linkStuff mime@1.2.11
5511 verbose linkBins mime@1.2.11
5512 verbose linkMans mime@1.2.11
5513 verbose rebuildBundles mime@1.2.11
5514 info install mime@1.2.11
5515 info postinstall mime@1.2.11
5516 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\mime-4c34cd9784e6ed09.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\mime
5517 info preinstall async@0.9.2
5518 silly install resolved []
5519 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\async
5520 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\async
5521 verbose linkStuff [ false,
5521 verbose linkStuff   false,
5521 verbose linkStuff   false,
5521 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\form-data\\node_modules' ]
5522 info linkStuff async@0.9.2
5523 verbose linkBins async@0.9.2
5524 verbose linkMans async@0.9.2
5525 verbose rebuildBundles async@0.9.2
5526 info install async@0.9.2
5527 info postinstall async@0.9.2
5528 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\async-5ecd74e1347aa257.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\async
5529 http 304 https://registry.npmjs.org/delayed-stream
5530 silly get cb [ 304,
5530 silly get   { date: 'Wed, 03 Jun 2015 13:53:06 GMT',
5530 silly get     via: '1.1 varnish',
5530 silly get     'cache-control': 'max-age=60',
5530 silly get     etag: '"3R3PDLMYOHW7LS95R001QU3HH"',
5530 silly get     age: '6',
5530 silly get     connection: 'keep-alive',
5530 silly get     'x-served-by': 'cache-lax1434-LAX',
5530 silly get     'x-cache': 'HIT',
5530 silly get     'x-cache-hits': '2',
5530 silly get     'x-timer': 'S1433339586.637882,VS0,VE0',
5530 silly get     vary: 'Accept' } ]
5531 verbose etag https://registry.npmjs.org/delayed-stream from cache
5532 verbose get saving delayed-stream to C:\Users\Administrator\AppData\Roaming\npm-cache\registry.npmjs.org\delayed-stream\.cache.json
5533 silly cache afterAdd delayed-stream@0.0.5
5534 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\delayed-stream\0.0.5\package\package.json not in flight; writing
5535 verbose afterAdd C:\Users\Administrator\AppData\Roaming\npm-cache\delayed-stream\0.0.5\package\package.json written
5536 silly install resolved [ { author:
5536 silly install resolved      { name: 'Felix Geisendörfer',
5536 silly install resolved        email: 'felix@debuggable.com',
5536 silly install resolved        url: 'http://debuggable.com/' },
5536 silly install resolved     name: 'delayed-stream',
5536 silly install resolved     description: 'Buffers events from a stream until you are ready to handle them.',
5536 silly install resolved     version: '0.0.5',
5536 silly install resolved     homepage: 'https://github.com/felixge/node-delayed-stream',
5536 silly install resolved     repository:
5536 silly install resolved      { type: 'git',
5536 silly install resolved        url: 'git://github.com/felixge/node-delayed-stream.git' },
5536 silly install resolved     main: './lib/delayed_stream',
5536 silly install resolved     engines: { node: '>=0.4.0' },
5536 silly install resolved     dependencies: {},
5536 silly install resolved     devDependencies: { fake: '0.2.0', far: '0.0.1' },
5536 silly install resolved     _id: 'delayed-stream@0.0.5',
5536 silly install resolved     _engineSupported: true,
5536 silly install resolved     _npmVersion: '1.0.3',
5536 silly install resolved     _nodeVersion: 'v0.4.9-pre',
5536 silly install resolved     _defaultsLoaded: true,
5536 silly install resolved     dist:
5536 silly install resolved      { shasum: 'd4b1f43a93e8296dfe02694f4680bc37a313c73f',
5536 silly install resolved        tarball: 'http://registry.npmjs.org/delayed-stream/-/delayed-stream-0.0.5.tgz' },
5536 silly install resolved     scripts: {},
5536 silly install resolved     directories: {},
5536 silly install resolved     _shasum: 'd4b1f43a93e8296dfe02694f4680bc37a313c73f',
5536 silly install resolved     _resolved: 'https://registry.npmjs.org/delayed-stream/-/delayed-stream-0.0.5.tgz',
5536 silly install resolved     _from: 'delayed-stream@0.0.5',
5536 silly install resolved     bugs: { url: 'https://github.com/felixge/node-delayed-stream/issues' },
5536 silly install resolved     readme: 'ERROR: No README data found!' } ]
5537 info install delayed-stream@0.0.5 into C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream
5538 info installOne delayed-stream@0.0.5
5539 verbose installOne of delayed-stream to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream not in flight; installing
5540 verbose lock using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\delayed-stream-ab71e85a4f5cd679.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream\node_modules\delayed-stream
5541 silly install write writing delayed-stream 0.0.5 to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream\node_modules\delayed-stream
5542 silly cache addNamed cb delayed-stream@0.0.5
5543 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream\node_modules\delayed-stream
5544 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream\node_modules\delayed-stream
5545 verbose tar unpack C:\Users\Administrator\AppData\Roaming\npm-cache\delayed-stream\0.0.5\package.tgz
5546 verbose tar unpacking to C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream\node_modules\delayed-stream
5547 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream\node_modules\delayed-stream
5548 silly gunzTarPerm modes [ '777', '666' ]
5549 silly gunzTarPerm extractEntry .gitignore
5550 silly gunzTarPerm modified mode [ '.gitignore', 420, 438 ]
5551 silly gunzTarPerm extractEntry License
5552 silly gunzTarPerm modified mode [ 'License', 420, 438 ]
5553 silly gunzTarPerm extractEntry Makefile
5554 silly gunzTarPerm modified mode [ 'Makefile', 420, 438 ]
5555 silly gunzTarPerm extractEntry package.json
5556 silly gunzTarPerm modified mode [ 'package.json', 420, 438 ]
5557 silly gunzTarPerm extractEntry Readme.md
5558 silly gunzTarPerm modified mode [ 'Readme.md', 420, 438 ]
5559 silly gunzTarPerm extractEntry lib/delayed_stream.js
5560 silly gunzTarPerm modified mode [ 'lib/delayed_stream.js', 420, 438 ]
5561 silly gunzTarPerm extractEntry test/common.js
5562 silly gunzTarPerm modified mode [ 'test/common.js', 420, 438 ]
5563 silly gunzTarPerm extractEntry test/run.js
5564 silly gunzTarPerm modified mode [ 'test/run.js', 493, 511 ]
5565 silly gunzTarPerm extractEntry test/integration/test-delayed-http-upload.js
5566 silly gunzTarPerm modified mode [ 'test/integration/test-delayed-http-upload.js', 420, 438 ]
5567 silly gunzTarPerm extractEntry test/integration/test-delayed-stream-auto-pause.js
5568 silly gunzTarPerm modified mode [ 'test/integration/test-delayed-stream-auto-pause.js',
5568 silly gunzTarPerm   420,
5568 silly gunzTarPerm   438 ]
5569 silly gunzTarPerm extractEntry test/integration/test-delayed-stream-pause.js
5570 silly gunzTarPerm modified mode [ 'test/integration/test-delayed-stream-pause.js', 420, 438 ]
5571 silly gunzTarPerm extractEntry test/integration/test-delayed-stream.js
5572 silly gunzTarPerm modified mode [ 'test/integration/test-delayed-stream.js', 420, 438 ]
5573 silly gunzTarPerm extractEntry test/integration/test-handle-source-errors.js
5574 silly gunzTarPerm modified mode [ 'test/integration/test-handle-source-errors.js', 420, 438 ]
5575 silly gunzTarPerm extractEntry test/integration/test-max-data-size.js
5576 silly gunzTarPerm modified mode [ 'test/integration/test-max-data-size.js', 420, 438 ]
5577 silly gunzTarPerm extractEntry test/integration/test-pipe-resumes.js
5578 silly gunzTarPerm modified mode [ 'test/integration/test-pipe-resumes.js', 420, 438 ]
5579 silly gunzTarPerm extractEntry test/integration/test-proxy-readable.js
5580 silly gunzTarPerm modified mode [ 'test/integration/test-proxy-readable.js', 420, 438 ]
5581 info preinstall delayed-stream@0.0.5
5582 silly install resolved []
5583 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream\node_modules\delayed-stream
5584 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream\node_modules\delayed-stream
5585 verbose linkStuff [ false,
5585 verbose linkStuff   false,
5585 verbose linkStuff   false,
5585 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\form-data\\node_modules\\combined-stream\\node_modules' ]
5586 info linkStuff delayed-stream@0.0.5
5587 verbose linkBins delayed-stream@0.0.5
5588 verbose linkMans delayed-stream@0.0.5
5589 verbose rebuildBundles delayed-stream@0.0.5
5590 info install delayed-stream@0.0.5
5591 info postinstall delayed-stream@0.0.5
5592 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\delayed-stream-ab71e85a4f5cd679.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream\node_modules\delayed-stream
5593 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream
5594 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream
5595 verbose linkStuff [ false,
5595 verbose linkStuff   false,
5595 verbose linkStuff   false,
5595 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules\\form-data\\node_modules' ]
5596 info linkStuff combined-stream@0.0.7
5597 verbose linkBins combined-stream@0.0.7
5598 verbose linkMans combined-stream@0.0.7
5599 verbose rebuildBundles combined-stream@0.0.7
5600 verbose rebuildBundles [ 'delayed-stream' ]
5601 info install combined-stream@0.0.7
5602 info postinstall combined-stream@0.0.7
5603 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\combined-stream-2af54947419fbc7a.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data\node_modules\combined-stream
5604 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data
5605 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data
5606 verbose linkStuff [ false,
5606 verbose linkStuff   false,
5606 verbose linkStuff   false,
5606 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules\\request\\node_modules' ]
5607 info linkStuff form-data@0.1.4
5608 verbose linkBins form-data@0.1.4
5609 verbose linkMans form-data@0.1.4
5610 verbose rebuildBundles form-data@0.1.4
5611 verbose rebuildBundles [ 'async', 'combined-stream', 'mime' ]
5612 info install form-data@0.1.4
5613 info postinstall form-data@0.1.4
5614 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\form-data-0e0682c7b9267ab0.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request\node_modules\form-data
5615 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
5616 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
5617 verbose linkStuff [ false,
5617 verbose linkStuff   false,
5617 verbose linkStuff   false,
5617 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\phantomjs\\node_modules' ]
5618 info linkStuff request@2.42.0
5619 verbose linkBins request@2.42.0
5620 verbose linkMans request@2.42.0
5621 verbose rebuildBundles request@2.42.0
5622 verbose rebuildBundles [ '.bin',
5622 verbose rebuildBundles   'aws-sign2',
5622 verbose rebuildBundles   'bl',
5622 verbose rebuildBundles   'caseless',
5622 verbose rebuildBundles   'forever-agent',
5622 verbose rebuildBundles   'form-data',
5622 verbose rebuildBundles   'hawk',
5622 verbose rebuildBundles   'http-signature',
5622 verbose rebuildBundles   'json-stringify-safe',
5622 verbose rebuildBundles   'mime-types',
5622 verbose rebuildBundles   'node-uuid',
5622 verbose rebuildBundles   'oauth-sign',
5622 verbose rebuildBundles   'qs',
5622 verbose rebuildBundles   'stringstream',
5622 verbose rebuildBundles   'tough-cookie',
5622 verbose rebuildBundles   'tunnel-agent' ]
5623 info install request@2.42.0
5624 info postinstall request@2.42.0
5625 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\request-a12d0c014bbd1eae.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs\node_modules\request
5626 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
5627 info build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
5628 verbose linkStuff [ false,
5628 verbose linkStuff   false,
5628 verbose linkStuff   false,
5628 verbose linkStuff   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules' ]
5629 info linkStuff phantomjs@1.9.17
5630 verbose linkBins phantomjs@1.9.17
5631 verbose link bins [ { phantomjs: './bin/phantomjs' },
5631 verbose link bins   'C:\\software\\node_modules\\grunt-contrib-qunit\\node_modules\\grunt-lib-phantomjs\\node_modules\\.bin',
5631 verbose link bins   false ]
5632 verbose linkMans phantomjs@1.9.17
5633 verbose rebuildBundles phantomjs@1.9.17
5634 verbose rebuildBundles [ '.bin',
5634 verbose rebuildBundles   'adm-zip',
5634 verbose rebuildBundles   'fs-extra',
5634 verbose rebuildBundles   'kew',
5634 verbose rebuildBundles   'npmconf',
5634 verbose rebuildBundles   'progress',
5634 verbose rebuildBundles   'request',
5634 verbose rebuildBundles   'request-progress',
5634 verbose rebuildBundles   'which' ]
5635 info install phantomjs@1.9.17
5636 verbose unsafe-perm in lifecycle true
5637 info phantomjs@1.9.17 Failed to exec install script
5638 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\phantomjs-384642f799066993.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
5639 verbose about to build C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs
5640 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\grunt-lib-phantomjs-215212905239f468.lock for C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs
5641 verbose about to build C:\software\node_modules\grunt-contrib-qunit
5642 verbose unlock done using C:\Users\Administrator\AppData\Roaming\npm-cache\_locks\grunt-contrib-qunit-eca42748d8416839.lock for C:\software\node_modules\grunt-contrib-qunit
5643 verbose stack Error: phantomjs@1.9.17 install: `node install.js`
5643 verbose stack Exit status 1
5643 verbose stack     at EventEmitter.<anonymous> (C:\software\nodejs\node_modules\npm\lib\utils\lifecycle.js:213:16)
5643 verbose stack     at EventEmitter.emit (events.js:110:17)
5643 verbose stack     at ChildProcess.<anonymous> (C:\software\nodejs\node_modules\npm\lib\utils\spawn.js:14:12)
5643 verbose stack     at ChildProcess.emit (events.js:110:17)
5643 verbose stack     at maybeClose (child_process.js:1008:16)
5643 verbose stack     at Process.ChildProcess._handle.onexit (child_process.js:1080:5)
5644 verbose pkgid phantomjs@1.9.17
5645 verbose cwd C:\software
5646 error Windows_NT 6.1.7601
5647 error argv "C:\\software\\nodejs\\\\node.exe" "C:\\software\\nodejs\\node_modules\\npm\\bin\\npm-cli.js" "install" "grunt-contrib-qunit"
5648 error node v0.12.0
5649 error npm  v2.5.1
5650 error code ELIFECYCLE
5651 error phantomjs@1.9.17 install: `node install.js`
5651 error Exit status 1
5652 error Failed at the phantomjs@1.9.17 install script 'node install.js'.
5652 error This is most likely a problem with the phantomjs package,
5652 error not with npm itself.
5652 error Tell the author that this fails on your system:
5652 error     node install.js
5652 error You can get their info via:
5652 error     npm owner ls phantomjs
5652 error There is likely additional logging output above.
5653 verbose exit [ 1, true ]
5654 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
5655 info preuninstall phantomjs@1.9.17
5656 info uninstall phantomjs@1.9.17
5657 verbose unbuild rmStuff phantomjs@1.9.17 from C:\software\node_modules
5658 verbose unbuild rmStuff in C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules
5659 verbose gentlyRm verifying that C:\software is managed by npm
5660 silly isManaged C:\software is not inside C:\software\node_modules
5661 silly isManaged C:\software is not inside C:\software\node_modules
5662 silly isManaged C:\software is inside C:\software
5663 silly gentlyRm C:\software is managed by npm
5664 silly gentlyRm C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\.bin\phantomjs.cmd is under C:\software
5665 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\.bin\phantomjs.cmd up to C:\software
5666 silly gentlyRm removing C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\.bin\phantomjs.cmd
5667 silly gentlyRm quitting because other entries in C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\.bin
5668 verbose gentlyRm verifying that C:\software is managed by npm
5669 silly isManaged C:\software is not inside C:\software\node_modules
5670 silly isManaged C:\software is not inside C:\software\node_modules
5671 silly isManaged C:\software is inside C:\software
5672 silly gentlyRm C:\software is managed by npm
5673 silly gentlyRm C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\.bin\phantomjs is under C:\software
5674 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\.bin\phantomjs up to C:\software
5675 silly gentlyRm removing C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\.bin\phantomjs
5676 silly gentlyRm quitting because other entries in C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\.bin
5677 info postuninstall phantomjs@1.9.17
5678 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
5679 silly gentlyRm purging C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules\phantomjs
5680 silly gentlyRm quitting because other entries in C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs\node_modules
5681 verbose unbuild node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs
5682 info preuninstall grunt-lib-phantomjs@0.6.0
5683 info uninstall grunt-lib-phantomjs@0.6.0
5684 verbose unbuild rmStuff grunt-lib-phantomjs@0.6.0 from C:\software\node_modules
5685 verbose unbuild rmStuff in C:\software\node_modules\grunt-contrib-qunit\node_modules
5686 info postuninstall grunt-lib-phantomjs@0.6.0
5687 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs
5688 silly gentlyRm purging C:\software\node_modules\grunt-contrib-qunit\node_modules\grunt-lib-phantomjs
5689 silly gentlyRm removing C:\software\node_modules\grunt-contrib-qunit\node_modules
5690 silly gentlyRm quitting because other entries in C:\software\node_modules\grunt-contrib-qunit
5691 verbose unbuild node_modules\grunt-contrib-qunit
5692 info preuninstall grunt-contrib-qunit@0.7.0
5693 info uninstall grunt-contrib-qunit@0.7.0
5694 verbose unbuild rmStuff grunt-contrib-qunit@0.7.0 from C:\software\node_modules
5695 info postuninstall grunt-contrib-qunit@0.7.0
5696 verbose gentlyRm vacuuming C:\software\node_modules\grunt-contrib-qunit
5697 silly gentlyRm purging C:\software\node_modules\grunt-contrib-qunit
5698 silly gentlyRm quitting because other entries in C:\software\node_modules
