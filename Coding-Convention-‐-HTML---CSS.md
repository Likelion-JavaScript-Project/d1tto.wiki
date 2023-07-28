<html>
<body>
<!--StartFragment--><h2>HTML/CSS</h2>
<ol>
<li>
<p>마크업 시 고려사항</p>
<ul>
<li>예시
<ol>
<li>img 태그에 alt(대체 텍스트) 부여</li>
<li>form 태그 내 label 필요(a11yHidden 처리)</li>
<li>section/div 내 heading이 없어도 heading 부여(a11yHidden 처리)</li>
<li>맡은 부분 마크업 완료시 validator확인(유효성 검증)</li>
<li>a태그 내 target=”_blank”지정시 rel=”noreferrer noopener” 속성 부여</li>
</ol>
</li>
</ul>
</li>
<li>
<p>클래스 이름에서 형태, 기능, 역할을 유추할 수 있게 만든다.</p>
<ul>
<li>
<p>예시</p>
<pre><code class="language-css">.page__title{}
.section__title{}
.sub__title{}
</code></pre>
</li>
</ul>
</li>
<li>
<p>CSS 스타일링에 있어서 요소형 셀렉터나 ID 셀렉터 사용을 권장하지 않는다. 기본적으로 클래스 셀렉터를 사용한다.</p>
<ul>
<li>
<p>예시</p>
<pre><code class="language-css">/* 잘못된 예: 요소형 셀렉터를 사용함 */
a{...}
a.button{...}

/* 올바른 예: 클래스 셀렉터만 사용함 */
.button {...}
</code></pre>
</li>
</ul>
</li>
<li>
<p>클래스 이름은 영문 소문자, 대문자, 숫자, 언더스코어 2개 (__) 로 작성한다.</p>
<ul>
<li>
<p>예시</p>
<pre><code class="language-css">globa nav =&gt; global__nav
</code></pre>
</li>
</ul>
</li>
<li>
<p>이름은 영문 소문자로만 시작할 수 있다.</p>
<ul>
<li>
<p>예시</p>


잘못된 예 | 올바른 예
-- | --
Button | button
_button | button


</li>
</ul>
</li>
</ol>
<p>참고페이지</p>
<p><a href="https://www.notion.so/cd7c5613bd1f41f185dd51f6dbd35a91?pvs=21"><a href="https://www.notion.so/cd7c5613bd1f41f185dd51f6dbd35a91">https://www.notion.so/cd7c5613bd1f41f185dd51f6dbd35a91</a></a></p>
<p><a href="https://www.notion.so/8-Coding-Convention-46852f41e5fb48608a687e0b1038f26c?pvs=21"><a href="https://www.notion.so/8-Coding-Convention-46852f41e5fb48608a687e0b1038f26c">https://www.notion.so/8-Coding-Convention-46852f41e5fb48608a687e0b1038f26c</a></a></p>
<!--EndFragment-->
</body>
</html>