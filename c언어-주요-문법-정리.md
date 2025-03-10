<html>
<body>
<!--StartFragment--><html><head></head><body><p>C 언어의 주요 문법을 정리해보겠습니다.</p>
<hr>
<h2><strong>1. 기본 문법</strong></h2>
<h3><strong>(1) 프로그램 구조</strong></h3>
<p>C 언어 프로그램은 기본적으로 <code inline="">main()</code> 함수에서 실행이 시작됩니다.</p>
<pre><code class="language-c">#include &lt;stdio.h&gt;

int main() {
    printf("Hello, World!\n");  // 출력
    return 0;
}
</code></pre>
<h3><strong>(2) 주석</strong></h3>
<ul>
<li>한 줄 주석: <code inline="">// 주석 내용</code></li>
<li>여러 줄 주석: <code inline="">/* 주석 내용 */</code></li>
</ul>
<hr>
<h2><strong>2. 변수와 자료형</strong></h2>
<h3><strong>(1) 기본 자료형</strong></h3>

자료형 | 크기(Byte) | 범위
-- | -- | --
char | 1 | -128 ~ 127 (or 0 ~ 255)
int | 4 | -2,147,483,648 ~ 2,147,483,647
float | 4 | 약 ±3.4 × 10^38
double | 8 | 약 ±1.7 × 10^308


<pre><code class="language-c">char ch = 'A';
int num = 10;
float pi = 3.14f;
double d = 3.141592;
</code></pre>
<hr>
<h2><strong>3. 연산자</strong></h2>
<h3><strong>(1) 산술 연산자</strong></h3>
<p><code inline="">+</code>, <code inline="">-</code>, <code inline="">*</code>, <code inline="">/</code>, <code inline="">%</code> (나머지 연산)</p>
<h3><strong>(2) 관계 연산자</strong></h3>
<p><code inline="">==</code>, <code inline="">!=</code>, <code inline="">&gt;</code>, <code inline="">&lt;</code>, <code inline="">&gt;=</code>, <code inline="">&lt;=</code></p>
<h3><strong>(3) 논리 연산자</strong></h3>
<p><code inline="">&amp;&amp;</code> (AND), <code inline="">||</code> (OR), <code inline="">!</code> (NOT)</p>
<h3><strong>(4) 대입 연산자</strong></h3>
<p><code inline="">=</code>, <code inline="">+=</code>, <code inline="">-=</code>, <code inline="">*=</code>, <code inline="">/=</code>, <code inline="">%=</code></p>
<pre><code class="language-c">int a = 10, b = 20;
int sum = a + b;  // 30
int mod = a % 3;  // 1
</code></pre>
<hr>
<h2><strong>4. 제어문</strong></h2>
<h3><strong>(1) 조건문 (<code inline="">if</code>, <code inline="">else if</code>, <code inline="">else</code>)</strong></h3>
<pre><code class="language-c">if (num &gt; 0) {
    printf("양수입니다.\n");
} else if (num &lt; 0) {
    printf("음수입니다.\n");
} else {
    printf("0입니다.\n");
}
</code></pre>
<h3><strong>(2) <code inline="">switch-case</code> 문</strong></h3>
<pre><code class="language-c">switch (num) {
    case 1:
        printf("One\n");
        break;
    case 2:
        printf("Two\n");
        break;
    default:
        printf("Other\n");
}
</code></pre>
<hr>
<h2><strong>5. 반복문</strong></h2>
<h3><strong>(1) <code inline="">for</code> 문</strong></h3>
<pre><code class="language-c">for (int i = 0; i &lt; 5; i++) {
    printf("%d\n", i);
}
</code></pre>
<h3><strong>(2) <code inline="">while</code> 문</strong></h3>
<pre><code class="language-c">int i = 0;
while (i &lt; 5) {
    printf("%d\n", i);
    i++;
}
</code></pre>
<h3><strong>(3) <code inline="">do-while</code> 문</strong></h3>
<pre><code class="language-c">int i = 0;
do {
    printf("%d\n", i);
    i++;
} while (i &lt; 5);
</code></pre>
<hr>
<h2><strong>6. 배열</strong></h2>
<pre><code class="language-c">int arr[5] = {1, 2, 3, 4, 5};
printf("%d\n", arr[0]); // 1
</code></pre>
<p>2차원 배열:</p>
<pre><code class="language-c">int matrix[2][3] = {{1, 2, 3}, {4, 5, 6}};
printf("%d\n", matrix[1][2]); // 6
</code></pre>
<hr>
<h2><strong>7. 함수</strong></h2>
<pre><code class="language-c">int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(3, 4);
    printf("%d\n", result); // 7
    return 0;
}
</code></pre>
<hr>
<h2><strong>8. 포인터</strong></h2>
<pre><code class="language-c">int num = 10;
int *ptr = &amp;num;
printf("%d\n", *ptr);  // 10
</code></pre>
<hr>
<h2><strong>9. 구조체 (<code inline="">struct</code>)</strong></h2>
<pre><code class="language-c">struct Student {
    char name[20];
    int age;
    float grade;
};

int main() {
    struct Student s1 = {"Alice", 20, 3.5};
    printf("%s, %d, %.1f\n", s1.name, s1.age, s1.grade);
}
</code></pre>
<hr>
<p>이 정도면 C 언어의 주요 문법을 이해하는 데 충분할 거예요. 더 궁금한 점이 있나요? 😊</p></body></html><!--EndFragment-->
</body>
</html>