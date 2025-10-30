# unplugin-dts-bug

This is a repository reproducing a bug I found that happens when building a vue project with vite, unplugin-dtd/vite and a vue-language-core server newer than version 3.0.5.
The project itself uses a modified version of the default vue project as a base. 

## The issue

When installing vue-language-core 3.0.6 and unplugin-dts 1.0.0-beta.6 files in the include pattern of tsconfig.json are ignored. I have this issue with all versions of vue-language-core up to and including 3.0.10, 3.1.x versions were not tried since they don't fulfill the peerDependency (which is set to ~3.0.1)

## What fixes it
Any of the following things make the issue go away
* installing vue-language-core 3.0.5
* manually listing all my files in tsconfig.json
* removing unplugin-dts (to ensure it is actually caused by this)


## Console log of npm run build
```
 npm run build

> unplugin-dts-bug@0.0.1 build
> vite build

vite v7.1.12 building for production...
src/App.vue:2:24 - error TS6307: File 'TRUNCATED/unplugin-dts-bug/src/components/HelloWorld.vue' is not listed within the file list of project 'TRUNCATED/unplugin-dts-bug/tsconfig.json'. Projects must list all files or use an 'include' pattern.
  The file is in the program because:
    Imported via './components/HelloWorld.vue' from file 'TRUNCATED/unplugin-dts-bug/src/App.vue'
    Imported via './HelloWorld.vue' from file 'TRUNCATED/unplugin-dts-bug/src/components/HelloWorld.vue'

2 import HelloWorld from './components/HelloWorld.vue'
                         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

src/main.ts:5:17 - error TS6307: File 'TRUNCATED/unplugin-dts-bug/src/App.vue' is not listed within the file list of project 'TRUNCATED/unplugin-dts-bug/tsconfig.json'. Projects must list all files or use an 'include' pattern.
  The file is in the program because:
    Imported via './App.vue' from file 'TRUNCATED/unplugin-dts-bug/src/main.ts'
    Imported via './App.vue' from file 'TRUNCATED/unplugin-dts-bug/src/App.vue'

5 import App from './App.vue'
                  ~~~~~~~~~~~


✓ 10 modules transformed.

[unplugin:dts] Start generate declaration files...
dist/components/HelloWorld.css              0.36 kB │ gzip: 0.19 kB
dist/App.css                                1.03 kB │ gzip: 0.42 kB
dist/assets/main.css                        2.53 kB │ gzip: 0.94 kB
dist/main.js                                0.14 kB │ gzip: 0.12 kB
dist/components/HelloWorld.vue2.js          0.19 kB │ gzip: 0.15 kB
dist/_virtual/_plugin-vue_export-helper.js  0.20 kB │ gzip: 0.15 kB
dist/App.vue2.js                            0.21 kB │ gzip: 0.15 kB
dist/assets/logo.svg.js                     0.40 kB │ gzip: 0.27 kB
dist/App.vue.js                             1.00 kB │ gzip: 0.53 kB
dist/components/HelloWorld.vue.js           1.19 kB │ gzip: 0.57 kB
[unplugin:dts] Declaration files built in 737ms.

✓ built in 815ms

```
