1. webpack을 설정하다 다음의 문제가 발생하였습니다.

```
npm ERR! code ERESOLVE
npm ERR! ERESOLVE unable to resolve dependency tree
npm ERR! 
npm ERR! Found: webpack@5.11.1
npm ERR! node_modules/webpack
npm ERR!   dev webpack@"4.44.1" from the root project
npm ERR! 
npm ERR! Could not resolve dependency:
npm ERR! dev webpack@"4.44.1" from the root project
npm ERR! 
npm ERR! Fix the upstream dependency conflict, or retry
npm ERR! this command with --force, or --legacy-peer-deps
npm ERR! to accept an incorrect (and potentially broken) dependency resolution.
npm ERR! 
npm ERR! See /Users/thdwlsgus0/.npm/eresolve-report.txt for a full report.
```  

찾아보니 npm을 최신 버전으로 설치하면 해결할 수 있는 문제였습니다.
아래의 명령어로 해결!!
```
npm install npm@latest -g
```
