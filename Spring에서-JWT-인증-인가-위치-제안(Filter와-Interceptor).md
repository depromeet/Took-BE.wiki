<h3><strong>1. 문제 제기</strong></h3>
<ul>
<li>현재 <code>Filter</code>에서 <code>sendError</code>를 통해 응답 바디를 일관된 형태로 변환하고 있음.</li>
<li>하지만 코드가 복잡해지고 유지보수성이 떨어지는 문제가 발생함.</li>
<li><code>Filter</code> 대신 <code>Interceptor</code>를 활용하면 응답 바디를 더 쉽게 통일할 수 있지 않을까?</li>
</ul>
<h3><strong>2. Filter를 선택한 이유 (나경호)</strong></h3>
<ul>
<li>요청을 <strong>가장 앞단에서</strong> 막을 수 있다는 점이 장점.</li>
<li>일반적으로 <strong>인증/인가는 Filter에서 처리하는 것이 일반적</strong>이므로, 자연스럽게 Filter를 선택.</li>
<li><code>Filter</code>는 <strong>보안 및 성능상 이점</strong>이 있음.
<ul>
<li>요청이 DispatcherServlet까지 가지 않고 차단 가능 → 불필요한 리소스 낭비 방지.</li>
<li>클라이언트에서 잘못된 요청을 보낸 경우, 빠르게 차단할 수 있음.</li>
</ul>
</li>
</ul>
<h3><strong>3. Interceptor를 제안한 이유 (손채영)</strong></h3>
<ul>
<li><code>Interceptor</code>는 <strong>SpringContainer의 DispatcherServlet 이후에 동작</strong>하므로, 요청에 대해 더 상세한 정보를 확인할 수 있음 (특히 다른 비즈니스 로직과 같이 GlobalExceptionHandler 활용이 가능하다는 점)</li>
<li><code>Filter</code>에서 <code>sendError</code>를 호출하는 방식보다, Interceptor를 활용하여 공통된 응답 바디를 처리하는 것이 더 일관적일 수 있음.</li>
<li><strong>필터와 인터셉터 사이에 인증 관련 로직이 존재하는 경우, 반드시 필터에서 처리해야 하지만, 그렇지 않다면 인터셉터에서도 충분히 가능</strong>.</li>
</ul>
<h3><strong>4. 필터 vs 인터셉터의 차이점</strong></h3>

  | Filter | Interceptor
-- | -- | --
동작 시점 | DispatcherServlet 실행 전 | DispatcherServlet 실행 후
동작 영역 | Servlet 레벨 (HttpServletRequest, HttpServletResponse) | Spring 레벨 (HandlerMethod 정보 접근 가능)
주요 역할 | 인증, 인가, 보안, 로깅, 요청/응답 변조 | 컨트롤러 접근 전후 처리, 추가적인 로깅 및 비즈니스 로직 수행 가능
응답 처리 | sendError()로 차단 가능 | 응답 조작 용이, 예외 핸들링 가능
예외 처리 | 예외 발생 시 직접 응답 처리 | @ControllerAdvice와 연계 가능


<h3><strong>5. 추가 참고 자료</strong></h3>
<ol>
<li><a href="https://blog.naver.com/chgy2131/223436696967">Spring에서 Filter를 사용하는 이유</a></li>
<li><a href="https://velog.io/@tomy8964/Spring-%EC%99%9C-Filter%EC%97%90%EC%84%9C-JWT-%EC%9D%B8%EC%A6%9D%EC%9D%84-%EC%B2%98%EB%A6%AC%ED%95%98%EB%8A%94%EA%B0%80">JWT 인증을 왜 Filter에서 처리하는가?</a></li>
</ol>
<h3><strong>6. 결론 및 제안</strong></h3>
<ul>
<li><strong>Filter 유지가 적절한 경우</strong>
<ul>
<li>인증/인가 같은 <strong>보안 관련 로직</strong>이 포함되어 있는 경우.</li>
<li>요청을 <strong>가장 빠르게 차단</strong>해야 하는 경우 (불필요한 컨트롤러 접근 방지).</li>
<li>DispatcherServlet까지 가기 전에 로직을 수행하는 것이 성능적으로 더 유리한 경우.</li>
</ul>
</li>
<li><strong>Interceptor로 변경이 유리한 경우</strong>
<ul>
<li>요청/응답 데이터를 조작할 필요가 있는 경우.</li>
<li>예외 처리를 통합해서 관리하고 싶은 경우.</li>
<li>필터와 인터셉터 사이에서 인증을 처리하는 별도의 로직이 존재하지 않는 경우.</li>
</ul>
</li>
</ul>