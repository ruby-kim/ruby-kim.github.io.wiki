# [hexo-theme-icarus](https://github.com/ppoffice/hexo-theme-icarus)   : **현재 테마**
  * demo: https://blog.zhangruipeng.me/hexo-theme-icarus/
<br><br><br>

## npm install
### 기본 plugin: icarus 폴더에서 입력
```npm
npm install cheerio --save
npm install hexo-deployer-git --save
npm install share-this --save
```


실행했을 때 다음 메세지가 난다면 추가적으로 npm을 설치해주자
```
npm WARN hexo-theme-icarus@3.0.0 requires a peer of bulma-stylus@0.8.0 but none is installed. You must install peer dependencies yourself.
npm WARN hexo-theme-icarus@3.0.0 requires a peer of hexo@^4.2.0 but none is installed. You must install peer dependencies yourself.
npm WARN hexo-theme-icarus@3.0.0 requires a peer of hexo-component-inferno@^0.2.0 but none is installed. You must install peer dependencies yourself.
npm WARN hexo-theme-icarus@3.0.0 requires a peer of hexo-log@^1.0.0 but none is installed. You must install peer dependencies yourself.
npm WARN hexo-theme-icarus@3.0.0 requires a peer of hexo-pagination@^1.0.0 but none is installed. You must install peer dependencies yourself.
npm WARN hexo-theme-icarus@3.0.0 requires a peer of hexo-renderer-inferno@^0.1.3 but none is installed. You must install peer dependencies yourself.
npm WARN hexo-theme-icarus@3.0.0 requires a peer of hexo-renderer-stylus@^1.1.0 but none is installed. You must install peer dependencies yourself.
npm WARN hexo-theme-icarus@3.0.0 requires a peer of inferno@^7.3.3 but none is installed. You must install peer dependencies yourself.
npm WARN hexo-theme-icarus@3.0.0 requires a peer of inferno-create-element@^7.3.3 but none is installed. You must install peer dependencies yourself.
npm WARN hexo-theme-icarus@3.0.0 requires a peer of semver@>=5.0.0 but none is installed. You must install peer dependencies yourself.

```
```npm
# npm install --save 설치할거
npm install --save bulma-stylus@0.8.0 hexo-component-inferno@^0.2.0 hexo-renderer-inferno@^0.1.3 inferno@^7.3.3 inferno-create-element@^7.3.3
```
<br><br>

## comment
### [Disqus](https://disqus.com/)
  * 기존 icarus 파일을 이용하면 <br>```We were unable to load Disqus. If you are a moderator please see our troubleshooting guide.```라는 에러 발생
  * icarus 폴더의 layout/comment/disqus.ejs의 내용 변경
    ```ejs
    <div id="disqus_thread"></div>
    아래에 추가
 
    <script>

    /**
    *  RECOMMENDED CONFIGURATION VARIABLES: EDIT AND UNCOMMENT THE SECTION BELOW TO INSERT DYNAMIC VALUES FROM YOUR PLATFORM OR CMS.
    *  LEARN WHY DEFINING THESE VARIABLES IS IMPORTANT: https://disqus.com/admin/universalcode/#configuration-variables*/
    /*
    var disqus_config = function () {
        this.page.url = PAGE_URL;  // Replace PAGE_URL with your page's canonical URL variable
        this.page.identifier = PAGE_IDENTIFIER; // Replace PAGE_IDENTIFIER with your page's unique identifier variable
    };
    */
    (function() { // DON'T EDIT BELOW THIS LINE
        var d = document, s = d.createElement('script');
        s.src = 'https://ggumgguda.disqus.com/embed.js';
        s.setAttribute('data-timestamp', +new Date());
        (d.head || d.body).appendChild(s);
    })();
    </script>
    <noscript>Please enable JavaScript to view the <a href="https://disqus.com/?ref_noscript">comments powered by Disqus.</a></noscript>
    ```
  * icarus 폴더의 _config.yml 변경
    ```yml
    comment:
        # Name of the comment plugin
        type: disqus
        shortname: kyeongnam_kim
    ```
### ~~[Gitment](https://github.com/imsun/gitment#options) (사용 x)~~
  * **현재 해결책이 나오지 않음. 검색하면 솔루션이 몇 개 나오긴 하는데 전부 서버 만료로 적용해도 안됨**
  * 기존 icarus 파일을 이용하면 에러 발생```object ProgressEvent```, ```Comments Not Initialized```<br>: 해당 테마를 만든 곳의 서버가 만료되어서 그런 것
  * icarus 폴더의 layout/comment/gitment.ejs의 내용 변경
    ```ejs
    <link rel="stylesheet" href="https://imsun.github.io/gitment/style/default.css">
    <script src="https://imsun.github.io/gitment/dist/gitment.browser.js"></script>
    여기부분을

    <link rel="stylesheet" href="https://jjeejj.github.io/css/gitment.css">
    <script src="https://www.wenjunjiang.win/js/gitment.js"></script>
    ```
  * icarus 폴더의 _config.yml 변경
    ```yml
    comment:
        # Name of the comment plugin 
        type: gitment
        owner: kimkyeongnam
        repo: kimkyeongnam.github.io
        client_id: github oauth 발급 참고
        client_secret: github oauth 발급 참고
    ```

### [Gitalk](https://github.com/gitalk/gitalk) : 현재 사용
  * Gitment랑 동작 원리가 똑같음. 그냥 다자인만 조금 다름 ~~그럼 gitment 안되면 같이 실패해야지 왜 되는건데~~
  * icarus 폴더의 _config.yml 변경
    ```yml
    comment:
        # Name of the comment plugin 
        type: gitalk
        owner: kimkyeongnam
        repo: kimkyeongnam.github.io
        client_id: github oauth 발급 참고
        client_secret: github oauth 발급 참고
        admin: kimkyeongnam
    ```
  * ```Related Issues not found```라는 에러가 난다면 ```Login with Github```버튼을 눌러주자.<br>
    localhost가 아닌 deploy 상태에서 해야 먹히는 듯

<br><br>

## MathJax
### [Hexo Filter MathJax](https://github.com/stevenjoezhang/hexo-filter-mathjax)
  * Markdown으로 공식 쓸 수 있도록 지원해줌

<br><br>

## [FeedBurner](https://feedburner.google.com/)
  * xml 파일에서 에러가 날 시, <디렉토리명>/source/rss/atom.xml을 생성 후 feedburner에 접속해서 구독 설정하면 됨<br>
    (다만 클라이언트 번호가 잘보여서.. 이거 이렇게 나둬도 되나 싶은데 일단 이렇게 하면 구독설정 할 수 있음)
