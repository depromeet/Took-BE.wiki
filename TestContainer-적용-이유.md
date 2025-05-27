<h2>TestContainer의 이점</h2>
<h3>1. <strong>테스트 환경의 현실성</strong></h3>
<ul>
<li><strong>문제점</strong>: 기존 테스트 방식(Local, In-Memory DB, Embedded Library 등)은 실제 운영 환경과 차이가 커서 Production 환경에서 발생할 수 있는 문제를 사전에 탐지하기 어렵다.</li>
<li><strong>해결책</strong>: Testcontainers는 실제 운영 환경과 유사한 Docker 컨테이너를 이용해 테스트를 진행함으로써, Production 환경과 동일한 조건에서 테스트를 수행할 수 있다.</li>
</ul>
<hr>
<h3>2. <strong>테스트의 멱등성 보장</strong></h3>
<ul>
<li><strong>문제점</strong>: 기존 테스트 방식에서는 데이터 초기화나 클린업(cleanup)이 번거롭고, 멱등성(idempotent)을 보장하기 어렵다.</li>
<li><strong>해결책</strong>: Testcontainers는 테스트 메서드 실행 전후로 컨테이너를 자동으로 관리(start/stop)하여 테스트 환경을 매번 새롭게 초기화할 수 있으므로 멱등성을 보장한다.</li>
</ul>
<hr>
<h3>3. <strong>귀차니즘 해소</strong></h3>
<ul>
<li><strong>문제점</strong>: 기존의 Docker-compose, 설정 파일 관리, 포트 충돌 처리 등의 작업은 복잡하고 반복적이다.</li>
<li><strong>해결책</strong>: Testcontainers는 Java 코드로 컨테이너를 직접 제어할 수 있어, 추가적인 Docker 설정 없이 코드만으로 간단하게 테스트 환경을 구성할 수 있다.</li>
</ul>
<hr>
<h3>4. <strong>병렬 테스트 지원</strong></h3>
<ul>
<li><strong>문제점</strong>: 병렬 테스트 시 포트 충돌이나 컨테이너 간 간섭이 발생할 가능성이 높다.</li>
<li><strong>해결책</strong>: Testcontainers는 병렬 테스트를 지원하며, 독립적인 컨테이너 관리로 포트 충돌 문제를 방지할 수 있다.</li>
</ul>
<hr>
<h3>5. <strong>다양한 모듈 지원</strong></h3>
<ul>
<li><strong>문제점</strong>: 기존 방식에서는 데이터베이스, 검색엔진, 외부 서비스 연동 등 각기 다른 테스트 환경을 별도로 구성해야 하는 부담이 있다.</li>
<li><strong>해결책</strong>: Testcontainers는 MySQL, Elasticsearch, MockServer 등 다양한 모듈을 지원해, 복잡한 설정 없이 필요한 환경을 쉽게 테스트할 수 있다.</li>
</ul>
<hr>
<h3>6. <strong>안전성 향상</strong></h3>
<ul>
<li><strong>문제점</strong>: Mocking은 테스트 속도를 높이고 비즈니스 로직에 집중할 수 있게 하지만, 실제 DB와 연동했을 때 발생할 수 있는 문제를 탐지하지 못할 가능성이 있다.</li>
<li><strong>해결책</strong>: Testcontainers는 실제 데이터베이스와 연동된 환경에서 테스트를 수행하므로, Mocking에서 발생할 수 있는 안전성 문제를 줄이고, 테스트 신뢰도를 높인다.</li>
</ul>
<hr>
<h3>7. <strong>운영 환경과 유사한 조건 제공</strong></h3>
<ul>
<li>Testcontainers는 클라우드에서 동작하는 Production 환경과 거의 동일한 조건에서 테스트를 수행할 수 있다. 이를 통해 배포 후 발생 가능한 문제를 사전에 줄일 수 있다.</li>
</ul>
<hr>
<h2>결론</h2>
<p>Testcontainers는 귀찮고 번거로운 테스트 환경 설정 문제를 해결하며, 멱등성을 보장하고, 운영 환경과 유사한 테스트 환경을 손쉽게 구성할 수 있는 강력한 도구라고 생각했습니다!</p>
<p>이를 통해 테스트 환경 구축에 대한 불필요한 resource를 줄이고 test의 품질을 유지하고자 합니다!</p>
<hr>
<h2>Test 방법</h2>
<h3>1. Gradle 명령어로 실행 (터미널)</h3>
<pre><code class="language-bash">./gradlew test
</code></pre>
<h3><strong>📌 특정 테스트 클래스만 실행하는 방법</strong></h3>
<pre><code class="language-bash">./gradlew test --tests &quot;com.example.MyTestClass&quot;

</code></pre>
<ul>
<li>특정 클래스의 테스트만 실행</li>
</ul>
<pre><code class="language-bash">./gradlew test --tests &quot;com.example.MyTestClass.testMethod&quot;
</code></pre>
<h2><strong>🚀 명령어 정리</strong></h2>

실행 방법 | 명령어
-- | --
모든 테스트 실행 | ./gradlew test
특정 클래스 테스트 실행 | ./gradlew test --tests "com.example.MyTestClass"
특정 메서드 테스트 실행 | ./gradlew test --tests "com.example.MyTestClass.testMethod"
테스트 + 커버리지 실행 | ./gradlew test jacocoTestReport
Gradle 빌드 시 테스트 제외 | ./gradlew build -x test
상세 로그 확인 | ./gradlew test --info


<h3>intellij</h3>
<p>클래스/메서드 왼쪽의 실행 아이콘 클릭</p>

![image](https://github.com/user-attachments/assets/751e4a1e-803d-4c5f-a795-d6331ca3d410)

<h3>전체 실행 gradle 창에서 test 클릭</h3>

![image](https://github.com/user-attachments/assets/cc86a68d-8fc0-4d7b-81ca-7d3ef5c54456)

<!-- notionvc: 9063260d-8d34-47b5-b345-25f5ba998138 -->